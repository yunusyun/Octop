---
kind: api-contract
scope: api-chat-and-agents
status: draft
origin: generated
source_paths: [src/octop/api/routers/chat/routes.py, src/octop/api/routers/chat/history.py, src/octop/api/routers/chat/ws.py, src/octop/api/routers/chat/sse.py, src/octop/api/routers/agents.py, src/octop/api/routers/cron.py, src/octop/api/routers/chat/turn.py]
symbols: [prepare_dashboard_turn, dashboard_chat_ws, format_sse, list_agents, create_agent, start_agent, CronManager, ChatTurnBody]
upstream: [contracts/api-reference.md, business/index.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口分组：Chat / Agents / Cron / Workspace / Memory

本页展开 [`../api-reference.md`](../api-reference.md) 第 2 节中聊天、专家、定时、工作区与记忆组的逐接口契约；执行链详见 [`../../business/chat-turn.md`](../../business/chat-turn.md) 与 [`../../business/agent-lifecycle.md`](../../business/agent-lifecycle.md)。

## 1. 分组协议与公共约定

| 维度 | 规则 | 锚点 |
|---|---|---|
| 前缀 | 多数挂 `/api` 或 `/api/agents`，专家路由统一 `/api/agents/{agent_id}/…` | `src/octop/api/app.py:264-268`、`:276` |
| 鉴权 | `Depends(current_user)` + `_assert_agent_owner`；少数遗留接口读 `X-Octop-Agent-Id` 头 | `src/octop/api/deps.py:221-233`、`AGENTS.md` §7 |
| 节流 | `THREAD_TURN_ACTIVE`(409) 防同线程并发轮次；`AGENT_BUSY`(409) 防记忆维护期写 | `src/octop/infra/errors.py:44`、`:47` |
| 流式 | `text/event-stream`，帧由 `format_sse(event, data)` 产出 | `src/octop/api/routers/chat/sse.py:22-32` |

## 2. 逐接口精确契约表

| 方法 / 路径 | 功能 | 入参与出参要点 | 执行链 / 锚点 | 错误分支 |
|---|---|---|---|---|
| `GET /api/agents/{agent_id}/chat/welcome` | 欢迎快捷卡片 | 出参：卡片列表 | `src/octop/api/routers/chat/routes.py:42` | 404 无 agent |
| `POST /api/agents/{agent_id}/chat/hitl/resume` | HITL 审批恢复（SSE） | 入参：审批决议；出参：`text/event-stream` | `src/octop/api/routers/chat/routes.py:227-234` | 403 越权 |
| `POST /api/agents/{agent_id}/chat/polish` | 提示词润色（兼容别名，`deprecated=True`） | 入参 `PolishBody{text, default_model}`；出参 `{"text": str}` | `src/octop/api/routers/chat/routes.py:296-317` | 归属校验 |
| `WS /api/agents/{agent_id}/chat/ws` | 双向聊天 | query `token`；帧镜像 harness chunk | `src/octop/api/routers/chat/ws.py:54-60` | 关闭码 |
| `GET /api/agents/{agent_id}/threads` | 线程列表 | 出参：线程数组 | `src/octop/api/routers/chat/history.py:223` | 404 |
| `POST /api/agents/{agent_id}/threads` | 新建线程（201） | 入参：标题/元数据；出参 `thread_id` | `src/octop/api/routers/chat/history.py:370` | 409 重名 |
| `GET /api/agents/{agent_id}/threads/{thread_id}/history` | 线程历史 | 出参：消息投影数组 | `src/octop/api/routers/chat/history.py:453` | 404 |
| `GET /api/agents` | 列出专家 | 出参：专家行数组 | `src/octop/api/routers/agents.py:266` | 401 |
| `POST /api/agents` | 创建专家（201） | 入参：名称/模板/MBTI/Provider；出参 `agent_id` | `src/octop/api/routers/agents.py:346` | `AGENT_NAME_TAKEN`(409) / `AGENT_ID_INVALID`(400) / `AGENT_QUOTA_EXCEEDED`(403) |
| `POST /api/agents/{agent_id}/read` | 标记已读（204） | 无 body | `src/octop/api/routers/agents.py:414` | 404 |
| `GET /api/agents/{agent_id}` | 专家详情 | 出参：专家行 + 运行态 | `src/octop/api/routers/agents.py:432` | 404 |
| `PATCH /api/agents/{agent_id}` | 更新专家 | 入参：可改字段 | `src/octop/api/routers/agents.py:456` | 409 / 403 |
| `DELETE /api/agents/{agent_id}` | 删除专家（204） | 级联删工作区与子表 | `src/octop/api/routers/agents.py:532` | 404 |
| `POST /api/agents/{agent_id}/avatar` | 上传头像（201） | multipart 文件 | `src/octop/api/routers/agents.py:547` | `AVATAR_INVALID`(400) / `AVATAR_TOO_LARGE`(413) |
| `GET /api/agents/{agent_id}/avatar` | 读取头像 | 二进制流 | `src/octop/api/routers/agents.py:571` | 404 |
| `DELETE /api/agents/{agent_id}/avatar` | 删除头像（204） | 无 body | `src/octop/api/routers/agents.py:590` | 404 |
| `POST /api/agents/{agent_id}/start` | 启动专家（204） | 无 body | `src/octop/api/routers/agents.py:604` | `AGENT_NOT_FOUND`(404) / `AGENT_BUSY`(409) |
| `POST /api/agents/{agent_id}/stop` | 停止专家（204） | 无 body | `src/octop/api/routers/agents.py:619` | `AGENT_NOT_RUNNING`(409) |
| `POST /api/agents/{agent_id}/reload` | 重载专家（204） | 无 body | `src/octop/api/routers/agents.py:634` | 404 |
| `GET /api/agents/{agent_id}/status` | 运行态 | 出参：运行/空闲/错误 | `src/octop/api/routers/agents.py:649` | 404 |
| `GET /api/cron/settings` | 定时服务器设置 | 出参：时区 | `src/octop/api/routers/cron.py:82` | — |
| `GET /api/agents/{agent_id}/cron` | 任务列表 | 出参：`cron_jobs` 数组 | `src/octop/api/routers/cron.py:113` | 404 |
| `POST /api/agents/{agent_id}/cron` | 创建任务（201） | 入参 `schedule_spec/prompt/session_key/task_type` | `src/octop/api/routers/cron.py:129` | `CRON_TRIGGER_INVALID`(400) |
| `GET /api/agents/{agent_id}/cron/{cron_id}` | 任务详情 | 出参：任务行 | `src/octop/api/routers/cron.py:177` | 404 |
| `PATCH /api/agents/{agent_id}/cron/{cron_id}` | 更新任务 | 入参：调度/提示 | `src/octop/api/routers/cron.py:193` | 400 |
| `DELETE /api/agents/{agent_id}/cron/{cron_id}` | 删除任务（204） | 无 body | `src/octop/api/routers/cron.py:269` | 404 |
| `POST /api/agents/{agent_id}/cron/{cron_id}/run-now` | 立即执行（204） | 无 body | `src/octop/api/routers/cron.py:286` | `CRON_ALREADY_RUNNING`(409) |

`workspace.py`（16 条）、`memory.py`（22 条）、`chat/history.py`（12 条）、`chat/trajectory.py`（5 条）、`chat/share.py`、`file_checkpoints.py`、`workspace_git.py`（11 条）等同组路由的完整路径见各自文件装饰器；参数形态与 [`../../business/domain-models/index.md`](../../business/domain-models/index.md) 的字段字典一致。

## 3. 关键入向 Schema 字典

| Schema / 字段 | 类型 | 必填 / 默认 | 约束与透传去向 | 锚点 |
|---|---|---|---|---|
| `ChatTurnBody.content` | `list[ContentPart]` | 必填 | `content_parts_from_dashboard_turn` 解析成 harness 内容块 | `src/octop/api/routers/chat/turn.py:183` |
| `ChatTurnBody.client_message_id` | `str` | 可选 | 幂等去重键 | `src/octop/api/routers/chat/turn.py:99` |
| `PolishBody.text` / `default_model` | `str` | 必填 / 可选 | 转 `run_text_assist(kind="chat.prompt")` | `src/octop/api/routers/chat/routes.py:296-317` |
| `CronCreateSpec.schedule_spec` / `prompt` / `session_key` / `task_type` | `str` | 必填 / `task_type='agent'` | 写 `cron_jobs` 并 `_schedule` | `src/octop/infra/cron/manager.py:52-74`、`src/octop/infra/db/migrations/001_initial.sql:96-113` |
| `CreateAgent` 请求体 | Pydantic | 名称必填 | 写 `agents` + 工作区种子 | `src/octop/api/routers/agents.py:346` |

## 4. 错误分支与共变修改清单

| 错误码 | 触发条件 | 锚点 |
|---|---|---|
| `THREAD_TURN_ACTIVE`(409) | 同一线程已有在途轮次 | `src/octop/infra/errors.py:44` |
| `AGENT_NOT_FOUND`(404) / `AGENT_NOT_RUNNING`(409) / `AGENT_BUSY`(409) | 专家不存在 / 未运行 / 维护中 | `src/octop/infra/errors.py:39`、`:42`、`:47` |
| `ATTACHMENT_TOO_LARGE`(413) | 上传超过 `max_upload_mb` | `src/octop/infra/errors.py:99` |
| `CRON_TRIGGER_INVALID`(400) / `CRON_ALREADY_RUNNING`(409) | 触发器非法 / 任务在跑 | `src/octop/infra/errors.py:94-95` |

新增或改路由时：`src/octop/api/app.py:246-332` 注册 → [`../api-reference.md`](../api-reference.md) 总表 → 本页契约表 → `src/octop/api/openapi_meta.py` 标签 → `uv run pytest tests/unit/api -q`。`POST /api/agents/{agent_id}/chat/polish` 是已标记 `deprecated=True` 的兼容别名，真正入口为 `/api/text/assist`（`src/octop/api/routers/chat/routes.py:296-317`），改文案润色逻辑勿改错文件；详见 [`../../operations/pitfalls-and-adr.md`](../../operations/pitfalls-and-adr.md)。
