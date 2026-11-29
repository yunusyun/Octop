---
kind: workflow
scope: WF-06-knowledge-rag
status: draft
origin: generated
source_paths: [src/octop/api/routers/knowledge_bases.py, src/octop/infra/knowledge/rerank.py, src/octop/infra/db/migrations/005_shared_experts_sso_knowledge.sql, src/octop/infra/errors.py, src/octop/config.py]
symbols: [capability, rerank_options, create_base, _parse_scores, KNOWLEDGE_FEATURE_DISABLED]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/model-providers-rerank.md, business/domain-models/index.md, contracts/error-codes.md]
---

# WF-06 · 知识库检索重排与能力门禁

知识库特性由能力开关控制；管理员启用并配置嵌入/重排模型后，用户可创建知识库、导入文档，检索链路对候选文本调用外部 rerank 供应商并返回按分数排序的结果。嵌入、OCR 与图谱抽取的具体实现由外部库承担，本仓只编排与门禁，见 [模型供应商与重排契约](../integrations/downstream/model-providers-rerank.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
GET /capability -> src/octop/api/routers/knowledge_bases.py:522 capability()
  ├─ [guard: 特性开关] KNOWLEDGE_FEATURE_DISABLED (src/octop/infra/errors.py:140) -> 拒绝
  ├─ [guard: 前置依赖] KNOWLEDGE_PREREQUISITES_FAILED (:141) / _RESTART_REQUIRED (:142) -> 拒绝或提示重启
  └─ 返回可用能力集合

GET /embedding-options -> :566 / GET /ocr-options -> :589 / GET /rerank-options -> :620 / GET /graph-options -> :637
PUT /feature -> :652 put_feature() 持久化开关
POST "" -> :816 create_base() -> knowledge_bases 行 (src/octop/infra/db/migrations/005_shared_experts_sso_knowledge.sql:107)

检索链路 -> src/octop/infra/knowledge/rerank.py:113 httpx.Client(timeout=_TIMEOUT_SEC)
  ├─ [assemble] :117-122 {"model": capability["model"], "query": query, "documents": texts, "top_n": len(texts)}
  ├─ [outbound] :114 client.post(f"{provider.base_url.rstrip('/')}/rerank", headers, json=...)
  ├─ [guard] :126 response.raise_for_status()
  └─ [unpack] :128 _parse_scores(payload, len(texts)) -> list[float] 等长分数数组
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 特性门禁 | `src/octop/infra/errors.py:140` | `KNOWLEDGE_FEATURE_DISABLED` | 拒绝所有知识库接口 | 无写入 |
| 前置依赖 | `src/octop/infra/errors.py:141`、`:142` | 依赖未安装或需重启 | 拒绝 / 提示重启 | 不改开关 |
| 数量上限 | `src/octop/infra/errors.py:147`、`:145` | `KNOWLEDGE_BASE_LIMIT` / `KNOWLEDGE_DOC_LIMIT` | 超限拒绝创建 | 无写入 |
| 文档体积 | `src/octop/infra/errors.py:146` | `KNOWLEDGE_DOC_TOO_LARGE` | 拒绝导入 | 无写入 |
| 名称规则 | `src/octop/infra/errors.py:149`、`:150` | `KNOWLEDGE_NAME_TAKEN` / `KNOWLEDGE_NAME_INVALID` | 拒绝创建或改名 | 无写入 |
| 重排就绪 | `src/octop/infra/errors.py:154` | `KNOWLEDGE_RERANK_NOT_READY` | 降级为不重排或拒绝检索 | 不写残缺结果 |
| 图谱就绪 | `src/octop/infra/errors.py:155` | `KNOWLEDGE_GRAPH_NOT_READY` | 跳过图谱增强 | 不改文档 |
| 本地 ONNX 下载 | `src/octop/api/routers/knowledge_bases.py:751`、`:764`、`:771`、`:789` | 下载、状态轮询、激活、探测四步 | 未激活不可用 | 本地模型文件 |
| 返回解析兼容 | `src/octop/infra/knowledge/rerank.py:130-145` | `results[]` 与 `output.results`；`relevance_score` 与 `score` | 任一命名均可解包 | 等长分数数组 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> disabled: 特性开关关闭
    disabled --> enabled: PUT /feature (src/octop/api/routers/knowledge_bases.py:652)
    enabled --> prereq_failed: 前置依赖未就绪
    enabled --> ready: 能力探测通过
    ready --> base_created: create_base (src/octop/api/routers/knowledge_bases.py:816)
    base_created --> documents: 导入文档
    documents --> reranked: _parse_scores 成功
    reranked --> degraded: KNOWLEDGE_RERANK_NOT_READY
```

- **不可违反的业务不变量**：`_parse_scores` 返回的分数数组长度必须等于候选 `texts` 长度（`src/octop/infra/knowledge/rerank.py:128`），否则排序下标越界；`top_n` 由 `len(texts)` 动态计算，不是固定常量。
- **降级不变量**：重排模型未就绪时以 `KNOWLEDGE_RERANK_NOT_READY` 明确标记降级，禁止把全零分数伪装成有效排序结果。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 知识库移动冲突 | `src/octop/infra/errors.py:151`、`:152`、`:153` | `KNOWLEDGE_MOVE_INVALID` / `MOVE_BUSY` / `MOVE_NAME_TAKEN` 拒绝并发移动 |
| 重排供应商超时 | `src/octop/infra/knowledge/rerank.py:113` | `httpx.Client(timeout=_TIMEOUT_SEC)` 限时，异常不写残缺结果 |
| 返回字段命名不一致 | `src/octop/infra/knowledge/rerank.py:130-145` | 同时兼容 `relevance_score` 与 `score` |
| 权限越界 | `src/octop/infra/errors.py:144` | `KNOWLEDGE_FORBIDDEN` 拒绝跨用户访问 |
| 未知文档类型 | `src/octop/infra/errors.py:148` | `KNOWLEDGE_UNSUPPORTED_TYPE` 拒绝导入 |
| 配置来源 | `src/octop/config.py:596` (`load_config`) | 能力开关与模型槽位持久化，重启后重建 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 入向参数与权限入口：`src/octop/api/routers/knowledge_bases.py:522-816` 全组端点与 [入向接口契约全集](../contracts/api-reference.md)。
2. 请求字典与解包：`src/octop/infra/knowledge/rerank.py:117-122`、`:128-145`，详见 [模型供应商与重排契约](../integrations/downstream/model-providers-rerank.md)。
3. 表结构与字段：`src/octop/infra/db/migrations/005_shared_experts_sso_knowledge.sql:107`、`:132` 与 [领域模型总览](domain-models/index.md)。
4. 错误码与配置：`src/octop/infra/errors.py:140-155`、[错误码字典](../contracts/error-codes.md)、[配置手册](../contracts/configuration.md)。
5. 必跑回归：`uv run pytest tests/unit/knowledge -q`，能力门禁变更另跑对应集成用例。
