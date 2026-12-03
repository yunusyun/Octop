---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop/api/app.py, src/octop/api/deps.py, src/octop/api/middleware/jwt_auth.py, src/octop/api/routers/health.py, src/octop/api/routers/chat/sse.py, src/octop/api/routers/chat/ws.py, src/octop/api/routers/chat/notify_ws.py, src/octop/cli/main.py, src/octop/cli/registry.py, src/octop/infra/gateway/slash/catalog.py, src/octop/api/routers/internal_mcp.py, src/octop/infra/errors.py]
symbols: [build_app, _mount_routers, _RouterMount, is_jwt_exempt_path, current_user, require_admin, format_sse, dashboard_chat_ws, cli, COMMANDS, CATALOG, SlashCommandSpec, handle_mcp_request]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口契约全集（HTTP / WS / SSE / MCP / CLI / Slash）

本仓对外暴露的全部入向接口按「协议 → 分组 → 精确路径」登记；因接口总数远超 20，本页保留公共协议约定与全量路由总表，逐接口参数字典按业务分组拆到 [`api/http-groups.md`](api/http-groups.md)、[`api/chat-and-agents.md`](api/chat-and-agents.md)、[`api/connectors-and-admin.md`](api/connectors-and-admin.md)。全仓共 684 个 HTTP 路由装饰器、77 个路由组挂载、26 个 CLI 一级命令、25 个斜杠命令。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点 |
|---|---|---|
| 统一前缀 | 绝大多数路由挂 `/api` 或 `/api/<资源>`；SPA 兜底为 `/{full_path:path}` | `src/octop/api/app.py:249-338`、`:364` |
| 认证凭据提取 | `Authorization: Bearer <token>` 或 query `access_token` | `src/octop/api/deps.py:112-121`、`:211-218` |
| JWT 守门 | 所有 `/api/*` 默认需 JWT；白名单由 `_JWT_EXEMPT_PREFIXES`（`:41-53`）与 `_JWT_EXEMPT_EXACT`（`:54-81`）声明 | `src/octop/api/middleware/jwt_auth.py:38-74` |
| 归属/权限 | `current_user` → `require_permission(key)` / `require_any_permission` / `require_admin`；admin 在 `user_has_permission` 内豁免 | `src/octop/api/deps.py:221-283` |
| 滑动续期 | 剩余寿命 `< 2/3 * access_token_ttl_seconds` 时响应头注入 `X-Octop-Access-Token` | `src/octop/api/deps.py:36-37`、`:170-208` |
| 标准成功包络 | 各路由 Pydantic `response_model` / `dict`；SSE 为 `event: …\ndata: …\n\n` | `src/octop/api/routers/chat/sse.py:22-32` |
| 标准错误包络 | `{"error": {"code", "message", "details"}}`，状态码由 `_DEFAULT_STATUS` 决定 | `src/octop/infra/errors.py:417-425`、`:195-377` |
| 文档开关 | `enable_api_docs=true` 才开放 `/api/docs`（Scalar）与 `/api/openapi.json` | `src/octop/api/app.py:122`、`:350-357` |
| 健康检查 | `GET /api/health` 免 JWT，返回 `ok/started_at/db/users_loaded/agents_running/channels` | `src/octop/api/routers/health.py:13-35` |

## 2. 全量入向接口路由总表（Master Inbound Inventory）

77 条 `_RouterMount` 全部登记（76 条主挂载 + 1 条 mobile 条件挂载），每行含前缀、路由模块表达式、OpenAPI 标签与 `app.py` 注册行号；逐端点参数见分组页。

