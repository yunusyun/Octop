---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [src/octop/config.py, src/octop/infra/server.py, src/octop/infra/utils/paths.py, src/octop/infra/agents/memory_sharing.py, src/octop/infra/skills/skills_hub.py, src/octop/infra/skills/skillhub_common.py, src/octop/infra/market/http.py, src/octop/infra/setup/service.py, src/octop/infra/agents/workspace/execute_env.py, deploy/docker/docker-compose.yml, .env.example, src/octop/api/app.py]
symbols: [OctopConfig, load_config, env_bind_overrides, _apply_database_env, PathLayout, service_url, portal_base, remote_base, build_app]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, operations/pitfalls-and-adr.md]
---

# 配置项、环境变量与动态开关全集

登记本仓全部进程环境变量、`config.json` 持久化配置段、下游连接参数与覆盖优先级链；部署时注入方式见 [`operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md)，退役键的陷阱见 [`operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md)。

## 1. 配置覆盖优先级链

`单次接口显式参数` > `进程环境变量（os.environ / os.getenv）` > `config.json 持久化段` > `代码硬编码默认值`。解析入口为 `load_config`（`src/octop/config.py:596-632`）：先写 `_defaults_for_file()` 缺省值（`src/octop/config.py:161-168`），再合并文件 `raw`，随后逐项应用环境变量覆盖（`:640-799`），最后 `validate_persisted_config` 只校验磁盘文档、不回显密钥（`src/octop/config.py:514-588`）。`OctopConfig` 为 `frozen dataclass`（`src/octop/config.py:128-155`），运行期不可变。

注意：控制面板库是否延迟绑定由 `should_defer_control_plane_db` 决定（`src/octop/infra/server.py:443`），与本节覆盖链独立。

## 2. 进程环境变量全集（100% 扫描 `getenv` / `environ`）

### 2.1 由 `config.py` 主解析的键

| 环境变量名 | 类型 | 代码默认值 | 控制行为 | 读取锚点 |
|---|---|---|---|---|
| `OCTOP_BIND_HOST` | `str` | `127.0.0.1` | HTTP 监听地址，CLI 与配置共用 | `src/octop/config.py:440` |
| `OCTOP_PORT` | `int` | `8088` | 监听端口；非法或 `>65535` 时忽略覆盖并告警 | `src/octop/config.py:442-455` |
| `OCTOP_LOG_LEVEL` | `str` | `info` | 日志级别（`debug/info/warning/error`） | `src/octop/config.py:645`、`:875` |
| `OCTOP_ACCESS_TOKEN_TTL` | `int` | `86400` | JWT 访问令牌存活秒数 | `src/octop/config.py:647-650` |
| `OCTOP_LOGIN_MAX_ATTEMPTS` | `int` | `5` | 登录失败锁定阈值 | `src/octop/config.py:651-654` |
| `OCTOP_LOGIN_LOCKOUT_SECONDS` | `int` | `900` | 登录锁定时长秒数 | `src/octop/config.py:655-658` |
| `OCTOP_DEFAULT_TIMEZONE` | `str` | `Asia/Shanghai` | 用户可见时间与 Cron 默认时区（IANA 名称） | `src/octop/config.py:659-662` |
| `OCTOP_CRON_TIMEZONE` | `str` | — | 旧时区键，仅作 `OCTOP_DEFAULT_TIMEZONE` 回退 | `src/octop/config.py:659-661` |
| `OCTOP_CORS_ORIGINS` | `str`（逗号分隔） | `[]` | CORS 允许来源列表 | `src/octop/config.py:663-664` |
| `OCTOP_ENABLE_DASHBOARD` | `bool` | `true` | 是否挂载 React SPA 回退路由 | `src/octop/config.py:665-668` |
| `OCTOP_ENABLE_API_DOCS` | `bool` | `false` | 是否开放 `/api/docs` 与 `/api/openapi.json` | `src/octop/config.py:669-672` |
| `OCTOP_REQUIRE_SETUP_PASSWORD` | `bool` | `true` | 首启向导是否要求一次性密码 | `src/octop/config.py:673-676` |
| `OCTOP_MAX_UPLOAD_MB` | `int` | `100`（钳制 `1..1024`） | 上传体积上限，`upload_mb_to_bytes` 换算 | `src/octop/config.py:677-684`、`:17-19` |
| `OCTOP_PUBLIC_BASE_URL` | `str` | `""` | 反代场景下对外 http(s) origin，禁止带路径 | `src/octop/config.py:686-687`、`:494-511` |
| `OCTOP_BROWSER_IDLE_TIMEOUT_MINUTES` | `int` | `30` | 浏览器会话空闲回收分钟数 | `src/octop/config.py:689-699` |
| `OCTOP_ENABLE_MOBILE` | `bool` | 跟随探测 | 强制开关远程 Android 能力 | `src/octop/config.py:702-723` |
| `OCTOP_BACKUP_AUTO_ENABLED` / `SCHEDULE` / `RETENTION_COUNT` / `INCLUDE_CONFIG` / `INCLUDE_WORKSPACES` / `INCLUDE_SKILL_PACKAGES` / `INCLUDE_PLUGINS` / `INCLUDE_KNOWLEDGE` / `INCLUDE_CHATS` / `REMOTE_ENABLED` / `REMOTE_BACKEND_ID` | `bool` / `str` / `int` | `false` / `cron:0 4 * * *` / `7` / … | 自动备份策略与远端后端绑定 | `src/octop/config.py:726-801` |
| `OCTOP_DATABASE_URL` / `DRIVER` / `SQLITE_PATH` / `HOST` / `PORT` / `NAME` / `USER` / `PASSWORD` | `str` / `int` | `sqlite` + `octop.db` | 控制面板库连接；`URL` 仅接受 `postgresql`/`postgres` scheme | `src/octop/config.py:24-33`、`:413-431`、`:334-354` |
| `OCTOP_HISTORY_V2_ENABLED` | — | — | **已退役**：命中仅告警并忽略 | `src/octop/config.py:626-627`、`:591-593` |

