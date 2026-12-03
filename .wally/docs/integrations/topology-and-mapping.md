---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [src/octop/api/routers/chat/turn.py, src/octop/infra/gateway/process/harness_request.py, src/octop/api/routers/setup.py, src/octop/infra/cloud/tencent.py, src/octop/infra/skills/skillhub_market.py, src/octop/api/common/memory_client.py, src/octop/infra/connectors/gateway/protocol.py]
symbols: [prepare_dashboard_turn, build_dashboard_inbound, build_harness_request, fetch_sts, _fetch_search_json, call_memory_rpc, handle_mcp_request]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/skillhub-market.md, integrations/downstream/tencent-cloud.md, integrations/downstream/octop-memory.md, business/chat-turn.md]
---

# 上下游参数组装与字段映射矩阵

专为「上游加字段透传/转换给下游、或下游返回字段回填给上游」需求设计，精确追踪字段在入向 DTO、中间转换函数与下游请求字典之间的变形规则；端点全集见 [`contracts/api-reference.md`](../contracts/api-reference.md)，逐系统契约见 [`integrations/index.md`](index.md)。

## 1. 上游入口 → 下游扇出编排顺序表

| 上游入口 | 主编排函数 | 按序调用的下游封装链 | 短路 / 聚合规则 |
|---|---|---|---|
| Dashboard `POST /api/agents/{agent_id}/chat/...` | `prepare_dashboard_turn`（`src/octop/api/routers/chat/turn.py:254`） | `content_parts_from_dashboard_turn`（`:183`）→ `build_dashboard_inbound`（`:355`）→ `GlobalProcessor.__call__`（`src/octop/infra/gateway/process/processor.py:906`）→ `build_harness_request` | 归属校验失败直接抛 `OctopError`；`turn_has_content`（`:154`）为空拒绝入站 |
| IM Webhook / Cron 消息 | `Gateway` → `GlobalProcessor` | `parse_slash` → `HitlChannelCoordinator` → `get_or_create_by_key` → `iter_turn_chunks` | HITL/斜杠/审批短语在建立线程前短路返回（`src/octop/infra/gateway/process/processor.py:933-1025`） |
| `POST /api/setup/database` | `src/octop/api/routers/setup.py:359` | `probe` → 持久化 `config.database` → `server.bind_control_plane()`（`src/octop/infra/server.py:460`） | 库非空抛 `DATABASE_NOT_EMPTY`（`src/octop/infra/errors.py:18`） |
| `POST /api/connectors/auth/{kind}/exchange-code` | `src/octop/api/routers/connectors.py:1675` | PKCE `new_pkce_pair` → 下游 token 端点 → `ConnectorRepo` 加密落库 | `CONNECTOR_OAUTH_HTTPS_REQUIRED` / `CONNECTOR_MCP_HTTPS_REQUIRED` 前置拦截 |
| 云工作台授权回调 | `decode_ticket` → `credential_from_ticket`（`src/octop/infra/cloud/tencent.py:222`） | `fetch_sts`（`:141`）→ `CloudCredentialStore.save`（`:333`）→ `mirror_to_tccli`（`:1108`） | 票据缺 `accessToken` 抛 `CloudError`（`:136-137`） |
| `/api/skills/hub/search` | `search_skillhub`（`src/octop/infra/skills/skillhub_market.py:348`） | `_fetch_search_json`（`:148`）→ `urlencode` → `_http_request`（`:89`） | `results` 非数组抛 `SkillHubMarketError`（`:166-167`） |

## 2. 核心场景入向 → 出向字段级映射矩阵

### 场景 A：Dashboard 聊天轮次 → harness 请求字典

#### A. 上游入参字段 → 下游请求字典键

