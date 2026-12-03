---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [src/octop/launch.py, src/octop/api/app.py, src/octop/infra/server.py, src/octop/config.py, src/octop/api/middleware/jwt_auth.py, src/octop/api/deps.py, pyproject.toml, AGENTS.md]
symbols: [run_foreground, build_app, OctopServer, AppRuntime, SharedServices, load_config, install_jwt_auth, get_server]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md, contracts/configuration.md]
---

# 系统技术架构

Octop 是自托管多用户多 Agent AI 助手：单进程承载 FastAPI HTTP、React Dashboard、Click CLI、IM 通道与 APScheduler Cron，状态全部从控制面板库（默认 SQLite WAL，可选 PostgreSQL）重建，无外部消息队列；四层运行时库（octop-harness / gateway / memory / browser）以同进程依赖组合进一个 `octop run`。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        HTTP["FastAPI /api + WS + SSE"]
        CLI["Click CLI / ACP stdio"]
        IM["IM Webhook / Cron"]
    end
    subgraph app ["业务编排层"]
        ROUTERS["api/routers"]
        PROCESSOR["GlobalProcessor"]
    end
    subgraph core ["核心引擎层"]
        AGENTS["AgentManager / HarnessAgent"]
        CRON["CronManager / ProactiveCareScheduler"]
    end
    subgraph infra ["存储与外部下游层"]
        SERVICES["SharedServices / RepoBundle"]
        WRAP["skills / market / connectors / cloud / bridge"]
    end
    HTTP --> ROUTERS
    CLI --> ROUTERS
    IM --> PROCESSOR
    ROUTERS --> PROCESSOR
    ROUTERS --> SERVICES
    PROCESSOR --> AGENTS
    PROCESSOR --> SERVICES
    AGENTS --> WRAP
    CRON --> PROCESSOR
    SERVICES --> WRAP
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令 |
|---|---|---|---|
| 接入与触发层 | `src/octop/api/`、`src/octop/cli/` | 协议解析、JWT 守门、参数初验、SSE/WS 分发 | 禁止直接拼装底层 SQL 或下游私有字典 |
| 业务编排层 | `src/octop/infra/gateway/process/`、`api/routers/` | 用例编排、归属/配额规则、上下游参数转换 | 禁止承载 harness 运行时行为 |
| 核心引擎层 | `src/octop/infra/agents/`、`infra/cron/`、`infra/knowledge/` | 专家生命周期、定时任务、RAG 索引 | 禁止 import `api/` / `cli/` / `launch.py` |
| 存储与适配层 | `src/octop/infra/db/`、`infra/backend/`、`infra/skills/`、`infra/market/` | 参数化 SQL、快照文件、缓存、下游协议发送 | 外部域名与凭据一律走配置项 |

分层红线源自 `AGENTS.md` §5：`octop.config` 只依赖标准库/pydantic，`infra/utils/` 与 `infra/db/repos/` 不反向依赖上层领域包，唯一允许同时 import `infra.server` 与 `api.app` 的是 `src/octop/launch.py:80-87`。

## 2. 核心主要业务速览

| 核心业务主线 | 关键入口 | 主干链路 | 流程专页 |
|---|---|---|---|
| 聊天轮次（🔥 持续迭代） | `WS /api/agents/{agent_id}/chat/ws`（`src/octop/api/routers/chat/ws.py:54`）、SSE chat 路由 | `api/routers/chat` → `GlobalProcessor.__call__` → `octop-harness` → `SharedServices` → SSE/WS | [`../business/chat-turn.md`](../business/chat-turn.md) |
| 专家生命周期（🏛️ 稳定基石） | `POST /api/agents`（`src/octop/api/routers/agents.py:346`） | `AgentManager` → `BackendWorkspace` → `agents` 表 | [`../business/agent-lifecycle.md`](../business/agent-lifecycle.md) |
| 定时与主动关怀（🏛️ 稳定基石） | `CronManager.boot`（`src/octop/infra/cron/manager.py:107`） | APScheduler → `CronDeliveryService` → `Gateway` | [`../business/cron-scheduling.md`](../business/cron-scheduling.md) |
| 首启向导（⚠️ 高危热点） | `POST /api/setup/database`（`src/octop/api/routers/setup.py:359`） | `bind_control_plane` → `run_migrations` → `_boot_runtime` | [`../business/setup-wizard.md`](../business/setup-wizard.md) |
| 连接器 OAuth / MCP（🔥 持续迭代） | `POST /api/connectors/oauth/start`（`src/octop/api/routers/connectors.py:1706`） | PKCE → 下游 token → `ConnectorRepo` → MCP `tools/call` | [`../business/connector-oauth.md`](../business/connector-oauth.md) |
| 技能市场（🧊 存量低频） | `GET /api/skills/hub/search` | `skillhub_market.py` → HTTP → ZIP 校验 | [`../integrations/downstream/skillhub-market.md`](../integrations/downstream/skillhub-market.md) |

