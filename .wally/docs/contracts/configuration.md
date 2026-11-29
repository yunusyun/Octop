---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [src/octop/config.py, src/octop/infra/app_config.py, .env.example, src/octop/infra/utils/paths.py, src/octop/infra/utils/ssrf_guard.py, src/octop/infra/skills/skillhub_common.py, src/octop/infra/market/http.py, deploy/docker/docker-compose.yml]
symbols: [OctopConfig, DatabaseConfig, BackupConfig, load_config, validate_persisted_config, AppConfigSnapshot, _ENV_OVERRIDE_KEYS]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, contracts/error-codes.md, integrations/downstream/oauth-mcp.md]
---

# 配置项、环境变量与动态开关全集

全仓 `src/octop/**/*.py` 中字面扫描 `os.environ.get` / `os.getenv` / `os.environ[...]` 共得到 **102 个不同环境变量**（含跨行 `os.environ.get(...)` 调用），逐组列出读取锚点；进程配置对象为 `src/octop/config.py:129` (`OctopConfig`)，磁盘配置为 `~/.octop/config.json`。部署注入见 [部署与运行时](../operations/deployment-and-runtime.md)，SSRF 与凭据安全见 [OAuth 与 MCP 契约](../integrations/downstream/oauth-mcp.md)。

## 1. 配置覆盖优先级链

`单次接口显式参数` > `进程环境变量（os.getenv / os.environ）` > `实例持久化配置 config.json` > `代码硬编码默认值`。解析入口：`src/octop/config.py:628` 先合并 `file_defaults` 与文件 `raw`，`:638` 再由 `_apply_database_env` 覆盖数据库段，`:640-699` 覆盖其余键；`src/octop/infra/app_config.py:66` (`active_config_env_overrides`) 列出当前生效的环境覆盖。

| 配置域 | 持久化位置 | 校验函数（`路径:行号`） | 写入函数（`路径:行号`） |
|---|---|---|---|
| 进程主配置 | `~/.octop/config.json` | `src/octop/config.py:514` (`validate_persisted_config`) | `src/octop/infra/app_config.py:160` (`save_structured_config`) |
| 数据库段 | `config.json` → `database` | `src/octop/config.py:366` (`parse_database_config`) | `src/octop/infra/app_config.py:361` (`_merge_database`) |
| TLS 段 | `config.json` → `tls` | `src/octop/config.py:171` (`_parse_tls_section`) | `src/octop/infra/app_config.py:400` (`_merge_tls`) |
| 备份段 | `config.json` → `backup` | `src/octop/config.py:221` (`_parse_backup_section`) | `src/octop/config.py:725-799` 环境变量覆盖 |
| 移动端能力 | `config.json` → `capabilities.mobile` | `src/octop/config.py:194` (`_parse_mobile_capabilities`) | `src/octop/infra/server.py:420` (`ensure_mobile_capabilities_probed`) |
| 显示配置快照 | 内存 `AppConfigSnapshot` | `src/octop/infra/app_config.py:54` | `read_app_config` (`:87`) 脱敏 `database.password` (`:296`) |

## 2. 进程环境变量全集（100% 扫描字面读取点）

下表每个键均附首个真实读取锚点；同一键的多处读取点数量一并给出。

### 2.1 数据库连接（8 个）

由 `src/octop/config.py:24` 的 `_DATABASE_ENV_KEYS` 统一登记，`_apply_database_env`（`:413`）逐键覆盖 `config.json` 的 `database` 段。

| 环境变量名 | 首个读取锚点（`路径:行号`） | 读取点数量 |
|---|---|---|
| `OCTOP_DATABASE_DRIVER` | `src/octop/config.py:417` | 1 |
| `OCTOP_DATABASE_HOST` | `src/octop/config.py:421` | 1 |
| `OCTOP_DATABASE_NAME` | `src/octop/config.py:425` | 1 |
| `OCTOP_DATABASE_PASSWORD` | `src/octop/config.py:429` | 1 |
| `OCTOP_DATABASE_PORT` | `src/octop/config.py:423` | 1 |
| `OCTOP_DATABASE_SQLITE_PATH` | `src/octop/config.py:419` | 1 |
| `OCTOP_DATABASE_URL` | `src/octop/config.py:415` | 1 |
| `OCTOP_DATABASE_USER` | `src/octop/config.py:427` | 1 |