| 上游入参字段路径（类型） | 转换 / 校验 / 默认值注入 | 目标下游与封装方法 | 下游请求字典键 | 组装锚点 |
|---|---|---|---|---|
| `ChatTurnBody.content`（`list[ContentPart]`） | `content_parts_from_dashboard_turn` 按块类型解析文本 / 图片 / 工作区路径 | `build_harness_request` | `request["messages"]` / `content blocks` | `src/octop/api/routers/chat/turn.py:183-253`、`src/octop/infra/gateway/process/harness_request.py` |
| `ChatTurnBody.client_message_id`（`str`） | `client_message_id_from_turn`（`:99`）提取用于去重 | 同上 | `metadata.client_message_id` | `src/octop/api/routers/chat/turn.py:99-116` |
| `metadata.thread_id`（`str`） | `_inbound_thread_id` 校验去空白 | `GlobalProcessor` | `thread_id` | `src/octop/infra/gateway/process/processor.py:114-119`、`:1027` |
| `msg.tenant_id`（`str`） | 空值立即短路 | 同上 | `agent_id` | `src/octop/infra/gateway/process/processor.py:911-915` |
| `config_json.model` / `reasoning` | `parse_config_json` + `reasoning_request_parameters` | 模型路由 | `request["model"]` / `reasoning` 参数 | `src/octop/infra/gateway/process/processor.py:762-905` |
| `X-Octop-Access-Token`（鉴权上下文） | `extract_raw_token` 取 Bearer 或 query `access_token` | 全部领域调用 | `request.state.octop_user` | `src/octop/api/deps.py:112-121`、`:221-233` |

#### B. 下游返回 → 本仓对象 / 上游出参回填

| 下游返回键 | 解包 / 兜底规则 | 回填目标 | 解包锚点 |
|---|---|---|---|
| harness stream chunk | `project_stream` 投影 + `enrich_tool_stream_chunk` 补附件 | SSE `event`/`data` 帧 | `src/octop/infra/gateway/process/stream_project.py`、`src/octop/api/routers/chat/sse.py:22-32` |
| `usage` 用量 | `UsageTracker` 累积 | `usage_log` 表 | `src/octop/infra/gateway/process/processor.py:2236-2253` |
| 轮次消息 | `TurnHistoryTracker` 投影 | `thread_messages` 表 | `src/octop/infra/gateway/process/processor.py:2265-2288` |

### 场景 B：腾讯云票据 → STS 请求字典 → 本仓凭证

| 上游输入 | 转换逻辑 | 出向字典键 | 返回解包键 → 本仓字段 | 锚点 |
|---|---|---|---|---|
| `code`（base64 票据） | `decode_ticket` 补 padding 后 base64 解码 | `{"TraceId": str(uuid4()), "AccessToken": access_token, "Site": site}` | `SecretId/SecretKey/Token/ExpiresAt` → `CloudCredential.secret_id/secret_key/token/expires_at` | `src/octop/infra/cloud/tencent.py:127-155` |
| `refresh_token` + `open_id` | `refresh_access_token` | `{"TraceId", "RefreshToken", "OpenId", "Site"}` | `AccessToken/ExpiresAt` → `access_token/access_expires_at` | `src/octop/infra/cloud/tencent.py:157-173` |
| `credential`（本仓对象） | `mirror_to_tccli` 组装 tccli 文件 | `{"type":"oauth", "secretId", "secretKey", "token", "expiresAt", "oauth":{...}}` | 写 `~/.tccli/<profile>.credential` | `src/octop/infra/cloud/tencent.py:1128-1153` |

### 场景 C：SkillHub 查询参数 → 市场请求 → 列表回填

| 上游入参 | 转换 | 出向字典 / 查询键 | 返回解包 | 锚点 |
|---|---|---|---|---|
| `query`（`str`） | 去空白，空则填 `"a"` | `{"q": query, "limit": max(1, min(limit, 100))}` | `data["results"][i]` → `slug/name/description/version` | `src/octop/infra/skills/skillhub_market.py:155-182`、`:348-362` |
| `slug`（`str`） | `urlencode({"slug": slug})` | `GET /api/v1/download?slug=...` | ZIP 校验后 `[(相对路径, bytes)]`，必须含根 `SKILL.md` | `src/octop/infra/skills/skillhub_market.py:288-301`、`:256-285` |
| `ranking_type` | `RANKING_ENDPOINTS.get` 白名单 | `GET /api/v1/showcase/{hot\|featured\|...}` | `{"rankings": {...}, "errors": {...}}` | `src/octop/infra/skills/skillhub_market.py:35-42`、`:380-436` |

