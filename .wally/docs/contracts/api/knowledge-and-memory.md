---
kind: api-contract
scope: knowledge-memory-api
status: draft
origin: generated
source_paths: [src/octop/api/routers/knowledge_bases.py, src/octop/api/routers/internal_mcp.py, src/octop/api/routers/memory.py]
symbols: [capability, create_base, handle_mcp_request, memory_router, search]
upstream: [contracts/api-reference.md, INDEX.md]
downstream: [contracts/error-codes.md, contracts/configuration.md]
---

# 知识库、记忆与内部 MCP 入向接口契约

本组覆盖知识库能力门禁与文档管理、六组记忆端点、内部 MCP 网关、决策与搜索。端点数在本仓最密集：`knowledge_bases.py` 38 个、`internal_mcp.py` 24 个、`memory.py` 22 个。逐接口协议见 [入向接口契约全集](../api-reference.md)，能力门禁流程见 [知识库检索重排](../../business/wf-knowledge-rag.md)。

## 1. 公共协议、鉴权与响应包络

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 能力门禁 | `KNOWLEDGE_FEATURE_DISABLED` 时全组拒绝 | `src/octop/infra/errors.py:140` |
| 重排字典 | `model`、`query`、`documents`、`top_n` | `src/octop/infra/knowledge/rerank.py:117-122` |
| MCP JSON-RPC | 入向读 `method`、`id`、`params`，`tools/call` 读 `name`、`arguments` | `src/octop/infra/connectors/gateway/protocol.py:21-23`、`:41-45` |
| 返回包络 | `_ok` 为 `jsonrpc`、`id`、`result`；`_err` 为 `error{code,message}` | `src/octop/infra/connectors/gateway/protocol.py:74`、`:78` |
| 凭据安全 | `provider.api_key` 不回显、不进日志 | `src/octop/config.py:165` |

## 2. 全量入向端点索引（本组 126 个）

> 最终路径 = `src/octop/api/app.py:246-332` 挂载表中该模块的前缀 + 下表声明路径；本表逐条列出，不做省略。

