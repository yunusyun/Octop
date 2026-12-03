---
kind: api-contract
scope: api-http-groups
status: draft
origin: generated
source_paths: [src/octop/api/routers/auth.py, src/octop/api/routers/auth_mfa.py, src/octop/api/routers/setup.py, src/octop/api/routers/settings.py, src/octop/api/routers/knowledge_bases.py, src/octop/api/routers/skills.py, src/octop/api/routers/skill_packages.py, src/octop/api/routers/plugins.py, src/octop/api/routers/update.py, src/octop/api/routers/i18n.py, src/octop/api/routers/health.py, src/octop/api/routers/desktop/status.py, src/octop/api/routers/browser/stream.py, src/octop/api/routers/voice.py]
symbols: [health, setup_status, list_catalog, KNOWLEDGE_FEATURE_DISABLED, search_skillhub, PLUGIN_INSTALL_FAILED, UPDATE_TARGET_NOT_NEWER]
upstream: [contracts/api-reference.md, overview/system-architecture.md]
downstream: [contracts/error-codes.md, contracts/configuration.md]
---

# 入向接口分组：Auth / Setup / Settings / Knowledge / Skills / Desktop 等

展开 [`../api-reference.md`](../api-reference.md) 中除 chat/agents/connectors/admin 之外的全部 HTTP 组；端点按源码装饰器逐组登记，配置键交叉见 [`../configuration.md`](../configuration.md)。

## 1. 分组协议与公共约定

| 维度 | 规则 | 锚点 |
|---|---|---|
| 前缀 | 多数挂 `/api`，少数 `/api/auth`、`/api/health`、`/api/providers`、`/api/storage-backends` | `src/octop/api/app.py:249-330` |
| 免 JWT | `/api/setup/`、`/api/health/`、`/api/i18n/`、`/api/connectors/oauth/callback`、`/api/internal/mcp/`、`/api/downloads/link/`、`/api/shares/`、`/api/channels/webhook/` 前缀与 `_JWT_EXEMPT_EXACT` 精确路径 | `src/octop/api/deps.py:41-81` |
| 响应 | 各路由 Pydantic / `dict`；错误统一 `{"error": {...}}` | `src/octop/infra/errors.py:417-425` |
| 静态资源 | `assets/` 长缓存、`monaco/` 与 `index.html` no-cache、缺失资源 404 不回退 HTML | `src/octop/api/app.py:36-78` |

## 2. 逐组精确契约表

