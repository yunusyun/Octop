---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop/infra/errors.py, src/octop/api/app.py, src/octop/api/middleware/setup_lockdown.py, src/octop/launch.py, src/octop/infra/server.py, src/octop/config.py]
symbols: [ErrorCode, OctopError, to_envelope, localized, _DEFAULT_STATUS, _octop, _unhandled]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md, operations/pitfalls-and-adr.md]
---

# 错误码、异常传播与降级标识字典

全量归档本仓 179 个 `ErrorCode` 枚举成员、默认 HTTP 状态映射、异常到协议状态的转换规则、下游错误翻译与可核实的降级/回退字面量。所有编号与行号取自 `src/octop/infra/errors.py` 原文，未找到统一 `degraded` 任务标识体系时如实写明，不虚构编号。公共协议见 [入向接口契约全集](api-reference.md)，故障定位见 [排障 Runbook](../operations/runbook-and-observability.md)。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外状态码 / 错误结构 | 是否阻断写盘或重试 |
|---|---|---|---|
| `src/octop/api/app.py:87` (`_octop`) | `OctopError` | `exc.status` + `exc.to_envelope(locale)` | 业务异常按各自状态码阻断 |
| `src/octop/api/app.py:102` (`_unhandled`) | 任意 `Exception` | `ErrorCode.INTERNAL_ERROR` (500) | 记录日志后返回，不重试 |
| `src/octop/api/app.py:91-98` | 5xx `OctopError` | 额外写 `logger.error` 原始英文消息 | 不吞异常 |
| `src/octop/api/middleware/setup_lockdown.py:42` | 首装未完成 | `503 {"setup_required": True}` | 阻断全部非白名单请求 |
| `src/octop/api/middleware/jwt_auth.py:44` | 非豁免路径未认证 | 401 | 阻断进入路由层 |
| `src/octop/infra/errors.py:381` (`OctopError`) | 领域异常 | `self.status = _DEFAULT_STATUS[self.code]` (`:389`) | 由处理器统一映射 |
| `src/octop/infra/errors.py:417` (`to_envelope`) | 任意错误码 | `{"error": {"code", "message", "details"}}` (`:419-425`) | 本地化 `message` |

默认状态分布：`400` × 66、`401` × 7、`403` × 18、`404` × 8、`409` × 49、`410` × 3、`413` × 3、`422` × 1、`429` × 5、`500` × 3、`502` × 12、`503` × 4，共 179 项 1:1 覆盖枚举。

## 2. 对外接口与领域层错误全表（179 项）

