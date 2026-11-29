---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [AGENTS.md, pyproject.toml, Makefile, src/octop/config.py, src/octop/launch.py, src/octop/api/app.py, src/octop/cli/main.py, src/octop/infra/server.py, dashboard/src/api/request.ts, deploy/docker/docker-compose.yml]
symbols: [OctopConfig, build_app, run_foreground, OctopServer, cli, request]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md, architecture/api-service.md, architecture/agent-runtime.md, architecture/gateway-and-cron.md, architecture/data-and-adapter.md, architecture/dashboard-and-cli.md]
---

# 组件技术架构总表

按运行时框架模型（Archetype）汇总全仓技术模块，并把不单独成篇的 Tier 3 工具目录完整归档，确保全仓源码目录 100% 纳入路由索引。依赖方向铁律见 `AGENTS.md:93`：传输层调用领域层，领域层禁止反向 import HTTP/CLI。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `api-service` | `API Service` | `src/octop/api/` | `build_app` (`src/octop/api/app.py:110`) | 77 个路由挂载、JWT/setup 中间件、异常映射、SPA 兜底 | 仪表盘、CLI、IM、云对端 | `infra/` 领域服务 | [api-service.md](api-service.md) |
| `agent-runtime` | `Core Engine` | `src/octop/infra/agents/`、`src/octop/infra/gateway/process/` | `AgentManager` (`src/octop/infra/agents/manager.py:574`) | 全局注册表、turn 编排、会话投影 | API、Gateway、Cron | `octop-harness`、控制面 DB | [agent-runtime.md](agent-runtime.md) |
| `gateway-and-cron` | `Async/Cron Worker` | `src/octop/infra/gateway/`、`src/octop/infra/cron/` | `Gateway.boot` (`src/octop/infra/gateway/gateway.py:271`)、`CronManager` (`src/octop/infra/cron/manager.py:75`) | IM 汇聚、APScheduler 作业、主动关怀推送 | 通道长连接、定时触发 | `GlobalProcessor`、控制面 DB | [gateway-and-cron.md](gateway-and-cron.md) |
| `data-and-adapter` | `Data & Adapter` | `src/octop/infra/db/`、`src/octop/infra/backend/` | `SharedServices` (`src/octop/infra/db/services.py:136`) | 35 个仓储、双方言迁移、工作区后端解析 | 全部领域模块 | SQLite / PostgreSQL / 远端存储 | [data-and-adapter.md](data-and-adapter.md) |
| `dashboard-and-cli` | `UI & CLI` | `dashboard/`、`src/octop/cli/` | `request` (`dashboard/src/api/request.ts:432`)、`cli` (`src/octop/cli/main.py:115`) | React SPA 路由、Click 26 条命令、纯 `/api` 通信 | 用户终端 | [入向接口契约全集](../contracts/api-reference.md) | [dashboard-and-cli.md](dashboard-and-cli.md) |

装配根：`src/octop/launch.py:67` (`run_foreground`) 是唯一允许同时 import `infra/server` 与 `api/app` 的模块（`AGENTS.md:148`）；`src/octop/config.py:129` (`OctopConfig`) 是进程配置的唯一权威类型；依赖与版本基线见 `pyproject.toml:13`。

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

文件数少、无需独立成篇的辅助模块统一登记于此；Agent 复用函数前先查表，禁止重复造轮子。