### 2.2 自动备份策略（11 个）

由 `src/octop/config.py:94` 的 `BackupConfig` 与 `:725-799` 的 `OCTOP_BACKUP_*` 分支控制，默认值见 `:97-107`。

| 环境变量名 | 首个读取锚点（`路径:行号`） | 读取点数量 |
|---|---|---|
| `OCTOP_BACKUP_AUTO_ENABLED` | `src/octop/config.py:726` | 1 |
| `OCTOP_BACKUP_INCLUDE_CHATS` | `src/octop/config.py:776` | 1 |
| `OCTOP_BACKUP_INCLUDE_CONFIG` | `src/octop/config.py:743` | 1 |
| `OCTOP_BACKUP_INCLUDE_KNOWLEDGE` | `src/octop/config.py:769` | 1 |
| `OCTOP_BACKUP_INCLUDE_PLUGINS` | `src/octop/config.py:764` | 1 |
| `OCTOP_BACKUP_INCLUDE_SKILL_PACKAGES` | `src/octop/config.py:755` | 1 |
| `OCTOP_BACKUP_INCLUDE_WORKSPACES` | `src/octop/config.py:748` | 1 |
| `OCTOP_BACKUP_REMOTE_BACKEND_ID` | `src/octop/config.py:786` | 1 |
| `OCTOP_BACKUP_REMOTE_ENABLED` | `src/octop/config.py:781` | 1 |
| `OCTOP_BACKUP_RETENTION_COUNT` | `src/octop/config.py:734` | 1 |
| `OCTOP_BACKUP_SCHEDULE` | `src/octop/config.py:731` | 1 |

### 2.3 进程与安全配置（20 个）

由 `src/octop/config.py:596` (`load_config`) 读取；`_ENV_OVERRIDE_KEYS` 在 `src/octop/infra/app_config.py:26-48` 复刻了 21 个覆盖键。

| 环境变量名 | 首个读取锚点（`路径:行号`） | 读取点数量 |
|---|---|---|
| `OCTOP_ACCESS_TOKEN_TTL` | `src/octop/config.py:647` | 1 |
| `OCTOP_BIND_HOST` | `src/octop/config.py:440` | 1 |
| `OCTOP_BROWSER_IDLE_TIMEOUT_MINUTES` | `src/octop/config.py:689` | 1 |
| `OCTOP_CORS_ORIGINS` | `src/octop/config.py:663` | 1 |
| `OCTOP_CRON_TIMEZONE` | `src/octop/config.py:660` | 1 |
| `OCTOP_DEFAULT_TIMEZONE` | `src/octop/config.py:659` | 1 |
| `OCTOP_ENABLE_API_DOCS` | `src/octop/config.py:669` | 1 |
| `OCTOP_ENABLE_DASHBOARD` | `src/octop/config.py:665` | 1 |
| `OCTOP_ENABLE_MOBILE` | `src/octop/config.py:702` | 2 |
| `OCTOP_LOGIN_LOCKOUT_SECONDS` | `src/octop/config.py:655` | 1 |
| `OCTOP_LOGIN_MAX_ATTEMPTS` | `src/octop/config.py:651` | 1 |
| `OCTOP_LOG_COMPRESS` | `src/octop/infra/server.py:171` | 1 |
| `OCTOP_LOG_LEVEL` | `src/octop/config.py:645` | 2 |
| `OCTOP_LOG_MAX_BYTES` | `src/octop/infra/server.py:211` | 1 |
| `OCTOP_LOG_RETENTION_DAYS` | `src/octop/infra/server.py:201` | 1 |
| `OCTOP_MAX_UPLOAD_MB` | `src/octop/config.py:677` | 1 |
| `OCTOP_PORT` | `src/octop/config.py:442` | 1 |
| `OCTOP_PORTAL_ORIGIN` | `src/octop/infra/market/http.py:33` | 1 |
| `OCTOP_PUBLIC_BASE_URL` | `src/octop/config.py:687` | 1 |
| `OCTOP_REQUIRE_SETUP_PASSWORD` | `src/octop/config.py:673` | 1 |

### 2.4 技能市场与技能包（15 个）

由 `src/octop/infra/skills/skills_hub.py` 与 `src/octop/infra/skills/skillhub_common.py:30`、`:40` 读取，控制导入 URL 白名单、HTTP 重试退避与市场源。