### 2.2 分散读取点（非 `config.py`）

| 环境变量名 | 作用 | 读取锚点 |
|---|---|---|
| `OCTOP_HOME` | 安装/数据根目录，未设时取 `~/.octop` | `src/octop/infra/utils/paths.py:24`、`:21-27` |
| `OCTOP_LOG_COMPRESS` / `OCTOP_LOG_RETENTION_DAYS` / `OCTOP_LOG_MAX_BYTES` | 日志轮转压缩、保留天数、单文件字节上限 | `src/octop/infra/server.py:170-217`、`:855-857` |
| `OCTOP_MEMORY_SERVICE_URL` / `OCTOP_MEMORY_SAME_ORIGIN` / `OCTOP_MEMORY_INSTALLER_URL` | 独立 octop-memory 服务地址与同域开关 | `src/octop/infra/agents/memory_sharing.py:22-26` |
| `OCTOP_SKILLS_HUB_BASE_URL` / `OCTOP_SKILLS_HUB_SEARCH_PATH` / `VERSION_PATH` / `DETAIL_PATH` / `FILE_PATH` / `HTTP_TIMEOUT` / `HTTP_RETRIES` / `HTTP_BACKOFF_BASE` / `HTTP_BACKOFF_CAP` | Skills Hub（默认 `https://clawhub.ai`）端点路径、超时与指数退避 | `src/octop/infra/skills/skills_hub.py:143-170`、`:135-138` |
| `SKILL_MARKET_ORIGIN` / `SKILLSET_ORIGIN` | SkillHub 市场 origin 覆盖与校验 | `src/octop/infra/skills/skillhub_common.py:30` |
| `OCTOP_SKILLS_IMPORT_URL_PREFIXES` / `OCTOP_SKILLS_DIR` | 技能导入 URL 白名单前缀与本地技能目录 | `src/octop/infra/skills/` |
| `OCTOP_MARKET_REMOTE_ORIGIN` / `OCTOP_PORTAL_ORIGIN` | 插件/专家市场对象 origin 与门户 origin（空值禁用远程目录） | `src/octop/infra/market/http.py:30-55` |
| `GITHUB_TOKEN` / `GH_TOKEN` | 仅当 host 命中 `api.github.com` 时注入 `Authorization: Bearer` | `src/octop/infra/skills/skills_hub.py:196-198` |
| `OCTOP_SERVICE_MODE` / `OCTOP_SERVICE_SCOPE` | 系统服务安装模式判定 | `src/octop/infra/setup/service.py:91` |
| `OCTOP_TCCLI_PROFILE` | 注入子进程执行环境的 tccli profile（`octop-<uid>`） | `src/octop/infra/agents/workspace/execute_env.py:89-93` |
| `OCTOP_SSRF_ALLOWLIST` / `OCTOP_SSRF_ALLOW_HTTP` | 出站 SSRF 白名单与是否放行 http | `deploy/docker/docker-compose.yml:61-62` |
| `OCTOP_ADMIN_USERNAME` / `OCTOP_DEFAULT_PASSWORD` / `OCTOP_ADMIN_DISPLAY_NAME` | Docker 首启管理员引导（密码策略 ≥8 位含字母数字） | `deploy/docker/docker-compose.yml:50-52`、`.env.example:26-29` |
| `OCTOP_CAPTCHA_PROVIDER` / `SITE_KEY` / `SECRET` / `V3_MIN_SCORE` | 登录验证码（boot 快照，改后需重启） | `.env.example:58-61` |
| `OPENAI_API_KEY` / `DASHSCOPE_API_KEY` / `OPENAI_BASE_URL` / `OPENAI_MODEL_NAME` | 常用 LLM 凭据（也可在控制台配置） | `.env.example:45-46`、`:90-92` |
| `LANGFUSE_TRACING_ENABLED` / `PUBLIC_KEY` / `SECRET_KEY` / `BASE_URL` | Langfuse 可观测性 SDK 级开关与密钥 | `.env.example:54-64` |
| `CLS_DEFAULT_REGION` / `CLS_TOPIC_ID` / `CLS_ACCESS_TYPE` / `TENCENTCLOUD_SECRET_ID` / `SECRET_KEY` / `TOKEN` | 腾讯云 CLS / AgentObs 环境变量兜底 | `.env.example:70-76` |
| `OSS_*` / `ALI_OSS_*` / `CONNECTOR_*` | 仅 `tests/live/*` 真实凭据，缺省自动跳过 | `.env.example:94-131` |

