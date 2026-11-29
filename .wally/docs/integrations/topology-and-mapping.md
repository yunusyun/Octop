---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [src/octop/api/routers/connectors.py, src/octop/infra/connectors/oauth/mcp.py, src/octop/infra/connectors/oauth/registry.py, src/octop/infra/skills/skillhub_market.py, src/octop/infra/voice/adapters.py, src/octop/infra/knowledge/rerank.py, src/octop/infra/bridge/manager.py, src/octop/infra/cloud/tencent.py, src/octop/infra/backup/remote/providers/s3.py]
symbols: [exchange_oauth_code, exchange_authorization_code, _fetch_search_json, transcribe_tencent, _parse_scores, fetch_sts, list_objects_v2]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/oauth-mcp.md, integrations/downstream/skillhub-market.md, integrations/downstream/voice-tencent-cloud.md, integrations/downstream/cloud-bridge.md, integrations/downstream/backup-remote.md, integrations/downstream/model-providers-rerank.md]
---

# 上下游参数组装与字段映射矩阵

专为「上游加字段透传/转换给下游、或下游返回字段回填给上游」需求设计，精确追踪字段在入向 DTO、中间转换函数与下游请求字典之间的变形规则。逐系统完整字典见 [上下游集成总览](index.md) 及其 `downstream/` 子页；本页聚焦跨层键名变化与短路规则。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| OAuth 上下文（三元组映射） | `src/octop/infra/connectors/oauth/registry.py:157` | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| `GET /api/connectors/oauth/callback` | `src/octop/api/routers/connectors.py:1746` | `1. 校验 state` → `2. exchange_oauth_code` (`:1792`) → `3. _normalize_tokens` → `4. 加密落 connector 凭据` | `state` 不匹配立即拒绝，不发起令牌交换 |
| `POST /api/skills/market/search` | `src/octop/infra/skills/skillhub_market.py:148` | `1. 组装 q/limit` → `2. urlopen` → `3. 解包 results[]` → `4. 可选下载 slug` | 任一榜单失败聚合进 `errors` 而非中断全部 |
| `POST /api/voice/*` | `src/octop/infra/voice/adapters.py:159` | `1. 组装腾讯云 payload` → `2. tc3_headers 签名` → `3. httpx.post` → `4. 解包 Response.Result/Audio` | `Response.Error` 存在即失败，不回退到其他供应商 |
| 知识库检索重排 | `src/octop/infra/knowledge/rerank.py:114` | `1. 取 provider 能力槽位` → `2. 组装 rerank 字典` → `3. httpx.post` → `4. _parse_scores 回填` | 返回分数数组长度必须与候选数一致 |
| 云协作连接 | `src/octop/infra/bridge/manager.py:1112` | `1. websockets.connect` → `2. 发 hello` → `3. 等 hello_ack` → `4. 启动心跳` | 未收到 `hello_ack` 不标记 connected |
| 远端备份 | `src/octop/infra/backup/remote/providers/s3.py:106` | `1. 构造 boto3 client` → `2. head_bucket` → `3. upload_file` → `4. list_objects_v2 校验` | `remote_enabled` 无 `remote_backend_id` 时启动期拒绝 |

## 2. 核心场景入向 → 出向字段级映射矩阵（Field-Level Mapping）

### 2.1 场景：连接器 OAuth 授权码换取令牌

#### A. 上游入参字段 → 下游请求字典键映射

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| 回调查询 `code` (`str`) | 原样透传，必填 | `exchange_authorization_code` | `data["code"]` (`str`) | `src/octop/infra/connectors/oauth/mcp.py:215` |
| 回调查询 `state` (`str`) | 与 `connector_oauth_states` 行比对 | `src/octop/api/routers/connectors.py:307` | 授权请求查询 `state` (`str`) | `src/octop/api/routers/connectors.py:1747` |
| `code_verifier` (`str`) | 从 OAuth 状态行取出，不重新生成 | 同上封装 | `data["code_verifier"]` (`str`) | `src/octop/infra/connectors/oauth/mcp.py:218` |
| `redirect_uri` (`str`) | 与授权请求一致，禁止二次变换 | 同上封装 | `data["redirect_uri"]` (`str`) | `src/octop/infra/connectors/oauth/mcp.py:216` |
| `client_id` (`str`) | DCR 返回或手工配置 | 同上封装 | `data["client_id"]` (`str`) | `src/octop/infra/connectors/oauth/mcp.py:217` |
| *(上下文隐式注入)* | 手工配置凭据存在才写 | 同上封装 | `data["client_secret"]` (`str`，条件键) | `src/octop/infra/connectors/oauth/mcp.py:221` |
| *(上下文隐式注入)* | RFC 8707 目标资源存在才写 | 同上封装 | `data["resource"]` (`str`，条件键) | `src/octop/infra/connectors/oauth/mcp.py:223` |
| 常量 | 固定授权码模式 | 同上封装 | `data["grant_type"]` = `"authorization_code"` | `src/octop/infra/connectors/oauth/mcp.py:214` |

