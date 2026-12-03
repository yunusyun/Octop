---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop/infra/errors.py, src/octop/api/app.py, src/octop/api/middleware/jwt_auth.py, src/octop/api/deps.py, src/octop/api/common/memory_client.py, src/octop/infra/skills/skillhub_market.py, src/octop/infra/connectors/gateway/protocol.py, src/octop/infra/market/http.py, src/octop/infra/cloud/tencent.py, src/octop/launch.py, src/octop/config.py]
symbols: [ErrorCode, OctopError, _DEFAULT_STATUS, to_envelope, _octop, _unhandled, _jwt_auth, require_database, call_memory_rpc, skill_market_failure_status, handle_mcp_request, PortalMarketError, CloudError]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md, operations/pitfalls-and-adr.md]
---

# 错误码、异常传播与降级标识字典

全量归档本仓稳定错误枚举、异常到 HTTP 状态的映射、下游错误翻译与后台降级字面量；所有编码取自源码，未虚构编号。入向接口清单见 [`contracts/api-reference.md`](api-reference.md)，故障定位顺序见 [`operations/runbook-and-observability.md`](../operations/runbook-and-observability.md)。

## 1. 异常捕获与协议状态映射规则

`OctopError` 是唯一跨 API 边界的领域异常：携带 `code`（`ErrorCode`）、`message`、`status`、`details`，`__post_init__` 在 `status==0` 时从 `_DEFAULT_STATUS` 补齐状态码（`src/octop/infra/errors.py:387-390`）。对外包络由 `to_envelope` 固定为 `{"error": {"code", "message", "details"}}`（`src/octop/infra/errors.py:417-425`）。

| 边界位置 | 捕获的内部异常 | 映射后的对外状态 / 错误结构 | 是否阻断写盘 |
|---|---|---|---|
| `src/octop/api/app.py:87-100`（`_octop`） | `OctopError` | `exc.status` + `exc.to_envelope(locale)`；`status>=500` 额外 `logger.error` 保留英文原文 | 取决于抛出点，鉴权类一律阻断 |
| `src/octop/api/app.py:102-107`（`_unhandled`） | 任意 `Exception` | `ErrorCode.INTERNAL_ERROR` 本地化后返回 500 | 阻断本次请求 |
| `src/octop/api/middleware/jwt_auth.py:51-64` | `OctopError`（鉴权） | 中间件直接 `JSONResponse`，绕过 FastAPI 异常处理器，按 `exc.status` 返回 | 阻断，未进入路由 |
| `src/octop/api/deps.py:102-109`（`require_database`） | 控制面板库未绑定 | `SETUP_REQUIRED`，`status=503` | 阻断 |
| `src/octop/api/deps.py:124-134`（`_decode`） | `TokenExpired` / `InvalidToken` | `TOKEN_EXPIRED` / `AUTH_FAILED` | 阻断 |

异常文案本地化：`OctopError.localized_message` 用 `i18n_error_message` 按 `errors.<CODE>` 查表，缺失时回退英文 `message`（`src/octop/infra/errors.py:392-397`）。

## 2. 全量错误码表（179 个成员，按域分组）

枚举定义于 `src/octop/infra/errors.py:14-192`，默认状态映射于 `src/octop/infra/errors.py:195-377`，两处一一对应、无遗漏。下表逐域列全成员字面量（状态见括号内数字，行号指枚举声明行）。