## 3. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
src/octop/launch.py:67 run_foreground()
  ├─ [1. domain] src/octop/launch.py:86-87 OctopServer() + await srv.start()
  │    └─ src/octop/infra/server.py:400 start()
  │         ├─ [config] load_config (src/octop/config.py:596) + _setup_logging (:844)
  │         ├─ [catalog] ExpertCatalog.refresh / SubagentCatalog.refresh (:423-429)
  │         ├─ [plugins] PluginManager.seed_bundled / load_installed (:431-437)
  │         ├─ [defer?] should_defer_control_plane_db (:443) -> 是则仅发向导密码并 return
  │         └─ [db+runtime] _open_control_plane (:477) -> _boot_runtime (:498)
  │              ├─ open_database -> run_migrations -> build_shared_services (:479-482)
  │              ├─ _ensure_jwt_secret (:486) / sync_provider_preset_models (:503)
  │              ├─ AgentManager (:537) / Gateway (:563) / CronManager (:588)
  │              ├─ ProactiveCareService + Scheduler (:612-632) / registry.boot (:634)
  │              ├─ UserManager + BridgeManager (:638-679) / AppRuntime (:681-689)
  │              └─ resume_pending_index_jobs / graph_jobs (:705-706) + run_startup_hooks (:721)
  ├─ [2. listen] build_listen_plan (src/octop/launch.py:102) + resolve_tls_paths (:100)
  ├─ [3. http] build_app(srv) (:117) -> install middleware + 77 路由挂载 + SPA 兜底
  ├─ [4. workers] MemorySlimControl.start (:170-176) + asyncio.gather(uvicorn.Server.serve)
  └─ [5. shutdown] finally: memory_control.close / _cancel_background_task / srv.stop (:177-180)
```

停机由 `OctopServer._teardown_runtime`（`src/octop/infra/server.py:815-840`）按「extension → agently_auth → proactive → cron → gateway → agent_registry → user_manager → db.close」顺序回收。

## 4. 跨切面工程机制速查表

| 机制维度 | 核心符号与锚点 | 全局实现规则 |
|---|---|---|
| 认证鉴权与租户隔离 | `install`（`src/octop/api/middleware/jwt_auth.py:33`）、`current_user`（`src/octop/api/deps.py:221`） | Bearer/query token → `request.state.octop_user`；`_assert_agent_owner` 逐资源校验，admin 豁免 |
| 并发、锁与线程卸载 | `asyncio.to_thread`（`src/octop/infra/server.py:503`、`:548`）、`ThreadPoolExecutor`（`src/octop/infra/cloud/tencent.py:621`） | 阻塞 IO 必须卸载，禁止 async 内直接跑 sqlite/git |
| 缓存与指纹失效 | `_MemoryCache`（`src/octop/api/common/memory_client.py:57`）、`cached`（`src/octop/infra/market/source.py:31`） | 指纹变化才重建；写后主动 `invalidate` |
| 异常到协议状态映射 | `_install_exception_handlers`（`src/octop/api/app.py:86-107`） | `OctopError` → `exc.status` + 本地化包络；未捕获异常 → `INTERNAL_ERROR` 500 |
| 外部边界与默认降级 | `is_local_network_failure`（`src/octop/infra/market/http.py:71`）、`skill_market_failure_status`（`src/octop/infra/skills/skillhub_market.py:65`） | 下游不可用显式报错/降级，不写残缺数据 |
| 国际化 | `tr`（`src/octop/i18n/loader.py:44`）、`resolve_user_locale`（`src/octop/infra/utils/locale.py`） | 服务端文案走 en/zh bundle，禁止硬编码英文用户可见串 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改启动顺序：`src/octop/infra/server.py:498-721` → 本页第 3 节调用树 → [`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md) 边表 → `tests/unit/` 全量。
2. 改分层红线：`AGENTS.md` §5 → [`../architecture/index.md`](../architecture/index.md) 第 3 节 → [`../operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) ADR-04。
3. 新增运行时库：`pyproject.toml:13-60` 依赖 → [`../integrations/index.md`](../integrations/index.md) 注册表 → [`../operations/boundary.md`](../operations/boundary.md) 黑盒清单。
4. 改监听/TLS：`src/octop/launch.py:92-168` → [`../contracts/configuration.md`](../contracts/configuration.md) → [`../operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md)。