| 组 / 路由文件 | 端点数 | 代表路径 | 入参与出参要点 | 锚点 |
|---|---|---|---|---|
| `auth.py` | 8 | `POST /api/auth/login` | 入参用户名/密码；出参 JWT；`AUTH_FAILED`/`LOGIN_LOCKED` | `src/octop/api/routers/auth.py`、`src/octop/api/deps.py:58` |
| `auth_mfa.py` | 14 | `POST /api/auth/mfa/verify` | TOTP / WebAuthn 校验；`MFA_*` | `src/octop/api/routers/auth_mfa.py`、`src/octop/infra/errors.py:178-184` |
| `auth_oauth.py` / `auth_oidc.py` / `auth_ldap.py` / `auth_device.py` | 9/7/—/— | `GET /api/auth/oauth/status`、`/oidc/start`、`/ldap/status` | SSO 状态与回调；`SSO_*` / `LDAP_*` / `OIDC_BAD_REQUEST` | `src/octop/api/routers/auth_oauth.py:9`、`src/octop/api/app.py:253-255` |
| `invites.py` | 7 | `POST /api/auth/invite/validate` / `redeem` | 邀请码校验与兑换；`INVITE_*`(400/409/410) | `src/octop/api/routers/invites.py`、`src/octop/infra/errors.py:158-170` |
| `users.py` / `user_roles.py` / `user_groups.py` | 13/7/10 | `GET /api/users`、`/api/users/roles`、`/api/user-groups` | 用户与角色/用户组 CRUD；`USER_*` | `src/octop/api/routers/users.py`、`src/octop/api/app.py:261-263` |
| `setup.py` | 10 | `GET /api/setup/status`、`POST /api/setup/database`、`/finish` | 向导流程见 [`../../business/setup-wizard.md`](../../business/setup-wizard.md)；`SETUP_*` | `src/octop/api/routers/setup.py:288-528` |
| `settings.py` / `decision.py` / `memory_defaults.py` / `envs.py` / `app_config.py` | 11/7/—/—/— | `GET /api/settings/timezone`、`/api/envs` | 运行期配置与开关；`APP_CONFIG_INVALID`(400) | `src/octop/api/routers/settings.py`、`src/octop/config.py:137` |
| `i18n.py` | — | `GET /api/i18n/tools` | 工具名本地化字典（前后端键一致） | `src/octop/api/routers/i18n.py`、`AGENTS.md` §7 |
| `health.py` | 1 | `GET /api/health` | 免 JWT；出参 `ok/db/users_loaded/agents_running/channels` | `src/octop/api/routers/health.py:13-35` |
| `knowledge_bases.py` | 38 | `GET /api/knowledge/capability`、`POST /api/knowledge`、`GET /api/knowledge/{kb_id}` | RAG 能力探测、库/文档 CRUD、ONNX 下载；`KNOWLEDGE_*`(16 码) | `src/octop/api/routers/knowledge_bases.py:522-1002` |
| `internal_mcp.py` | 24 | 见 [`connectors-and-admin.md`](connectors-and-admin.md) | 内置 MCP 工具 | `src/octop/api/routers/internal_mcp.py` |
| `skills.py` | 20 | `GET /api/skills/hub/search`、`/rankings` | 调 `search_skillhub` / `fetch_skillhub_rankings`；`SKILL_*` | `src/octop/api/routers/skills.py`、`src/octop/infra/skills/skillhub_market.py:348` |
| `skill_packages.py` | 22 | `GET /api/skill-packages` | 技能包安装/共享/下载；`SKILL_PACKAGE_*` | `src/octop/api/routers/skill_packages.py` |
| `plugins.py` | 14 | `GET /api/plugins`、`POST /api/plugins/install` | 插件安装与管理；`PLUGIN_*`(4 码) | `src/octop/api/routers/plugins.py` |
| `update.py` | 6 | `POST /api/update/check` | 版本检查；`UPDATE_TARGET_NOT_NEWER`(400) | `src/octop/api/routers/update.py`、`src/octop/infra/errors.py:26` |
| `usage.py` / `observability.py` / `security.py` / `admin.py` | 4/8/7/— | `/api/usage`、`/api/admin/observability` | 用量、可观测性、安全策略 | `src/octop/api/app.py:284-296`、`:318-319` |
| `browser/`（5 文件）/ `desktop/`（5 文件）/ `mobile/`（5 文件） | 见文件 | `WS` 浏览器流、`/api/desktop/status`、`/api/mobile/status` | 主机控制面；`DESKTOP_*` / `BROWSER_NOT_ENABLED` | `src/octop/api/routers/browser/stream.py`、`src/octop/api/routers/desktop/status.py` |
| `voice.py` / `ollama_models.py` / `onnx_models.py` / `media_generation.py` | 13/7/8/— | `/api/voice`、`/api/ollama/*`、`/api/onnx/*` | 语音与本地模型；`VOICE_*` | `src/octop/api/routers/voice.py`、`src/octop/api/app.py:283`、`:328-329` |
| `workspace.py` / `filesystem.py` / `terminal.py` / `text_assist.py` / `search.py` | 16/9/—/—/— | `/api/filesystem`、`/api/terminal`、`/api/search` | 工作区/终端/检索；`WORKSPACE_*` | `src/octop/api/routers/workspace.py`、`src/octop/api/app.py:281`、`:301`、`:306`、`:323` |
| `acp.py` / `agent_mcp.py` / `agent_tools.py` / `subagents.py` / `teams.py` / `experts.py` / `mbti.py` | 15/—/—/5/6/14/7 | `/api/acp`、`/api/teams`、`/api/experts` | ACP runner、团队、专家库 | `src/octop/api/routers/acp.py`、`src/octop/api/app.py:265-267`、`:302-304` |
| `proactive_care.py` / `memory*.py`（6 组） | — | `/api/memory/*`、`/api/proactive-care/*` | 记忆管理与主动关怀 | `src/octop/api/app.py:311-317` |
| `uploads.py` / `chat/share.py` | — | `POST /api/uploads`、`/api/shares/*` | 附件写入 `{workspace}/inbound/`；分享链接免 JWT | `src/octop/api/routers/uploads.py`、`src/octop/api/deps.py:50` |
| `tls.py` / `storage_backends.py` / `backup.py` / `cloud.py` / `bridge.py` / `cron.py` | — | 见各文件 | 证书/存储/备份/云/协作/定时 | `src/octop/api/app.py:275`、`:286`、`:295-300` |

## 3. 关键入向 Schema 字典

| Schema / 字段 | 类型 | 约束 | 锚点 |
|---|---|---|---|
| 登录请求 `username` / `password` | `str` | 密码策略 ≥8 位含字母数字（`README.md:300`）；锁定阈值 `login_max_attempts=5` | `src/octop/config.py:134-135`、`.env.example:22` |
| `SetupDatabase` 请求体 | dict | `database.driver/url/...` 经 `validate_persisted_config` 校验 | `src/octop/config.py:514-588` |
| 知识库 `kb_id` | `str` | 对外字符串唯一键，子表引用字符串键 | `src/octop/infra/db/services.py:57-66` |
| 技能市场 `query` / `ranking_type` | `str` | `limit` 钳制 `1..100`，`ranking_type` 走 `RANKING_ENDPOINTS` 白名单 | `src/octop/infra/skills/skillhub_market.py:155`、`:324-326` |
| 上传文件 | multipart | 上限 `max_upload_mb`（默认 100，钳制 1..1024） | `src/octop/config.py:17-19`、`:264-291` |

## 4. 错误分支与共变修改清单

`AUTH_*` / `SETUP_*` / `KNOWLEDGE_*` / `SKILL_*` / `PLUGIN_*` / `VOICE_*` / `DESKTOP_*` 全表见 [`../error-codes.md`](../error-codes.md)；配置键见 [`../configuration.md`](../configuration.md)。

1. 新增非 chat/agents/connectors/admin 组路由：在 `src/octop/api/app.py:168-244` 补 import、`:246-332` 注册 → [`../api-reference.md`](../api-reference.md) 总表加行 → 本页分组表 → `uv run pytest tests/unit/api -q`。
2. 改免 JWT 路径：同步 `src/octop/api/deps.py:41-81` 白名单与 [`../../architecture/api-service.md`](../../architecture/api-service.md) 洋葱链；`/api/shares/`、`/api/downloads/link/` 靠不可猜 token 作凭据，别误加登录依赖。
3. 改 `assets/` / `monaco/` 静态路径：同步 `src/octop/api/app.py:36-78` 的缓存与 404 规则，避免浏览器把 HTML 当模块脚本。
4. 改 i18n 键：在 `src/octop/i18n/en.json` / `zh.json` 与 `dashboard/src/locales/` 双向补齐，跑 `uv run pytest tests/unit/i18n -q`。