| 错误码（枚举值同名） | 默认 HTTP 状态 | 枚举定义（`路径:行号`） | 状态映射（`路径:行号`） |
|---|---|---|---|
| `AUTH_FAILED` | `401` | `src/octop/infra/errors.py:14` | `src/octop/infra/errors.py:196` |
| `MISSING_CREDENTIALS` | `401` | `src/octop/infra/errors.py:15` | `src/octop/infra/errors.py:197` |
| `TOKEN_EXPIRED` | `401` | `src/octop/infra/errors.py:16` | `src/octop/infra/errors.py:198` |
| `SETUP_REQUIRED` | `409` | `src/octop/infra/errors.py:17` | `src/octop/infra/errors.py:199` |
| `DATABASE_NOT_EMPTY` | `409` | `src/octop/infra/errors.py:18` | `src/octop/infra/errors.py:200` |
| `BACKUP_DRIVER_MISMATCH` | `400` | `src/octop/infra/errors.py:19` | `src/octop/infra/errors.py:201` |
| `BACKUP_SCHEMA_INCOMPATIBLE` | `400` | `src/octop/infra/errors.py:20` | `src/octop/infra/errors.py:202` |
| `BACKUP_IN_PROGRESS` | `409` | `src/octop/infra/errors.py:21` | `src/octop/infra/errors.py:203` |
| `BACKUP_CLIENT_MISSING` | `503` | `src/octop/infra/errors.py:22` | `src/octop/infra/errors.py:204` |
| `BACKUP_REMOTE_UNSUPPORTED` | `400` | `src/octop/infra/errors.py:23` | `src/octop/infra/errors.py:205` |
| `BACKUP_REMOTE_FAILED` | `502` | `src/octop/infra/errors.py:24` | `src/octop/infra/errors.py:206` |
| `FORBIDDEN` | `403` | `src/octop/infra/errors.py:25` | `src/octop/infra/errors.py:207` |
| `UPDATE_TARGET_NOT_NEWER` | `400` | `src/octop/infra/errors.py:26` | `src/octop/infra/errors.py:208` |
| `NOT_FOUND` | `404` | `src/octop/infra/errors.py:27` | `src/octop/infra/errors.py:209` |
| `USER_DISABLED` | `403` | `src/octop/infra/errors.py:28` | `src/octop/infra/errors.py:210` |
| `LOGIN_LOCKED` | `429` | `src/octop/infra/errors.py:29` | `src/octop/infra/errors.py:211` |
| `USERNAME_TAKEN` | `409` | `src/octop/infra/errors.py:30` | `src/octop/infra/errors.py:212` |
| `EMAIL_TAKEN` | `409` | `src/octop/infra/errors.py:31` | `src/octop/infra/errors.py:213` |
| `EMAIL_INVALID` | `400` | `src/octop/infra/errors.py:32` | `src/octop/infra/errors.py:214` |
| `PASSWORD_SAME_AS_OLD` | `400` | `src/octop/infra/errors.py:33` | `src/octop/infra/errors.py:215` |
| `PASSWORD_NOT_SET` | `400` | `src/octop/infra/errors.py:34` | `src/octop/infra/errors.py:216` |
| `PASSWORD_TOO_WEAK` | `400` | `src/octop/infra/errors.py:35` | `src/octop/infra/errors.py:217` |
| `SETUP_PASSWORD_WRONG` | `401` | `src/octop/infra/errors.py:36` | `src/octop/infra/errors.py:218` |
| `SETUP_RATE_LIMITED` | `429` | `src/octop/infra/errors.py:37` | `src/octop/infra/errors.py:219` |
| `SETUP_TOKEN_INVALID` | `401` | `src/octop/infra/errors.py:38` | `src/octop/infra/errors.py:220` |
| `AGENT_NOT_FOUND` | `404` | `src/octop/infra/errors.py:39` | `src/octop/infra/errors.py:221` |
| `EXPERT_TEMPLATE_NOT_FOUND` | `404` | `src/octop/infra/errors.py:40` | `src/octop/infra/errors.py:222` |
| `DEFAULT_EXPERT_FAILED` | `500` | `src/octop/infra/errors.py:41` | `src/octop/infra/errors.py:223` |
| `AGENT_NOT_RUNNING` | `409` | `src/octop/infra/errors.py:42` | `src/octop/infra/errors.py:224` |
| `CHECKPOINT_DELETE_FAILED` | `409` | `src/octop/infra/errors.py:43` | `src/octop/infra/errors.py:225` |
| `THREAD_TURN_ACTIVE` | `409` | `src/octop/infra/errors.py:44` | `src/octop/infra/errors.py:226` |
| `THREAD_CONTRIBUTE_REQUIRES_SHARE` | `400` | `src/octop/infra/errors.py:45` | `src/octop/infra/errors.py:227` |
| `AGENT_FAILED` | `500` | `src/octop/infra/errors.py:46` | `src/octop/infra/errors.py:228` |
| `AGENT_BUSY` | `409` | `src/octop/infra/errors.py:47` | `src/octop/infra/errors.py:229` |
| `GIT_NO_CHANGES` | `400` | `src/octop/infra/errors.py:48` | `src/octop/infra/errors.py:230` |
| `GIT_COMMIT_MESSAGE_INVALID` | `400` | `src/octop/infra/errors.py:49` | `src/octop/infra/errors.py:231` |
| `GIT_PUSH_DETACHED` | `400` | `src/octop/infra/errors.py:50` | `src/octop/infra/errors.py:232` |
| `AGENT_NAME_TAKEN` | `409` | `src/octop/infra/errors.py:51` | `src/octop/infra/errors.py:233` |
| `AGENT_ID_INVALID` | `400` | `src/octop/infra/errors.py:52` | `src/octop/infra/errors.py:234` |
| `AGENT_ID_TAKEN` | `409` | `src/octop/infra/errors.py:53` | `src/octop/infra/errors.py:235` |
| `PROVIDER_NAME_TAKEN` | `409` | `src/octop/infra/errors.py:54` | `src/octop/infra/errors.py:236` |
| `PROVIDER_NOT_VISIBLE` | `400` | `src/octop/infra/errors.py:55` | `src/octop/infra/errors.py:237` |
| `PROVIDER_REFERENCED` | `409` | `src/octop/infra/errors.py:56` | `src/octop/infra/errors.py:238` |
| `PROVIDER_LOCAL_PROTECTED` | `409` | `src/octop/infra/errors.py:57` | `src/octop/infra/errors.py:239` |
| `CODEX_OAUTH_START_FAILED` | `502` | `src/octop/infra/errors.py:58` | `src/octop/infra/errors.py:240` |
| `MEMORY_SERVICE_CONFLICT` | `409` | `src/octop/infra/errors.py:59` | `src/octop/infra/errors.py:241` |
| `STORAGE_BACKEND_NAME_TAKEN` | `409` | `src/octop/infra/errors.py:60` | `src/octop/infra/errors.py:242` |
| `RESOURCE_NOT_ALLOWED` | `403` | `src/octop/infra/errors.py:61` | `src/octop/infra/errors.py:243` |
| `STORAGE_BACKEND_REFERENCED` | `409` | `src/octop/infra/errors.py:62` | `src/octop/infra/errors.py:244` |
| `STORAGE_BACKEND_BACKUP_REMOTE` | `409` | `src/octop/infra/errors.py:63` | `src/octop/infra/errors.py:245` |
| `STORAGE_BACKEND_DEPS_FAILED` | `503` | `src/octop/infra/errors.py:64` | `src/octop/infra/errors.py:246` |
| `STORAGE_BROWSE_FAILED` | `400` | `src/octop/infra/errors.py:65` | `src/octop/infra/errors.py:247` |
| `CHANNEL_KIND_UNSUPPORTED` | `400` | `src/octop/infra/errors.py:66` | `src/octop/infra/errors.py:248` |
| `CHANNEL_INVALID_CREDENTIALS` | `400` | `src/octop/infra/errors.py:67` | `src/octop/infra/errors.py:249` |
| `CHANNEL_OPTIONS_UNSUPPORTED` | `400` | `src/octop/infra/errors.py:68` | `src/octop/infra/errors.py:250` |
| `CHANNEL_NAME_TAKEN` | `409` | `src/octop/infra/errors.py:69` | `src/octop/infra/errors.py:251` |
| `CONNECTOR_NOT_FOUND` | `404` | `src/octop/infra/errors.py:70` | `src/octop/infra/errors.py:252` |
| `CONNECTOR_NAME_TAKEN` | `409` | `src/octop/infra/errors.py:71` | `src/octop/infra/errors.py:253` |
| `CONNECTOR_INVALID_CREDENTIALS` | `400` | `src/octop/infra/errors.py:72` | `src/octop/infra/errors.py:254` |
| `CONNECTOR_OAUTH_HTTPS_REQUIRED` | `400` | `src/octop/infra/errors.py:73` | `src/octop/infra/errors.py:255` |
| `CONNECTOR_MCP_URL_INVALID` | `400` | `src/octop/infra/errors.py:74` | `src/octop/infra/errors.py:256` |
| `CONNECTOR_MCP_HTTPS_REQUIRED` | `400` | `src/octop/infra/errors.py:75` | `src/octop/infra/errors.py:257` |
| `CONNECTOR_KIND_UNSUPPORTED` | `400` | `src/octop/infra/errors.py:76` | `src/octop/infra/errors.py:258` |
| `CONNECTOR_NOT_BOUND` | `400` | `src/octop/infra/errors.py:77` | `src/octop/infra/errors.py:259` |
| `CONNECTOR_ALREADY_BOUND` | `409` | `src/octop/infra/errors.py:78` | `src/octop/infra/errors.py:260` |
| `CONNECTOR_MCP_LOAD_FAILED` | `502` | `src/octop/infra/errors.py:79` | `src/octop/infra/errors.py:261` |
| `CONNECTOR_AUTH_REQUIRED` | `409` | `src/octop/infra/errors.py:80` | `src/octop/infra/errors.py:262` |
| `BRIDGE_NOT_FOUND` | `404` | `src/octop/infra/errors.py:81` | `src/octop/infra/errors.py:263` |
| `BRIDGE_AUTH_FAILED` | `400` | `src/octop/infra/errors.py:82` | `src/octop/infra/errors.py:266` |
| `BRIDGE_PEER_UNREACHABLE` | `502` | `src/octop/infra/errors.py:83` | `src/octop/infra/errors.py:267` |
| `BRIDGE_NOT_CONNECTED` | `503` | `src/octop/infra/errors.py:84` | `src/octop/infra/errors.py:268` |
| `BRIDGE_TUNNEL_FAILED` | `502` | `src/octop/infra/errors.py:85` | `src/octop/infra/errors.py:269` |
| `BRIDGE_REMOTE_UNSUPPORTED` | `403` | `src/octop/infra/errors.py:86` | `src/octop/infra/errors.py:270` |
| `BRIDGE_DISPLAY_NAME_TAKEN` | `409` | `src/octop/infra/errors.py:87` | `src/octop/infra/errors.py:271` |
| `BRIDGE_PEER_ALREADY_LINKED` | `409` | `src/octop/infra/errors.py:88` | `src/octop/infra/errors.py:272` |
| `BRIDGE_CONNECTION_LIMIT` | `400` | `src/octop/infra/errors.py:89` | `src/octop/infra/errors.py:273` |
| `BRIDGE_SELF_CONNECT` | `400` | `src/octop/infra/errors.py:90` | `src/octop/infra/errors.py:274` |
| `BRIDGE_INBOUND_PASSIVE` | `400` | `src/octop/infra/errors.py:91` | `src/octop/infra/errors.py:275` |
| `BRIDGE_PEER_FORBIDDEN` | `403` | `src/octop/infra/errors.py:92` | `src/octop/infra/errors.py:276` |
| `BRIDGE_PEER_CONNECTION_OWNED` | `409` | `src/octop/infra/errors.py:93` | `src/octop/infra/errors.py:277` |
| `CRON_TRIGGER_INVALID` | `400` | `src/octop/infra/errors.py:94` | `src/octop/infra/errors.py:278` |
| `CRON_ALREADY_RUNNING` | `409` | `src/octop/infra/errors.py:95` | `src/octop/infra/errors.py:279` |
| `SLASH_UNKNOWN` | `400` | `src/octop/infra/errors.py:96` | `src/octop/infra/errors.py:280` |
| `SLASH_BAD_ARGS` | `400` | `src/octop/infra/errors.py:97` | `src/octop/infra/errors.py:281` |
| `ATTACHMENT_UNSUPPORTED_TYPE` | `400` | `src/octop/infra/errors.py:98` | `src/octop/infra/errors.py:282` |
| `ATTACHMENT_TOO_LARGE` | `413` | `src/octop/infra/errors.py:99` | `src/octop/infra/errors.py:283` |
| `VOICE_BROWSER_ONLY` | `422` | `src/octop/infra/errors.py:100` | `src/octop/infra/errors.py:284` |
| `VOICE_KIND_UNSUPPORTED` | `400` | `src/octop/infra/errors.py:101` | `src/octop/infra/errors.py:285` |
| `VOICE_CAPABILITY_MISMATCH` | `400` | `src/octop/infra/errors.py:102` | `src/octop/infra/errors.py:286` |
| `VOICE_PROVIDER_DISABLED` | `400` | `src/octop/infra/errors.py:103` | `src/octop/infra/errors.py:287` |
| `VOICE_REALTIME_UNAVAILABLE` | `400` | `src/octop/infra/errors.py:104` | `src/octop/infra/errors.py:288` |
| `INTERNAL_ERROR` | `500` | `src/octop/infra/errors.py:105` | `src/octop/infra/errors.py:289` |
| `TLS_NOT_ELIGIBLE` | `403` | `src/octop/infra/errors.py:106` | `src/octop/infra/errors.py:290` |
| `TLS_ISSUE_IN_PROGRESS` | `409` | `src/octop/infra/errors.py:107` | `src/octop/infra/errors.py:291` |
| `TLS_DOMAIN_MISMATCH` | `400` | `src/octop/infra/errors.py:108` | `src/octop/infra/errors.py:292` |
| `WORKSPACE_OP_UNSUPPORTED` | `400` | `src/octop/infra/errors.py:109` | `src/octop/infra/errors.py:293` |
| `SKILL_IMPORT_UNSUPPORTED_URL` | `400` | `src/octop/infra/errors.py:110` | `src/octop/infra/errors.py:294` |
| `SKILL_IMPORT_FAILED` | `502` | `src/octop/infra/errors.py:111` | `src/octop/infra/errors.py:295` |
| `SKILL_ALREADY_EXISTS` | `409` | `src/octop/infra/errors.py:112` | `src/octop/infra/errors.py:296` |
| `SKILL_PACKAGE_NOT_FOUND` | `404` | `src/octop/infra/errors.py:113` | `src/octop/infra/errors.py:297` |
| `SKILL_PACKAGE_NAME_TAKEN` | `409` | `src/octop/infra/errors.py:114` | `src/octop/infra/errors.py:298` |
| `SKILL_PACKAGE_BACKEND_UNSUPPORTED` | `400` | `src/octop/infra/errors.py:115` | `src/octop/infra/errors.py:299` |
| `SKILL_PACKAGE_COPY_DENIED` | `403` | `src/octop/infra/errors.py:116` | `src/octop/infra/errors.py:300` |
| `SKILL_PACKAGE_DOWNLOAD_DENIED` | `403` | `src/octop/infra/errors.py:117` | `src/octop/infra/errors.py:301` |
| `SKILL_PACKAGE_LOCKED` | `403` | `src/octop/infra/errors.py:118` | `src/octop/infra/errors.py:302` |
| `ACP_BACKEND_UNSUPPORTED` | `400` | `src/octop/infra/errors.py:119` | `src/octop/infra/errors.py:303` |
| `PUBLISHED_EXPERT_SLUG_TAKEN` | `409` | `src/octop/infra/errors.py:120` | `src/octop/infra/errors.py:304` |
| `PUBLISHED_EXPERT_ALREADY_EXISTS` | `409` | `src/octop/infra/errors.py:121` | `src/octop/infra/errors.py:305` |
| `OIDC_BAD_REQUEST` | `400` | `src/octop/infra/errors.py:122` | `src/octop/infra/errors.py:306` |
| `SSO_IDENTITY_TAKEN` | `409` | `src/octop/infra/errors.py:123` | `src/octop/infra/errors.py:307` |
| `SSO_UNBIND_REQUIRES_PASSWORD` | `400` | `src/octop/infra/errors.py:124` | `src/octop/infra/errors.py:308` |
| `LDAP_BAD_REQUEST` | `400` | `src/octop/infra/errors.py:125` | `src/octop/infra/errors.py:309` |
| `LDAP_UNAVAILABLE` | `502` | `src/octop/infra/errors.py:126` | `src/octop/infra/errors.py:310` |
| `LDAP_USER_NOT_PROVISIONED` | `403` | `src/octop/infra/errors.py:127` | `src/octop/infra/errors.py:311` |
| `LDAP_GROUP_NOT_ALLOWED` | `403` | `src/octop/infra/errors.py:128` | `src/octop/infra/errors.py:312` |
| `LDAP_NOT_CONFIGURED` | `400` | `src/octop/infra/errors.py:129` | `src/octop/infra/errors.py:313` |
| `EXPERT_MARKET_FAILED` | `502` | `src/octop/infra/errors.py:130` | `src/octop/infra/errors.py:314` |
| `NETWORK_ERROR` | `502` | `src/octop/infra/errors.py:131` | `src/octop/infra/errors.py:315` |
| `SKILLHUB_SSL_FAILED` | `502` | `src/octop/infra/errors.py:132` | `src/octop/infra/errors.py:316` |
| `DESKTOP_SESSION_LIMIT` | `429` | `src/octop/infra/errors.py:133` | `src/octop/infra/errors.py:317` |
| `DESKTOP_CAPTURE_FAILED` | `503` | `src/octop/infra/errors.py:134` | `src/octop/infra/errors.py:318` |
| `BROWSER_NOT_ENABLED` | `409` | `src/octop/infra/errors.py:135` | `src/octop/infra/errors.py:319` |
| `PLUGIN_INVALID_ARCHIVE` | `400` | `src/octop/infra/errors.py:136` | `src/octop/infra/errors.py:320` |
| `PLUGIN_INSTALL_FAILED` | `502` | `src/octop/infra/errors.py:137` | `src/octop/infra/errors.py:321` |
| `PLUGIN_MARKET_FAILED` | `502` | `src/octop/infra/errors.py:138` | `src/octop/infra/errors.py:322` |
| `PLUGIN_ALREADY_EXISTS` | `409` | `src/octop/infra/errors.py:139` | `src/octop/infra/errors.py:323` |
| `KNOWLEDGE_FEATURE_DISABLED` | `403` | `src/octop/infra/errors.py:140` | `src/octop/infra/errors.py:324` |
| `KNOWLEDGE_PREREQUISITES_FAILED` | `409` | `src/octop/infra/errors.py:141` | `src/octop/infra/errors.py:325` |
| `KNOWLEDGE_PREREQUISITES_RESTART_REQUIRED` | `409` | `src/octop/infra/errors.py:142` | `src/octop/infra/errors.py:326` |
| `KNOWLEDGE_NOT_FOUND` | `404` | `src/octop/infra/errors.py:143` | `src/octop/infra/errors.py:327` |
| `KNOWLEDGE_FORBIDDEN` | `403` | `src/octop/infra/errors.py:144` | `src/octop/infra/errors.py:328` |
| `KNOWLEDGE_DOC_LIMIT` | `409` | `src/octop/infra/errors.py:145` | `src/octop/infra/errors.py:329` |
| `KNOWLEDGE_DOC_TOO_LARGE` | `413` | `src/octop/infra/errors.py:146` | `src/octop/infra/errors.py:330` |
| `KNOWLEDGE_BASE_LIMIT` | `409` | `src/octop/infra/errors.py:147` | `src/octop/infra/errors.py:331` |
| `KNOWLEDGE_UNSUPPORTED_TYPE` | `400` | `src/octop/infra/errors.py:148` | `src/octop/infra/errors.py:332` |
| `KNOWLEDGE_NAME_TAKEN` | `409` | `src/octop/infra/errors.py:149` | `src/octop/infra/errors.py:333` |
| `KNOWLEDGE_NAME_INVALID` | `400` | `src/octop/infra/errors.py:150` | `src/octop/infra/errors.py:334` |
| `KNOWLEDGE_MOVE_INVALID` | `400` | `src/octop/infra/errors.py:151` | `src/octop/infra/errors.py:335` |
| `KNOWLEDGE_MOVE_BUSY` | `409` | `src/octop/infra/errors.py:152` | `src/octop/infra/errors.py:336` |
| `KNOWLEDGE_MOVE_NAME_TAKEN` | `409` | `src/octop/infra/errors.py:153` | `src/octop/infra/errors.py:337` |
| `KNOWLEDGE_RERANK_NOT_READY` | `400` | `src/octop/infra/errors.py:154` | `src/octop/infra/errors.py:338` |
| `KNOWLEDGE_GRAPH_NOT_READY` | `409` | `src/octop/infra/errors.py:155` | `src/octop/infra/errors.py:339` |
| `AVATAR_INVALID` | `400` | `src/octop/infra/errors.py:156` | `src/octop/infra/errors.py:340` |
| `AVATAR_TOO_LARGE` | `413` | `src/octop/infra/errors.py:157` | `src/octop/infra/errors.py:341` |
| `INVITE_INVALID` | `400` | `src/octop/infra/errors.py:158` | `src/octop/infra/errors.py:342` |
| `INVITE_ROLE_MISSING` | `409` | `src/octop/infra/errors.py:159` | `src/octop/infra/errors.py:343` |
| `USER_ROLE_IN_USE` | `409` | `src/octop/infra/errors.py:160` | `src/octop/infra/errors.py:344` |
| `USER_ROLE_ID_INVALID` | `400` | `src/octop/infra/errors.py:161` | `src/octop/infra/errors.py:345` |
| `USER_ROLE_ID_TAKEN` | `409` | `src/octop/infra/errors.py:162` | `src/octop/infra/errors.py:346` |
| `USER_GROUP_ID_INVALID` | `400` | `src/octop/infra/errors.py:163` | `src/octop/infra/errors.py:347` |
| `USER_GROUP_ID_TAKEN` | `409` | `src/octop/infra/errors.py:164` | `src/octop/infra/errors.py:348` |
| `INVITE_USED` | `409` | `src/octop/infra/errors.py:165` | `src/octop/infra/errors.py:349` |
| `INVITE_EXPIRED` | `410` | `src/octop/infra/errors.py:166` | `src/octop/infra/errors.py:350` |
| `INVITE_REVOKED` | `410` | `src/octop/infra/errors.py:167` | `src/octop/infra/errors.py:351` |
| `INVITE_DISABLED` | `410` | `src/octop/infra/errors.py:168` | `src/octop/infra/errors.py:352` |
| `INVITE_EXHAUSTED` | `409` | `src/octop/infra/errors.py:169` | `src/octop/infra/errors.py:353` |
| `INVITE_RATE_LIMITED` | `429` | `src/octop/infra/errors.py:170` | `src/octop/infra/errors.py:354` |
| `WORKSPACE_ROOT_RESTRICTED` | `400` | `src/octop/infra/errors.py:171` | `src/octop/infra/errors.py:355` |
| `WORKSPACE_ROOT_CONTAINER_UNSUPPORTED` | `400` | `src/octop/infra/errors.py:172` | `src/octop/infra/errors.py:356` |
| `TOKEN_QUOTA_EXCEEDED` | `403` | `src/octop/infra/errors.py:173` | `src/octop/infra/errors.py:357` |
| `AGENT_QUOTA_EXCEEDED` | `403` | `src/octop/infra/errors.py:174` | `src/octop/infra/errors.py:358` |
| `BACKEND_TYPE_NOT_ALLOWED` | `403` | `src/octop/infra/errors.py:175` | `src/octop/infra/errors.py:359` |
| `CAPTCHA_REQUIRED` | `400` | `src/octop/infra/errors.py:176` | `src/octop/infra/errors.py:360` |
| `CAPTCHA_FAILED` | `400` | `src/octop/infra/errors.py:177` | `src/octop/infra/errors.py:361` |
| `MFA_INVALID` | `401` | `src/octop/infra/errors.py:178` | `src/octop/infra/errors.py:362` |
| `MFA_LOCKED` | `429` | `src/octop/infra/errors.py:179` | `src/octop/infra/errors.py:363` |
| `MFA_REAUTH_REQUIRED` | `401` | `src/octop/infra/errors.py:180` | `src/octop/infra/errors.py:364` |
| `MFA_LAST_FACTOR` | `400` | `src/octop/infra/errors.py:181` | `src/octop/infra/errors.py:365` |
| `WEBAUTHN_CONFIG_INVALID` | `400` | `src/octop/infra/errors.py:182` | `src/octop/infra/errors.py:366` |
| `WEBAUTHN_INVALID_DOMAIN` | `400` | `src/octop/infra/errors.py:183` | `src/octop/infra/errors.py:367` |
| `WEBAUTHN_LOGIN_DISABLED` | `403` | `src/octop/infra/errors.py:184` | `src/octop/infra/errors.py:368` |
| `CONFIG_FILE_CORRUPT` | `400` | `src/octop/infra/errors.py:185` | `src/octop/infra/errors.py:369` |
| `APP_CONFIG_INVALID` | `400` | `src/octop/infra/errors.py:186` | `src/octop/infra/errors.py:370` |
| `TEAM_NOT_FOUND` | `404` | `src/octop/infra/errors.py:187` | `src/octop/infra/errors.py:371` |
| `TEAM_MEMBERS_TOO_FEW` | `400` | `src/octop/infra/errors.py:188` | `src/octop/infra/errors.py:372` |
| `TEAM_MEMBER_INVALID` | `400` | `src/octop/infra/errors.py:189` | `src/octop/infra/errors.py:373` |
| `TEAM_MEMBER_BUSY` | `409` | `src/octop/infra/errors.py:190` | `src/octop/infra/errors.py:374` |
| `TEAM_NOT_SHAREABLE` | `400` | `src/octop/infra/errors.py:191` | `src/octop/infra/errors.py:375` |
| `LOCAL_DOWNLOAD_UNAVAILABLE` | `403` | `src/octop/infra/errors.py:192` | `src/octop/infra/errors.py:376` |

