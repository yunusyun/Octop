---
kind: api-contract
scope: api-connectors-and-admin
status: draft
origin: generated
source_paths: [src/octop/api/routers/connectors.py, src/octop/api/routers/internal_mcp.py, src/octop/api/routers/providers.py, src/octop/api/routers/cloud.py, src/octop/api/routers/channels.py, src/octop/api/routers/backup.py, src/octop/api/routers/setup.py]
symbols: [list_catalog, handle_mcp_request, require_admin, fetch_sts, CONNECTOR_MCP_URL_INVALID, BRIDGE_SELF_CONNECT]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口分组：Connectors / Internal MCP / Admin / Providers / Cloud

展开 [`../api-reference.md`](../api-reference.md) 的连接器、内部 MCP、管理端、Provider 与云工作台/通道组逐接口契约；字典键见 [`../../integrations/downstream/connectors-mcp-oauth.md`](../../integrations/downstream/connectors-mcp-oauth.md)。

## 1. 分组协议与公共约定

| 维度 | 规则 | 锚点 |
|---|---|---|
| 前缀 | `/api/connectors`、`/api/connector-instances`、`/api/internal/mcp`、`/api/admin/*`、`/api/providers`、`/api/cloud` | `src/octop/api/app.py:270-275`、`:282-297` |
| 鉴权 | 管理组 `require_admin` / `require_permission`；`/api/internal/mcp/` 前缀免 JWT（靠实例凭据）；Webhook 靠平台签名 | `src/octop/api/deps.py:41-53`、`:275-283` |
| 凭据 | 连接器凭据经 `ConnectorRepo` 加密 BLOB 存储，不回显 | `src/octop/infra/db/migrations/001_initial.sql:150-165` |
| HTTPS 强制 | `CONNECTOR_OAUTH_HTTPS_REQUIRED` / `CONNECTOR_MCP_HTTPS_REQUIRED` 前置拦截 | `src/octop/infra/errors.py:73`、`:75` |

## 2. 逐接口精确契约表

| 方法 / 路径 | 功能 | 入参与出参要点 | 锚点 | 错误分支 |
|---|---|---|---|---|
| `GET /api/connectors/catalog` | 32 种连接器目录 | 出参：`ConnectorCatalogEntry[]` | `src/octop/api/routers/connectors.py:701` | — |
| `GET /api/connectors/weknora/detect-local` | 探测本地 WeKnora | 出参：可用性 | `src/octop/api/routers/connectors.py:720` | — |
| `GET /api/connector-instances` | 实例列表 | 出参：实例数组 | `src/octop/api/routers/connectors.py:729` | 401 |
| `GET /api/connectors/custom-mcp` / `PUT /api/connectors/custom-mcp` | 自定义 MCP 读/写 | 入参：服务器配置字典 | `src/octop/api/routers/connectors.py:758`、`:768` | `CONNECTOR_MCP_URL_INVALID`(400) |
| `POST /api/connectors/custom-mcp/test` | 探测自定义 MCP | 入参：URL/凭据 | `src/octop/api/routers/connectors.py:837` | `CONNECTOR_MCP_LOAD_FAILED`(502) |
| `GET /api/connector-instances/{instance_id}` | 实例详情 | 出参：实例行 | `src/octop/api/routers/connectors.py:954` | `CONNECTOR_NOT_FOUND`(404) |
| `POST /api/connector-instances` | 创建实例（201） | 入参：`kind/display_name/credentials` | `src/octop/api/routers/connectors.py:989` | `CONNECTOR_NAME_TAKEN`(409) / `CONNECTOR_ALREADY_BOUND`(409) |
| `PATCH /api/connector-instances/{instance_id}` | 更新实例 | 入参：可改字段 | `src/octop/api/routers/connectors.py:1075` | 404 |
| `DELETE /api/connector-instances/{instance_id}` | 删除实例（204） | 无 body | `src/octop/api/routers/connectors.py:1217` | 404 |
| `POST /api/connector-instances/{instance_id}/test` | 测试连通性 | 出参：探测结果 | `src/octop/api/routers/connectors.py:1300` | `CONNECTOR_INVALID_CREDENTIALS`(400) |
| `POST /api/connectors/test-credentials` | 测试未保存凭据 | 出参：探测结果 | `src/octop/api/routers/connectors.py:1347` | 400 |
| `POST /api/connector-instances/{instance_id}/refresh` | 刷新 OAuth token | 出参：新过期时间 | `src/octop/api/routers/connectors.py:1626` | `CONNECTOR_AUTH_REQUIRED`(409) |
| `GET /api/connectors/auth/{kind}/info` / `authorize-url` | OAuth 信息 / 授权 URL | 出参：URL + PKCE state | `src/octop/api/routers/connectors.py:1644`、`:1661` | `CONNECTOR_KIND_UNSUPPORTED`(400) |
| `POST /api/connectors/auth/{kind}/exchange-code` | 交换授权码 | 入参 `code/state` | `src/octop/api/routers/connectors.py:1675` | `CONNECTOR_INVALID_CREDENTIALS`(400) |
| `POST /api/connectors/oauth/start` / `/{kind}/start` | 统一 / 遗留 OAuth 启动 | 入参：`kind/redirect_after` | `src/octop/api/routers/connectors.py:1706`、`:1725` | 400 |
| `GET /api/connectors/oauth/callback` / `pending/{state_id}` | 回调 / 轮询 | 出参：绑定结果 | `src/octop/api/routers/connectors.py:1743`、`:1892` | `SETUP_TOKEN_INVALID` 类短时校验 |
| `POST /api/internal/mcp/{kind}/{instance_id}` | MCP JSON-RPC 入口 | 入参：`{jsonrpc,id,method,params}` | `src/octop/api/routers/internal_mcp.py:50` | `-32601` 帧 |
| `GET /api/internal/mcp/{kind}/{instance_id}` / `DELETE` | 状态 / 解绑 | 出参：状态 | `src/octop/api/routers/internal_mcp.py:99`、`:136` | 404 |
| `POST /api/internal/mcp/knowledge` / `agents` / `cron` / `memory` / `plugins` / `files` / `team-workspace` | 7 组内置 MCP 工具 | 同上 JSON-RPC | `src/octop/api/routers/internal_mcp.py:172`、`:245`、`:344`、`:389`、`:429`、`:475`、`:550` | `-32601` |
| `GET /api/providers/presets` / `resolved` / `active-model` / `PUT /active-model` | 模型预设与当前模型 | 出参：模型数组 / 入参：模型 id | `src/octop/api/routers/providers.py:349-389` | `PROVIDER_NOT_VISIBLE`(400) |
| `POST /api/admin/providers` / `PATCH`/`DELETE /{provider_id}` | Provider 管理（201/204） | 入参：`name/kind/base_url/api_key` | `src/octop/api/routers/providers.py:469`、`:504`、`:534` | `PROVIDER_NAME_TAKEN`(409) / `PROVIDER_REFERENCED`(409) |
| `POST /api/admin/providers/test-draft` / `fetch-models` | 草稿探测 / 列模型 | 出参：模型列表 | `src/octop/api/routers/providers.py:566`、`:605` | `NETWORK_ERROR`(502) |
| `POST /api/admin/providers/codex-oauth/start` / `GET pending/{state_id}` / `DELETE` | ChatGPT OAuth 设备登录 | 出参：轮询结果 | `src/octop/api/routers/providers.py:685-743` | `CODEX_OAUTH_START_FAILED`(502) |
| `POST /api/connector-instances/{instance_id}/refresh` 之外的 `/api/cloud/*`（12 条） | CVM 列表 / 监控 / 操作 | 入参：`region/instance_id/targets` | `src/octop/api/routers/cloud.py` | `CloudError` / 401 未授权 |
| `GET /api/channels` 等（27 条） | 频道增删查改 | 入参：`ChannelCreateSpec` | `src/octop/api/routers/channels.py` | `CHANNEL_*`(400/409) |
| `/api/admin/backup/*`（16 条） | 备份导出/恢复 | 入参：备份 id / 选项 | `src/octop/api/routers/backup.py` | `BACKUP_*`(400/409/503) |
| `/api/setup/*`（10 条） | 首启向导 | 见 [`../../business/setup-wizard.md`](../../business/setup-wizard.md) | `src/octop/api/routers/setup.py:288-528` | `SETUP_*`(401/409/429) |

