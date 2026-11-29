---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [src/octop/launch.py, src/octop/api/app.py, src/octop/infra/server.py, src/octop/config.py, src/octop/api/deps.py, src/octop/infra/db/services.py, src/octop/infra/backend/resolver.py, src/octop/infra/errors.py, AGENTS.md]
symbols: [run_foreground, build_app, OctopServer.start, OctopServer.stop, load_config, get_server, SharedServices, resolve_agent_backend_spec, ErrorCode]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md, business/index.md]
---

# 系统技术架构

单进程自托管 AI 助手平台：FastAPI + uvicorn 提供 HTTP/WebSocket，React 仪表盘与 Click CLI 是纯客户端，IM 通道由 `octop-gateway` 汇聚，APScheduler 承载定时任务；全站无外部队列，控制面状态集中在 SQLite 或 PostgreSQL，Agent 工作区文件经外部库 `BackendWorkspace` 读写。依赖方向向内，越界禁令见 `AGENTS.md:114-121`。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        HTTP["dashboard / CLI / HTTP API (src/octop/api/app.py:110)"]
        Ws["WebSocket 与 IM 网关 (src/octop/infra/gateway/gateway.py:271)"]
        Sched["Cron 与主动关怀 (src/octop/infra/cron/manager.py:75)"]
    end
    subgraph app ["业务编排与转换层"]
        Svc["OctopServer 与 SharedServices (src/octop/infra/server.py:400)"]
        Proc["GlobalProcessor 会话投影 (src/octop/infra/gateway/process/processor.py:906)"]
    end
    subgraph core ["核心引擎层"]
        Engine["AgentManager 注册表 (src/octop/infra/agents/manager.py:574)"]
        Harness["octop-harness 运行时 (外部库)"]
    end
    subgraph infra ["存储与外部下游层"]
        Store["控制面 DB 与仓储 (src/octop/infra/db/services.py:136)"]
        Wrap["下游业务封装 (connectors/, voice/, skills/)"]
    end
    HTTP --> Svc
    Ws --> Proc
    Sched --> Svc
    Svc --> Engine
    Proc --> Engine
    Engine --> Harness
    Engine --> Store
    Svc --> Wrap
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与触发层 | `src/octop/api/`、`src/octop/cli/` | 协议解析、JWT 鉴权、参数初验、静态资源兜底 | 禁止直接拼装底层 SQL 或下游私有字典 |
| 业务编排层 | `src/octop/infra/server.py`、`infra/gateway/process/`、`infra/cron/` | 单例装配、用例编排、会话键与线程绑定、上下游参数转换 | 禁止把业务规则写进 `api/routers/` |
| 核心引擎层 | `src/octop/infra/agents/`、外部 `octop-harness` | Agent 生命周期、turn 编排、MCP 工具缓存、状态机 | 禁止耦合外层 HTTP/UI 框架对象 |
| 存储与适配层 | `src/octop/infra/db/`、`infra/backend/`、`infra/connectors/` | 参数化 SQL、双方言迁移、工作区后端解析、下游协议发送 | 外部域名与凭据一律走配置项，禁止硬编码 |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
octop run -> src/octop/cli/registry.py:9 -> src/octop/launch.py:183 run_foreground_blocking()
  └─ src/octop/launch.py:86 OctopServer() -> :87 await srv.start()
       ├─ [1. paths]    src/octop/infra/server.py:404 ensure_root()
       ├─ [2. env]      :410-412 apply_env_file(...)；:413 _setup_logging()
       ├─ [3. config]   :420 ensure_mobile_capabilities_probed(...)；src/octop/config.py:596 load_config()
       ├─ [4. catalogs] :423-429 ExpertCatalog / SubagentCatalog.refresh()
       ├─ [5. plugins]  :431-437 PluginManager.seed_bundled() / load_installed()
       ├─ [6. defer]    :443 should_defer_control_plane_db() -> greenfield 时延迟绑定并 return
       ├─ [7. db]       :479 open_database() -> :481 run_migrations() -> :482 build_shared_services()
       ├─ [8. runtime]  :487 _boot_runtime() -> :537 AgentManager / :563 Gateway / :569 gateway.boot()
       ├─ [9. cron]     :588 CronManager / :595 boot()；:638 UserManager / :639 boot()
       └─ [10. ready]   :681 AppRuntime(...) 挂到 server.app_runtime
  └─ src/octop/launch.py:117 build_app(srv) -> :145-147 中间件 -> :246 路由挂载
  └─ :173-176 MemorySlimControl.start() + asyncio.gather(uvicorn.Server.serve)
  └─ [shutdown] :178-180 memory_control.close() / 取消后台任务 / await srv.stop() (src/octop/infra/server.py:806)