| 域 | 成员数 | 全量错误码（状态） | 枚举行区间 |
|---|---|---|---|
| 认证 | 3 | `AUTH_FAILED`(401)、`MISSING_CREDENTIALS`(401)、`TOKEN_EXPIRED`(401) | `src/octop/infra/errors.py:14-16` |
| 安装向导 | 5 | `SETUP_REQUIRED`(409)、`SETUP_PASSWORD_WRONG`(401)、`SETUP_RATE_LIMITED`(429)、`SETUP_TOKEN_INVALID`(401)、`DATABASE_NOT_EMPTY`(409) | `src/octop/infra/errors.py:17-18` |
| 备份 | 6 | `BACKUP_DRIVER_MISMATCH`(400)、`BACKUP_SCHEMA_INCOMPATIBLE`(400)、`BACKUP_IN_PROGRESS`(409)、`BACKUP_CLIENT_MISSING`(503)、`BACKUP_REMOTE_UNSUPPORTED`(400)、`BACKUP_REMOTE_FAILED`(502) | `src/octop/infra/errors.py:19-24` |
| 通用权限与更新 | 4 | `FORBIDDEN`(403)、`UPDATE_TARGET_NOT_NEWER`(400)、`NOT_FOUND`(404)、`RESOURCE_NOT_ALLOWED`(403) | `src/octop/infra/errors.py:25-61` |
| 用户与登录 | 14 | `USER_DISABLED`(403)、`LOGIN_LOCKED`(429)、`USERNAME_TAKEN`(409)、`EMAIL_TAKEN`(409)、`EMAIL_INVALID`(400)、`PASSWORD_SAME_AS_OLD`(400)、`PASSWORD_NOT_SET`(400)、`PASSWORD_TOO_WEAK`(400)、`USER_ROLE_IN_USE`(409)、`USER_ROLE_ID_INVALID`(400)、`USER_ROLE_ID_TAKEN`(409)、`USER_GROUP_ID_INVALID`(400)、`USER_GROUP_ID_TAKEN`(409)、`CAPTCHA_REQUIRED` / `CAPTCHA_FAILED` 见下方 MFA 域 | `src/octop/infra/errors.py:28-164` |
| 专家与线程 | 5 | `AGENT_NOT_FOUND`(404)、`EXPERT_TEMPLATE_NOT_FOUND`(404)、`DEFAULT_EXPERT_FAILED`(500)、`CHECKPOINT_DELETE_FAILED`(409)、`THREAD_TURN_ACTIVE`(409)、`THREAD_CONTRIBUTE_REQUIRES_SHARE`(400) | `src/octop/infra/errors.py:39-45` |
| Agent 运行 | 7 | `AGENT_NOT_RUNNING`(409)、`AGENT_FAILED`(500)、`AGENT_BUSY`(409)、`AGENT_NAME_TAKEN`(409)、`AGENT_ID_INVALID`(400)、`AGENT_ID_TAKEN`(409)、`AGENT_QUOTA_EXCEEDED`(403) | `src/octop/infra/errors.py:42-174` |
| Git 工作区 | 3 | `GIT_NO_CHANGES`(400)、`GIT_COMMIT_MESSAGE_INVALID`(400)、`GIT_PUSH_DETACHED`(400) | `src/octop/infra/errors.py:48-50` |
| Provider | 5 | `PROVIDER_NAME_TAKEN`(409)、`PROVIDER_NOT_VISIBLE`(400)、`PROVIDER_REFERENCED`(409)、`PROVIDER_LOCAL_PROTECTED`(409)、`CODEX_OAUTH_START_FAILED`(502) | `src/octop/infra/errors.py:54-58` |
| 存储后端 | 6 | `MEMORY_SERVICE_CONFLICT`(409)、`STORAGE_BACKEND_NAME_TAKEN`(409)、`STORAGE_BACKEND_REFERENCED`(409)、`STORAGE_BACKEND_BACKUP_REMOTE`(409)、`STORAGE_BACKEND_DEPS_FAILED`(503)、`STORAGE_BROWSE_FAILED`(400) | `src/octop/infra/errors.py:59-65` |
| 频道 | 4 | `CHANNEL_KIND_UNSUPPORTED`(400)、`CHANNEL_INVALID_CREDENTIALS`(400)、`CHANNEL_OPTIONS_UNSUPPORTED`(400)、`CHANNEL_NAME_TAKEN`(409) | `src/octop/infra/errors.py:66-69` |
| 连接器 | 11 | `CONNECTOR_NOT_FOUND`(404)、`CONNECTOR_NAME_TAKEN`(409)、`CONNECTOR_INVALID_CREDENTIALS`(400)、`CONNECTOR_OAUTH_HTTPS_REQUIRED`(400)、`CONNECTOR_MCP_URL_INVALID`(400)、`CONNECTOR_MCP_HTTPS_REQUIRED`(400)、`CONNECTOR_KIND_UNSUPPORTED`(400)、`CONNECTOR_NOT_BOUND`(400)、`CONNECTOR_ALREADY_BOUND`(409)、`CONNECTOR_MCP_LOAD_FAILED`(502)、`CONNECTOR_AUTH_REQUIRED`(409) | `src/octop/infra/errors.py:70-80` |
| Bridge 云协作 | 13 | `BRIDGE_NOT_FOUND`(404)、`BRIDGE_AUTH_FAILED`(400)、`BRIDGE_PEER_UNREACHABLE`(502)、`BRIDGE_NOT_CONNECTED`(503)、`BRIDGE_TUNNEL_FAILED`(502)、`BRIDGE_REMOTE_UNSUPPORTED`(403)、`BRIDGE_DISPLAY_NAME_TAKEN`(409)、`BRIDGE_PEER_ALREADY_LINKED`(409)、`BRIDGE_CONNECTION_LIMIT`(400)、`BRIDGE_SELF_CONNECT`(400)、`BRIDGE_INBOUND_PASSIVE`(400)、`BRIDGE_PEER_FORBIDDEN`(403)、`BRIDGE_PEER_CONNECTION_OWNED`(409) | `src/octop/infra/errors.py:81-93` |
| Cron / 斜杠 / 附件 | 6 | `CRON_TRIGGER_INVALID`(400)、`CRON_ALREADY_RUNNING`(409)、`SLASH_UNKNOWN`(400)、`SLASH_BAD_ARGS`(400)、`ATTACHMENT_UNSUPPORTED_TYPE`(400)、`ATTACHMENT_TOO_LARGE`(413) | `src/octop/infra/errors.py:94-99` |
| 语音 / 内部 / TLS | 9 | `VOICE_BROWSER_ONLY`(422)、`VOICE_KIND_UNSUPPORTED`(400)、`VOICE_CAPABILITY_MISMATCH`(400)、`VOICE_PROVIDER_DISABLED`(400)、`VOICE_REALTIME_UNAVAILABLE`(400)、`INTERNAL_ERROR`(500)、`TLS_NOT_ELIGIBLE`(403)、`TLS_ISSUE_IN_PROGRESS`(409)、`TLS_DOMAIN_MISMATCH`(400) | `src/octop/infra/errors.py:100-108` |
| 技能与技能包 | 12 | `WORKSPACE_OP_UNSUPPORTED`(400)、`SKILL_IMPORT_UNSUPPORTED_URL`(400)、`SKILL_IMPORT_FAILED`(502)、`SKILL_ALREADY_EXISTS`(409)、`SKILL_PACKAGE_NOT_FOUND`(404)、`SKILL_PACKAGE_NAME_TAKEN`(409)、`SKILL_PACKAGE_BACKEND_UNSUPPORTED`(400)、`SKILL_PACKAGE_COPY_DENIED`(403)、`SKILL_PACKAGE_DOWNLOAD_DENIED`(403)、`SKILL_PACKAGE_LOCKED`(403)、`ACP_BACKEND_UNSUPPORTED`(400)、`SKILLHUB_SSL_FAILED`(502) | `src/octop/infra/errors.py:109-132` |
| 专家市场 / 网络 / 桌面 / 浏览器 / 插件 | 9 | `PUBLISHED_EXPERT_SLUG_TAKEN`(409)、`PUBLISHED_EXPERT_ALREADY_EXISTS`(409)、`OIDC_BAD_REQUEST`(400)、`SSO_IDENTITY_TAKEN`(409)、`SSO_UNBIND_REQUIRES_PASSWORD`(400)、`LDAP_BAD_REQUEST`(400)、`LDAP_UNAVAILABLE`(502)、`LDAP_USER_NOT_PROVISIONED`(403)、`LDAP_GROUP_NOT_ALLOWED`(403)、`LDAP_NOT_CONFIGURED`(400)、`EXPERT_MARKET_FAILED`(502)、`NETWORK_ERROR`(502)、`DESKTOP_SESSION_LIMIT`(429)、`DESKTOP_CAPTURE_FAILED`(503)、`BROWSER_NOT_ENABLED`(409)、`PLUGIN_INVALID_ARCHIVE`(400)、`PLUGIN_INSTALL_FAILED`(502)、`PLUGIN_MARKET_FAILED`(502)、`PLUGIN_ALREADY_EXISTS`(409) | `src/octop/infra/errors.py:120-139` |
| 知识库 | 16 | `KNOWLEDGE_FEATURE_DISABLED`(403)、`KNOWLEDGE_PREREQUISITES_FAILED`(409)、`KNOWLEDGE_PREREQUISITES_RESTART_REQUIRED`(409)、`KNOWLEDGE_NOT_FOUND`(404)、`KNOWLEDGE_FORBIDDEN`(403)、`KNOWLEDGE_DOC_LIMIT`(409)、`KNOWLEDGE_DOC_TOO_LARGE`(413)、`KNOWLEDGE_BASE_LIMIT`(409)、`KNOWLEDGE_UNSUPPORTED_TYPE`(400)、`KNOWLEDGE_NAME_TAKEN`(409)、`KNOWLEDGE_NAME_INVALID`(400)、`KNOWLEDGE_MOVE_INVALID`(400)、`KNOWLEDGE_MOVE_BUSY`(409)、`KNOWLEDGE_MOVE_NAME_TAKEN`(409)、`KNOWLEDGE_RERANK_NOT_READY`(400)、`KNOWLEDGE_GRAPH_NOT_READY`(409) | `src/octop/infra/errors.py:140-155` |
| 头像 / 邀请 / 配额 | 11 | `AVATAR_INVALID`(400)、`AVATAR_TOO_LARGE`(413)、`INVITE_INVALID`(400)、`INVITE_ROLE_MISSING`(409)、`INVITE_USED`(409)、`INVITE_EXPIRED`(410)、`INVITE_REVOKED`(410)、`INVITE_DISABLED`(410)、`INVITE_EXHAUSTED`(409)、`INVITE_RATE_LIMITED`(429)、`TOKEN_QUOTA_EXCEEDED`(403) | `src/octop/infra/errors.py:156-173` |
| 后端类型 / 验证码 / MFA / WebAuthn / 配置 | 12 | `BACKEND_TYPE_NOT_ALLOWED`(403)、`CAPTCHA_REQUIRED`(400)、`CAPTCHA_FAILED`(400)、`MFA_INVALID`(401)、`MFA_LOCKED`(429)、`MFA_REAUTH_REQUIRED`(401)、`MFA_LAST_FACTOR`(400)、`WEBAUTHN_CONFIG_INVALID`(400)、`WEBAUTHN_INVALID_DOMAIN`(400)、`WEBAUTHN_LOGIN_DISABLED`(403)、`CONFIG_FILE_CORRUPT`(400)、`APP_CONFIG_INVALID`(400) | `src/octop/infra/errors.py:175-186` |
| Team / 下载 / 工作区根目录 | 8 | `TEAM_NOT_FOUND`(404)、`TEAM_MEMBERS_TOO_FEW`(400)、`TEAM_MEMBER_INVALID`(400)、`TEAM_MEMBER_BUSY`(409)、`TEAM_NOT_SHAREABLE`(400)、`LOCAL_DOWNLOAD_UNAVAILABLE`(403)、`WORKSPACE_ROOT_RESTRICTED`(400)、`WORKSPACE_ROOT_CONTAINER_UNSUPPORTED`(400) | `src/octop/infra/errors.py:171-192` |