| 环境变量名 | 首个读取锚点（`路径:行号`） | 读取点数量 |
|---|---|---|
| `GH_TOKEN` | `src/octop/infra/skills/skills_hub.py:196` | 2 |
| `GITHUB_TOKEN` | `src/octop/infra/skills/skills_hub.py:196` | 2 |
| `OCTOP_SKILLS_DIR` | `src/octop/infra/agents/builtin_skills/skill-manager/scripts/manage_skills.py:83` | 1 |
| `OCTOP_SKILLS_HUB_BASE_URL` | `src/octop/infra/skills/skills_hub.py:143` | 1 |
| `OCTOP_SKILLS_HUB_SEARCH_PATH` | `src/octop/infra/skills/skills_hub.py:148` | 1 |
| `OCTOP_SKILLS_HUB_VERSION_PATH` | `src/octop/infra/skills/skills_hub.py:155` | 1 |
| `OCTOP_SKILLS_HUB_DETAIL_PATH` | `src/octop/infra/skills/skills_hub.py:162` | 1 |
| `OCTOP_SKILLS_HUB_FILE_PATH` | `src/octop/infra/skills/skills_hub.py:169` | 1 |
| `OCTOP_SKILLS_HUB_HTTP_BACKOFF_BASE` | `src/octop/infra/skills/skills_hub.py:121` | 1 |
| `OCTOP_SKILLS_HUB_HTTP_BACKOFF_CAP` | `src/octop/infra/skills/skills_hub.py:129` | 1 |
| `OCTOP_SKILLS_HUB_HTTP_RETRIES` | `src/octop/infra/skills/skills_hub.py:113` | 1 |
| `OCTOP_SKILLS_HUB_HTTP_TIMEOUT` | `src/octop/infra/skills/skills_hub.py:105` | 1 |
| `OCTOP_SKILLS_IMPORT_URL_PREFIXES` | `src/octop/infra/skills/skills_hub.py:53` | 1 |
| `SKILLSET_ORIGIN` | `src/octop/infra/skills/skillhub_common.py:40` | 1 |
| `SKILL_MARKET_ORIGIN` | `src/octop/infra/skills/skillhub_common.py:30` | 1 |

### 2.5 门户市场与自更新（5 个）

由 `src/octop/infra/market/http.py:33`、`:44` 与 `src/octop/infra/setup/self_update.py` 读取，控制门户地址、绿包清单与 wheel 安装路径。

| 环境变量名 | 首个读取锚点（`路径:行号`） | 读取点数量 |
|---|---|---|
| `OCTOP_FPK_SITE_PACKAGES` | `src/octop/infra/setup/self_update.py:149` | 2 |
| `OCTOP_MARKET_REMOTE_ORIGIN` | `src/octop/infra/market/http.py:44` | 1 |
| `OCTOP_PORTAL_ORIGIN` | `src/octop/infra/market/http.py:33` | 1 |
| `OCTOP_UV_BIN` | `src/octop/infra/utils/runtime_packages.py:44` | 1 |
| `VIRTUAL_ENV` | `src/octop/infra/setup/self_update.py:96` | 1 |

### 2.6 记忆、Agent 与可观测性（20 个）

由 `src/octop/infra/agents/`、`src/octop/api/routers/memory_sharing.py` 与 `src/octop/infra/agents/settings/cls_observability.py:684-710` 读取；`TENCENTCLOUD_*` 为 CLS 日志上报凭据，禁止写入日志。