```

`src/octop/launch.py:67` 是唯一允许同时 import `infra/server` 与 `api/app` 的装配根（`AGENTS.md:148`）。若 `:443` 判定为 greenfield，`services` 保持 `None` 直到首装向导的 `bind_control_plane`（`src/octop/infra/server.py:460`）完成；期间全站由 `src/octop/api/middleware/setup_lockdown.py:25` 锁定。

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 认证鉴权与租户隔离 | `get_server`（`src/octop/api/deps.py:95`）、`current_user`（`:221`）、`require_admin`（`:275`）、`is_jwt_exempt_request`（`:91`） | JWT 每请求校验，`agents.user_id` 行级归属，admin 豁免；免登路径由 `:41-81` 两张白名单表控制 |
| 并发、锁与线程卸载 | `_lock`（`src/octop/infra/agents/manager.py:627`）、`_agent_lifecycle_locks`（`:630`）、`_thread_execution_locks`（`:635`） | 阻塞 IO 必须 `run_in_executor`（`AGENTS.md:370`）；会话锁在 `src/octop/infra/cron/delivery.py:121` 串行化投递 |
| 缓存与指纹失效 | `_mcp_tool_cache`（`src/octop/infra/agents/manager.py:689`）、`dashboard_cache_control`（`src/octop/api/app.py:36`） | 本仓无统一内容指纹缓存；MCP 工具缓存随 `reload`（`:2407`）重建，静态资源按内容哈希缓存 |
| 异常到协议状态映射 | `_install_exception_handlers`（`src/octop/api/app.py:86`）、`_DEFAULT_STATUS`（`src/octop/infra/errors.py:195`）、`to_envelope`（`:417`） | 179 个 `ErrorCode` 1:1 映射 HTTP 状态，全表见 [错误码字典](../contracts/error-codes.md) |
| 外部边界与默认降级 | `resolve_agent_backend_spec`（`src/octop/infra/backend/resolver.py:92`）、`safe_request`（`src/octop/infra/utils/ssrf_guard.py:255`） | 未配置外部服务时本地 filesystem 后端与 Fixture 降级；详见 [上下游集成总览](../integrations/index.md) |
| 国际化 | `src/octop/i18n/loader.py`、`src/octop/infra/utils/locale.py` | 用户偏好 → `Accept-Language` → 通道提示；服务端文案走 `en.json`/`zh.json`（`AGENTS.md:274-298`） |
| 可观测性 | `METRICS`（`src/octop/infra/metrics.py:10`）、`src/octop/api/routers/admin.py:79` | 进程内计数器，重启清零；诊断入口见 [排障 Runbook](../operations/runbook-and-observability.md) |

## 4. 分层红线与单进程不变量

1. **单进程不变量**：`docs/adr/001-single-process-model.md` 与 `docs/architecture.md:32-34` 明确无独立 worker、无外部 MQ；全部状态重建自控制面 DB。
2. **依赖向内不变量**：`AGENTS.md:93`；`infra/` 不得 import `api/`、`cli/`、`launch.py`，`api/` 不得 import `cli/`。
3. **双键资源不变量**：`AGENTS.md:255-270`，资源表用整数 `id` + 公开串 `{entity}_id`，子表只引用公开串。
4. **写时契约闭合**：损坏配置拒绝改写（`src/octop/config.py:609-618`），迁移成对且幂等（`src/octop/infra/db/migrate.py:2766`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改启动序列：改 `src/octop/infra/server.py:400` 后同步 `src/octop/launch.py:86-117` 的装配顺序、[部署与运行时](../operations/deployment-and-runtime.md) 的进程拓扑与本页 §2 的调用树。
- 新增分层模块：先在 `AGENTS.md:102` 的允许/禁止 import 表登记，再更新 [组件技术架构总表](../architecture/index.md) 与 [模块依赖矩阵](../architecture/module-dep-matrix.md)。
- 调整鉴权或异常映射：同步 `src/octop/api/deps.py:41` 白名单、`src/octop/infra/errors.py:195` 状态表与 [错误码字典](../contracts/error-codes.md)。
- 运行时库升级：按 [认知边界声明](../operations/boundary.md) 确认行为归属仓库，改 `pyproject.toml:24-27` 后跑 `make all`。
