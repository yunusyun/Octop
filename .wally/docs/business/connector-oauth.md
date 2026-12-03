---
kind: workflow
scope: WF-05
status: draft
origin: generated
source_paths: [src/octop/api/routers/connectors.py, src/octop/infra/connectors/oauth/pkce.py, src/octop/infra/connectors/catalog.py, src/octop/infra/connectors/crypto.py, src/octop/infra/errors.py]
symbols: [new_pkce_pair, s256_challenge, ConnectorCatalogEntry, ConnectorRepo, CONNECTOR_OAUTH_HTTPS_REQUIRED, CONNECTOR_MCP_HTTPS_REQUIRED, CONNECTOR_ALREADY_BOUND]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/connectors-mcp-oauth.md, integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# WF-05 · 连接器 OAuth 授权与 MCP 绑定

用户从控制台选择一种连接器（32 种 `kind`），按 `catalog.json` 的 `auth_kind` 走 PKCE OAuth、个人令牌或 API Key，凭据加密落 `ConnectorRepo`，随后 MCP 工具经内部网关暴露给 Agent。目录字段字典见 [`../integrations/downstream/connectors-mcp-oauth.md`](../integrations/downstream/connectors-mcp-oauth.md)。

## 1. 符号级端到端执行调用树

```text
Trigger: GET /api/connectors/catalog (src/octop/api/routers/connectors.py:701)
  -> list_catalog() (src/octop/infra/connectors/catalog.py:264) -> 32 条 ConnectorCatalogEntry

Trigger: POST /api/connectors/oauth/start (:1706) 或 /{kind}/start (:1725)
  -> new_pkce_pair() (src/octop/infra/connectors/oauth/pkce.py:16)
       ├─ verifier = secrets.token_urlsafe(64)
       └─ challenge = s256_challenge(verifier) -> SHA256 + base64url 去 padding (:10-13)
  -> GET /api/connectors/auth/{kind}/authorize-url (:1661) 生成授权 URL
  -> 用户在外部平台确认 -> GET /api/connectors/oauth/callback (:1743)
  -> GET /api/connectors/oauth/pending/{state_id} (:1892) 轮询结果
  -> POST /api/connectors/auth/{kind}/exchange-code (:1675) 换 token
  -> ConnectorRepo 加密持久化 (src/octop/infra/connectors/crypto.py)

Trigger: POST /api/connector-instances (connectors.py:989)
  -> 绑定专家与连接器 -> MCP tools/list / tools/call (protocol.py:15-68)
Trigger: POST /api/connector-instances/{instance_id}/refresh (:1626)
  -> 刷新 OAuth token -> 重新落库
```

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确条件 / 阈值 | 命中分支 | 副作用 |
|---|---|---|---|---|
| 目录查找 | `get_catalog_entry(kind)`（`src/octop/infra/connectors/catalog.py:268`） | `kind` 不在 32 种内 | `CONNECTOR_NOT_FOUND`(404)（`src/octop/infra/errors.py:70`） | 无 |
| HTTPS 前置 | `CONNECTOR_OAUTH_HTTPS_REQUIRED`（`src/octop/infra/errors.py:73`） | 回调非 HTTPS | 400 拒绝 | 无 |
| MCP URL 校验 | `CONNECTOR_MCP_URL_INVALID` / `CONNECTOR_MCP_HTTPS_REQUIRED`（`src/octop/infra/errors.py:74-75`） | URL 非法或非 HTTPS | 400 拒绝 | 无 |
| 重复绑定 | `CONNECTOR_ALREADY_BOUND`(409)（`src/octop/infra/errors.py:78`） | 已绑定同一实例 | 拒绝 | 无 |
| 未绑定调用 | `CONNECTOR_NOT_BOUND`(400)（`src/octop/infra/errors.py:77`） | 工具调用时未绑定 | 拒绝 | 无 |
| 凭据无效 | `CONNECTOR_INVALID_CREDENTIALS`(400)（`src/octop/infra/errors.py:72`） | token 校验失败 | 拒绝 | 无 |
| 远端 MCP 加载失败 | `CONNECTOR_MCP_LOAD_FAILED`(502)（`src/octop/infra/errors.py:79`） | `tools/list` 失败 | 502 | 记录 |
| 需要重新授权 | `CONNECTOR_AUTH_REQUIRED`(409)（`src/octop/infra/errors.py:80`） | token 过期且无法续期 | 引导重授权 | 无 |
| 凭据测试 | `POST /api/connectors/test-credentials`（`src/octop/api/routers/connectors.py:1347`） | 探测失败 | 返回失败详情 | 不落库 |

## 3. 状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> catalog: GET /api/connectors/catalog
    catalog --> pkce_ready: new_pkce_pair
    pkce_ready --> authorized: 外部平台回调
    authorized --> bound: 交换 code + ConnectorRepo 落库
    bound --> tools_ready: MCP tools/list 成功
    bound --> expired: token 过期
    expired --> bound: refresh 刷新
    tools_ready --> [*]
```

- **不可违反的不变量**：PKCE verifier 只在服务端内存短时持有，`challenge` 用 SHA-256（协议哈希，非口令哈希，`src/octop/infra/connectors/oauth/pkce.py:10-13`）；所有凭据经 `ConnectorRepo` + `crypto.py` 加密，禁止明文回显（[`../contracts/configuration.md`](../contracts/configuration.md) 第 4 节）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 | 检测条件 | 保护 / 回滚动作 |
|---|---|---|
| 重复回调 | `state_id` 轮询（`src/octop/api/routers/connectors.py:1892`） | 以 state 关联一次性结果，避免重复换 token |
| 授权中止 | 用户未在外部平台确认 | 保持 `pkce_ready`，可重新 start |
| 刷新失败 | `/refresh`（`src/octop/api/routers/connectors.py:1626`） | 返回错误并保留旧凭据，不写残缺 token |
| 插件频道登记失败 | `refresh_plugin_channels`（`src/octop/infra/server.py:723-744`） | 汇总 `registration_errors` 抛 `PLUGIN_INSTALL_FAILED`，不静默吞掉 |
| 目录解析失败 | `_parse_entry`（`src/octop/infra/connectors/catalog.py:197-235`） | 启动期拒绝非法目录记录 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 `kind`：改 `src/octop/infra/connectors/catalog.json` → 过 `_parse_entry` 校验 → 若属 `mcp_oauth_remote` 更新 `mcp_oauth_remote_kinds()`（`src/octop/infra/connectors/catalog.py:116-125`）→ 补 `api/routers/internal_mcp.py` 组 → `tests/unit/connectors/`。
2. 改 OAuth 参数：`src/octop/infra/connectors/oauth/pkce.py:16-18` → `authorize-url` / `exchange-code` 路由（`src/octop/api/routers/connectors.py:1661-1675`）→ [`../integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md) 场景 C。
3. 改 MCP 方法分发：与 [`../integrations/downstream/connectors-mcp-oauth.md`](../integrations/downstream/connectors-mcp-oauth.md) 第 4 节成对修改，保持 `isError` 帧语义。
4. 必跑回归：`uv run pytest tests/unit/connectors -q`；改目录后另跑 `uv run pytest tests/unit/i18n -q` 校验双语键。