### 2.3 补充登记：分散读取的 `OCTOP_*` 键（逐键锚点）

以下键由 `os.environ.get` 或 `src.get`（`src = os.environ`）读取，或先存成常量再传给 `_env_flag` 一类助手；全部登记以确保 `getenv` / `environ` 扫描零遗漏。

| 环境变量名（完整字面量） | 读取模块与锚点 | 作用 |
|---|---|---|
| `OCTOP_AGENTOBS_ENABLED` | `src/octop/infra/agents/settings/cls_observability.py:684` | CLS / AgentObs 环境变量兜底开关 |
| `OCTOP_BACKUP_SCHEDULE`、`OCTOP_BACKUP_RETENTION_COUNT`、`OCTOP_BACKUP_INCLUDE_CONFIG`、`OCTOP_BACKUP_INCLUDE_WORKSPACES`、`OCTOP_BACKUP_INCLUDE_SKILL_PACKAGES`、`OCTOP_BACKUP_INCLUDE_PLUGINS`、`OCTOP_BACKUP_INCLUDE_KNOWLEDGE`、`OCTOP_BACKUP_INCLUDE_CHATS`、`OCTOP_BACKUP_REMOTE_ENABLED`、`OCTOP_BACKUP_REMOTE_BACKEND_ID` | `src/octop/config.py:726-801` | 自动备份逐项覆盖（见 2.1 备份行） |
| `OCTOP_CAPTCHA_SITE_KEY`、`OCTOP_CAPTCHA_SECRET`、`OCTOP_CAPTCHA_CAM_SECRET_ID`、`OCTOP_CAPTCHA_CAM_SECRET_KEY`、`OCTOP_CAPTCHA_V3_MIN_SCORE` | `src/octop/infra/auth/captcha/config.py:40-51` | 登录验证码 boot 快照，`snapshot_env` 读取 |
| `OCTOP_CHECKPOINT_BACKUP_BEFORE_PRUNE`、`OCTOP_CHECKPOINT_BACKUP_KEEP_DAYS`、`OCTOP_CHECKPOINT_KEEP_DAYS`、`OCTOP_CHECKPOINT_KEEP_LAST`、`OCTOP_CHECKPOINT_RETENTION` | `src/octop/infra/agents/memory/sqlite_storage.py:32-98` | checkpoint 清理前的备份与保留天数 |
| `OCTOP_CUBE_WORKSPACE_BACKUP_PATH`、`OCTOP_CUBE_WORKSPACE_BACKUP_PREFIX` | `src/octop/infra/agents/manager.py:4408-4411` | Cube 工作区备份路径与前缀 |
| `OCTOP_DATABASE_DRIVER`、`OCTOP_DATABASE_SQLITE_PATH`、`OCTOP_DATABASE_HOST`、`OCTOP_DATABASE_PORT`、`OCTOP_DATABASE_NAME`、`OCTOP_DATABASE_USER`、`OCTOP_DATABASE_PASSWORD` | `src/octop/infra/app_config.py:41-47` | 与 `config.py` 同源的第二处数据库键读取 |
| `OCTOP_DESKTOP_GEOMETRY`、`OCTOP_DESKTOP_INSTALL_SCRIPT`、`OCTOP_DESKTOP_RESIZE_SCRIPT`、`OCTOP_DESKTOP_START_SCRIPT`、`OCTOP_DESKTOP_STOP_SCRIPT` | `src/octop/infra/control/desktop/setup.py:173-279` | 桌面宿主脚本与几何参数 |
| `OCTOP_DESKTOP_SHELL` | `src/octop/infra/desktop.py:18` | 桌面 sidecar 归属标志，与 `OCTOP_DESKTOP` 语义不同 |
| `OCTOP_SKILLS_HUB_VERSION_PATH`、`OCTOP_SKILLS_HUB_DETAIL_PATH`、`OCTOP_SKILLS_HUB_FILE_PATH` | `src/octop/infra/skills/skills_hub.py:155-169` | Skills Hub 端点路径覆盖 |
| `OCTOP_SKILLS_HUB_HTTP_TIMEOUT`、`OCTOP_SKILLS_HUB_HTTP_RETRIES`、`OCTOP_SKILLS_HUB_HTTP_BACKOFF_BASE`、`OCTOP_SKILLS_HUB_HTTP_BACKOFF_CAP` | `src/octop/infra/skills/skills_hub.py:105-129` | 超时（默认 15s）、重试（默认 3）与指数退避上下限 |
| `OCTOP_ADMIN_PASSWORD` | `src/octop/cli/commands/init.py:17` | 首启管理员密码键（CLI 上下文常量，非进程级配置覆盖） |