`ErrorCode` 是 `StrEnum`（`src/octop/infra/errors.py:13`），枚举值即对外 `error.code` 字面量；`OctopError.localized`（`:400`）按请求 locale 取 `errors.*` 语言包键，仪表盘 `apiErrors.*` 键树必须与之同步（`AGENTS.md:298`）。

## 3. 下游错误码 → 本仓错误翻译矩阵（Downstream Error Translation）

| 下游系统 | 下游原始错误 / 条件 | 本仓拦截位置（`路径:行号`） | 翻译后的本仓错误码 / 兜底返回值 |
|---|---|---|---|
| OAuth 授权服务 | 令牌端点非 2xx | `src/octop/infra/connectors/oauth/mcp.py:233` | 抛 `ValueError("token exchange failed ...")`，不落凭据 |
| 连接器 / MCP | URL 非法或非 HTTPS | `src/octop/infra/errors.py:74`、`:75` | `CONNECTOR_MCP_URL_INVALID`、`CONNECTOR_MCP_HTTPS_REQUIRED` |
| 腾讯 ASR / TTS | `Response.Error{Code,Message}` | `src/octop/infra/voice/adapters.py:197-201` | 判定失败，不走兜底供应商 |
| SkillHub / 市场 | SSL 握手失败 | `src/octop/infra/agents/experts/skillhub_market.py:533` | `SKILLHUB_SSL_FAILED`（HTTP 502，`src/octop/infra/errors.py:316`） |
| 远端备份 | Dropbox 适配器未实现 | `src/octop/infra/backup/remote/providers/dropbox.py:11` | `BACKUP_REMOTE_UNSUPPORTED`（`src/octop/infra/errors.py:23`） |
| 重排供应商 | 返回结构不符 / 超时 | `src/octop/infra/knowledge/rerank.py:126`、`:128` | `KNOWLEDGE_RERANK_NOT_READY`（`src/octop/infra/errors.py:154`） |
| ACME / Let's Encrypt | 域名不匹配或资格不足 | `src/octop/infra/errors.py:106`、`:108` | `TLS_NOT_ELIGIBLE`、`TLS_DOMAIN_MISMATCH` |
| 云协作对端 | 认证 / 隧道失败 | `src/octop/infra/errors.py:82`、`:85` | `BRIDGE_AUTH_FAILED`、`BRIDGE_TUNNEL_FAILED` |

