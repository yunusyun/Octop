---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [src/octop/api/routers/chat/turn.py, src/octop/api/routers/chat/sse.py, src/octop/api/routers/chat/ws.py, src/octop/infra/gateway/process/processor.py, src/octop/infra/gateway/slash/catalog.py]
symbols: [prepare_dashboard_turn, build_dashboard_inbound, turn_has_content, content_parts_from_dashboard_turn, GlobalProcessor, iter_turn_chunks, format_sse, dashboard_chat_ws, parse_slash]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/octop-harness.md, business/domain-models/index.md, contracts/error-codes.md]
---

# WF-01 · 聊天轮次端到端流程

一条用户消息从 Dashboard / IM / CLI 进入，经 `GlobalProcessor` 汇聚、组装 harness 请求、流式执行，最终落库并回传 SSE/WS 帧；是最核心的在线链路，组件架构见 [`../architecture/core-engine.md`](../architecture/core-engine.md)。

## 1. 符号级端到端执行调用树

```text
Trigger: POST /api/agents/{agent_id}/chat/... 或 WS /api/agents/{agent_id}/chat/ws
  -> src/octop/api/routers/chat/turn.py:254 prepare_dashboard_turn(...)
     ├─ [Step 1 内容校验] :154 turn_has_content(turn) -> 空则拒绝入站
     ├─ [Step 2 内容解析] :183 content_parts_from_dashboard_turn(turn) -> list[ContentPart]
     ├─ [Step 3 入站构造] :355 build_dashboard_inbound(...) -> InboundMessage
     └─ [Step 4 统一入口] src/octop/infra/gateway/process/processor.py:906 GlobalProcessor.__call__(msg)
          ├─ [guard: tenant_id] :911-915 空 -> MessageEvent.error_event + completed
          ├─ [shortcut: 斜杠/HITL/审批短语] :926-1025 parse_slash / _relay_im_approval / _dispatcher.handle
          ├─ [thread] :1027 get_or_create_by_key(session_key, ...) -> thread_id
          ├─ [request] harness_request.py build_harness_request(...) -> request dict
          ├─ [model/mcp] :793 _resolve_harness_model_route / :2016 _resolve_turn_mcp_servers
          ├─ [stream] :1214 iter_turn_chunks -> project_stream -> SSE/WS 帧
          └─ [commit] :2236 _record_turn_usage + :2265 _record_turn_history + :2116 _touch_thread_after_turn
```

流帧由 `format_sse(event, data)` 产出 `event: …\ndata: …\n\n`（`src/octop/api/routers/chat/sse.py:22-32`），WS 版本 `dashboard_chat_ws` 镜像 harness chunk 线协议（`src/octop/api/routers/chat/ws.py:54-60`）。

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确布尔条件 / 校验规则 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 内容准入 | `turn_has_content`（`src/octop/api/routers/chat/turn.py:154`） | 内容块全部为空 / `client_message_id` 缺失 | 拒绝入站，不建线程 | 无写入 |
| 归属校验 | `require_agent_owner_row`（`src/octop/api/common/agent.py`） | `agent.user_id != user.id` 且非 admin | `FORBIDDEN`(403) 或 `AGENT_NOT_FOUND`(404) | 无写入 |
| 斜杠短路 | `parse_slash` + `HITL_APPROVAL_COMMANDS`（`src/octop/infra/gateway/slash/catalog.py:18`） | 命令为 `approve/reject/pending` | 走 `_relay_im_approval`，`completed()` 直接返回 | 不建新线程 |
| HITL 待答 | `resolve_ask_pending`（`src/octop/infra/gateway/process/processor.py:950-955`） | 存在未答 `ask_user_question` | 把本条消息当作答案注入在途轮次 | 复用原 `thread_id`，记录用量与历史 |
| 自然语言批准 | `_phrase_to_apply`（`:988`） | 命中批准短语 | `_iter_applied_phrase` 应用后返回 | 不建新线程 |
| 普通斜杠 | `_dispatcher.handle`（`:1010`） | `handled == True` | 输出 `SlashSink` 事件后 `completed()` | 不建新线程 |
| 线程复用 | `get_or_create_by_key`（`:1027-1034`） | `session_key` 已存在 | 复用既有 `thread_id` | 追加 `thread_messages` |
| 记忆维护互斥 | `call_memory_rpc` 状态检查（`src/octop/api/common/memory_client.py:165-179`） | `phase ∈ {backing_up,inspecting,cleaning,deduplicating,compacting,draining,validating,backing_up_current,restoring,restarting}` | 抛 `AGENT_BUSY`(409) | 无写入 |
| 标题生成 | `_schedule_auto_thread_title`（`src/octop/infra/gateway/process/processor.py:2141`） | 新线程首条消息 | 后台异步生成标题并推送 | 更新 `threads.title` |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> inbound: 消息到达
    inbound --> shortcut: 斜杠/HITL/审批
    inbound --> threaded: get_or_create_by_key
    threaded --> streaming: iter_turn_chunks
    streaming --> committed: 用量与历史落库
    shortcut --> [*]
    committed --> [*]
    streaming --> failed: 流异常或取消
    failed --> [*]
```

- **不可违反的不变量**：短路分支不得建立或污染 `thread_id`（`src/octop/infra/gateway/process/processor.py:1024-1025` 在 `handled` 后立即 `completed()` 返回）；`cancel_agent_stream`（`:1202`）取消在途流但仍需收尾 `completed()`。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件 | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 同一线程重复提交 | `client_message_id_from_turn`（`src/octop/api/routers/chat/turn.py:99`） | 客户端幂等键去重，不重复建轮次 |
| 线程已有在途轮次 | `THREAD_TURN_ACTIVE`(409)（`src/octop/infra/errors.py:44`） | 拒绝并发第二轮 |
| 流执行异常 | `_stream_error`（`src/octop/infra/gateway/process/processor.py:122`）、`_record_stream_error`（`:2065`） | 产出本地化错误帧并 `_persist_incomplete_turn`（`:2254`）保存未完成轮次 |
| 下游模型不可用 | `log_turn_failure` / `log_failed_tool_results`（`:94`） | 记录失败工具结果，不写残缺最终答案 |
| SSE 断连 | `close_event_stream`（`src/octop/infra/gateway/process/processor.py:974`） | `finally` 中关闭事件流，避免悬挂生成器 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改入向 Schema：`src/octop/api/routers/chat/turn.py:50-253` 与 `chat/models.py` → 同步 [`../contracts/api-reference.md`](../contracts/api-reference.md) 的 chat 分组页。
2. 改请求组装：`harness_request.py` 与 `_build_dashboard_request`（`src/octop/infra/gateway/process/processor.py:1680`）→ 更新 [`../integrations/downstream/octop-harness.md`](../integrations/downstream/octop-harness.md) 请求键表 → `tests/unit/gateway/`。
3. 改流帧格式：`stream_project.py` 与 `src/octop/api/routers/chat/sse.py:22-32` 必须成对，并核对 `dashboard/src/api/modules/agentChat.ts` 的解析。
4. 必跑回归：`uv run pytest tests/unit/gateway tests/unit/api -q`；改斜杠命令另跑 `tests/unit/i18n -q`。