分组仅用于阅读，逐成员精确状态与行号以 `src/octop/infra/errors.py:14-192` 和 `src/octop/infra/errors.py:195-377` 为准；`SETUP_PASSWORD_WRONG` 等跨行区间成员已按主域归并。

## 3. 下游错误码 → 本仓错误翻译矩阵

| 下游系统 | 下游原始错误 | 本仓拦截位置 | 翻译后的本仓错误 |
|---|---|---|---|
| octop-memory（JSON-RPC Bridge） | `error.code == -32010`（`ERR_PATH_NOT_FOUND`） | `src/octop/api/common/memory_client.py:205-206` | `OctopError(ErrorCode.NOT_FOUND, message)` |
| octop-memory（JSON-RPC Bridge） | `-32602`（`ERR_INVALID_PARAMS`） | `src/octop/api/common/memory_client.py:207-208` | `INTERNAL_ERROR`，强制 `status=400` |
| octop-memory（JSON-RPC Bridge） | `-32601`（`ERR_METHOD_NOT_FOUND`） | `src/octop/api/common/memory_client.py:209-213` | `INTERNAL_ERROR`，附 `unknown memory dashboard method` 说明 |
| 内部 MCP 网关 | 未识别 `method` | `src/octop/infra/connectors/gateway/protocol.py:68` | JSON-RPC `error.code = -32601`，`Method not found` |
| 内部 MCP 网关 | `tools/call` 抛异常 | `src/octop/infra/connectors/gateway/protocol.py:58-63` | 不抛异常，返回 `{"isError": true, "content":[...]}` 帧 |
| SkillHub 市场 | `HTTPError 404` | `src/octop/infra/skills/skillhub_market.py:132-137` | `SkillHubSkillNotFound` → `skill_market_failure_status` 映射 404 |
| SkillHub 市场 | `URLError` / `TimeoutError` | `src/octop/infra/skills/skillhub_market.py:138-143` | `SkillHubMarketTimeout` → 504；其余 `SkillHubMarketError` → 502 |
| SkillHub 市场 | 其他 `HTTPError` / `OSError` | `src/octop/infra/skills/skillhub_market.py:137-145` | `SkillHubMarketError` → 502 |
| Octop Portal 市场 | `status==404` / `>=400` / 响应超限 | `src/octop/infra/market/http.py:100-114` | `PortalMarketError("not found", 404)` / `PortalMarketError(f"http {status}")` / `"response too large"` |
| Octop Portal 市场 | `HTTPError` / `URLError` / `TimeoutError` | `src/octop/infra/market/http.py:118-127` | `PortalMarketError`，`network=is_local_network_failure(exc)` 标记本地断网 |
| 腾讯云 OAuth 网关 | `HTTPError` | `src/octop/infra/cloud/tencent.py:97-99` | `CloudError(f"HTTP {code}: {detail}")` |
| 腾讯云 OAuth 网关 | 不可达 / 返回体含 `Error` | `src/octop/infra/cloud/tencent.py:100-110` | `CloudError("腾讯云 OAuth 网关不可达: …")` / 透传 `Error` JSON |

