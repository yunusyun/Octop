---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [AGENTS.md, src/octop/api/app.py, src/octop/infra/server.py, src/octop/infra/db/services.py, src/octop/launch.py, src/octop/config.py]
symbols: [build_app, OctopServer, SharedServices, run_foreground, load_config]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [operations/pitfalls-and-adr.md, operations/dev-and-test.md]
---

# 仓内模块依赖矩阵与影响面图谱

刻画各层之间的真实 import 调用边、高扇入底座枢纽与硬禁令，供 Agent 评估重构波及范围；依赖方向依据 `AGENTS.md:93`，允许/禁止清单见 `AGENTS.md:102` 与 `AGENTS.md:114`。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    UI["dashboard / CLI (dashboard/, src/octop/cli/)"] --> API["api/ (src/octop/api/app.py:110)"]
    API --> Svc["infra/ 领域编排 (src/octop/infra/server.py:400)"]
    API --> Worker["gateway / cron (src/octop/infra/gateway/, infra/cron/)"]
    Svc --> Engine["agents 运行时 (src/octop/infra/agents/manager.py:574)"]
    Worker --> Engine
    Svc --> Repo["db/repos + SharedServices (src/octop/infra/db/services.py:136)"]
    Engine --> Repo
    Engine --> Backend["backend 工作区适配器 (src/octop/infra/backend/resolver.py:92)"]
    Repo --> Store["SQLite / PostgreSQL (src/octop/config.py:45)"]
    Launch["src/octop/launch.py:67 装配根"] --> Svc
    Launch --> API
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质 | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| `src/octop/cli/main.py` | `src/octop/launch.py` | 同步函数调用（`octop run`） | `run_foreground_blocking` | `src/octop/launch.py:183` |
| `src/octop/launch.py` | `src/octop/infra/server.py` | 同进程装配 | `OctopServer()` / `await srv.start()` | `src/octop/launch.py:86`、`:87` |
| `src/octop/launch.py` | `src/octop/api/app.py` | 同进程装配 | `build_app(srv)` | `src/octop/launch.py:117` |
| `src/octop/api/app.py` | `src/octop/infra/server.py` | `Depends(get_server)` | `get_server` | `src/octop/api/app.py:110`、`src/octop/api/deps.py:95` |
| `src/octop/api/routers/*` | `src/octop/infra/db/services.py` | 经 `server.services` 属性 | `SharedServices` | `src/octop/infra/db/services.py:136` |
| `src/octop/infra/server.py` | `src/octop/infra/db/factory.py` | 同步调用 | `open_database` | `src/octop/infra/server.py:479` |
| `src/octop/infra/server.py` | `src/octop/infra/db/migrate.py` | 同步调用 | `run_migrations` | `src/octop/infra/server.py:481` |
| `src/octop/infra/server.py` | `src/octop/infra/agents/manager.py` | 单例构造 | `AgentManager` | `src/octop/infra/server.py:537` |
| `src/octop/infra/gateway/process/processor.py` | `src/octop/infra/agents/manager.py` | 异步流式调用 | `AgentManager.stream` | `src/octop/infra/agents/manager.py:2245` |
| `src/octop/infra/server.py` | `src/octop/config.py` | 启动时读取 | `load_config` | `src/octop/config.py:596` |
| `dashboard/src/api/request.ts` | `src/octop/api/app.py` | HTTP `/api` | `request()` | `dashboard/src/api/request.ts:432` |

硬禁令（`AGENTS.md:114-121`）：`infra/` 不得 import `api/`、`cli/`、`launch.py`；`api/` 不得 import `cli/` 或 `launch.py`；`cli/` 不得 import `api/`；`infra/db/repos/` 与 `infra/utils/` 不得反向依赖其他 `infra/` 领域包；`api/routers/` 必须保持薄层。

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（改签名必须全仓搜索调用点并跑全量单测）**：
  1. `src/octop/infra/db/services.py:136` (`SharedServices`)：35 个仓储属性的唯一出口，被全部领域模块与路由层消费。
  2. `src/octop/config.py:129` (`OctopConfig`)：`server.py`、`launch.py`、`api/app.py`、`app_config.py` 与 21 个环境变量覆盖键共同依赖。
  3. `src/octop/infra/errors.py:13` (`ErrorCode`)：179 个枚举值被 `src/octop/api/app.py:86` 的异常处理器与全站 i18n 键树同时引用。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：`src/octop/infra/server.py:42` 用 `TYPE_CHECKING` 守卫 `SharedServices` 等类型；`src/octop/infra/server.py:407`、`:410`、`:439` 等处用 `# noqa: PLC0415` 在函数体内延迟导入，规避启动顺序与可选依赖；`src/octop/infra/backend/resolver.py:23` 延迟导入 harness 默认后端规格；`src/octop/api/deps.py:25` 同为类型守卫。源码中未发现字面写明的「circular import」注释，原因由导入位置与 `TYPE_CHECKING` 结构推断。
- **内嵌子仓 / 跨进程边界**：本仓无 `vendor/` 内嵌引擎，四个运行时库以 wheel 依赖注入（`pyproject.toml:24-27`）；修改其行为必须到对应库仓库，详见 [认知边界声明](../operations/boundary.md)。

## 4. 跨仓依赖矩阵（`repo_deps`）

单仓模式：本工作区仅纳管 `repo/` 一个 Git 仓库，`repo_deps` 为空数组，不存在仓到仓的 `rpc/http/mq/sdk/db` 边，也无跨仓环可检测。所有对外依赖均为**仓库外黑盒下游系统**，其边界文件与请求字典契约逐系统登记于 [上下游集成总览](../integrations/index.md)，不在本表伪造占位边。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `SharedServices` 属性名：全仓 Grep 调用点 → 更新 `src/octop/infra/db/services.py:146-272` 属性镜像 → 跑 `make test`。
- 修改 `OctopConfig` 字段：按 [配置手册](../contracts/configuration.md) 的覆盖优先级链逐层核对 → 更新 [高危雷区](../operations/pitfalls-and-adr.md) 中的全量覆盖写入警示。
- 新增跨层调用边：先用 `AGENTS.md:102` 表核对允许 import 范围，再在本页 §2 补证据锚点，禁止凭空补画依赖边。
- 架构变更后按 [构建与单测映射](../operations/dev-and-test.md) 运行 `make lint` 与 `make typecheck`，确认没有违反分层禁令的导入。