### 场景 D：MCP / JSON-RPC 公共信封

| 公共字典骨架 | 键与来源 | 组装锚点 |
|---|---|---|
| 记忆 Bridge 请求 | `{"jsonrpc":"2.0", "id":1, "method": method, "params": params or {}}` | `src/octop/api/common/memory_client.py:194-199` |
| 记忆 Bridge 响应 | `response["error"]["code"/"message"]` 或 `response["result"]` | `src/octop/api/common/memory_client.py:200-215` |
| 内部 MCP 成功帧 | `{"jsonrpc":"2.0", "id": req_id, "result": {...}}`；`tools/call` 的 `result` 含 `content`/`isError` | `src/octop/infra/connectors/gateway/protocol.py:71-74`、`:54-57` |
| 内部 MCP 错误帧 | `{"jsonrpc":"2.0", "id": req_id, "error":{"code":-32601,"message":...}}` | `src/octop/infra/connectors/gateway/protocol.py:77-78` |

## 3. 通用字典拼装模式与共变修改清单（Co-Change Checklist）

- **公共信封构造器**：`_ok` / `_err`（`src/octop/infra/connectors/gateway/protocol.py:71-78`）固定包裹 `jsonrpc/id/result|error`；`call_memory_rpc` 用同一 JSON-RPC 2.0 形状（`src/octop/api/common/memory_client.py:194-199`）。
- **分块与体积上限**：`_http_request` 用 `_HTTP_READ_CHUNK` 分块读取并在 `total > max_bytes` 时抛异常（`src/octop/infra/skills/skillhub_market.py:117-129`）；`fetch_bytes` 用 `READ_CHUNK = 64 KiB`（`src/octop/infra/market/http.py:22`）。
- **新增透传字段标准改动链**：入向 Pydantic Schema（`src/octop/api/routers/chat/turn.py`）→ 中间转换（`content_parts_from_dashboard_turn` 或 `build_harness_request`）→ 下游封装字典（对应 `downstream/*.md`）→ 响应序列化（`src/octop/api/routers/chat/sse.py`）→ Mock 夹具与 `tests/unit/gateway/` 回归单测。
- **参数化铁律**：所有 SQL 走 `RepoBundle` 仓储的占位符拼接，禁止把入向字段直接插进 SQL 字面量，见 [`../architecture/data-and-adapter.md`](../architecture/data-and-adapter.md)。

## 4. 跨场景共变核对表（Agent Cross-Scene Checklist）

| 变更类型 | 首个改动点 | 必须联动的其余改动点 |
|---|---|---|
| 聊天入向新增字段 | `src/octop/api/routers/chat/turn.py:183-253` | `build_harness_request` 键表、[`downstream/octop-harness.md`](downstream/octop-harness.md)、`src/octop/api/routers/chat/sse.py:22-32`、前端 `agentChat.ts` |
| OAuth 票据新增声明 | `src/octop/infra/cloud/tencent.py:127-138` | `fetch_sts` 请求字典、[`downstream/tencent-cloud.md`](downstream/tencent-cloud.md)、`mirror_to_tccli` 写出结构 |
| SkillHub 查询参数新增 | `src/octop/infra/skills/skillhub_market.py:148-182` | `urlencode` 字典、结果回填键、[`downstream/skillhub-market.md`](downstream/skillhub-market.md) 第 4 节 |
| MCP 新增方法 | `src/octop/infra/connectors/gateway/protocol.py:15-68` | `_ok`/`_err` 信封、`tools/list` 暴露名、[`downstream/connectors-mcp-oauth.md`](downstream/connectors-mcp-oauth.md) |
| 记忆 Bridge 新增错误码 | `src/octop/api/common/memory_client.py:201-214` | [`../contracts/error-codes.md`](../contracts/error-codes.md) 第 3 节翻译矩阵与排障决策树 |

任一改动完成后，按 [`../operations/dev-and-test.md`](../operations/dev-and-test.md) 的模块→测试映射执行回归，并复核本页第 1 节扇出顺序是否仍成立。