## 3. 关键入向 Schema 字典

| Schema / 字段 | 类型 | 必填 / 默认 | 约束与透传 | 锚点 |
|---|---|---|---|---|
| MCP 请求体 `method` | `str` | 必填 | `initialize` / `notifications/initialized` / `tools/list` / `tools/call` / `ping` | `src/octop/infra/connectors/gateway/protocol.py:21-68` |
| MCP 请求体 `params.arguments` | `dict` | `tools/call` 必填 | `{"kwargs": {...}}` 单键会被拆包 | `src/octop/infra/connectors/gateway/protocol.py:42-51` |
| `ConnectorCatalogEntry.kind` / `auth_kind` / `mcp_mode` | `str` | 必填 | 32 种 kind，`auth_kind` 五类、`mcp_mode` 四类 | `src/octop/infra/connectors/catalog.json:4-15` |
| `ChannelCreateSpec` | dataclass | `kind/name/config_json` 必填 | 写 `channels` 表 | `src/octop/infra/gateway/gateway.py:87-102` |
| Provider 草稿 | dict | `name/kind` 必填 | 凭据加密落库 | `src/octop/api/routers/providers.py:469` |

## 4. 错误分支与共变修改清单

`CONNECTOR_*` 域（11 码，`src/octop/infra/errors.py:70-80`）、`BRIDGE_*` 域（13 码，`:81-93`）、`PROVIDER_*` / `CHANNEL_*` / `BACKUP_*` / `SETUP_*` 全表见 [`../error-codes.md`](../error-codes.md)。

新增或改路由时：`src/octop/api/app.py:246-332` 注册 → [`../api-reference.md`](../api-reference.md) 总表 → 本页契约表 → 对应 `integrations/downstream/*.md` 字典键 → `uv run pytest tests/unit/api tests/unit/connectors -q`。注意 `/api/internal/mcp/` 在 `_JWT_EXEMPT_PREFIXES` 内（`src/octop/api/deps.py:46`），新增内置 MCP 组必须同步评估鉴权边界，不可默认套用 `Depends(current_user)`。
