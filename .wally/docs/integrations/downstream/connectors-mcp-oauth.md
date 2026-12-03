---
kind: downstream-contract
scope: connectors-mcp-oauth
status: draft
origin: generated
source_paths: [src/octop/infra/connectors/catalog.py, src/octop/infra/connectors/catalog.json, src/octop/infra/connectors/gateway/protocol.py, src/octop/infra/connectors/oauth/pkce.py, src/octop/api/routers/internal_mcp.py, src/octop/api/routers/connectors.py]
symbols: [ConnectorCatalogEntry, list_catalog, get_catalog_entry, is_inprocess_gateway, handle_mcp_request, mcp_tools_for_kind, call_gateway_tool, new_pkce_pair, s256_challenge, MCP_PROTOCOL_VERSION]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：连接器 MCP 网关与 OAuth

`src/octop/infra/connectors/` 把 32 种外部资源（腾讯文档、会议、Notion、GitHub、各类 CLI 等）统一为连接器实例，按 `catalog.json` 的 `auth_kind` / `mcp_mode` 选择 OAuth、MCP 网关或子进程 CLI；本仓封装层是 `gateway/protocol.py` 的 MCP JSON-RPC 处理器与 `api/routers/internal_mcp.py` 的内部端点。错误码见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 内置目录 | `src/octop/infra/connectors/catalog.json`（899 行，32 个 `kind`） | `src/octop/infra/connectors/catalog.py:237-268` |
| 目录类型 | `ConnectorCatalogEntry`（字段 `kind/name/description/auth_kind/mcp_mode/allowed_tools/...`） | `src/octop/infra/connectors/catalog.py:62-95` |
| `auth_kind` 分布 | `api_key` 13、`custom_fields` 7、`oauth2` 5、`personal_token` 6、`imap_app_password` 1 | `src/octop/infra/connectors/catalog.json` 逐条 |
| `mcp_mode` 分布 | `gateway` 18、`remote` 12、`internal` 1、`stdio` 1 | `src/octop/infra/connectors/catalog.json` 逐条 |
| MCP 协议版本 | `MCP_PROTOCOL_VERSION="2024-11-05"` | `src/octop/infra/connectors/gateway/protocol.py:12` |
| 网关模式判定 | `is_inprocess_gateway` / `uses_internal_http_mcp` / `is_mcp_oauth_remote` | `src/octop/infra/connectors/catalog.py:96-125` |
| PKCE | `new_pkce_pair` → `secrets.token_urlsafe(64)` + `s256_challenge`（SHA-256 + base64url 去 padding） | `src/octop/infra/connectors/oauth/pkce.py:10-18` |
| 内部 MCP 端点 | `/api/internal/mcp/{kind}/{instance_id}` 等 24 条路由（knowledge/agents/cron/memory/plugins/files/team-workspace 组） | `src/octop/api/routers/internal_mcp.py:50-631` |
| OAuth 端点 | `/api/connectors/oauth/start`、`/{kind}/start`、`/callback`、`/pending/{state_id}`、`/auth/{kind}/authorize-url`、`/exchange-code` | `src/octop/api/routers/connectors.py:1626-1892` |
| 成功判定 | `initialize` 返回 `result.protocolVersion`；`tools/call` 返回 `result.content` 且 `isError=false` | `src/octop/infra/connectors/gateway/protocol.py:25-63` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 业务流 | 调用点锚点 |
|---|---|---|---|
| `handle_mcp_request` | `api/routers/internal_mcp.py` POST 组 | Agent 工具调用 | `src/octop/infra/connectors/gateway/protocol.py:15` |
| `mcp_tools_for_kind` / `call_gateway_tool` | `gateway/registry.py` | `tools/list` / `tools/call` | `src/octop/infra/connectors/gateway/protocol.py:8`、`:39`、`:53` |
| `list_catalog` / `get_catalog_entry` | `src/octop/api/routers/connectors.py:701` 目录路由 | 控制台目录 | `src/octop/infra/connectors/catalog.py:264-273` |
| `new_pkce_pair` | `oauth/` 统一与遗留 start 流程 | OAuth 授权 | `src/octop/infra/connectors/oauth/pkce.py:16` |
| `ConnectorCatalogEntry.allowed_tools` | MCP 工具白名单组装 | 工具暴露 | `src/octop/infra/connectors/catalog.json:20-32` |

## 3. 封装方法总清单

| 序号 | 函数签名 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `handle_mcp_request(*, kind, creds, body) -> dict` | MCP JSON-RPC 方法分发 | 读写 | `notifications/initialized` 与 `id is None` 返回 `{}` | `src/octop/infra/connectors/gateway/protocol.py:15-68` |
| 2 | `_ok(req_id, result)` / `_err(req_id, code, message)` | 响应信封 | 纯函数 | 成功帧/错误帧固定结构 | `src/octop/infra/connectors/gateway/protocol.py:71-78` |
| 3 | `mcp_tools_for_kind(kind)` / `call_gateway_tool(kind, creds, name, arguments)` | 外部 MCP / CLI | 读写 | 异常被捕获成 `isError=true` 帧，不抛 | `src/octop/infra/connectors/gateway/protocol.py:38-63` |
| 4 | `new_pkce_pair() -> tuple[str,str]` | OAuth authorize URL 参数 | 读 | 每次新随机 verifier | `src/octop/infra/connectors/oauth/pkce.py:16-18` |
| 5 | `list_catalog() -> list[ConnectorCatalogEntry]` | 本地 JSON | 读 | `_load_catalog` 解析校验 | `src/octop/infra/connectors/catalog.py:249-268` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `handle_mcp_request` → MCP JSON-RPC