| 源码目录 | 核心职责 | 典型导出 / 入口 | 调用方模块 |
|---|---|---|---|
| `src/octop/infra/agent_mcp/` | Agent 暴露为 MCP Server 的管理服务 | `agent_mcp/service.py` | `src/octop/api/routers/agent_mcp.py` |
| `src/octop/infra/auth/` | 验证码、LDAP、OIDC、MFA、WebAuthn 认证支撑 | `captcha.py`、`ldap/` | `src/octop/api/routers/auth*.py` |
| `src/octop/infra/backup/` | 本地/远端备份与恢复，S3、WebDAV 适配器 | `src/octop/infra/backup/remote/providers/s3.py:106` | `src/octop/api/routers/backup.py` |
| `src/octop/infra/bridge/` | 云协作对端 WebSocket 协议与隧道 | `src/octop/infra/agents/manager.py:1112`、`src/octop/infra/bridge/transport.py:205` | `src/octop/api/routers/bridge.py` |
| `src/octop/infra/cloud/` | 腾讯云 OAuth / CVM / Monitor 封装 | `src/octop/infra/cloud/tencent.py:86` (`_post_json`) | `src/octop/api/routers/cloud.py` |
| `src/octop/infra/connectors/` | 连接器目录、OAuth、MCP 网关、凭据加密 | `src/octop/infra/connectors/catalog.py:36`、`src/octop/infra/connectors/oauth/mcp.py:197` | `src/octop/api/routers/connectors.py` |
| `src/octop/infra/control/` | 浏览器、远程桌面、移动端控制面 | `browser/`、`desktop/`、`mobile/` | `src/octop/api/routers/{browser,desktop,mobile}/` |
| `src/octop/infra/crypto/` | Fernet 加解密与用途分隔 | `fernet.py` | `src/octop/infra/connectors/crypto.py:11` |
| `src/octop/infra/git/` | git 可执行文件定位与工作区 git 操作 | `src/octop/infra/git/binary.py:107` | `src/octop/api/routers/workspace_git.py` |
| `src/octop/infra/history/` | 版本化消息归档与轨迹投影 | `trajectory/` | `src/octop/api/routers/chat/` |
| `src/octop/infra/knowledge/` | 知识库、重排、嵌入与 OCR 编排 | `src/octop/infra/knowledge/rerank.py:113` | `src/octop/api/routers/knowledge_bases.py` |
| `src/octop/infra/market/` | 专家市场与门户 HTTP 客户端 | `src/octop/infra/market/http.py:99` (`urlopen`) | `src/octop/api/routers/experts.py` |
| `src/octop/infra/migration/` | 旧数据迁移辅助 | 迁移辅助函数 | `infra/db/migrate.py` |
| `src/octop/infra/proactive/` | 主动关怀调度与推送记录 | `scheduler.py`、`service.py` | `src/octop/infra/server.py:619` |
| `src/octop/infra/setup/` | 首装向导、系统服务、TLS/ACME | `src/octop/infra/setup/tls/acme_issue.py:56` | `src/octop/api/routers/setup.py` |
| `src/octop/infra/skills/` | 技能包与 SkillHub 市场客户端 | `src/octop/infra/skills/skillhub_market.py:89` | `src/octop/api/routers/skills.py` |
| `src/octop/infra/users/` | 用户、角色、用户组、权限 | `manager.py`、`src/octop/infra/users/permissions.py:465` | `src/octop/api/routers/users.py` |
| `src/octop/infra/utils/` | 纯工具：路径、ULID、env 文件、SSRF 守卫、i18n locale | `src/octop/infra/utils/paths.py:24`、`src/octop/infra/utils/ssrf_guard.py:255` | 全仓通用 |
| `src/octop/infra/voice/` | 语音转写与合成适配器 | `src/octop/infra/voice/adapters.py:94`、`:159`、`:205` | `src/octop/api/routers/voice.py` |
| `src/octop/i18n/` | 服务端 en/zh 语言包与 `tr()` | `loader.py`、`domains/` | 全仓用户可见文案 |
| `src/octop/infra/extensions.py` | 插件 `configure_app` 钩子分发 | `extension_hooks` (`src/octop/api/app.py:345`) | `build_app` |
| `src/octop/infra/metrics.py` | 进程内计数器 `METRICS` | 热路径延迟导入 | `AGENTS.md:334` |
| `src/octop/infra/desktop.py` | 桌面壳开关 `desktop_shell_enabled` | `src/octop/launch.py:94` | `run_foreground` |
| `src/octop/infra/text_assist.py` | 文本助手（提示词润色） | `src/octop/api/routers/text_assist.py` | 聊天兼容路由 |
| `scripts/` | 安装、FPK、wheel、发布辅助脚本 | `install.sh`、`wheel_build.sh` | CI 与本机运维 |
| `plugins/` | 内置插件样例与种子包 | `demo-greeting-skill/` | `PluginManager.seed_bundled` |
| `desktop/`、`fnos/` | 原生客户端与 fnOS 打包资产 | `desktop/src/`、`fnos/docker/` | 发布流水线 |
| `docs/` | 人工编写参考文档（含 `adr/`） | `docs/architecture.md:15` | 人工查阅 |
| `tests/` | pytest 单元/集成/live 与共享夹具 | `tests/conftest.py:73` | [构建与单测映射](../operations/dev-and-test.md) |
| `deploy/` | Docker Compose 与 Helm Chart | `deploy/docker/docker-compose.yml:25` | [部署与运行时](../operations/deployment-and-runtime.md) |

