---
kind: downstream-contract
scope: llm-providers
status: draft
origin: generated
source_paths: [src/octop/infra/agents/providers/reasoning.py, src/octop/api/routers/providers.py, src/octop/infra/db/services.py, .env.example]
symbols: [reasoning_capability, reasoning_request_parameters, sync_provider_preset_models, SealedProviderRepo, resolve_harness_model_route, ProviderRepo]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：LLM / Embedding Provider

Provider 是对话、嵌入、重排、语音模型的外部下游，端点与凭据由控制台或 `config.json` 配置（OpenAI 兼容 API、DashScope、Ollama 等）；本仓不实现模型推理，只负责配置解析、连通性探测、模型解析与请求参数组装。服务端推理实现属黑盒，见 [`../../operations/boundary.md`](../../operations/boundary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 配置存储 | DB `providers` 表，经 `SealedProviderRepo` 加密凭据 | `src/octop/infra/db/services.py:61`、`:102` |
| 预设同步 | `sync_provider_preset_models(provider_repo)` 开机补齐内置模型 | `src/octop/infra/server.py:26`、`:503-507` |
| 模型解析 | `_resolve_harness_model` / `_resolve_harness_model_route` | `src/octop/infra/gateway/process/processor.py:776-862` |
| 推理参数 | `reasoning_request_parameters` | `src/octop/infra/agents/providers/reasoning.py:160` |
| 连通性探测 | `providers/probe.py`、`health.py`、`POST /api/providers/{provider_id}/test` | `src/octop/api/routers/providers.py:760` |
| 常用凭据 | `OPENAI_API_KEY`、`DASHSCOPE_API_KEY`、`OPENAI_BASE_URL`、`OPENAI_MODEL_NAME` | `.env.example:45-46`、`:90-92` |
| 成功判定 | 探测返回可用模型列表；实际推理成功由 harness 流事件判定 | `src/octop/api/routers/providers.py:605`、`:566` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 业务流 | 调用点锚点 |
|---|---|---|---|
| `reasoning_request_parameters` | `GlobalProcessor._resolve_reasoning_overrides` | 每轮模型请求 | `src/octop/infra/agents/providers/reasoning.py:160`、`src/octop/infra/gateway/process/processor.py:863` |
| `sync_provider_preset_models` | `OctopServer._boot_runtime` | 启动装配 | `src/octop/infra/server.py:503-507` |
| `provider_repo` | `SharedServices` | 全局注入 | `src/octop/infra/db/services.py:163-165` |
| `POST /api/providers/fetch-models` | 控制台模型选择 | 列出 OpenAI 兼容模型 | `src/octop/api/routers/providers.py:605` |
| `POST /api/admin/providers/test-draft` | 控制台 | 未保存草稿连通性 | `src/octop/api/routers/providers.py:566` |

## 3. 封装方法总清单

| 序号 | 函数 / 端点 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `reasoning_capability(model_id, ...)` | 本地能力判定 | 读 | 纯函数 | `src/octop/infra/agents/providers/reasoning.py:61` |
| 2 | `reasoning_request_parameters(...)` | 出向请求参数字典 | 读 | 依据模型能力开关 | `src/octop/infra/agents/providers/reasoning.py:160` |
| 3 | `POST /api/providers/fetch-models` | OpenAI 兼容 `/models` | 读 | 探测超时由调用方控制 | `src/octop/api/routers/providers.py:605` |
| 4 | `POST /api/providers/{provider_id}/test` | Provider 端点 | 读 | 禁自动无限重试 | `src/octop/api/routers/providers.py:760` |
| 5 | `POST /api/admin/providers/codex-oauth/start` | ChatGPT OAuth 设备登录 | 读写 | `CODEX_OAUTH_START_FAILED`(502) | `src/octop/api/routers/providers.py:685`、`src/octop/infra/errors.py:58` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 推理请求参数字典（`reasoning_request_parameters`）

`src/octop/infra/agents/providers/reasoning.py:144-160` 先经 `_selected_reasoning` 选中推理档位，再由 `reasoning_request_parameters` 产出附加到 harness 请求的参数字典；`_legacy_adapter`（`:41-59`）为旧模型 id 补 `base_url` 适配，`_string_list`（`:35`）统一把配置值规范为字符串列表。字典键与取值完全取决于模型能力判定结果，调用方按 `**` 透传进 harness `request`，无本仓私有信封。

### 4.2 Provider 持久化配置字典

| 配置键 | 类型 | 约束 | 读取锚点 |
|---|---|---|---|
| `provider_id` | `str` | 唯一，`PROVIDER_NAME_TAKEN`(409) 防重 | `src/octop/infra/errors.py:54` |
| `api_key` / `base_url` / `model` | `str` | 经 `SealedProviderRepo` 加密存储，日志不回显 | `src/octop/infra/db/services.py:102` |
| `preset` 模型槽位 | `str` | 开机 `sync_provider_preset_models` 补齐 | `src/octop/infra/server.py:503-507` |
| `config_json.memory.backend` | `dict` | 记忆后端可与主库分离 | `src/octop/api/common/memory_client.py:1-6` |

### 4.3 下游错误拦截与翻译

| 下游条件 | 本仓错误 | 锚点 |
|---|---|---|
| 模型端点不可用 / 网络错误 | `NETWORK_ERROR`(502) | `src/octop/infra/errors.py:131` |
| Provider 被引用无法删除 | `PROVIDER_REFERENCED`(409) | `src/octop/infra/errors.py:56` |
| 内置本地 Provider 受保护 | `PROVIDER_LOCAL_PROTECTED`(409) | `src/octop/infra/errors.py:57` |
| Token 配额超限 | `TOKEN_QUOTA_EXCEEDED`(403) | `src/octop/infra/errors.py:173` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增推理参数键**：改 `src/octop/infra/agents/providers/reasoning.py:160` → 核对 `GlobalProcessor._resolve_reasoning_overrides`（`src/octop/infra/gateway/process/processor.py:863`）→ 更新 [`../../architecture/core-engine.md`](../../architecture/core-engine.md) 管线 Stage 6 → 跑 `uv run pytest tests/unit/providers -q`。
- **特殊协议陷阱**：凭据必须经 `SealedProviderRepo`（`src/octop/infra/db/services.py:102`），禁止在路由或日志中明文回显；`_setup_logging` 已把 `httpx`/`httpcore` 降到 WARNING 防 URL query 密钥泄漏（`src/octop/infra/server.py:877-881`）。
- **配置联动**：新增 Provider 环境变量时同步 [`../../contracts/configuration.md`](../../contracts/configuration.md) 第 2 节、`.env.example` 与 `deploy/docker/docker-compose.yml:45-68`。
- **外部黑盒**：真实端点、限流与计费不在本仓，禁止据弱命中推测响应字段。