| 环境变量名 | 首个读取锚点（`路径:行号`） | 读取点数量 |
|---|---|---|
| `CLS_ACCESS_TYPE` | `src/octop/infra/agents/settings/cls_observability.py:699` | 1 |
| `CLS_DEFAULT_REGION` | `src/octop/infra/agents/settings/cls_observability.py:694` | 1 |
| `CLS_MASK_CONTENT` | `src/octop/infra/agents/settings/cls_observability.py:710` | 1 |
| `CLS_SERVICE_NAME` | `src/octop/infra/agents/settings/cls_observability.py:701` | 1 |
| `CLS_TOPIC_ID` | `src/octop/infra/agents/settings/cls_observability.py:695` | 1 |
| `CLS_USE_INTERNAL_ENDPOINT` | `src/octop/infra/agents/settings/cls_observability.py:705` | 1 |
| `OCTOP_AGENTOBS_ENABLED` | `src/octop/infra/agents/settings/cls_observability.py:684` | 1 |
| `OCTOP_ALLOW_RUNTIME_PIP` | `src/octop/infra/agents/providers/onnx_service.py:56` | 1 |
| `OCTOP_CODEX_ATTRIBUTION_VERSION` | `src/octop/infra/agents/providers/codex_oauth.py:46` | 1 |
| `OCTOP_CUBE_WORKSPACE_BACKUP` | `src/octop/infra/agents/manager.py:4398` | 1 |
| `OCTOP_CUBE_WORKSPACE_BACKUP_PATH` | `src/octop/infra/agents/manager.py:4408` | 1 |
| `OCTOP_CUBE_WORKSPACE_BACKUP_PREFIX` | `src/octop/infra/agents/manager.py:4411` | 1 |
| `OCTOP_MEMORY_INSTALLER_URL` | `src/octop/api/routers/memory_sharing.py:222` | 1 |
| `OCTOP_MEMORY_SAME_ORIGIN` | `src/octop/api/routers/memory_sharing.py:152` | 1 |
| `OCTOP_MEMORY_SERVICE_URL` | `src/octop/infra/agents/memory_sharing.py:26` | 1 |
| `OCTOP_TCCLI_PROFILE` | `src/octop/infra/agents/experts/library/tencent-cvm-ops/skills/tencentcloud-infra/scripts/tccli-oauth-helper.py:93` | 1 |
| `SERVICE_NAME` | `src/octop/infra/agents/settings/cls_observability.py:702` | 1 |
| `TENCENTCLOUD_SECRET_ID` | `src/octop/infra/agents/settings/cls_observability.py:696` | 1 |
| `TENCENTCLOUD_SECRET_KEY` | `src/octop/infra/agents/settings/cls_observability.py:697` | 1 |
| `TENCENTCLOUD_TOKEN` | `src/octop/infra/agents/settings/cls_observability.py:698` | 1 |

### 2.7 路径、服务模式与桌面（6 个）

由 `src/octop/infra/utils/paths.py:24` (`OCTOP_HOME`)、`src/octop/infra/setup/service.py`、`src/octop/infra/desktop.py:18` 与 `src/octop/infra/control/desktop/setup.py` 读取。

| 环境变量名 | 首个读取锚点（`路径:行号`） | 读取点数量 |
|---|---|---|
| `OCTOP_DESKTOP` | `src/octop/api/routers/update.py:393` | 2 |
| `OCTOP_DESKTOP_GEOMETRY` | `src/octop/infra/control/desktop/setup.py:279` | 1 |
| `OCTOP_GIT_BINARY` | `src/octop/infra/git/binary.py:107` | 1 |
| `OCTOP_HOME` | `src/octop/infra/control/desktop/setup.py:149` | 3 |
| `OCTOP_IN_CONTAINER` | `src/octop/infra/utils/host_dirs.py:160` | 1 |
| `OCTOP_SERVICE_MODE` | `src/octop/infra/setup/service.py:91` | 1 |

### 2.8 宿主运行时与工具链（18 个）

操作系统与第三方工具链变量，由终端、浏览器、桌面与安装脚本读取；跨平台测试禁止硬编码 POSIX 路径（`AGENTS.md:344-351`）。

