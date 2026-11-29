---
kind: downstream-contract
scope: model-providers-and-rerank
status: draft
origin: generated
source_paths: [src/octop/infra/knowledge/rerank.py, src/octop/infra/db/migrations/001_initial.sql, src/octop/config.py, pyproject.toml, AGENTS.md]
symbols: [_parse_scores, OctopConfig, DatabaseConfig]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：模型供应商与知识库重排

本仓不实现 LLM 对话循环、嵌入计算与 Agent 工具执行：这些能力由 `octop-harness`、`octop-memory`、`octop-gateway`、`octop-browser` 四个 wheel 依赖提供（`pyproject.toml:24-27`）。本仓唯一字典可核实的出向调用是知识库 **rerank**；模型供应商配置仅落库为 `providers` 行。远端服务端实现不在本仓，见 [认知边界声明](../../operations/boundary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 重排客户端 | `httpx.Client(timeout=_TIMEOUT_SEC)` | `src/octop/infra/knowledge/rerank.py:113` |
| 出向端点 | `POST {provider.base_url}/rerank` | `src/octop/infra/knowledge/rerank.py:114` |
| 鉴权头 | `{"Authorization": "Bearer " + provider.api_key}`，可叠加 `ensure_opencode_session_header` 额外头 | `src/octop/infra/knowledge/rerank.py:105`、`:106-111` |
| 模型供应商表 | `providers(name, kind, base_url, api_key, extra_json, models_json, enabled, ...)` | `src/octop/infra/db/migrations/001_initial.sql:52` |
| 语音供应商表 | `voice_providers(name, kind, capability, base_url, api_key, ...)` | `src/octop/infra/db/migrations/001_initial.sql:66` |
| 凭据安全 | `api_key` 落库，进程配置不回显密码字段 | `src/octop/config.py:165` (`_defaults_for_file` 弹出 `password`) |
| 外部运行时库 | `octop-harness`、`octop-gateway`、`octop-memory`、`octop-browser` | `pyproject.toml:24-27`；`AGENTS.md:44-54` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| 重排打分 | 知识库检索链路 | `src/octop/api/routers/knowledge_bases.py:619` (`rerank_options`) | `src/octop/infra/knowledge/rerank.py:113` |
| `providers` 行读取 | 模型工厂与路由 | `GET /api/providers` | `src/octop/infra/db/services.py:61` (`provider_repo`) |
| `SharedServices` 注入 | 全仓模型能力消费方 | 启动装配 | `src/octop/infra/db/services.py:280` (`build_shared_services`) |
| 外部 harness 调用 | `AgentManager.stream` | [对话轮次流程](../../business/wf-chat-turn.md) | `src/octop/infra/agents/manager.py:2268` |

## 3. 重排请求字典与响应解包契约（Full Dict Schemas）

### 3.1 发往下游的组装字典表（`src/octop/infra/knowledge/rerank.py:114-122`）

```json
{
  "model": "{capability['model']}",
  "query": "{query}",
  "documents": ["{texts}"],
  "top_n": 4
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | — | `capability["model"]`，来自供应商能力槽位 | `:117` |
| `query` | `str` | 必填 | — | 上游检索问题原文 | `:118` |
| `documents` | `list[str]` | 必填 | — | 候选文本数组 `texts` | `:119` |
| `top_n` | `int` | 必填 | `len(texts)` | 候选数量，随文档数动态变化 | `:120` |
| `Authorization` | `str` 头 | 必填 | `Bearer` + `provider.api_key` | 供应商凭据 | `:105` |

### 3.2 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `results[]` | `list[dict]` | 首选路径；兼容 `output.results` | `src/octop/infra/knowledge/rerank.py:128`、`:130-145` |
| `results[].index` | `int` | 还原候选文档下标 | `:130-145` |
| `results[].relevance_score` 或 `score` | `float` | 两种字段名兼容，缺失时兜底 | `:130-145` |
| 解析结果 | `list[float]` | `_parse_scores(payload, len(texts))` 按候选数返回等长分数数组 | `:128` |

`response.raise_for_status()` 位于 `src/octop/infra/knowledge/rerank.py:126`；超时常量 `_TIMEOUT_SEC` 随客户端传入（`:113`）。

## 4. 外部运行时库黑盒边界（Out-of-Repo Black Boxes）

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| `octop-harness`（Agent loop、工具、技能、检查点） | `src/octop/infra/agents/manager.py:2268` | 仅 `stream(agent_id, req)` 调用签名 | 对话循环、工具 schema、模型请求字典 |
| `octop-gateway`（IM 通道协议） | `src/octop/infra/gateway/gateway.py:271` | `Gateway.boot` 装配 | 各 IM 平台协议与媒体上传 |
| `octop-memory`（记忆召回） | `pyproject.toml:25` | wheel 依赖声明 | 记忆表结构与排序实现 |
| `octop-browser`（CDP/DOM） | `pyproject.toml:42` | wheel 依赖声明 | 浏览器会话与截图实现 |
| LLM / 嵌入 / OCR 供应商 | `src/octop/infra/db/migrations/001_initial.sql:52` | `providers` 行的 `base_url`、`api_key`、`models_json` | 请求体字段、限流配额、计费口径 |

按 `AGENTS.md:44-54` 的约定，上述库的行为改动必须落在各自仓库，禁止在 `src/octop/` 复制实现；本仓只负责用户、控制面 DB、HTTP、CLI、仪表盘与 cron 的装配。

## 5. 下游错误码拦截与翻译

| 下游错误 / 条件 | 本仓拦截位置（`路径:行号`） | 转换后的本仓错误码 / 兜底 |
|---|---|---|
| 知识库特性关闭 | `src/octop/infra/errors.py:140` | `KNOWLEDGE_FEATURE_DISABLED` |
| 前置依赖未就绪 | `src/octop/infra/errors.py:141` | `KNOWLEDGE_PREREQUISITES_FAILED` |
| 重排模型未就绪 | `src/octop/infra/errors.py:154` | `KNOWLEDGE_RERANK_NOT_READY` |
| 知识图谱未就绪 | `src/octop/infra/errors.py:155` | `KNOWLEDGE_GRAPH_NOT_READY` |
| 网络异常 | `src/octop/infra/errors.py:131` | `NETWORK_ERROR` |

全量错误码与 HTTP 状态映射见 [错误码字典](../../contracts/error-codes.md)。

## 6. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改重排请求字典：改 `src/octop/infra/knowledge/rerank.py:117-120` → 同步 `_parse_scores`（`:128-145`）对新返回字段的兼容 → 更新 [参数组装映射](../topology-and-mapping.md) → 跑知识库相关单测。
- 新增模型供应商字段：改 `src/octop/infra/db/migrations/001_initial.sql:52` 建表 → 补 `src/octop/infra/db/services.py:61` 仓储映射 → 更新 [领域模型总览](../../business/domain-models/index.md)。
- 升级外部库：改 `pyproject.toml:24-27` 版本钉 → 同步 `uv.lock` → 跑 `make all` 与 [构建与单测映射](../../operations/dev-and-test.md) 的全量回归。
- 特殊协议陷阱：rerank 的 `top_n` 不是固定常量而是 `len(texts)`；返回分数同时兼容 `relevance_score` 与 `score` 两种键名，删掉任一兼容分支都会让部分供应商返回全零。
