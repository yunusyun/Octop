---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [src/octop/api/app.py, src/octop/launch.py, src/octop/config.py, src/octop/infra/server.py, src/octop/infra/db/services.py, src/octop/cli/main.py, src/octop/cli/registry.py, src/octop/i18n/loader.py, src/octop/__main__.py, AGENTS.md]
symbols: [build_app, run_foreground, OctopConfig, OctopServer, SharedServices, cli, COMMANDS, tr, load_extensions]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md, architecture/api-service.md, architecture/async-job-worker.md, architecture/core-engine.md, architecture/data-and-adapter.md, architecture/ui-and-cli.md]
---

# 组件技术架构总表

按运行时框架模型（Archetype）汇总全仓技术模块，并将不单独成篇的二级源码目录与轻量工具完整归档，保证「源码目录 → 文档」零遗漏；逐层依赖红线见 [`module-dep-matrix.md`](module-dep-matrix.md)，启动装配见 [`overview/system-architecture.md`](../overview/system-architecture.md)。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型 | 源码路径 | 核心入口符号 | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `http-api` | `API Service` | `src/octop/api/` | `build_app`（`src/octop/api/app.py:110`） | FastAPI 路由注册、JWT 守门、SSE/WS、异常到 HTTP 映射、SPA 兜底 | Dashboard / IM Webhook / CLI 嵌入式 | `infra/` 全部领域服务 | [`api-service.md`](api-service.md) |
| `async-jobs` | `Async/Cron Worker` | `src/octop/infra/cron/`、`src/octop/infra/proactive/`、`src/octop/infra/knowledge/` | `CronManager.boot`（`src/octop/infra/cron/manager.py:107`）、`ProactiveCareScheduler` | APScheduler 定时、自动备份/证书续期、主动关怀、知识库索引/图任务 | `OctopServer._boot_runtime` | `Gateway` / `octop-harness` / 磁盘 | [`async-job-worker.md`](async-job-worker.md) |
| `message-engine` | `Core Engine` | `src/octop/infra/gateway/process/`、`src/octop/infra/agents/` | `GlobalProcessor.__call__`（`src/octop/infra/gateway/process/processor.py:906`） | 全入口消息汇聚、斜杠分发、HITL 审批、模型路由、流投影、历史与用量落库 | `Gateway` / `api/routers/chat` | `octop-harness` / `SharedServices` | [`core-engine.md`](core-engine.md) |
| `data-and-adapter` | `Data & Adapter` | `src/octop/infra/db/`、`src/octop/infra/backend/`、`src/octop/infra/crypto/` | `RepoBundle.from_pool`（`src/octop/infra/db/services.py:93`） | SQL 参数化仓储、迁移、密钥密封、工作区后端解析与远程探测 | 全部领域模块 | SQLite / PostgreSQL / 对象存储 | [`data-and-adapter.md`](data-and-adapter.md) |
| `ui-and-cli` | `UI & CLI` | `dashboard/src/`、`src/octop/cli/` | `cli`（`src/octop/cli/main.py:115`）、`_LazyCLI.get_command`（`:65`） | React SPA 经 `/api` 通信；Click 惰性命令树含 Offline/Embedded/External 三种传输 | 用户终端 / 浏览器 | `http-api` / `launch.py` | [`ui-and-cli.md`](ui-and-cli.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

以下目录/文件不单独成篇，统一登记其职责与调用方；`src/octop/` 顶层与全部二级源码目录 100% 覆盖。

| 源码路径 | 核心导出 / 职责 | 调用方模块 | 说明 |
|---|---|---|---|
| `src/octop/config.py` | `OctopConfig` / `load_config` / `DatabaseConfig` | 全仓 | 进程配置解析，禁 import `infra/`，见 `src/octop/config.py:596` |
| `src/octop/launch.py` | `run_foreground` / `run_foreground_blocking` | `cli/run_cmd.py` | 唯一允许同时 import `infra.server` 与 `api.app` 的模块，见 `src/octop/launch.py:80-87` |
| `src/octop/__main__.py` | `python -m octop` → `cli` | 终端 | 透传 Click 根命令 |
| `src/octop/__init__.py` | `__version__` | `src/octop/infra/server.py:571` | 包版本供斜杠 `/status` 使用 |
| `src/octop/api/common/` | `require_agent_owner_row`、`resolve_agent_workspace_dir`、`memory_client`、附件/上传工具 | `api/routers/*` | HTTP 适配复用件，不含领域规则 |
| `src/octop/api/middleware/` | `jwt_auth.py`、`setup_lockdown.py`、`bridge_proxy.py` | `build_app` | 洋葱链：`bridge_proxy` 在 JWT 内层，见 `src/octop/api/app.py:141-147` |
| `src/octop/api/deps.py` | `get_server` / `current_user` / `require_admin` / `require_permission` | 全部路由 | 依赖注入与鉴权，见 `src/octop/api/deps.py:95-99` |
| `src/octop/api/openapi_meta.py` | `OPENAPI_TAGS` / `API_DESCRIPTION` / `configure_openapi` | `build_app` | Scalar 文档标签与简介 |
| `src/octop/api/bridge_peer.py` | `prepare_peer_dashboard_turn` | `BridgeManager.bind_asgi_app` | 对端会话入站桥接，见 `src/octop/api/app.py:149-157` |
| `src/octop/api/routers/` | 99 个路由文件（含 `browser/`、`chat/`、`desktop/`、`mobile/` 子目录） | 外部客户端 | 逐组清单见 [`contracts/api-reference.md`](../contracts/api-reference.md) |
| `src/octop/cli/commands/` | 26 个子命令实现 + `doctor/` | `_LazyCLI` | 注册表见 `src/octop/cli/registry.py:6-45` |
| `src/octop/cli/repl/` | `session.py` / `turn.py` / `render.py` / `toolbar.py` | `chats` 命令 | 交互式 REPL 渲染与轮次 |
| `src/octop/cli/support/` | `db.py` / `offline_ops.py` / `embedded_ops.py` / `acting.py` / `ctx.py` / `state.py` | CLI 命令 | Offline/Embedded/External 传输分层 |
| `src/octop/i18n/` | `loader.py`（`tr` / `lookup`）、`en.json` / `zh.json` | 全仓 | 服务端文案，见 `src/octop/i18n/loader.py:44` |
| `src/octop/i18n/domains/` | `errors.py` / `tools.py` / `slash.py` / `channel.py` / `agents.py` 等 | 各领域 | 按命名空间的本地化助手 |
| `src/octop/infra/agent_mcp/` | `protocol.py` / `service.py` | `api/routers/agent_mcp.py` | Agent 侧 MCP 协议 |
| `src/octop/infra/agents/` | `manager.py`、子包 `experts/` / `providers/` / `settings/` / `workspace/` / `teams/` / `plugins/` / `memory/` / `subagents/` | `OctopServer` | 专家注册表与生命周期，见 `src/octop/infra/server.py:537` |
| `src/octop/infra/auth/` | `tokens.py` / `mfa.py` / `captcha.py` / `ldap/` / `sso/` | `api/routers/auth*` | JWT 签发校验、MFA、LDAP/SSO |
| `src/octop/infra/backend/` | `resolver.py` / `adapter.py` / `probe.py` / `tos_backend.py` / `docker_spec.py` / `postgres_spec.py` | `agents/` | 工作区存储后端解析，见 `src/octop/infra/backend/resolver.py` |
| `src/octop/infra/backup/` | `auto.py` / 导出恢复 | `CronManager` | 自动备份任务，见 `src/octop/infra/server.py:602-604` |
| `src/octop/infra/bridge/` | `manager.py` / `transport.py` / `http_tunnel.py` / `peer_auth.py` | `api/routers/bridge.py` | 跨实例云协作 WebSocket，见 `src/octop/infra/bridge/transport.py:25-45` |
| `src/octop/infra/cloud/` | `tencent.py` | `api/routers/cloud.py` | 腾讯云 CVM/监控，见 `src/octop/infra/cloud/tencent.py:86-111` |
| `src/octop/infra/connectors/` | `catalog.py` / `catalog.json` / `oauth/` / `gateway/` / `crypto.py` | `api/routers/connectors.py` | 32 种连接器目录与 MCP 网关 |
| `src/octop/infra/control/` | `browser/` / `desktop/` / `mobile/` | 对应 `api/routers/*` | 主机控制面适配 |
| `src/octop/infra/desktop.py` | `_DESKTOP_SHELL_ENV`（`:18`）、`SHELL_OWNED_ENV_KEYS`（`:22`）、`desktop_shell_enabled`（`:46`） | `launch.py`、`api/`、`cli/` | 桌面 sidecar 归属标志，`OCTOP_DESKTOP_SHELL` 与 `OCTOP_DESKTOP` 语义不同 |
| `src/octop/infra/cron/` | `manager.py` / `job.py` / `trigger.py` / `delivery.py` / `tools.py` | `OctopServer` | 定时调度与投递 |
| `src/octop/infra/crypto/` | `sealed_repos.py` | `SharedServices` | Provider/Backend/Voice 凭据加密封装 |
| `src/octop/infra/db/` | `pool.py` / `factory.py` / `migrate.py` / `migrations/`(001–026) / `repos/`(每表一仓储) / `services.py` | 全仓 | 控制面板持久化，见 `src/octop/infra/db/services.py:53-133` |
| `src/octop/infra/gateway/` | `gateway.py` / `threads.py` / `process/` / `slash/` / `hitl/` / `media/` / `ws/` / `bot_creators/` / `channels/` / `cli/` / `steer/` | `OctopServer` | IM 入站统一管道 |
| `src/octop/infra/git/` | 工作区 git 操作 | `api/routers/workspace_git.py` | 提交/推送/变更检查 |
| `src/octop/infra/history/` | `projection.py` / `trajectory/` / `retire_v2.py` | `GlobalProcessor` | 版本化消息归档与轮次投影 |
| `src/octop/infra/knowledge/` | `jobs.py` / `graph.py` / `ocr.py` / `gate.py` | `OctopServer` | RAG 索引、图谱、OCR |
| `src/octop/infra/market/` | `http.py` / `source.py` / `plugins.py` / `experts.py` / `install.py` | `api/routers/plugins.py` | 插件/专家市场客户端 |
| `src/octop/infra/migration/` | OpenClaw / Hermes 迁入 | `cli/commands/migrate.py` | 存量配置迁移 |
| `src/octop/infra/proactive/` | `scheduler.py` / `service.py` / `picker.py` | `OctopServer` | 主动关怀调度 |
| `src/octop/infra/setup/` | `wizard_tokens.py` / `password_file.py` / `tls/` / `service.py` / `completion.py` | `api/routers/setup.py`、`launch.py` | 首启向导、系统服务、Let's Encrypt |
| `src/octop/infra/skills/` | `skillhub_market.py` / `skills_hub.py` / `skill_packages.py` / `install.py` | `api/routers/skills.py` | 技能包与技能市场 |
| `src/octop/infra/users/` | `manager.py` / `identity.py` / `permissions.py` / `preferences.py` | `OctopServer` | 用户、角色与权限 |
| `src/octop/infra/utils/` | `paths.py` / `locale.py` / `env_file.py` / `ulid.py` / `json_file.py` / 等 38 文件 | 全仓 | 纯工具，禁止 import 其它 `infra/*` |
| `src/octop/infra/voice/` | 语音 Provider 适配 | `api/routers/voice.py` | TTS/实时语音 |
| `src/octop/infra/errors.py` | `ErrorCode` / `OctopError` / `corrupt_config_error` | 全仓 | 跨域异常，见 [`contracts/error-codes.md`](../contracts/error-codes.md) |
| `src/octop/infra/metrics.py` | `METRICS` | 热路径延迟 import | 进程内计数器，见 `src/octop/infra/gateway/process/processor.py:907-909` |
| `src/octop/infra/extensions.py` | `load_extensions` / `extension_hooks` / `extension_public_paths` | `build_app` / `OctopServer` | 运行期插件钩子，见 `src/octop/infra/extensions.py:58-85` |
| `src/octop/dashboard/` | 构建产物 `index.html` / `assets/` | `build_app` 静态挂载 | 禁止手改，源码在仓库 `dashboard/` |
| `dashboard/` | React 18 + TS + Vite 源 | `make build-frontend` | 前端工程，见 [`ui-and-cli.md`](ui-and-cli.md) |
| `deploy/` | `docker/`（Dockerfile + 5 个 compose）、`helm/octop/`、`k8s/` | 运维 | 见 [`operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md) |
| `tests/` | `unit/` / `integration/` / `live/` / `support/` / `fixtures/` | `make test` | 见 [`operations/dev-and-test.md`](../operations/dev-and-test.md) |
| `scripts/` | 安装与发布脚本 | 安装器 | 见 `README.md:223` |
| `docs/` | 人工参考（含 `adr/`） | 维护者 | 3 篇 ADR 见 [`operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) |
| `plugins/` / `desktop/` / `fnos/` / `.github/` / `.githooks/` | 打包与 CI 资产 | 发布流程 | 边界见 [`operations/boundary.md`](../operations/boundary.md) |

## 3. 跨层依赖红线（Agent 修改前必读）

- 依赖方向向内：`dashboard/` → `api/` → `infra/`，`cli/` → `launch.py` → `api/` + `infra/`；`infra/` 禁止 import `api/`、`cli/`、`launch.py`（`AGENTS.md` §5）。
- `octop.config` 只能 import 标准库与 pydantic；`infra/utils/` 与 `infra/db/repos/` 不得依赖上层领域包（同上）。
- 只有 `launch.py` 允许在同一模块同时 import `infra/server.py` 与 `api/app.py`；`src/octop/launch.py:80-87` 是唯一装配点。
- `api/routers/` 必须保持薄层：校验 HTTP → 调 `infra/` → 映射错误，不得承载领域规则（同上）。
- 路由通过 `Depends(get_server)` 取得 `OctopServer`，核心服务统一挂于 `server.services`（`SharedServices`），见 [`data-and-adapter.md`](data-and-adapter.md)。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增二级源码目录：必须在本表 Tier 3 登记，并在 [`module-dep-matrix.md`](module-dep-matrix.md) 补调用边、`operations/boundary.md` 的已扫描目录清单补路径，保持未映射目录为 0。
2. 新增路由组：在 `src/octop/api/app.py:246-332` 注册 `_RouterMount`，同步 [`contracts/api-reference.md`](../contracts/api-reference.md) 总表与对应 `contracts/api/*.md` 分组页。
3. 新增 `infra/` 子包：核对 [`overview/system-architecture.md`](../overview/system-architecture.md) 分层表与 [`data-and-adapter.md`](data-and-adapter.md) 的 DI 归属，避免反向依赖。
4. 改 `OctopConfig` 字段：`src/octop/config.py:128-155` → `:161-168` 默认值 → `:514-588` 校验 → [`contracts/configuration.md`](../contracts/configuration.md)，缺一步会在启动期被拒。