| 环境变量名 | 首个读取锚点（`路径:行号`） | 读取点数量 |
|---|---|---|
| `BROWSER_USE_IDLE_TIMEOUT_MINUTES` | `src/octop/infra/utils/browser_media.py:135` | 1 |
| `BROWSER_USE_PROFILES_DIR` | `src/octop/api/routers/channels.py:449` | 2 |
| `BROWSER_USE_SCREENSHOTS_DIR` | `src/octop/infra/utils/browser_media.py:109` | 1 |
| `COMSPEC` | `src/octop/api/routers/terminal.py:121` | 1 |
| `DISPLAY` | `src/octop/api/routers/desktop/stream.py:63` | 11 |
| `LOCALAPPDATA` | `src/octop/infra/connectors/gateway/cli_install.py:186` | 6 |
| `OLLAMA_MODELS` | `src/octop/infra/utils/ollama_manager.py:108` | 3 |
| `PATH` | `src/octop/infra/agents/settings/laya_runtime.py:161` | 3 |
| `PLAYWRIGHT_BROWSERS_PATH` | `src/octop/infra/control/browser/setup.py:369` | 1 |
| `PROGRAMFILES` | `src/octop/infra/connectors/gateway/cli_install.py:190` | 3 |
| `SHELL` | `src/octop/api/routers/terminal.py:138` | 2 |
| `SYSTEMROOT` | `src/octop/api/routers/terminal.py:125` | 1 |
| `USER` | `src/octop/api/routers/terminal.py:491` | 2 |
| `USERNAME` | `src/octop/api/routers/terminal.py:491` | 1 |
| `USERPROFILE` | `src/octop/infra/git/binary.py:80` | 1 |
| `WAYLAND_DISPLAY` | `src/octop/infra/control/desktop/setup.py:535` | 1 |
| `HARNESS_BROWSER_PROFILES_DIR` | `src/octop/api/routers/channels.py:450` | 1 |
| `XDG_RUNTIME_DIR` | `src/octop/infra/control/browser/setup.py:78` | 1 |

## 3. 动态运行时 / 单实例策略开关表

| 所属配置域 | 配置键 | 类型 / 默认值 | 允许取值范围 | 生效时机与副作用 | 读写校验锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `OctopConfig` | `bind_host` / `port` | `str "127.0.0.1"` / `int 8088` | 端口 `0-65535` | 启动时监听地址；`deploy/docker/docker-compose.yml:39` 映射同端口 | `src/octop/config.py:130-131`、`:527` |
| `OctopConfig` | `enable_dashboard` / `enable_api_docs` | `bool True` / `bool False` | `true/false` | 控制 SPA 兜底与 Scalar 文档挂载 | `src/octop/config.py:141-142`；`src/octop/api/app.py:112-113` |
| `OctopConfig` | `require_setup_password` | `bool True` | `true/false` | 首装向导是否强制密码 | `src/octop/config.py:143`；`src/octop/api/routers/setup.py:119` |
| `OctopConfig` | `default_timezone` | `str "Asia/Shanghai"` | IANA 时区名 | cron 与用户时间显示；`ZoneInfo` 校验 | `src/octop/config.py:137`、`:545-553` |
| `OctopConfig` | `max_upload_mb` | `int 100` | `1-1024` | 附件上限，超出钳制到 `MAX_MAX_UPLOAD_MB` | `src/octop/config.py:17-19`、`:264`、`:557-559` |
| `OctopConfig` | `browser_idle_timeout_minutes` | `int 30` | `>= 0` | 浏览器会话空闲回收 | `src/octop/config.py:20`、`:560-562` |
| `capabilities.mobile` | `enabled` / `backend` | `bool False` / `str "none"` | `physical/redroid/emulator/none` | 为真才挂载 mobile 路由 | `src/octop/config.py:110`、`:194-209`；`src/octop/api/app.py:334` |
| `backup` | `auto_enabled` / `schedule` / `retention_count` | `False` / `cron:0 4 * * *` / `7` | `retention_count >= 1` | 保存后下一调度周期生效 | `src/octop/config.py:97-99`、`:229-233` |
| `backup` | `remote_enabled` / `remote_backend_id` | `False` / `None` | 二者须同时设置 | 启动期校验，否则抛 `ValueError` | `src/octop/config.py:240-242`、`:800-801` |
| SSRF 守卫 | `OCTOP_SSRF_ALLOWLIST` / `OCTOP_SSRF_ALLOW_HTTP` | 环境变量 | 逗号分隔域名 / 布尔 | 控制出网目标白名单 | `src/octop/infra/utils/ssrf_guard.py:39-40` |

## 4. `.env.example` 与部署注入变量

`.env.example` 共 131 行，是 Docker/本机启动的安全占位示例；其中部分键并非运行时 `os.getenv` 读取点，而是由 `docker-entrypoint.sh` 或首装向导消费。