另有平台相关键 `DISPLAY` / `WAYLAND_DISPLAY` / `XDG_RUNTIME_DIR` / `COMSPEC` / `SYSTEMROOT` / `PROGRAMFILES` / `LOCALAPPDATA` / `USERPROFILE` / `USERNAME` / `USER` / `SHELL` / `PATH` / `VIRTUAL_ENV` / `SERVICE_NAME` / `PLAYWRIGHT_BROWSERS_PATH` / `OLLAMA_MODELS` / `BROWSER_USE_*` / `OCTOP_FPK_SITE_PACKAGES` / `OCTOP_IN_CONTAINER` / `OCTOP_GIT_BINARY` / `OCTOP_UV_BIN` / `OCTOP_ALLOW_RUNTIME_PIP` / `OCTOP_CODEX_ATTRIBUTION_VERSION` / `OCTOP_ONNX_COS_BASE` / `OCTOP_GREEN_PACKAGES` / `OCTOP_WEB_TERMINAL` / `OCTOP_BUILTIN_SKILLS_ROOT` / `OCTOP_AUTH_DIR` / `OCTOP_AGENT_ID` / `OCTOP_AGENT` / `OCTOP_USER`，均由各自模块就地读取，逐项以 `grep -rn "os.environ" src/octop` 定位，不在此臆造默认值。

## 3. 动态运行时 / 单实例策略开关表