#### A. 入向 body 与分支表

| `method` 值 | 使用的 body 键 | 返回 `result` 骨架 | 分支行号 |
|---|---|---|---|
| `initialize` | `id` | `{"protocolVersion":"2024-11-05","capabilities":{"tools":{}},"serverInfo":{"name":f"octop-{kind}","version":"0.1.0"}}` | `src/octop/infra/connectors/gateway/protocol.py:25-33` |
| `notifications/initialized` | — | 返回 `{}`（无响应帧） | `src/octop/infra/connectors/gateway/protocol.py:35-36` |
| `tools/list` | `id` | `{"tools": mcp_tools_for_kind(kind)}` | `src/octop/infra/connectors/gateway/protocol.py:38-39` |
| `tools/call` | `params.name`、`params.arguments` | `{"content":[{"type":"text","text":...}],"isError": bool}` | `src/octop/infra/connectors/gateway/protocol.py:41-63` |
| `ping` | `id` | `{}` | `src/octop/infra/connectors/gateway/protocol.py:65-66` |
| 其它 | `id` | `-32601` 错误帧 | `src/octop/infra/connectors/gateway/protocol.py:68` |

`params` 用 `body.get("params") or {}` 兜底（`:23`）；`tools/call` 对 `arguments={"kwargs": {...}}` 单键形态做拆包（`:44-51`），并 `str(name)` 强制字符串（`:53`）。

#### B. 成功/错误响应字典键

| 帧键路径 | 类型 | 值来源 | 行号 |
|---|---|---|---|
| `jsonrpc` | `str` | 固定 `"2.0"` | `src/octop/infra/connectors/gateway/protocol.py:74`、`:78` |
| `id` | `any` | 原样回传 `req_id`；为 `None` 时成功帧返回 `{}` | `src/octop/infra/connectors/gateway/protocol.py:71-74` |
| `result` | `dict` | 见上表 | `src/octop/infra/connectors/gateway/protocol.py:74` |
| `error.code` | `int` | `-32601` | `src/octop/infra/connectors/gateway/protocol.py:68`、`:78` |
| `error.message` | `str` | `f"Method not found: {method}"` | `src/octop/infra/connectors/gateway/protocol.py:68` |

### 4.2 `catalog.json` 单条记录字段字典

| 字段路径 | 类型 | 示例 / 约束 | 锚点 |
|---|---|---|---|
| `kind` | `str` | 如 `tencent-docs`，共 32 种 | `src/octop/infra/connectors/catalog.json:4` |
| `name.en` / `name.zh` | `str` | 双语名称 | `src/octop/infra/connectors/catalog.json:5-8` |
| `auth_kind` | `str` | `personal_token` / `api_key` / `oauth2` / `custom_fields` / `imap_app_password` | `src/octop/infra/connectors/catalog.json:12` |
| `mcp_mode` | `str` | `remote` / `gateway` / `internal` / `stdio` | `src/octop/infra/connectors/catalog.json:15` |
| `allowed_tools` | `list[str]` | 该连接器允许暴露的工具名白名单 | `src/octop/infra/connectors/catalog.json:20-32` |
| `quick_auth_url` / `guide_url` / `manual_url` / `auth_hint` | `str` / 对象 | 控制台引导 | `src/octop/infra/connectors/catalog.json:16-19` |

### 4.3 OAuth 出向参数与错误拦截

`build_authorization`（腾讯云侧）与 PKCE 流程共用 `new_pkce_pair`：verifier 64 字节随机、challenge 为 SHA-256 后 base64url 无 padding（`src/octop/infra/connectors/oauth/pkce.py:10-18`）。`CONNECTOR_OAUTH_HTTPS_REQUIRED` / `CONNECTOR_MCP_HTTPS_REQUIRED`（`src/octop/infra/errors.py:73`、`:75`）在非 HTTPS 回调或 MCP URL 时前置拦截；`CONNECTOR_MCP_LOAD_FAILED`（`:79`）在远端 MCP 加载失败时映射 502。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增连接器 kind**：改 `src/octop/infra/connectors/catalog.json` 加记录（字段须过 `_parse_entry` 校验，`src/octop/infra/connectors/catalog.py:197-235`）→ 若属 `mcp_oauth_remote` 还要更新 `mcp_oauth_remote_kinds()`（`src/octop/infra/connectors/catalog.py:116-125`）→ 补 `api/routers/internal_mcp.py` 路由组 → 更新 [`../index.md`](../index.md) 注册表与 `tests/unit/connectors/`。
- **改 MCP 协议方法**：`src/octop/infra/connectors/gateway/protocol.py:25-68` 分支与 `_ok`/`_err`（`:71-78`）成对修改；`tools/call` 异常必须保持 `isError=true` 帧语义，否则前端误判成功。
- **特殊协议陷阱**：`notifications/initialized` 与 `id=None` 成功帧必须返回 `{}`（无响应体）；`arguments` 的 `{"kwargs": {...}}` 单键拆包不可删；`allowed_tools` 是白名单，新增工具需同步目录。
- **凭据安全**：连接器凭据经 `ConnectorRepo` 与 `crypto.py` 加密落库，禁止明文回显，见 [`../../contracts/configuration.md`](../../contracts/configuration.md)。