#### B. 下游返回字典 → 本仓对象 / 上游出参回填映射

| 下游返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `access_token` (`str`) | 必取，缺失即失败 | 加密后写入 `connectors.credential_blob` | `src/octop/infra/connectors/oauth/mcp.py:236` |
| `expires_in` (`int`) | 转绝对时间戳 | `connectors.credential_expires_at` | `src/octop/infra/connectors/oauth/mcp.py:286`、`:291` |
| `refresh_token` (`str`) | 存在才持久化 | 凭据字典 `refresh_token` | `src/octop/infra/connectors/oauth/mcp.py:290` |
| `token_type` (`str`) | 归一化 | 凭据字典 `token_type` | `src/octop/infra/connectors/oauth/mcp.py:293-294` |

### 2.2 场景：技能搜索、语音转写与重排

| 上游入参字段（类型） | 转换/校验/默认值 | 目标下游与封装方法 | 下游请求字典精确 Key（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `query` (`str`) | 原样 | SkillHub `_fetch_search_json` | 查询参数 `q` (`str`) | `src/octop/infra/skills/skillhub_market.py:155` |
| `limit` (`int`) | 常量上限 | 同上 | 查询参数 `limit` (`int`) | `src/octop/infra/skills/skillhub_market.py:155` |
| `slug` (`str`) | 来自搜索结果条目 | `_download_skillhub_package` | 查询参数 `slug` (`str`) | `src/octop/infra/skills/skillhub_market.py:294` |
| `audio` (`bytes`) | base64 编码 | `transcribe_tencent` | `Data` (`str`) 与 `DataLen` (`int`，原始字节数) | `src/octop/infra/voice/adapters.py:175-176` |
| `mime` (`str`) | 格式映射 | 同上 | `VoiceFormat` (`str`) | `src/octop/infra/voice/adapters.py:174` |
| `language` (`str`) | 英文前缀判断 | 同上 | `EngSerViceType` (`str`，`16k_zh` / `16k_en`) | `src/octop/infra/voice/adapters.py:168-171` |
| `texts` (`list[str]`) | 原样 | rerank | `documents` (`list[str]`) 与 `top_n` = `len(texts)` | `src/octop/infra/knowledge/rerank.py:119-120` |
| `query` (`str`) | 原样 | rerank | `query` (`str`) | `src/octop/infra/knowledge/rerank.py:118` |
| `connection_id` / `display_name` | 从连接行读取 | Bridge `hello` | `connection_id`、`display_name`、`role` 等八键 | `src/octop/infra/bridge/manager.py:1123-1132` |
| `AccessToken` / `Site` / `TraceId` | 云上下文注入 | `fetch_sts` | `{"TraceId","AccessToken","Site"}` | `src/octop/infra/cloud/tencent.py:144` |
| `Bucket` / `Key` | 后端行与对象键 | S3 `list_objects_v2` | `Bucket` (`str`)、`Key` (`str`) | `src/octop/infra/backup/remote/providers/s3.py:228-234` |

## 3. 通用字典拼装模式与短路规则

- **公共信封构造器**：MCP JSON-RPC 成功包络为 `jsonrpc`、`id`、`result`（`src/octop/infra/connectors/gateway/protocol.py:74`），错误包络为 `error{code,message}`（`:78`）；Bridge 通用体帧为 `{"type": frame_type, "id": req_id, **fields}`（`src/octop/infra/bridge/transport.py:433`）。
- **条件键注入模式**：`client_secret`、`resource`、`scope` 均为 `if 值非空:` 才写入的键，缺失时**不写空值**（`src/octop/infra/connectors/oauth/mcp.py:220-223`、`:175-177`），这是最易被误改为必填键的位置。
- **签名与载荷共变**：腾讯云 TC3 签名把整个 payload 纳入签名计算（`src/octop/infra/voice/adapters.py:178-187`），任何字段增删都必须同步签名步骤。
- **前置校验短路**：setup 锁定中间件在首装未完成时对非白名单路径直接返回 503（`src/octop/api/middleware/setup_lockdown.py:42-45`），JWT 中间件对非豁免路径返回 401（`src/octop/api/middleware/jwt_auth.py:44`），下游扇出根本不会发生。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 入向 Schema 新增字段并加校验：改对应 `src/octop/api/routers/` 请求模型 → 核对 [入向接口契约全集](../contracts/api-reference.md)。
2. 中间转换函数提取并映射键名/类型：按本页 §2 表格定位具体封装文件与行号。
3. 下游封装方法写入请求 `dict`：逐系统核对 `integrations/downstream/` 对应契约页的完整键表。
4. 如需回显，更新响应序列化与解包链：`src/octop/infra/connectors/oauth/mcp.py:281` (`_normalize_tokens`)、`src/octop/infra/knowledge/rerank.py:128` (`_parse_scores`)。
5. 更新下游 Mock 夹具并按 [构建与单测映射](../operations/dev-and-test.md) 运行 `make test`，同时复核 [错误码字典](../contracts/error-codes.md) 的翻译分支。
