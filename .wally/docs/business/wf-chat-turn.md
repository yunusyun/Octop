---
kind: workflow
scope: WF-01-chat-turn
status: draft
origin: generated
source_paths: [src/octop/api/routers/chat/ws.py, src/octop/infra/gateway/process/processor.py, src/octop/infra/gateway/threads.py, src/octop/infra/agents/manager.py, src/octop/infra/gateway/gateway.py, src/octop/infra/errors.py]
symbols: [dashboard_chat_ws, GlobalProcessor.__call__, session_key_from_message, build_harness_request, project_stream, AgentManager.stream, make_key, push_text_from_session]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/model-providers-rerank.md, business/domain-models/agent-thread.md, contracts/error-codes.md]
---

# WF-01 · 对话轮次（WebSocket / IM / CLI 三入口归一）

仪表盘 WebSocket、CLI REPL 与 IM 通道三条入口汇聚到同一 `GlobalProcessor → AgentManager → octop-harness` 管线；最终产物是线程消息投影与向各通道的流式推送。旧版 SSE `POST /api/agents/{aid}/chat/stream` 已被双向 WebSocket 取代，仅 `hitl/resume` 仍用 SSE。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
WS /api/agents/{agent_id}/chat/ws -> src/octop/api/routers/chat/ws.py:54 dashboard_chat_ws(websocket)
  ├─ [Step 1: token 校验] :63 缺 access_token -> close(4001, "missing token")
  ├─ [Step 2: 认证] :69 auth 失败 -> close(4001, "auth: {code}")
  ├─ [Step 3: 桥接分支] :74 bridge_ref 命中 -> _bridge_chat_ws (:311)
  ├─ [Step 4: gateway 就绪] :82 未就绪 -> close(1011, "gateway not ready")
  ├─ [Step 5: accept + 收帧] :95 websocket.accept()；:107-108 循环 receive_text()
  ├─ [Step 6: 会话键] src/octop/infra/gateway/process/processor.py:922 session_key_from_message(msg)
  │    └─ src/octop/infra/gateway/threads.py:44 make_key -> "{aid}:{channel}:{subject}:{chat_type}"
  ├─ [Step 7: 组装 harness 请求] src/octop/infra/gateway/process/processor.py:1087 build_harness_request(...) -> HarnessRequest
  ├─ [Step 8: 核心执行] src/octop/infra/agents/manager.py:2245 stream(agent_id, req)
  │    └─ :2268 _harness_manager.stream(agent_id, req) -> 外部 octop-harness
  ├─ [Step 9: 投影] src/octop/infra/gateway/process/processor.py:1136 project_stream(...) -> ThreadMessage 行 + 帧
  ├─ [Step 10: 中断] src/octop/api/routers/chat/ws.py:193 agent_registry.cancel_stream(agent_id, thread_id)
  └─ [Step 11: 推送] src/octop/infra/gateway/gateway.py:516 push_text_from_session(...)
```

`GlobalProcessor.__call__` 定义于 `src/octop/infra/gateway/process/processor.py:906`，另有 `iter_turn_chunks` (`:1214`) 与 `iter_hitl_resume_chunks` (`:1593`) 两个流式入口；`send_frame` 用 `websocket.send_text` 发送（`src/octop/api/routers/chat/ws.py:97-100`）。

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 连接准入 | `dashboard_chat_ws` (`src/octop/api/routers/chat/ws.py:54`) | 查询参数 `access_token` 缺失 | `close(code=4001, reason="missing token")` (`:63`) | 无写入 |
| 认证 | 同上 | `authenticate_request` 抛 `OctopError` | `close(4001, "auth: " + exc.code.value)` (`:69`) | 无写入 |
| 网关就绪 | 同上 | `app_runtime.gateway is None` | `close(1011, "gateway not ready")` (`:82`) | 无写入 |
| 帧循环 | `send_frame` (`:97`) | `application_state != CONNECTED` | 跳过发送，避免向已断连 WS 写入 (`:98`) | 无写入 |
| 会话键 | `make_key` (`src/octop/infra/gateway/threads.py:44`) | 四段拼装 `agent_id:channel_type:channel_subject_id:channel_chat_type` | 同键复用既有 `thread_id`；不同键新建会话 | `sessions.session_key` UNIQUE (`:117`) |
| 回合互斥 | `src/octop/infra/errors.py:44` | 同一 `thread_id` 已有进行中回合 | `THREAD_TURN_ACTIVE` 拒绝并发回合 | 不写入残缺消息 |
| Agent 忙 | `src/octop/infra/errors.py:47` | Agent 处于不可服务状态 | `AGENT_BUSY` | 不发起 harness 调用 |
| 模型重试 | `src/octop/infra/agents/manager.py:141` | 旧版恢复提示词格式化器 | 仅显式请求时才走 legacy 分支 | 不改变主线 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> connected: WS accept (src/octop/api/routers/chat/ws.py:95)
    connected --> turn_active: 收到 turn 帧
    turn_active --> streaming: harness 开始产出 chunk
    streaming --> projected: project_stream 写线程消息
    projected --> turn_done: turn.end 帧
    turn_active --> rejected: THREAD_TURN_ACTIVE / AGENT_BUSY
    streaming --> cancelled: cancel_stream (src/octop/api/routers/chat/ws.py:193)
    connected --> closed: 连接关闭 (src/octop/api/routers/chat/ws.py:299-308)
```

- **不可违反的业务不变量**：`thread_id` 本身不编码来源，来源由 `chat_sessions` / `threads` 的列记录；线程复用与归档是行更新，不得通过改 `session_key` 实现（`docs/architecture.md:92-94`）。
- **流式协议不变量**：仪表盘回合支持在流中发送 `/compact` 与 slash 命令，因此帧通道必须保持双向；改回单向 SSE 会丢失该能力。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 同一会话并发两个回合 | `src/octop/infra/errors.py:44` (`THREAD_TURN_ACTIVE`) | 拒绝第二个回合，不写半条消息 |
| Agent 未运行 | `src/octop/infra/errors.py:42` (`AGENT_NOT_RUNNING`) | 拒绝调用并提示先启动 Agent |
| 客户端中途断开 | `src/octop/api/routers/chat/ws.py:193` (`cancel_stream`) | 取消 harness 流；`:299-308` 做弱流恢复订阅 |
| 对端回合经云桥接 | `src/octop/api/routers/chat/ws.py:311` (`_bridge_chat_ws`) | 帧改写为 `user_turn`（`src/octop/infra/bridge/peer_turn.py:87`）后复用本地管线 |
| harness 返回异常 | `src/octop/api/app.py:102` 全局异常处理器 | 映射 `INTERNAL_ERROR`，不落残缺线程消息 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 入向参数与权限入口：`src/octop/api/routers/chat/ws.py:54` 与 [入向接口契约全集](../contracts/api-reference.md)。
2. 下游字典拼装与返回解包：`src/octop/infra/gateway/process/processor.py:1087` (`build_harness_request`) 与 `:1136` (`project_stream`)，契约见 [模型供应商与重排](../integrations/downstream/model-providers-rerank.md)。
3. 状态枚举与前端展示同步：`src/octop/infra/gateway/threads.py:44` 与 [领域模型](domain-models/agent-thread.md)、仪表盘帧解析器。
4. 必跑流程闭环回归单测：`uv run pytest tests/unit/gateway tests/unit/agents -q`，异常分支对照 [错误码字典](../contracts/error-codes.md)。