## 4. 后台异步任务失败与优雅降级标识表

本仓**未发现**以 `degraded` 字段统一标记的后台任务降级状态枚举（无字面任务状态字典）；可核实的降级/回退字面量与触发点如下，禁止推测不存在的标识。

| 标识字符串字面量 / 机制 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `"degraded"`（bubblewrap 预置状态） | `src/octop/launch.py:38`、`:39` | `_ensure_linux_bubblewrap()` 返回 `status == "degraded"` | 仅告警，不阻断 `octop run` 进程 |
| `install_safe_grep_fallback` / `install_shell_output_decoding` | `src/octop/infra/server.py:415`、`:418` | 启动期安装安全回退 | grep 与 shell 输出解码降级，进程继续启动 |
| `"control-plane database deferred until setup wizard chooses a backend"` | `src/octop/infra/server.py:452` | greenfield 延迟绑定 | `services=None`，仅放行 setup/health |
| 退役配置告警 | `src/octop/config.py:593`、`:626` | 存在 `history_v2_enabled` 或 `OCTOP_HISTORY_V2_ENABLED` | 告警并忽略，兼容旧配置 |
| `NETWORK_ERROR` / `SKILLHUB_SSL_FAILED` | `src/octop/infra/errors.py:131`、`:132` | 下游网络或 SSL 异常 | 502 返回，不写残缺数据 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增错误码：在 `src/octop/infra/errors.py:13` 枚举末尾追加 → 在 `_DEFAULT_STATUS`（`:195`）补状态 → 在 `src/octop/i18n/en.json` 与 `zh.json` 的 `errors.*` 同步加键 → 仪表盘 `apiErrors.*` 镜像键 → 跑 `uv run pytest tests/unit/i18n -q`。
2. 修改状态码：只改 `_DEFAULT_STATUS` 对应行，禁止在路由内硬编码 HTTP 状态；`src/octop/api/app.py:86` 是唯一映射出口。
3. 新增下游错误翻译：先在本页 §3 登记拦截位置与翻译结果 → 再更新对应 `integrations/downstream/` 契约页 → 核对 [参数组装映射](../integrations/topology-and-mapping.md)。
4. 排查异常时按 [排障 Runbook](../operations/runbook-and-observability.md) 的信号入口定位，并按 [高危雷区](../operations/pitfalls-and-adr.md) 复核是否有存量死代码导致错误处理分支未生效。
5. 错误码表共 179 项、12 种默认状态码，任何增删都要重算本页 §1 的分布统计与 `.wiki-meta.json` 的覆盖记录。