| 前缀 | 路由模块表达式 | 标签 | 注册锚点 |
|---|---|---|---|
| `/api` | `setup.router` | `setup` | `src/octop/api/app.py:249` |
| `/api/auth` | `auth.router` | `auth` | `src/octop/api/app.py:250` |
| `/api/auth` | `auth_mfa.router` | `auth` | `src/octop/api/app.py:251` |
| `/api/auth` | `auth_device.router` | `auth` | `src/octop/api/app.py:252` |
| `/api/auth` | `auth_oidc.router` | `auth` | `src/octop/api/app.py:253` |
| `/api/auth` | `auth_oauth.router` | `auth` | `src/octop/api/app.py:254` |
| `/api/auth` | `auth_ldap.router` | `auth` | `src/octop/api/app.py:255` |
| `/api/auth/invite` | `invites.public_router` | `auth` | `src/octop/api/app.py:256` |
| `/api` | `preferences.router` | `auth` | `src/octop/api/app.py:257` |
| `/api` | `i18n.router` | `i18n` | `src/octop/api/app.py:258` |
| `/api/health` | `health.router` | `health` | `src/octop/api/app.py:259` |
| `/api/users/invites` | `invites.admin_router` | `users` | `src/octop/api/app.py:260` |
| `/api/users/roles` | `user_roles.router` | `users` | `src/octop/api/app.py:261` |
| `/api/user-groups` | `user_groups.router` | `users` | `src/octop/api/app.py:262` |
| `/api/users` | `users.router` | `users` | `src/octop/api/app.py:263` |
| `/api/agents` | `agents.router` | `agents` | `src/octop/api/app.py:264` |
| `/api` | `agent_tools.router` | `agents` | `src/octop/api/app.py:265` |
| `/api` | `acp.router` | `agents` | `src/octop/api/app.py:266` |
| `/api` | `agent_mcp.router` | `agent-mcp` | `src/octop/api/app.py:267` |
| `/api` | `chat.router` | `chat` | `src/octop/api/app.py:268` |
| `/api` | `slash.router` | `slash` | `src/octop/api/app.py:269` |
| `/api` | `connectors.router` | `connectors` | `src/octop/api/app.py:270` |
| `/api` | `bridge.router` | `bridge` | `src/octop/api/app.py:271` |
| `/api` | `knowledge_bases.router` | `knowledge` | `src/octop/api/app.py:272` |
| `/api` | `internal_mcp.router` | `internal-mcp` | `src/octop/api/app.py:273` |
| `/api` | `channels.router` | `channels` | `src/octop/api/app.py:274` |
| `/api/cloud` | `cloud.router` | `cloud` | `src/octop/api/app.py:275` |
| `/api` | `cron.router` | `cron` | `src/octop/api/app.py:276` |
| `/api` | `settings.router` | `settings` | `src/octop/api/app.py:277` |
| `/api` | `decision_router` | `settings` | `src/octop/api/app.py:278` |
| `/api` | `memory_defaults_router` | `settings` | `src/octop/api/app.py:279` |
| `/api` | `envs.router` | `envs` | `src/octop/api/app.py:280` |
| `/api` | `search.router` | `search` | `src/octop/api/app.py:281` |
| `/api/providers` | `providers.router` | `providers` | `src/octop/api/app.py:282` |
| `/api/voice` | `voice.router` | `voice` | `src/octop/api/app.py:283` |
| `/api/admin` | `admin.router` | `admin` | `src/octop/api/app.py:284` |
| `/api` | `app_config.router` | `admin` | `src/octop/api/app.py:285` |
| `/api/admin` | `backup.router` | `admin` | `src/octop/api/app.py:286` |
| `/api/admin/providers` | `admin_providers_router` | `admin` | `src/octop/api/app.py:287` |
| `/api/admin/voice/providers` | `admin_voice_router` | `admin` | `src/octop/api/app.py:288` |
| `/api/admin/observability` | `observability_router` | `observability` | `src/octop/api/app.py:289` |
| `/api/admin/media-generation` | `media_generation.router` | `providers` | `src/octop/api/app.py:290` |
| `/api/admin/tls` | `tls_router` | `tls` | `src/octop/api/app.py:295` |
| `/api/admin/security` | `security_router` | `security` | `src/octop/api/app.py:296` |
| `/api/admin/storage-backends` | `admin_storage_router` | `admin` | `src/octop/api/app.py:297` |
| `/api/storage-backends` | `storage_backends_user_router` | `storage-backends` | `src/octop/api/app.py:298` |
| `/api/filesystem` | `filesystem_router` | `filesystem` | `src/octop/api/app.py:301` |
| `/api` | `mbti.router` | `mbti` | `src/octop/api/app.py:302` |
| `/api` | `experts.router` | `experts` | `src/octop/api/app.py:303` |
| `/api` | `teams.router` | `teams` | `src/octop/api/app.py:304` |
| `/api` | `managed.router` | `agents` | `src/octop/api/app.py:305` |
| `/api` | `text_assist.router` | `text-assist` | `src/octop/api/app.py:306` |
| `/api` | `workspace.router` | `workspace` | `src/octop/api/app.py:307` |
| `/api` | `workspace_git.router` | `git` | `src/octop/api/app.py:308` |
| `/api` | `file_checkpoints.router` | `git` | `src/octop/api/app.py:309` |
| `/api` | `agent_files.router` | `agent_files` | `src/octop/api/app.py:310` |
| `/api` | `memory.router` | `memory` | `src/octop/api/app.py:311` |
| `/api` | `memory_sharing.router` | `memory` | `src/octop/api/app.py:312` |
| `/api` | `codex_memory_review.router` | `memory` | `src/octop/api/app.py:313` |
| `/api` | `memory_mcp.router` | `memory` | `src/octop/api/app.py:314` |
| `/api` | `memory_portable.router` | `memory` | `src/octop/api/app.py:315` |
| `/api` | `memory_storage.router` | `memory` | `src/octop/api/app.py:316` |
| `/api` | `proactive_care.router` | `proactive-care` | `src/octop/api/app.py:317` |
| `/api` | `usage.router` | `usage` | `src/octop/api/app.py:318` |
| `/api/admin` | `usage.admin_router` | `admin` | `src/octop/api/app.py:319` |
| `/api` | `skill_packages.router` | `skill-packages` | `src/octop/api/app.py:320` |
| `/api` | `skills.router` | `skills` | `src/octop/api/app.py:321` |
| `/api` | `subagents.router` | `subagents` | `src/octop/api/app.py:322` |
| `/api` | `terminal.router` | `terminal` | `src/octop/api/app.py:323` |
| `/api` | `uploads.router` | `chat` | `src/octop/api/app.py:324` |
| `/api` | `update.router` | `update` | `src/octop/api/app.py:325` |
| `/api` | `browser.router` | `browser` | `src/octop/api/app.py:326` |
| `/api` | `desktop.router` | `desktop` | `src/octop/api/app.py:327` |
| `/api` | `ollama_models.router` | `ollama` | `src/octop/api/app.py:328` |
| `/api` | `onnx_models.router` | `onnx` | `src/octop/api/app.py:329` |
| `/api` | `plugins.router` | `plugins` | `src/octop/api/app.py:330` |
| `/api` | `mobile.router` | `mobile` | `src/octop/api/app.py:338`（条件挂载，`enable_mobile`） |

