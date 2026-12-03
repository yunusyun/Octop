---
kind: component
scope: message-engine
status: draft
origin: generated
source_paths: [src/octop/infra/gateway/process/processor.py, src/octop/infra/gateway/process/harness_request.py, src/octop/infra/gateway/slash/dispatcher.py, src/octop/infra/gateway/slash/catalog.py, src/octop/infra/gateway/hitl/coordinator.py, src/octop/infra/history/projection.py, src/octop/infra/server.py]
symbols: [GlobalProcessor, __call__, iter_turn_chunks, build_harness_request, project_stream, parse_slash, SlashDispatcher, HitlChannelCoordinator, TurnHistoryTracker, Gateway]
upstream: [architecture/index.md, contracts/api-reference.md]
downstream: [business/chat-turn.md, integrations/downstream/octop-harness.md, contracts/error-codes.md]
---

# 消息处理核心引擎（GlobalProcessor）

`message-engine` 把 Web Dashboard、IM 与 Cron 三类入口统一汇聚到 `GlobalProcessor`，负责斜杠命令分发、HITL 审批、模型路由、流投影、历史与用量落库；引擎级不变量是「单进程内全部会话面共享一条处理管道」，端到端流程见 [`business/chat-turn.md`](../business/chat-turn.md)。

## 1. 引擎核心不变量（Hard Invariants）

1. **单入口汇聚不变量**：`OctopServer` 只构造一个 `Gateway`，其 `processor` 注入 `AgentManager` 的团队与 HITL 钩子（`src/octop/infra/server.py:563-569`、`:607-610`）；任何新入口必须复用该 processor，禁止旁路直连 harness。
2. **归属先于执行不变量**：`__call__` 先由 `msg.tenant_id` 取 `agent_row` 并解析 `user_id`（`src/octop/infra/gateway/process/processor.py:911-921`），无 `tenant_id` 立即产出 `error_event` 并 `completed` 返回（`:913-915`）。
3. **短路优先不变量**：HITL 审批命令、`ask_user_question` 待答、自然语言批准短语、普通斜杠命令均在建立新线程前短路返回（`src/octop/infra/gateway/process/processor.py:933-1025`），避免污染会话。
4. **线程键稳定不变量**：`session_key_from_message` 统一生成会话键，`get_or_create_by_key` 保证同会话复用 `thread_id`（`:922`、`:1027-1034`）。

## 2. 核心类型层次与职责表

| 核心符号 | 源码锚点 | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `GlobalProcessor` | `src/octop/infra/gateway/process/processor.py:173-228` | `agent_manager`、`thread_registry`、`_hitl`、`teams`、repo 句柄 | 进程级单例，Gateway 持有 |
| `GlobalProcessor.__call__` | `:906-1035` | `MessageEvent` 异步生成器 | 每条入站消息一次，产出事件流 |
| `iter_turn_chunks` | `:1214` | 仪表盘流块字典 | Dashboard SSE/WS 的底层块源 |
| `_build_dashboard_request` | `:1680` | harness `request` 字典 | 组装模型/MCP/知识库/附件配置 |
| `SlashDispatcher` | `src/octop/infra/gateway/slash/dispatcher.py` | `CATALOG` 元数据 | 斜杠命令分发 |
| `HitlChannelCoordinator` | `src/octop/infra/gateway/hitl/coordinator.py` | 待审批会话策略 | 工具审批与 `ask_user_question` 暂停 |
| `TurnHistoryTracker` | `src/octop/infra/history/projection.py` | 轮次投影 | 版本化消息归档 |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
InboundMessage -> GlobalProcessor.__call__ (src/octop/infra/gateway/process/processor.py:906)
  ├─ [Stage 1: 指标与归属] METRICS.inc("messages_total") (:907-909) + agent_row/user_id (:911-921)
  ├─ [Stage 2: 解析与短路] parse_slash (:926) / HITL_APPROVAL_COMMANDS (:933) / ask_pending (:950)
  ├─ [Stage 3: 命令分发] _dispatcher.handle (:1010-1020) -> SlashSink 事件
  ├─ [Stage 4: 线程与准入] get_or_create_by_key (:1027) + _schedule_auto_thread_title (:1035)
  ├─ [Stage 5: 请求组装] build_harness_request (harness_request.py) -> request dict
  ├─ [Stage 6: 模型与 MCP] _resolve_harness_model_route (:793) + _resolve_turn_mcp_servers (:2016)
  ├─ [Stage 7: 流式执行] iter_turn_chunks (:1214) -> project_stream (stream_project.py)
  └─ [Stage 8: 收尾] _record_turn_usage (:2236) + _record_turn_history (:2265) + _touch_thread_after_turn (:2116)
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务作用 |
|---|---|---|---|
| `CATEGORY_ORDER` | `core/session/media/system/debug` | `src/octop/infra/gateway/slash/catalog.py:16` | `/help` 与控制台分组顺序 |
| `HITL_APPROVAL_COMMANDS` | `approve/reject/pending` | `src/octop/infra/gateway/slash/catalog.py:18` | 命中即走 `_relay_im_approval` 短路 |
| `_MAX_CACHED`（Memory LRU） | `16` | `src/octop/api/common/memory_client.py:54` | 记忆实例缓存淘汰上限 |
| 斜杠命令来源 | `all/im/ui/cli` | `src/octop/infra/gateway/slash/catalog.py:11` | `visible_in` 决定各端可见性 |

## 4. 上下游调用关系

- **上游**：`Gateway`（IM 入站）、`api/routers/chat/routes.py` 与 `ws.py`（Dashboard）、`CronDeliveryService`（定时投递），见 [`async-job-worker.md`](async-job-worker.md)。
- **下游**：`octop-harness`（模型/工具/技能执行，见 [`integrations/downstream/octop-harness.md`](../integrations/downstream/octop-harness.md)）、`SharedServices` 各 repo（落库）、`octop-memory`（记忆，见 [`integrations/downstream/octop-memory.md`](../integrations/downstream/octop-memory.md)）。
- **流协议**：`format_sse` 产出 `event: ...\ndata: ...`（`src/octop/api/routers/chat/sse.py:22-32`），WS 帧结构镜像 harness chunk（`src/octop/api/routers/chat/ws.py:54`）。

## 5. 共变耦合与扩展清单（Agent Co-Change Playbook）

1. 新增斜杠命令：`src/octop/infra/gateway/slash/catalog.py:71` 加 `SlashCommandSpec` → `dispatcher.py` / `handlers/` 注册实现 → `src/octop/i18n/en.json`、`zh.json` 补 `slash.catalog.<name>.*` → 跑 `uv run pytest tests/unit/i18n -q`。
2. 改请求组装字典：`src/octop/infra/gateway/process/harness_request.py` 与 `_build_dashboard_request`（`:1680`）→ 同步 [`integrations/downstream/octop-harness.md`](../integrations/downstream/octop-harness.md) 的请求键表 → `tests/unit/gateway/`。
3. 改流投影：`stream_project.py` 的 `project_stream` 与 `src/octop/api/routers/chat/sse.py:22` 的帧格式必须成对修改，否则前端解析失败。
4. 改归属/准入：`src/octop/infra/gateway/process/processor.py:911-921` 与 [`api-service.md`](api-service.md) 的 `_assert_agent_owner` 同源，两处都要覆盖遗留 `X-Octop-Agent-Id` 头来源。
