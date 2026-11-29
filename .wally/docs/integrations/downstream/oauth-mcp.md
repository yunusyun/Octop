---
kind: downstream-contract
scope: oauth-mcp-connectors
status: draft
origin: generated
source_paths: [src/octop/infra/connectors/oauth/mcp.py, src/octop/infra/connectors/catalog.py, src/octop/infra/connectors/builder.py, src/octop/infra/connectors/qcc.py, src/octop/infra/connectors/gateway/protocol.py, src/octop/infra/utils/ssrf_guard.py, src/octop/api/routers/connectors.py]
symbols: [exchange_authorization_code, refresh_access_token, register_dynamic_client, build_authorize_url, build_http_mcp_spec, handle_mcp_request, safe_request]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：OAuth 授权服务与 MCP 网关

外部动态 OAuth 授权服务器（Notion、Ardot、OpenAlex、Dida 等）与 MCP Server 提供连接器能力；本仓业务封装位于 `src/octop/infra/connectors/`，统一经 `safe_request` 出网。底层 HTTP 发送器在 `src/octop/infra/utils/ssrf_guard.py:255`，但**真正的业务字典组装层在 `oauth/mcp.py` 与 `builder.py`**，本页逐键展开，不以传输底座代替。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop/infra/connectors/oauth/mcp.py` | `exchange_authorization_code` (`:197`) |
| 目录元数据 | `catalog.json` 的 `connectors` 数组，解析入口 `_CATALOG_RESOURCE` | `src/octop/infra/connectors/catalog.py:36`；`src/octop/infra/connectors/catalog.json:3` |
| 底层传输底座 | `safe_request` → `httpx.AsyncClient.request(method, url, json, data, headers, timeout)` | `src/octop/infra/utils/ssrf_guard.py:280` |
| 令牌请求固定头 | `Content-Type`、`Accept` | `src/octop/infra/connectors/oauth/mcp.py:26` (`_TOKEN_REQUEST_HEADERS`) |
| 元数据发现 | `GET /.well-known/oauth-authorization-server...`，`timeout=20.0` | `src/octop/infra/connectors/oauth/mcp.py:112`、`:116` |
| 端点与超时 | 令牌交换 `timeout=30.0`；动态注册 `timeout=20.0` | `src/octop/infra/connectors/oauth/mcp.py:224`、`:148` |
| 下游成功判定 | `r.raise_for_status()` 后取 `r.json()` | `src/octop/infra/connectors/oauth/mcp.py:232-236` |
| SSRF 守卫 | `OCTOP_SSRF_ALLOWLIST`、`OCTOP_SSRF_ALLOW_HTTP` 控制可访问目标 | `src/octop/infra/utils/ssrf_guard.py:39`、`:40` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `build_authorize_url` | `oauth/registry.py` 构造授权跳转 | [连接器绑定流程](../../business/wf-connector-oauth.md) | `src/octop/infra/connectors/oauth/registry.py:157` |
| `exchange_authorization_code` | OAuth 回调路由 | `GET /api/connectors/oauth/callback` | `src/octop/api/routers/connectors.py:1792` |
| `refresh_access_token` | 凭据续期任务 | 连接器凭据轮换 | `src/octop/infra/connectors/oauth/mcp.py:241` |
| `build_http_mcp_spec` | Agent 启动时组装 MCP 工具 | [Agent 运行时](../../architecture/agent-runtime.md) | `src/octop/infra/connectors/builder.py:190` |
| `handle_mcp_request` | 内部 MCP 网关 JSON-RPC 分发 | `src/octop/api/routers/internal_mcp.py` | `src/octop/infra/connectors/gateway/protocol.py:15` |

## 3. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 3.1 `register_dynamic_client` → DCR `POST reg_url`（`src/octop/infra/connectors/oauth/mcp.py:126-151`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{
  "client_name": "octop",
  "redirect_uris": ["https://host/api/connectors/oauth/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none"
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `client_name` | `str` | 必填 | 常量字面量 | 本仓产品名 | `:142` |
| `redirect_uris` | `list[str]` | 必填 | 由回调地址构造 | `src/octop/infra/connectors/oauth/registry.py:158-166` 的 `redirect_uri` | `:143` |
| `grant_types` | `list[str]` | 必填 | 常量数组 | 授权码 + 刷新令牌两种模式 | `:144` |
| `response_types` | `list[str]` | 必填 | `["code"]` | 固定 | `:145` |
| `token_endpoint_auth_method` | `str` | 必填 | 常量 | PKCE 公共客户端 | `:146` |

#### B. 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `client_id` | `str` | 直接取出并写入 OAuth 上下文 | `:151` |

### 3.2 `build_authorize_url` → 授权跳转查询串（`src/octop/infra/connectors/oauth/mcp.py:156-177`）

| 查询键 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `response_type` | `str` | 必填 | 固定 `code` | `:167` |
| `client_id` | `str` | 必填 | DCR 返回或手工配置 | `:168` |
| `redirect_uri` | `str` | 必填 | 回调地址 | `:169` |
| `state` | `str` | 必填 | `secrets.token_urlsafe(24)`（`src/octop/api/routers/connectors.py:307`） | `:170` |
| `code_challenge` / `code_challenge_method` | `str` | 必填 | PKCE 挑战值与 `S256` | `:171-172` |
| `scope` | `str` | `if scope` 才写入 | 目录 `oauth_scopes` 透传 | `:175` |
| `resource` | `str` | `if resource` 才写入 | 目录 `oauth_resource` 透传 | `:177` |

### 3.3 `exchange_authorization_code` → `POST token_url`（`src/octop/infra/connectors/oauth/mcp.py:197-236`）

#### A. 发往下游的组装字典表

```json
{
  "grant_type": "authorization_code",
  "code": "{authorization_code}",
  "redirect_uri": "{callback_url}",
  "client_id": "{client_id}",
  "code_verifier": "{pkce_verifier}"
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `grant_type` | `str` | 必填 | `"authorization_code"` | 常量字面量 | `:214` |
| `code` | `str` | 必填 | — | 回调查询参数 `code`（`src/octop/api/routers/connectors.py:1746`） | `:215` |
| `redirect_uri` | `str` | 必填 | — | 与授权请求一致的回调地址 | `:216` |
| `client_id` | `str` | 必填 | — | DCR 或手工配置 | `:217` |
| `code_verifier` | `str` | 必填 | — | `connector_oauth_states.code_verifier` | `:218` |
| `client_secret` | `str` | `if client_secret` 条件写入 | 不传该键 | 手工配置凭据 | `:221` |
| `resource` | `str` | `if resource` 条件写入 | 不传该键 | RFC 8707 目标资源 | `:223` |

#### B. 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `access_token` | `str` | 必取，缺失即失败 | `:236` |
| `expires_in` | `int` | 转绝对时间 `expires_at` | `:286`、`:291` |
| `refresh_token` | `str` | 存在则持久化加密 | `:290` |
| `token_type` | `str` | 归一化后写入 | `:293`、`:294` |

`refresh_access_token` 的字典为 `grant_type`、`refresh_token`、`client_id`，条件键 `client_secret`、`resource`（`src/octop/infra/connectors/oauth/mcp.py:255-263`）；QCC 撤销令牌字典为 `client_id`、`token`、`token_type_hint`（`src/octop/infra/connectors/qcc.py:174-178`）。

### 3.4 MCP Server 规格与工具调用协议

`builder.py` 组装 stdio / remote 两类 MCP 规格：stdio 字典键为 `transport`、`command`、`args`、`env`（`src/octop/infra/connectors/builder.py:216-219`），`env` 内真实注入 `YUQUE_PERSONAL_TOKEN`、`YUQUE_BASE_URL`（`:220-221`）；remote 字典键为 `transport`、`url`、`headers`（`:231-233`），凭据头包括 `Authorization`、`WyHeader`、`X-Tencent-Meeting-Token`、`X-Skill-Version`、`x-api-key`、`User-Agent`（`:267`、`:279-280`、`:308`、`:328-331`）。

内部 MCP JSON-RPC 由 `src/octop/infra/connectors/gateway/protocol.py:15` (`handle_mcp_request`) 处理：入向读 `method`、`id`、`params`（`:21-23`），`tools/call` 读 `name`、`arguments`、`kwargs`（`:41-45`）；响应 `result` 形如 `content[{"type":"text","text"}]` 与 `isError`（`:56`），成功包络 `_ok` 为 `jsonrpc`、`id`、`result`（`:74`），错误包络 `_err` 为 `error{code,message}`（`:78`）。**发往远端 MCP Server 的 JSON-RPC 帧由外部 `mcp` / `langchain-mcp-adapters` 库构造，本仓不含其字面实现**，见 [认知边界声明](../../operations/boundary.md)。

## 4. 下游错误码拦截与翻译

| 下游错误 / 条件 | 本仓拦截位置（`路径:行号`） | 转换后的本仓错误码 / 兜底返回值 |
|---|---|---|
| `httpx.HTTPStatusError` | `src/octop/infra/connectors/oauth/mcp.py:233` | 抛 `ValueError("token exchange failed ...")` |
| 授权回调 `state` 不匹配 | `src/octop/api/routers/connectors.py:1747` | `CONNECTOR_OAUTH_HTTPS_REQUIRED` / `CONNECTOR_AUTH_REQUIRED` 类错误 |
| MCP 工具加载失败 | `src/octop/infra/errors.py:79` | `CONNECTOR_MCP_LOAD_FAILED` |
| SkillHub / 市场 SSL 失败 | `src/octop/infra/errors.py:132` | `SKILLHUB_SSL_FAILED`（HTTP 502，`:316`） |

全量错误码与状态映射见 [错误码字典](../../contracts/error-codes.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 给令牌交换新增入参键：改 `src/octop/infra/connectors/oauth/mcp.py:213-223` 字典拼装 → 核对 §2 全部上游调用点 → 更新 [参数组装映射](../topology-and-mapping.md) 与 [连接器绑定流程](../../business/wf-connector-oauth.md) → 跑 `uv run pytest tests/unit/connectors -q`。
- 新增 MCP 传输规格：改 `src/octop/infra/connectors/builder.py:190` → 同步 `catalog.json` 的 `mcp_mode`、`remote_transport`、`mcp_user_agent` 键解析（`src/octop/infra/connectors/catalog.py:213-229`）。
- 修改 `state` 生成或回调路径：同步 `src/octop/api/deps.py:41` 的免登前缀白名单，否则回调会被 JWT 中间件拦截。
- 特殊协议陷阱：令牌交换用 `data=` 表单编码而非 `json=`；PKCE 公共客户端的 `token_endpoint_auth_method` 固定 `none`；`client_secret` 与 `resource` 均为条件键，缺失时不得写入空值。
