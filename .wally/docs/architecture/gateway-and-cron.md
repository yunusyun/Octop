---
kind: component
scope: gateway-and-cron
status: draft
origin: generated
source_paths: [src/octop/infra/cron/manager.py, src/octop/infra/cron/delivery.py, src/octop/infra/cron/task_type.py, src/octop/infra/gateway/gateway.py, src/octop/infra/server.py]
symbols: [CronManager, AsyncIOScheduler, CronTaskType, CronDeliveryCommand, Gateway, push_text_from_session]
upstream: [architecture/api-service.md, contracts/configuration.md]
downstream: [architecture/agent-runtime.md, business/wf-cron-delivery.md, operations/runbook-and-observability.md]
---

# 网关入口与定时投递 Worker（APScheduler / IM 汇聚组件）

单进程内没有独立 worker 与消息队列：IM 通道由 `Gateway` 汇聚，定时作业由进程级 `AsyncIOScheduler` 驱动，二者都复用同一 `HarnessProcessor`。本页刻画后台任务全集、执行流与可靠性边界；配置键见 [配置手册](../contracts/configuration.md)，故障定位见 [排障 Runbook](../operations/runbook-and-observability.md)。

## 1. 后台任务类型全集（Job Registry）

| 任务标识（Kind） | 触发源 | 间隔 / 超时阈值（配置键） | 执行主函数（`路径:行号`） | 最终状态 / 产物落点 |
|---|---|---|---|---|
| `text` | APScheduler 到点 / API 立即运行 | `misfire_grace_time=grace` (`src/octop/infra/cron/manager.py:581`)，默认 `300` (`:758`) | `src/octop/infra/cron/delivery.py:115` (`_publish_fixed`) | 固定文案直接投影为线程消息并推送 |
| `agent` | APScheduler 到点 / API 立即运行 | 同上；`DEFAULT_CRON_TASK_TYPE="agent"` (`src/octop/infra/cron/task_type.py:12`) | `src/octop/infra/cron/delivery.py:119` (`_deliver_agent`) | 触发一轮 AI turn 后推送 |
| `script` | APScheduler 到点 | 同上 | `src/octop/infra/cron/delivery.py:117` (`_deliver_script`) | 执行脚本产物后推送 |
| IM 入站消息 | `ChannelManager` 长连接 / Webhook | 通道侧超时由 `octop-gateway` 管理 | `src/octop/infra/gateway/gateway.py:271` (`boot`) | 汇入 [Agent 运行时](agent-runtime.md) |
| 主动关怀推送 | `ProactiveCareScheduler` | `active_hours_start/end` 与间隔见 `src/octop/infra/db/migrations/001_initial.sql:249` | `src/octop/infra/server.py:619` | `care_push_records` 去重记录 |

任务类型字面量集合定义于 `src/octop/infra/cron/task_type.py:9` (`CronTaskType`) 与 `:18` (`_CRON_TASK_TYPES`)；注意 `src/octop/infra/db/migrations/001_initial.sql:106` 的 `CHECK` 约束只列 `'text' | 'agent'`，`script` 是后续运行期扩展，改 DDL 时须对齐两处。

## 2. 执行流与并发控制调用树

```text
CronManager.boot (src/octop/infra/cron/manager.py:107)
  └─ AsyncIOScheduler.start() (src/octop/infra/cron/manager.py:109, 实例创建于 :92)
       └─ job fire -> CronDeliveryCommand -> src/octop/infra/cron/delivery.py:121 run_in_session
            ├─ [lock] session_key 维度串行化，避免同一会话并发改写 thread_id
            ├─ [guard: 归属] src/octop/infra/cron/delivery.py:96 session.user_id != command.user_id -> ValueError
            ├─ [if fresh_thread] :100 -> recovered 空线程复用，否则 reset_by_session_key (:108)
            ├─ [elif pinned] :110 _bind_pinned_thread / [else] :112 _bind_latest_thread
            ├─ [dispatch text] :114 -> _publish_fixed -> 本地化标题 + ThreadMessage 投影
            ├─ [dispatch script] :116 -> _deliver_script
            └─ [dispatch agent] :119 -> _deliver_agent -> 走 AgentManager.stream 全链路
```

`EVENT_JOB_MISSED` 监听器注册于 `src/octop/infra/cron/manager.py:93`，错过触发窗口由 `misfire_grace_time` 决定是补跑还是丢弃。`reload_from_db` (`src/octop/infra/cron/manager.py:117`) 在配置保存后重建作业表，因此 CLI 写入的配置需重启或显式重载才生效。

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> scheduled
    scheduled --> due: APScheduler 到点
    due --> locked: run_in_session 获取会话锁
    locked --> projecting: 绑定 thread_id
    projecting --> delivered: 推送到 dashboard / IM
    locked --> rejected: 归属校验失败或会话不存在
    projecting --> failed: 下游模型超时或投影异常
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| 作业注册与触发 | `AsyncIOScheduler` 进程内实例，`cron/date/interval` 三类触发器 | `src/octop/infra/cron/manager.py:92`；触发器导入见 `src/octop/infra/cron/trigger.py:9` |
| 时区来源 | `config.default_timezone` 传入调度器，默认 `Asia/Shanghai` | `src/octop/infra/server.py:592`；`src/octop/config.py:137` |
| 作业落库 | `cron_jobs` 表含 `last_run_at`、`last_status`、`last_error` | `src/octop/infra/db/migrations/001_initial.sql:96` (`:108-110`) |
| 重启影响边界 | 调度器为内存态，进程重启后由 `reload_from_db` 依据数据库行重建 | `src/octop/infra/cron/manager.py:117` |

## 4. 跨线程 / 队列 / 子进程桥接表

| 投递方符号（`路径:行号`） | 桥接机制 | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `src/octop/infra/server.py:569` (`gateway.boot`) | 同进程异步任务 + WebSocketHub | `src/octop/infra/gateway/process/processor.py:906` (`__call__`) | `InboundMessage` |
| `src/octop/infra/cron/manager.py:575` (`add_job`) | APScheduler 内存作业表 | `src/octop/infra/cron/delivery.py:121` (`run_in_session`) | `CronDeliveryCommand` |
| `src/octop/infra/gateway/gateway.py:516` (`push_text_from_session`) | 会话键回查 + 推送 | `src/octop/infra/gateway/gateway.py:628` (session_key 拼装) | 文本 + 会话键 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增任务类型：改 `src/octop/infra/cron/task_type.py:9` 与 `:18` → 补 `src/octop/infra/cron/delivery.py:114-119` 分发分支 → 若落库需同步 `src/octop/infra/db/migrations/001_initial.sql:106` 的 `CHECK` 约束 → 跑 `uv run pytest tests/unit/cron -q`。
- 修改会话绑定策略：改 `src/octop/infra/cron/delivery.py:100-112` → 复核 [Agent 运行时](agent-runtime.md) 的 `session_key` 拼装 → 更新 [定时任务投递流程](../business/wf-cron-delivery.md)。
- 变更时区或调度默认：改 `src/octop/config.py:137` → 同步 `src/octop/infra/app_config.py:26` 覆盖白名单 → 检查 `src/octop/infra/server.py:592` 传参。
- 排查作业不触发时按 [排障 Runbook](../operations/runbook-and-observability.md) 依次核验调度器状态、作业表重载与会话归属断言。