## 4. 后台失败与降级标识字面量

| 标识字符串字面量 | 产出位置 | 触发条件 | 系统兜底行为 |
|---|---|---|---|
| `"degraded"` | `src/octop/launch.py:38-39` | Linux bubblewrap 后台预置返回 `status == "degraded"` | 仅 `logger.warning`，不阻断 `octop run` 启动 |
| `"skill_client_unavailable"` 类兜底 | `src/octop/infra/skills/skillhub_market.py:65-71` | `SkillHubMarketError` 族异常 | `skill_market_failure_status` 统一转 404/504/502，不写残缺包 |
| `"unreachable: …"` / `"timeout"` | `src/octop/infra/market/http.py:122-127` | `URLError` / `TimeoutError` | `PortalMarketError.network` 标记，目录读取方按不可用降级 |
| `"腾讯云 OAuth 网关不可达: …"` | `src/octop/infra/cloud/tencent.py:100-101` | 出站 HTTP 异常 | `CloudError` 上抛，云工作台按未授权展示 |
| 退役配置告警 | `src/octop/config.py:591-593`、`:626-627` | 出现 `history_v2_enabled` / `OCTOP_HISTORY_V2_ENABLED` | `_warn_retired_history_config` 仅告警并忽略，不改变任何配置值 |
| `"Cannot migrate history v2 without its original control-plane database"` | `src/octop/infra/server.py:447-449` | 延迟绑定库且检测到 history v2 遗留 | 启动期直接抛 `ValueError`，禁止静默丢历史 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 `ErrorCode` 成员：必须同步在 `src/octop/infra/errors.py:13-192` 声明，并在 `src/octop/infra/errors.py:195-377` 的 `_DEFAULT_STATUS` 登记状态，否则 `OctopError.__post_init__` 抛 `KeyError`。
2. 补齐文案：在 `src/octop/i18n/en.json` 与 `src/octop/i18n/zh.json` 的 `errors.<CODE>` 加同名键，并在 `dashboard/src/locales/{en,zh}.json` 的 `apiErrors.*` 镜像，跑 `uv run pytest tests/unit/i18n -q`。
3. 新增下游错误翻译：在对应 `integrations/downstream/*.md`（见 [`integrations/index.md`](../integrations/index.md)）登记原始码与本仓映射，并更新本页第 3 节。
4. 状态映射变更会影响 [`contracts/api-reference.md`](api-reference.md) 的错误分支列与 [`operations/runbook-and-observability.md`](../operations/runbook-and-observability.md) 的决策树，需一并核对。
