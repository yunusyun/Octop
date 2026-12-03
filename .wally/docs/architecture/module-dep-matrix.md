---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [src/octop/launch.py, src/octop/api/app.py, src/octop/api/deps.py, src/octop/infra/server.py, src/octop/infra/db/services.py, src/octop/infra/gateway/process/processor.py, src/octop/config.py, AGENTS.md]
symbols: [run_foreground, build_app, get_server, OctopServer, SharedServices, Gateway, GlobalProcessor, AgentManager, CronManager, OctopConfig]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [operations/pitfalls-and-adr.md, operations/dev-and-test.md]
---

# 仓内模块依赖矩阵与影响面图谱

刻画各模块之间真实调用边、高扇入底座枢纽与循环/延迟导入边界，供 Agent 评估重构波及范围；组件清单见 [`architecture/index.md`](index.md)，红线来源 `AGENTS.md` §5。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    UI["dashboard / CLI"] --> LAUNCH["launch.py"]
    LAUNCH --> API["api/app.py"]
    LAUNCH --> SERVER["infra/server.py"]
    API --> DEPS["api/deps.py"]
    API --> ROUTERS["api/routers"]
    SERVER --> SERVICES["infra/db/services.py"]
    SERVER --> ENGINE["infra/gateway/process"]
    SERVER --> WORKER["infra/cron"]
    ROUTERS --> SERVICES
    ENGINE --> SERVICES
    ENGINE --> HARNESS["octop-harness 外部库"]
    WORKER --> ENGINE
    SERVICES --> DB["SQLite / PostgreSQL"]
    SERVICES --> CONFIG["octop/config.py"]
```

图中 12 个节点、14 条边均来自真实 import 与装配调用：`launch.py` 同时拉起 `build_app` 与 `OctopServer`（`src/octop/launch.py:80-87`），`build_app` 通过 `Depends(get_server)` 暴露领域单例（`src/octop/api/deps.py:95-99`）。

## 2. 模块×模块真实调用边明细

| 调用方模块 | 被调方模块 | 耦合介质 | 契约符号 | 证据锚点 |
|---|---|---|---|---|
| `cli/run_cmd.py` | `launch.py` | 同步函数调用 | `run_foreground_blocking` | `src/octop/launch.py:183-185` |
| `launch.py` | `infra/server.py` | 异步装配 | `OctopServer()` / `await srv.start()` | `src/octop/launch.py:86-87` |
| `launch.py` | `api/app.py` | 工厂调用 | `build_app(srv)` | `src/octop/launch.py:117` |
| `api/app.py` | `api/middleware/*` | 中间件安装 | `install_bridge_proxy` / `install_jwt_auth` / `install_setup_lockdown` | `src/octop/api/app.py:141-147` |
| `api/app.py` | `api/routers/*` | 路由挂载 | `_mount_routers`（76 条主挂载 + 1 条 mobile 条件挂载） | `src/octop/api/app.py:246-332` |
| `api/deps.py` | `infra/users/identity.py` | 依赖注入 | `current_user` / `require_admin` | `src/octop/api/deps.py:221-283` |
| `infra/server.py` | `infra/db/services.py` | DI 装配 | `build_shared_services` | `src/octop/infra/server.py:482` |
| `infra/server.py` | `infra/agents/manager.py` | 单例构造 | `AgentManager(...)` | `src/octop/infra/server.py:537-543` |
| `infra/server.py` | `infra/gateway/gateway.py` | 单例构造 | `Gateway(...)` / `await gateway.boot()` | `src/octop/infra/server.py:563-569` |
| `infra/server.py` | `infra/cron/manager.py` | 单例构造 | `CronManager(...)` / `await cron_mgr.boot()` | `src/octop/infra/server.py:588-595` |
| `infra/gateway/gateway.py` | `infra/gateway/process/processor.py` | 处理器注入 | `gateway.processor` | `src/octop/infra/server.py:607-608` |
| `infra/gateway/process/processor.py` | `infra/db/repos/*` | 同步 SQL 仓储 | `_agent_repo.get` / `thread_repo` | `src/octop/infra/gateway/process/processor.py:917-922` |
| `infra/db/services.py` | `infra/crypto/sealed_repos.py` | 组合包装 | `SealedProviderRepo(ProviderRepo(db), secret_repo)` | `src/octop/infra/db/services.py:102`、`:114`、`:120` |
| `config.py` | 标准库 / pydantic | 数据类 | `OctopConfig` | `src/octop/config.py:128-155` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（改签名必须全仓搜索调用点并跑全量单测）**：
  1. `SharedServices` / `RepoBundle`（`src/octop/infra/db/services.py:53-133`）：所有领域代码经 `server.services.*_repo` 取仓储，属性转发改一处即影响全仓。
  2. `OctopConfig`（`src/octop/config.py:128-155`）：`launch.py`、`build_app`、`CronManager`、`ProactiveCareService` 均读取字段。
  3. `ErrorCode` / `OctopError`（`src/octop/infra/errors.py:13-439`）：`api/app.py` 异常处理器与全部路由共享包络结构。
  4. `GlobalProcessor.__call__`（`src/octop/infra/gateway/process/processor.py:906`）：Web、IM、Cron 三入口汇聚点，改动波及所有会话面。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：`infra/` 与 `api/` 之间用 `Depends` 解耦；`src/octop/infra/server.py:344-394` 的 `sso_service` / `ldap_service` / `ldap_bind_throttle` 属性把 import 写在函数体内以规避循环；`src/octop/infra/gateway/process/processor.py:907` 延迟 import `METRICS`（`AGENTS.md` §7 要求热路径延迟导入）。`src/octop/launch.py:78-84`、`src/octop/api/app.py:141-157`、`src/octop/infra/server.py:407-419` 亦为函数内 import。
- **内嵌子仓 / 跨进程边界**：`octop-harness` / `octop-gateway` / `octop-memory` / `octop-browser` 为同进程 Python 依赖（非本仓源码），行为改动必须去对应库仓库；`dashboard/` 产物由 `make build-frontend` 生成，不在此仓手改。外部子进程边界见 [`operations/boundary.md`](../operations/boundary.md)。

## 4. 跨仓依赖矩阵（`repo_deps`）

本工作区为**单仓模式**（`git ls-files` 仅含一个 `src/octop/` 包），不存在纳管多仓之间的 `repo_deps` 边；外部下游依赖（octop-harness、octop-gateway、octop-memory、octop-browser、腾讯云、SkillHub、Portal 市场）统一登记在 [`integrations/index.md`](../integrations/index.md) 与逐篇 `integrations/downstream/*.md`，不虚构 `src_repo → dst_repo` 占位边。跨仓环检测结论：不适用（单仓）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改 `RepoBundle` 字段：同步 `src/octop/infra/db/services.py:93-133` 构造与 `:142-272` 属性转发，再跑 `uv run pytest tests/unit/db -q`。
2. 改 `OctopServer._boot_runtime` 装配顺序：核对 `src/octop/infra/server.py:498-721` 的依赖先后（DB → 服务 → Agent → Gateway → Cron → Proactive → UserManager → Bridge），并更新 [`overview/system-architecture.md`](../overview/system-architecture.md) 启动调用树。
3. 新增中间件：在 `src/octop/api/app.py:141-147` 按 Starlette「后加先执行」顺序安装，并复核 [`api-service.md`](api-service.md) 洋葱链。
4. 全量回归：`make all`（`AGENTS.md` §6），改路由后额外看 `/api/docs` 卡片可读。
