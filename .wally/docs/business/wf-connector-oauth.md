---
kind: workflow
scope: WF-05-connector-oauth
status: draft
origin: generated
source_paths: [src/octop/api/routers/connectors.py, src/octop/infra/connectors/oauth/registry.py, src/octop/infra/connectors/oauth/mcp.py, src/octop/infra/connectors/catalog.py, src/octop/infra/connectors/crypto.py, src/octop/infra/db/migrations/001_initial.sql, src/octop/infra/errors.py]
symbols: [build_authorize_url, exchange_oauth_code, exchange_authorization_code, register_dynamic_client, encrypt_credentials, _parse_entry]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/oauth-mcp.md, integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# WF-05 · 连接器 OAuth 绑定与 MCP 工具装配

用户把外部 SaaS 连接器绑定到自己的账号：授权跳转 → 回调校验 → 令牌交换 → 凭据加密落库 → Agent 启动时装载 MCP 工具。全程使用 PKCE，凭据不明文落库。逐键字典契约见 [OAuth 与 MCP 下游契约](../integrations/downstream/oauth-mcp.md)，字段映射见 [参数组装映射](../integrations/topology-and-mapping.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
POST /api/connectors/{kind}/oauth/start -> src/octop/api/routers/connectors.py:307 state = secrets.token_urlsafe(24)
  ├─ [目录读取] src/octop/infra/connectors/catalog.py:36 _CATALOG_RESOURCE -> src/octop/infra/connectors/catalog.json:3 connectors[]
  ├─ [元数据发现] src/octop/infra/connectors/oauth/mcp.py:104 fetch_authorization_metadata() -> :116 safe_request GET
  ├─ [可选 DCR] :126 register_dynamic_client() -> :148 POST payload(client_name, redirect_uris, ...)
  ├─ [构造跳转] :156 build_authorize_url() -> :166-177 查询串(response_type, client_id, redirect_uri, state, code_challenge, ...)
  └─ [状态落库] connector_oauth_states 行 (src/octop/infra/db/migrations/001_initial.sql:168)

GET /api/connectors/oauth/callback -> src/octop/api/routers/connectors.py:1746 (code) / :1747 (state)
  ├─ [guard: state 匹配] 不匹配 -> 拒绝，不发令牌请求
  ├─ [exchange] :1792 exchange_oauth_code(code=..., code_verifier=...)
  │    └─ src/octop/infra/connectors/oauth/mcp.py:197 exchange_authorization_code() -> :224 POST token_url
  ├─ [normalize] :281 _normalize_tokens() -> access_token / refresh_token / expires_at / token_type
  ├─ [encrypt] src/octop/infra/connectors/crypto.py:11 encrypt_credentials()
  └─ [persist] connectors.credential_blob / credential_expires_at (src/octop/infra/db/migrations/001_initial.sql:158-160)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 目录解析 | `src/octop/infra/connectors/catalog.py:197`；OAuth 上下文由 `src/octop/infra/connectors/oauth/registry.py:157` 构造 (`_parse_entry`) | `auth_kind`、`mcp_mode`、`oauth_issuer`、`mcp_url`、`oauth_resource`、`oauth_scopes`、`remote_transport` 逐键读取（`:208-229`） | 缺失键按默认降级 | 目录条目转内部字典 |
| state 生成 | `src/octop/api/routers/connectors.py:307` | `secrets.token_urlsafe(24)` | 固定 24 字节随机串 | 写入 `connector_oauth_states.state` |
| HTTPS 强制 | `src/octop/infra/errors.py:73` | `CONNECTOR_OAUTH_HTTPS_REQUIRED` | 非 HTTPS 回调地址拒绝 | 不发起跳转 |
| MCP URL 校验 | `src/octop/infra/errors.py:74`、`:75` | `CONNECTOR_MCP_URL_INVALID` / `CONNECTOR_MCP_HTTPS_REQUIRED` | 非法或明文 URL 拒绝 | 不装配工具 |
| 令牌交换 | `src/octop/infra/connectors/oauth/mcp.py:224` | `data=` 表单 + `timeout=30.0` + `_TOKEN_REQUEST_HEADERS` (`:26`) | `raise_for_status()` 失败 → `ValueError` | 无凭据落库 |
| 条件键 | `src/octop/infra/connectors/oauth/mcp.py:220-223` | `if client_secret` / `if resource` | 缺失时**不写**该键 | 影响下游签名校验 |
| 凭据加密 | `src/octop/infra/connectors/crypto.py:11` | 委托 `PURPOSE_CONNECTOR` 的 Fernet 加解密（`:7`） | 不明文、不回显、不进日志 | BLOB 落库 |
| 绑定冲突 | `src/octop/infra/errors.py:77`、`:78` | `CONNECTOR_NOT_BOUND` / `CONNECTOR_ALREADY_BOUND` | 重复绑定拒绝 | 不覆盖既有凭据 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> unbound: 目录条目可见
    unbound --> pending: 生成 state 与 code_verifier
    pending --> authorized: 回调 code 与 state 校验通过
    authorized --> bound: 令牌交换成功并加密落库
    pending --> rejected: state 不匹配或令牌交换失败
    bound --> refreshing: refresh_access_token (src/octop/infra/connectors/oauth/mcp.py:241)
    refreshing --> bound: 凭据轮换完成
    bound --> unbound: 解绑删除 connector 行
```

- **不可违反的业务不变量**：`connectors` 表对 `(user_id, kind)` 有唯一约束（`src/octop/infra/db/migrations/001_initial.sql:164`），同一用户同一类型只能有一条绑定；子表引用 `instance_id` 公开串。
- **回调免登不变量**：`/api/connectors/oauth/callback` 必须留在 `src/octop/api/deps.py:41` 的 JWT 豁免前缀表中，否则第三方回调会被 401 拦截。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 回调 state 重放 | `src/octop/api/routers/connectors.py:1747` | 与状态行比对，不匹配拒绝；状态行含 `code_verifier`（`src/octop/infra/db/migrations/001_initial.sql:174`） |
| 令牌端点非 2xx | `src/octop/infra/connectors/oauth/mcp.py:233` | 抛 `ValueError`，不写 `credential_blob` |
| 连接未绑定即调用工具 | `src/octop/infra/errors.py:77` | `CONNECTOR_NOT_BOUND` |
| MCP 工具装载失败 | `src/octop/infra/errors.py:79` | `CONNECTOR_MCP_LOAD_FAILED`，Agent 仍可启动但缺该工具 |
| 凭据轮换 | `src/octop/infra/connectors/oauth/mcp.py:241` (`refresh_access_token`) | 用 `refresh_token` 换新令牌，失败保留旧凭据 |
| 撤销令牌 | `src/octop/infra/connectors/qcc.py:161` | QCC 专用 revoke 字典 `client_id`、`token`、`token_type_hint`（`:174-178`） |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 入向参数与权限入口：`src/octop/api/routers/connectors.py:307`、`:1746-1798` 与 [入向接口契约全集](../contracts/api-reference.md)。
2. 目录与字典拼装：`src/octop/infra/connectors/catalog.py:197`、`src/octop/infra/connectors/oauth/mcp.py:213-223`，详见 [OAuth 下游契约](../integrations/downstream/oauth-mcp.md)。
3. 状态与凭据持久化：`src/octop/infra/db/migrations/001_initial.sql:150-177` 与 [领域模型](domain-models/user-config.md)。
4. 错误码与豁免白名单：`src/octop/infra/errors.py:70-80`、`src/octop/api/deps.py:41`、[错误码字典](../contracts/error-codes.md)。
5. 必跑回归：`uv run pytest tests/unit/connectors -q`，并按 [参数组装映射](../integrations/topology-and-mapping.md) 复核新增透传字段的联动链。
