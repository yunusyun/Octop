---
kind: downstream-contract
scope: connector-vendor-gateways
status: draft
origin: generated
source_paths: [src/octop/infra/connectors/gateway/adapters/gitea.py, src/octop/infra/connectors/gateway/adapters/ragflow.py, src/octop/infra/connectors/gateway/adapters/tencent_news.py, src/octop/infra/connectors/gateway/adapters/wechat_reading.py, src/octop/infra/connectors/gateway/adapters/baidu_map.py, src/octop/infra/connectors/gateway/protocol.py, src/octop/infra/connectors/gateway/cli_runner.py]
symbols: [handle_mcp_request, _ok, _err]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：连接器厂商网关适配器

`src/octop/infra/connectors/gateway/adapters/` 下的厂商适配器把统一 MCP 工具调用翻译为各家 HTTP API；本页展开真实的请求参数字典与返回解包字段。这些服务的服务端实现均在本仓之外，边界声明见 [认知边界声明](../../operations/boundary.md)，总拓扑见 [上下游集成总览](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 适配器目录 | `src/octop/infra/connectors/gateway/adapters/` | `src/octop/infra/connectors/gateway/adapters/gitea.py:251`、`src/octop/infra/connectors/gateway/adapters/ragflow.py:94` |
| 统一分发协议 | `handle_mcp_request` 读 `method`、`id`、`params` | `src/octop/infra/connectors/gateway/protocol.py:15`、`:21-23` |
| 成功包络 | `_ok` 返回 `jsonrpc`、`id`、`result` | `src/octop/infra/connectors/gateway/protocol.py:71`、`:74` |
| 错误包络 | `_err` 返回 `error{code,message}` | `src/octop/infra/connectors/gateway/protocol.py:77`、`:78` |
| CLI 型连接器 | `subprocess.run` 拉起本地 CLI 网关 | `src/octop/infra/connectors/gateway/cli_runner.py:38` |
| 传输底座 | `safe_request` 统一出网并做 SSRF 校验 | `src/octop/infra/utils/ssrf_guard.py:255` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| 各适配器 `request` | `internal_mcp` 路由的 `/api/internal/mcp/` 端点 | 工具调用 | `src/octop/api/routers/internal_mcp.py:50` |
| `handle_mcp_request` | 网关协议层 | MCP `tools/call` | `src/octop/infra/connectors/gateway/protocol.py:41` |
| `tools/list` | 工具目录枚举 | Agent 启动装配 | `src/octop/infra/connectors/qcc.py:101` |
| `subprocess.run` | CLI 型连接器（wecom-cli / lark-cli） | 通道绑定 | `src/octop/infra/connectors/gateway/cli_runner.py:38` |

## 3. 逐适配器请求字典契约（Outbound Payload Dict）

### 3.1 Gitea（`src/octop/infra/connectors/gateway/adapters/gitea.py:251-259`）

| 下游字典键 / 参数 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `Authorization` 头 | `str` | 必填 | `token` 前缀拼接 | `:254` |
| `params` | `dict` | 可选 | 分页与过滤条件透传 | `:255-259` |
| `json` | `dict` | 写操作必填 | 工具 `arguments` 直接映射 | `:259` |
| `state`、`type`、`page`、`limit` | `any` | 列表查询 | 固定查询字典 | `:421` |

### 3.2 RAGFlow（`src/octop/infra/connectors/gateway/adapters/ragflow.py:94-212`）

| 下游字典键 / 参数 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `Authorization` | `str` | 必填 | `Bearer` + api_key | `:97` |
| `json` | `dict` | 写操作 | 工具参数透传 | `:99` |
| `page`、`page_size` | `int` | 列表查询 | 分页参数字典 | `:212` |

### 3.3 其他厂商适配器

| 下游系统 | 请求字典 / 头的真实键 | 调用点（`路径:行号`） |
|---|---|---|
| 腾讯新闻 | 请求体 `{"query": ...}`、`Authorization` 头 | `src/octop/infra/connectors/gateway/adapters/tencent_news.py:76`、`:63`、`:83` |
| 微信读书 | `Authorization Bearer`、`json=body` | `src/octop/infra/connectors/gateway/adapters/wechat_reading.py:77`、`:82` |
| 百度地图 | `params`、`Authorization` | `src/octop/infra/connectors/gateway/adapters/baidu_map.py:98`、`:102` |
| WeCom 凭据 | `urllib.request.urlopen` 拉取 | `src/octop/infra/connectors/gateway/wecom_creds.py:15` |

### 3.4 统一 MCP `tools/call` 入向字典

`src/octop/infra/connectors/gateway/protocol.py:41-45`：读 `params["name"]`、条件读 `params.get("arguments", {})`、可选 `kwargs`；返回 `result.content` 元素为 `{"type": "text", "text": "..."}`，并携带 `isError`（`:56`）。

## 4. 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `result.content[].text` | `str` | 拼装为工具文本结果 | `src/octop/infra/connectors/gateway/protocol.py:56` |
| `result.isError` | `bool` | 真值时标记工具执行失败 | `:56` |
| `jsonrpc` / `id` / `result` | 包络 | `_ok` 原样回传请求 `id` | `:74` |
| `error.code` / `error.message` | 包络 | `_err` 映射为本地错误文本 | `:78` |

**黑盒边界**：Gitea、RAGFlow、腾讯新闻、微信读书、百度地图等远端 API 的服务端实现不在本仓；本仓只记录上述字面请求键与解包键，远端内部字段与限流策略不可推测，详见 [认知边界声明](../../operations/boundary.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增厂商适配器：在 `src/octop/infra/connectors/gateway/adapters/` 新建模块 → 在 `catalog.json` 的 `connectors` 数组登记 `remote_transport` 与认证头 → 更新 [上下游集成总览](../index.md) 下游注册表 → 补 `tests/unit/connectors` 用例。
- 修改 `tools/call` 参数结构：改 `src/octop/infra/connectors/gateway/protocol.py:41-45` → 同步全部适配器对 `arguments` 的取值 → 更新 [参数组装映射](../topology-and-mapping.md)。
- 调整鉴权头命名：所有适配器与 `src/octop/infra/connectors/builder.py:30` 的 `_mcp_http_headers` 必须一并核对，避免出现两套 `Authorization` 拼装逻辑。
- 排查工具调用失败时按 [错误码字典](../../contracts/error-codes.md) 的 `CONNECTOR_MCP_LOAD_FAILED`、`CONNECTOR_INVALID_CREDENTIALS` 分支定位。