| 示例键 | 行号 | 说明 |
|---|---|---|
| `OCTOP_PORT=8088` | `.env.example:7` | 默认监听端口，与 `deploy/docker/Dockerfile:88`、`:195` 一致 |
| `OCTOP_LOG_LEVEL=info` | `.env.example:8` | 日志级别，允许 `debug/info/warning/error`（`src/octop/config.py:458`） |
| `OCTOP_BIND_HOST=0.0.0.0` | `.env.example:9` | 容器内需绑定全网卡 |
| `OCTOP_ADMIN_USERNAME=admin` | `.env.example:26` | 首装管理员登录名 |
| `OCTOP_DEFAULT_PASSWORD=` | `.env.example:28` | 首装初始密码，禁止提交真实值 |
| `OCTOP_ADMIN_DISPLAY_NAME=Admin` | `.env.example:29` | 管理员展示名 |
| `OPENAI_API_KEY=` | `.env.example:45` | 模型供应商凭据示例，禁止明文入库 |
| `LANGFUSE_TRACING_ENABLED=true` | `.env.example:54` | 可观测性开关示例 |
| `OSS_KIND=cos` | `.env.example:97` | 对象存储类型示例 |
| `CONNECTOR_TENCENT_DOCS_TOKEN` | `.env.example:116` | 连接器凭据示例 |
| `OCTOP_SSRF_ALLOWLIST` / `OCTOP_SSRF_ALLOW_HTTP` | `deploy/docker/docker-compose.yml:61-62` | 容器出网白名单注入 |
| `OCTOP_DATABASE_*` | `deploy/docker/docker-compose.yml:53-60` | PostgreSQL 连接参数注入 |

## 5. 下游服务端点与凭据安全规则

| 下游目标 | 地址/模型配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退行为 | 源码锚点 |
|---|---|---|---|---|
| LLM / 嵌入供应商 | `providers` 表 `base_url`、`models_json` | `api_key` 加密落库，不回显、不进日志 | 能力门禁报 `KNOWLEDGE_PREREQUISITES_FAILED` | `src/octop/infra/db/migrations/001_initial.sql:56-59` |
| 数据库 | `config.json` → `database` 或 `OCTOP_DATABASE_*` | `password` 被 `_defaults_for_file` 弹出、展示快照置 `None` | 默认本地 SQLite `octop.db` | `src/octop/config.py:165-166`、`:46` |
| Market / SkillHub | `OCTOP_PORTAL_ORIGIN`、`SKILL_MARKET_ORIGIN` | 无密钥时用公开只读接口 | 空 origin 时跳过远端市场 | `src/octop/infra/market/http.py:33`；`src/octop/infra/skills/skillhub_common.py:14`、`:30` |
| TLS / ACME | `LE_DIRECTORY_PROD` / `LE_DIRECTORY_STAGING` | 账户密钥本地生成 | `acme_staging` 控制暂存环境 | `src/octop/infra/setup/tls/acme_issue.py:25-26` |
| 云协作对端 | 连接行 `advertise_base_url` | `Authorization: Bearer` 令牌 | 未连接时桥接端点报 `BRIDGE_NOT_CONNECTED` | `src/octop/infra/bridge/manager.py:1119` |

## 6. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增环境变量：改 `src/octop/config.py:129` `OctopConfig` → 同步 `:161` `_defaults_for_file`、`:514` `validate_persisted_config`、`src/octop/infra/app_config.py:26` `_ENV_OVERRIDE_KEYS` → 补 `.env.example` 与 `deploy/docker/docker-compose.yml` 占位 → 更新本页 §2 全表。
2. 修改 `config.json` 结构：`save_structured_config`（`src/octop/infra/app_config.py:160`）经 `_apply_structured`（`:334`）从 `dict(existing)` 起步合并，会保留未知键；但 `save_raw_config`（`:176`）整文件替换，且两者都用 `write_json_atomic` 整体写回，并发修改需自行加串行化，该陷阱见 [高危雷区](../operations/pitfalls-and-adr.md)。
3. 修改 SSRF 白名单：同步 `src/octop/infra/utils/ssrf_guard.py:39-40` 与容器 Compose 注入，并复核 [上下游集成总览](../integrations/index.md) 的全部出向通道。
4. 调整时区或端口：同步 `src/octop/config.py:137`、`:130-131`、`src/octop/infra/server.py:592`、[部署与运行时](../operations/deployment-and-runtime.md) 与 [定时投递流程](../business/wf-cron-delivery.md)。
5. 本页共登记 102 个环境变量读取点、12 类配置域；任何增删都要重算计数并复核 `.wiki-meta.json` 的 `fileToDocs` 映射。