| 配置段（存储位置） | 配置键 | 类型 | 默认值 | 生效时机与副作用 | 校验锚点 |
|---|---|---|---|---|---|
| `config.json` → `database` | `driver` (`sqlite`/`postgresql`)、`sqlite_path`、`host`、`port`、`database`、`user`、`password`、`url` | `str`/`int` | `sqlite` + `octop.db` | 启动时 `open_database` 建池；改动需重启 | `src/octop/config.py:41-76`、`:366-410` |
| `config.json` → `tls` | `enabled`、`mode`、`domains`、`cert_file`、`key_file`、`issued_at`、`expires_at`、`acme_staging`、`http_port` | `bool`/`str`/`list` | 全部关闭 / 空 | `launch.py` 依据 `resolve_tls_paths` 决定单/双监听 | `src/octop/config.py:78-91`、`:171-191`、`:576-584` |
| `config.json` → `backup` | `auto_enabled`、`schedule`、`retention_count`、`include_*`、`remote_enabled`、`remote_backend_id` | `bool`/`str`/`int` | `false` / `cron:0 4 * * *` / `7` | 开机经 `install_auto_backup_job` 注册 Cron | `src/octop/config.py:93-108`、`:221-257` |
| `config.json` → `capabilities.mobile` | `enabled`、`backend`（`physical/redroid/emulator/none`）、`probed_at`、`reason` | `bool`/`str` | `false` / `none` | `build_app` 据此条件挂载 `mobile.router` | `src/octop/config.py:110-125`、`:194-218`、`src/octop/api/app.py:114-116`、`:334-340` |
| `config.json` 顶层 | `enable_dashboard`、`enable_api_docs`、`require_setup_password`、`max_upload_mb`、`browser_idle_timeout_minutes`、`public_base_url`、`default_timezone` | `bool`/`int`/`str` | 见 `OctopConfig` | `build_app` 读取以决定 SPA/文档挂载与 CORS | `src/octop/api/app.py:110-139` |
| DB `settings` 表 | `observability_langfuse_enabled` 等 | `bool` | 控制台管理 | 管理端保存后即时生效 | `src/octop/infra/db/services.py:207-208`（`settings_repo`） |

## 4. 下游服务端点与凭据安全规则

| 下游目标 | 地址/模型配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退 | 源码锚点 |
|---|---|---|---|---|
| LLM Provider | DB `providers` 表 + 控制台 | `SealedProviderRepo` 加密存储，日志不回显 | 显式报未配置，不猜测端点 | `src/octop/infra/db/services.py:61`、`:163-165` |
| octop-memory 服务 | `OCTOP_MEMORY_SERVICE_URL` | 会话 token 走 `SharingSession` 内存短时持有 | 默认 `http://127.0.0.1:8790` | `src/octop/infra/agents/memory_sharing.py:22-29` |
| Octop Portal / 远程市场 | `OCTOP_PORTAL_ORIGIN` / `OCTOP_MARKET_REMOTE_ORIGIN` | 无密钥，仅 origin 白名单校验 | 默认 `https://octop.cloud` / `https://download.octop.cloud` | `src/octop/infra/market/http.py:16-17`、`:30-55` |
| 腾讯云 | OAuth 票据 + STS 临时凭证 | `CloudCredentialStore` 用 Fernet 加密落盘或写共享 `secrets` 表，文件权限 0600 | 抛 `CloudError("尚未授权腾讯云")` | `src/octop/infra/cloud/tencent.py:294-339`、`:492-500` |
| 控制面板 DB | `config.json` / `OCTOP_DATABASE_*` | URL 中的密码经 `quote` 编码，`_coerce_int` 不记录原始值 | 默认 SQLite 本地文件 | `src/octop/config.py:67-75`、`:294-300` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增环境变量：先在 `src/octop/config.py:596-832` 的 `load_config` 注册解析与默认值，再补 `.env.example` 与 `deploy/docker/docker-compose.yml:45-68` 的 `environment` 列表（Compose 只注入列出的键），最后同步本页第 2 节。
2. 新增 `config.json` 段：必须同时补 `_defaults_for_file`（`src/octop/config.py:161-168`）、`validate_persisted_config`（`:514-588`）与对应 `OctopConfig` 字段（`:128-155`），否则持久化写入会被拒绝。
3. 修改监听/端口相关键后核对 `src/octop/launch.py:92-110` 的 `build_listen_plan` 与 `src/octop/api/app.py:129-139` 的 CORS 注入。
4. 凭据类键变更后执行 `uv run pytest tests/unit/test_config.py -q`，确认异常信息不含密钥字面值。