此外 `build_app` 直接注册：`GET /.well-known/acme-challenge/{token}`（`src/octop/api/app.py:161`）、`GET /api/docs` 与 `GET /api/openapi.json`（条件，`:350-357`）、`GET /{full_path:path}` SPA 兜底（`:364`）。

## 3. WebSocket / SSE / MCP / ACP / CLI / Slash 入向清单

| 协议 / 类别 | 精确入口 | 鉴权级别 | 执行模式 | 锚点 |
|---|---|---|---|---|
| WebSocket | `WS /api/agents/{agent_id}/chat/ws` | `token` query | 双向流，帧镜像 harness chunk | `src/octop/api/routers/chat/ws.py:54` |
| WebSocket | `WS /api/notifications/ws` | JWT | 通知推送 | `src/octop/api/routers/chat/notify_ws.py:23` |
| SSE | `POST /api/agents/{agent_id}/chat/hitl/resume` | `current_user` | `text/event-stream` | `src/octop/api/routers/chat/routes.py:227` |
| SSE | chat 主流式路由 | `current_user` | `StreamingResponse("text/event-stream")` | `src/octop/api/routers/chat/routes.py:234-293` |
| 内部 MCP | `/api/internal/mcp/{kind}/{instance_id}` 与 knowledge/agents/cron/memory/plugins/files/team-workspace 共 24 条 | 前缀免 JWT | JSON-RPC 2.0 | `src/octop/api/routers/internal_mcp.py:50-631` |
| ACP | `octop acp`（stdio ACP server，入向）+ `/api/acp` 路由（出向 runner 配置） | 设备/会话 | stdio / HTTP | `src/octop/cli/registry.py:37`、`src/octop/api/app.py:266` |
| CLI | 26 个一级命令（`COMMANDS`）：`memory, init, run, service, config, user, agent, chats, channel, cron, provider, models, skills, admin, captcha, version, completion, update, clean, backup, doctor, bridge, acp, plugin, cloud, migrate` | 本地文件系统信任 | Offline / Embedded / External | `src/octop/cli/registry.py:6-45` |
| Slash | 25 个命令：`help, status, model, mode, new, compact, memory, stop, agent, connectors, cron, delete, exit, history, list, pending, pin, reject, resume, skills, switch, title, token, unpin, approve` | 会话内 | `SlashDispatcher` 分发 | `src/octop/infra/gateway/slash/catalog.py:71-332`、`src/octop/infra/gateway/slash/catalog.py:18` |

CLI 根选项 `--user`（`envvar=OCTOP_USER`）、`--agent`（`envvar=OCTOP_AGENT`）、`--json` 见 `src/octop/cli/main.py:93-126`；命令惰性加载见 `:65-73`。

## 4. 逐接口入参/出参精确契约（分组页索引）

- [`api/chat-and-agents.md`](api/chat-and-agents.md)：chat / agents / cron / workspace / memory 等高频业务组。
- [`api/connectors-and-admin.md`](api/connectors-and-admin.md)：connectors / internal_mcp / admin / providers / 云协作组。
- [`api/http-groups.md`](api/http-groups.md)：auth / setup / settings / knowledge / skills / 桌面与浏览器等其余组。

每组的执行链、入参/出参 Schema 与错误分支均带 `路径:行号`，错误码全表见 [`error-codes.md`](error-codes.md)。

## 5. 共变耦合与新增接口清单（Agent Co-Change Playbook）

1. 新增路由：在 `src/octop/api/app.py:168-244` 补 import、`:246-332` 注册 `_RouterMount` → 本页第 2 节总表加行 → 对应 `api/<group>.md` 分组页补 Schema → `src/octop/api/openapi_meta.py` 标签。
2. 新增 CLI 命令：`src/octop/cli/registry.py:6-45` 注册 → `cli/commands/` 实现 → 决定 Offline/Embedded/External 层 → 本页第 3 节清单。
3. 新增斜杠命令：`src/octop/infra/gateway/slash/catalog.py:71` 加 `SlashCommandSpec` → `dispatcher.py` / `handlers/` → i18n 双语键 → 本页第 3 节。
4. 改鉴权：同步 `src/octop/api/deps.py:41-81` 白名单、[`../architecture/api-service.md`](../architecture/api-service.md) 洋葱链与 `tests/unit/api/`；改后看 `/api/docs` 卡片可读。