| `dashboard/src/assets` | 静态资源（图片、字体、图标） | 构建产物随 Vite 输出 | dashboard/ |
| `dashboard/src/components` | 可复用 UI 组件 | 禁止直接 fetch，须走 api/ 模块 | dashboard-and-cli.md §1 |
| `dashboard/src/context` | App 级 React Context（agent、auth 等） | 不得在无 api/ 封装下直接请求后端 | AGENTS.md:196 |
| `dashboard/src/hooks` | 可复用 React Hooks（含 useServerTimezone） | 页面级一次性逻辑不放此处 | AGENTS.md:195 |
| `dashboard/src/layouts` | 页面壳层与侧边栏布局 | 不含业务规则 | AGENTS.md:197 |
| `dashboard/src/pages` | 路由级页面与页面内局部 hooks | 通用组件下沉 components/ | AGENTS.md:193 |
| `dashboard/src/plugins` | 前端插件挂载点 | 与后端 PluginManager 种子包对应 | dashboard-and-cli.md §1 |
| `dashboard/src/styles` | 全局样式表 | 无构建步骤之外的样式预处理 | dashboard/ |
| `dashboard/src/utils` | 前端纯函数助手（时间格式化等） | 不得包含服务端知识 | AGENTS.md:199 |
| `desktop/docs` | 桌面客户端说明文档 | 人工查阅 | desktop/README.md |
| `desktop/portable` | 便携版模板与 launch 启动脚本 | 打包流水线注入 | desktop/portable/templates/launch.py |
| `docs/assets` | README 横幅与图片资源 | 人工参考文档资产 | README.md:2 |
| `docs/pr-assets` | PR 与发布用图片资源 | 人工参考文档资产 | docs/ |
| `fnos/native` | fnOS 原生打包资产 | 与 fnos/docker/ 并列 | fnos/README.md |
| `plugins/bilibili-anime` | 内置插件种子样例 | PluginManager.seed_bundled() | src/octop/infra/server.py:435 |
| `plugins/demo-greeting-skill` | 内置技能插件样例 | 默认不启用，按需开启 | src/octop/infra/server.py:435 |
| `plugins/demo-toolkit` | 内置工具插件样例 | 默认不启用，按需开启 | src/octop/infra/server.py:435 |
| `plugins/demo-turn-logger` | 回合日志插件样例 | 默认不启用，按需开启 | src/octop/infra/server.py:435 |
| `plugins/demo-ui-card` | UI 卡片插件样例 | 默认不启用，按需开启 | src/octop/infra/server.py:435 |
| `plugins/server-status` | 服务状态插件样例 | 默认不启用，按需开启 | src/octop/infra/server.py:435 |
| `scripts/ci` | CI 辅助脚本 | GitHub Actions 复用 | .github/workflows/ci.yml |
| `scripts/fnos` | fnOS 打包与 FPK 脚本 | 发布流水线调用 | scripts/build-fpk.sh |
| `src/octop/api/common` | 路由层公共助手（附件、工作区路径规范化） | workspace_api_path() 与 attachments.py | AGENTS.md:234 |
| `src/octop/cli/repl` | CLI 交互式 REPL | 嵌入式 OctopServer 会话 | AGENTS.md:182 |
| `src/octop/cli/support` | CLI 离线/嵌入式支撑层 | open_cli_services、acting、ctx、state | AGENTS.md:168-173 |
| `tests/fixtures` | pytest 固定样例与数据文件 | 单元/集成测试复用 | tests/ |
| `tests/live` | 真实 LLM / 外部服务用例 | marker live，默认跳过 | pyproject.toml:221 |

## 3. 源码目录零遗漏对账表

| 层级 | 目录集合 | 归档位置 | 未映射数 |
|---|---|---|---|
| 顶层源码/资产目录 | `src/`、`dashboard/`、`tests/`、`deploy/`、`docs/`、`scripts/`、`plugins/`、`desktop/`、`fnos/` | 本页 §2 与本页 §1 | `0` |
| `src/octop/` 一级 | `api/`、`cli/`、`i18n/`、`infra/`、`config.py`、`launch.py`、`__init__.py`、`__main__.py` | 本页 §1、§2 与 `moduleTree` | `0` |
| `src/octop/infra/` 二级 | 26 个子包（见 §2 逐行登记） | 本页 §2 | `0` |
| `dashboard/src/` 二级 | `api/`、`pages/`、`components/`、`hooks/`、`context/`、`layouts/`、`routes/`、`locales/`、`utils/`、`assets/`、`plugins/`、`styles/`、`test/` | `dashboard-and-cli.md` §1 与 §2 | `0` |
| `tests/` 二级 | `unit/`、`integration/`、`live/`、`support/`、`fixtures/` | [构建与单测映射](../operations/dev-and-test.md) | `0` |
| `deploy/` 二/三级 | `docker/`、`docker/postgres/`、`helm/octop/`、`k8s/` | [部署与运行时](../operations/deployment-and-runtime.md) | `0` |
| 仓库外黑盒 | `octop-harness`、`octop-gateway`、`octop-memory`、`octop-browser` | [认知边界声明](../operations/boundary.md) | `0` |

构建产物 `src/octop/dashboard/` 不在磁盘上（`Makefile:19` 定义输出路径，`.dockerignore` 排除），属于生成物而非源码目录；wheel 打包清单见 `pyproject.toml:113`。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增 `infra/` 子包：先在 `AGENTS.md:123` 的模块边界表登记归属与允许 import 范围 → 在本页 §2 Tier 3 表补行 → 更新 [模块依赖矩阵](module-dep-matrix.md) 的调用边 → 更新 `moduleTree`。
- 调整组件 Archetype：同步本页 §1 矩阵、[系统技术架构](../overview/system-architecture.md) 分层表与 `INDEX.md` 反向索引。
- 修改 `pyproject.toml:13` 依赖后必须复核 `uv.lock` 与 CI 质量作业（`.github/workflows/ci.yml:14`），再跑 `make all`。
- 任一目录增删都要回到本页 §3 对账表重算未映射数，确保恒为 `0`。