| 路由文件 | 行号 | 方法 | 声明路径 | 鉴权级别 | 执行模式 |
|---|---|---|---|---|---|
| `src/octop/api/routers/codex_memory_review.py:39` | `39` | `POST` | `/memory-mcp/codex-config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/codex_memory_review.py:48` | `48` | `POST` | `/memory-mcp/codex-review` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/decision.py:179` | `179` | `GET` | `/settings/decision` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/decision.py:188` | `188` | `PUT` | `/settings/decision` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/decision.py:227` | `227` | `POST` | `/settings/decision/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/decision.py:251` | `251` | `GET` | `/settings/decision/laya` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/decision.py:259` | `259` | `POST` | `/settings/decision/laya/install` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/decision.py:278` | `278` | `POST` | `/settings/decision/laya/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/decision.py:287` | `287` | `POST` | `/settings/decision/laya/stop` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:50` | `50` | `POST` | `/internal/mcp/{kind}/{instance_id}` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:99` | `99` | `GET` | `/internal/mcp/{kind}/{instance_id}` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:136` | `136` | `DELETE` | `/internal/mcp/{kind}/{instance_id}` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:172` | `172` | `POST` | `/internal/mcp/knowledge` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:211` | `211` | `GET` | `/internal/mcp/knowledge` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:236` | `236` | `DELETE` | `/internal/mcp/knowledge` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:245` | `245` | `POST` | `/internal/mcp/agents` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:279` | `279` | `GET` | `/internal/mcp/agents` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:300` | `300` | `DELETE` | `/internal/mcp/agents` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:344` | `344` | `POST` | `/internal/mcp/cron` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:364` | `364` | `GET` | `/internal/mcp/cron` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:371` | `371` | `DELETE` | `/internal/mcp/cron` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:389` | `389` | `POST` | `/internal/mcp/memory` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:413` | `413` | `GET` | `/internal/mcp/memory` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:420` | `420` | `DELETE` | `/internal/mcp/memory` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:429` | `429` | `POST` | `/internal/mcp/plugins` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:459` | `459` | `GET` | `/internal/mcp/plugins` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:466` | `466` | `DELETE` | `/internal/mcp/plugins` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:475` | `475` | `POST` | `/internal/mcp/files` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:508` | `508` | `GET` | `/internal/mcp/files` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:529` | `529` | `DELETE` | `/internal/mcp/files` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:550` | `550` | `POST` | `/internal/mcp/team-workspace` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:610` | `610` | `GET` | `/internal/mcp/team-workspace` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/internal_mcp.py:631` | `631` | `DELETE` | `/internal/mcp/team-workspace` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:522` | `522` | `GET` | `/capability` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:530` | `530` | `PUT` | `/advanced-settings` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:565` | `565` | `GET` | `/embedding-options` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:588` | `588` | `GET` | `/ocr-options` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:619` | `619` | `GET` | `/rerank-options` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:636` | `636` | `GET` | `/graph-options` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:652` | `652` | `PUT` | `/feature` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:751` | `751` | `POST` | `/onnx-download` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:764` | `764` | `GET` | `/onnx-download-status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:771` | `771` | `POST` | `/onnx-activate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:789` | `789` | `POST` | `/onnx-test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:802` | `802` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:815` | `815` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:856` | `856` | `GET` | `/default-open` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:873` | `873` | `GET` | `/{kb_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:893` | `893` | `PATCH` | `/{kb_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:936` | `936` | `DELETE` | `/{kb_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:958` | `958` | `POST` | `/{kb_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1002` | `1002` | `GET` | `/{kb_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1022` | `1022` | `DELETE` | `/{kb_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1052` | `1052` | `GET` | `/{kb_id}/documents` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1076` | `1076` | `POST` | `/{kb_id}/folders` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1099` | `1099` | `POST` | `/{kb_id}/documents/text` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1130` | `1130` | `POST` | `/{kb_id}/documents` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1171` | `1171` | `GET` | `/{kb_id}/documents/{doc_id}/chunks` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1192` | `1192` | `GET` | `/{kb_id}/documents/{doc_id}/preview` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1213` | `1213` | `GET` | `/{kb_id}/documents/{doc_id}/file` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1245` | `1245` | `GET` | `/{kb_id}/documents/{doc_id}/content` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1266` | `1266` | `PUT` | `/{kb_id}/documents/{doc_id}/content` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1295` | `1295` | `POST` | `/{kb_id}/documents/{doc_id}/rename` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1322` | `1322` | `POST` | `/{kb_id}/documents/{doc_id}/move` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1359` | `1359` | `DELETE` | `/{kb_id}/documents/{doc_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1381` | `1381` | `POST` | `/{kb_id}/documents/{doc_id}/reindex` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1406` | `1406` | `POST` | `/{kb_id}/reindex` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1437` | `1437` | `GET` | `/{kb_id}/graph` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1466` | `1466` | `GET` | `/{kb_id}/graph/entity` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1488` | `1488` | `POST` | `/{kb_id}/graph/build` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/knowledge_bases.py:1518` | `1518` | `DELETE` | `/{kb_id}/graph` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:352` | `352` | `POST` | `/agents/{agent_id}/memory/atoms/list` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:373` | `373` | `POST` | `/agents/{agent_id}/memory/raw_events/list` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:394` | `394` | `POST` | `/agents/{agent_id}/memory/entities/list` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:415` | `415` | `POST` | `/agents/{agent_id}/memory/episodes/list` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:436` | `436` | `POST` | `/agents/{agent_id}/memory/journal/list` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:457` | `457` | `POST` | `/agents/{agent_id}/memory/candidates/list` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:483` | `483` | `GET` | `/agents/{agent_id}/memory/raw_events/{event_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:504` | `504` | `GET` | `/agents/{agent_id}/memory/candidates/{candidate_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:525` | `525` | `GET` | `/agents/{agent_id}/memory/atoms/{atom_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:546` | `546` | `GET` | `/agents/{agent_id}/memory/entities/{entity_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:567` | `567` | `GET` | `/agents/{agent_id}/memory/episodes/{episode_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:593` | `593` | `GET` | `/agents/{agent_id}/memory/stats/counts` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:613` | `613` | `GET` | `/agents/{agent_id}/memory/stats/growth` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:634` | `634` | `GET` | `/agents/{agent_id}/memory/stats/atom_kinds` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:654` | `654` | `GET` | `/agents/{agent_id}/memory/journal/recent` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:680` | `680` | `POST` | `/agents/{agent_id}/memory/candidates/{candidate_id}:promote` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:701` | `701` | `POST` | `/agents/{agent_id}/memory/candidates/{candidate_id}:reject` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:724` | `724` | `POST` | `/agents/{agent_id}/memory/atoms/{atom_id}:deprecate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:747` | `747` | `POST` | `/agents/{agent_id}/memory/atoms` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:775` | `775` | `POST` | `/agents/{agent_id}/memory/atoms/{atom_id}:replace` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:970` | `970` | `GET` | `/agents/{agent_id}/memory/extract-config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory.py:987` | `987` | `PUT` | `/agents/{agent_id}/memory/extract-config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_defaults.py:74` | `74` | `GET` | `/settings/memory-defaults` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_defaults.py:85` | `85` | `PUT` | `/settings/memory-defaults` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_mcp.py:208` | `208` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_mcp.py:232` | `232` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_mcp.py:263` | `263` | `PATCH` | `/{token_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_mcp.py:290` | `290` | `POST` | `/{token_id}/rotate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_mcp.py:320` | `320` | `DELETE` | `/{token_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_mcp.py:363` | `363` | `GET` | `/{token_id}/codex-model` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_mcp.py:376` | `376` | `PUT` | `/{token_id}/codex-model` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_mcp.py:402` | `402` | `GET` | `/{token_id}/codex-status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_portable.py:98` | `98` | `GET` | `/memory/portable/sources` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_portable.py:123` | `123` | `POST` | `/agents/{agent_id}/memory/portable/pack` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_portable.py:198` | `198` | `POST` | `/agents/{agent_id}/memory/portable/adopt` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_portable.py:253` | `253` | `POST` | `/agents/{agent_id}/memory/portable/doctor` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:171` | `171` | `GET` | `/session` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:181` | `181` | `POST` | `/session` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:196` | `196` | `DELETE` | `/session` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:259` | `259` | `GET` | `/terminal/install.sh` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:272` | `272` | `GET` | `/spaces` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:281` | `281` | `GET` | `/tokens` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:290` | `290` | `POST` | `/tokens` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:300` | `300` | `POST` | `/tokens/{token_id}/rotate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:310` | `310` | `DELETE` | `/tokens/{token_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:320` | `320` | `GET` | `/clients` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:329` | `329` | `GET` | `/binding/{agent_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_sharing.py:342` | `342` | `POST` | `/binding` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_storage.py:142` | `142` | `GET` | `/backups` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_storage.py:162` | `162` | `DELETE` | `/backups` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_storage.py:185` | `185` | `POST` | `/restore` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_storage.py:212` | `212` | `GET` | `/check` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_storage.py:232` | `232` | `GET` | `/maintenance` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/memory_storage.py:246` | `246` | `POST` | `/maintenance` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/search.py:39` | `39` | `POST` | `/{provider_id}/test` | JWT + 行级归属 | 同步 JSON |

## 3. 分组执行特征与边界

`src/octop/api/routers/knowledge_bases.py:522` 的能力探针、`:565` 嵌入选项、`:588` OCR 选项、`:619` 重排选项、`:636` 图谱选项、`:652` 特性开关、`:751-790` 的本地 ONNX 下载/轮询/激活/探测、`:802` 列表与 `:815` 创建构成完整能力链。内部 MCP 端点属于 `src/octop/api/deps.py:41` 的免登前缀例外，其调用链见 [厂商网关契约](../../integrations/downstream/connector-gateway.md)。记忆服务本体在外部 `octop-memory` 库，本仓只提供管理代理与专家绑定。

## 4. 错误分支与包络

| 错误码 | 状态码 | 精确触发条件 | 产出位置（`路径:行号`） |
|---|---|---|---|
| `KNOWLEDGE_FEATURE_DISABLED` | `403` | 特性开关关闭 | `src/octop/infra/errors.py:140` |
| `KNOWLEDGE_DOC_TOO_LARGE` | `413` | 文档超限 | `src/octop/infra/errors.py:146` |
| `KNOWLEDGE_RERANK_NOT_READY` | `503` | 重排模型未就绪 | `src/octop/infra/errors.py:154` |
| `KNOWLEDGE_GRAPH_NOT_READY` | `503` | 图谱未就绪 | `src/octop/infra/errors.py:155` |
| `CONNECTOR_MCP_LOAD_FAILED` | `502` | MCP 工具装载失败 | `src/octop/infra/errors.py:79` |

全量错误码与 HTTP 状态映射字典见 [错误码字典](../error-codes.md)，环境变量与开关见 [配置手册](../configuration.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增知识库端点：改 `src/octop/api/routers/knowledge_bases.py` 并补 `src/octop/api/openapi_meta.py` 标签 → 同步 [知识库检索重排](../../business/wf-knowledge-rag.md) 的流程页 → 更新 [入向接口契约全集](../api-reference.md)。
2. 修改重排字典：改 `src/octop/infra/knowledge/rerank.py:117-122` → 同步 `:128-145` 解包兼容分支 → 更新 [模型供应商契约](../../integrations/downstream/model-providers-rerank.md)。
3. 调整 MCP 协议字段：改 `src/octop/infra/connectors/gateway/protocol.py:21-45` → 核对 [参数组装映射](../../integrations/topology-and-mapping.md) 与全部适配器。
4. 必跑回归：`uv run pytest tests/unit/knowledge tests/unit/connectors -q`，错误码对照 [错误码字典](../error-codes.md)。

本组共 126 个端点，覆盖 11 个路由模块；任何路径或方法变更都必须同步 [入向接口契约全集](../api-reference.md) 的总表与 [源码反向索引](../../INDEX.md)。
