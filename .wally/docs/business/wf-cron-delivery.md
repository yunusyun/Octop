---
kind: workflow
scope: WF-04-cron-delivery
status: draft
origin: generated
source_paths: [src/octop/infra/cron/manager.py, src/octop/infra/cron/delivery.py, src/octop/infra/cron/task_type.py, src/octop/infra/db/migrations/001_initial.sql, src/octop/config.py, src/octop/infra/errors.py]
symbols: [CronManager, CronTaskType, CronDeliveryCommand, run_in_session, _publish_fixed, _deliver_agent, _deliver_script]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [architecture/gateway-and-cron.md, business/domain-models/agent-thread.md, contracts/configuration.md]
---

# WF-04 · 定时作业投递与会话绑定

APScheduler 进程内调度器到点后，把 `cron_jobs` 行转成投递命令，在会话锁内绑定线程并按 `task_type` 分发到固定文案、AI 回合或脚本执行，最终推送到仪表盘或 IM 通道。无外部消息队列，重启后作业由数据库行重建。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
APScheduler fire -> src/octop/infra/cron/manager.py:107 boot() -> :109 _scheduler.start()
  └─ job -> CronDeliveryCommand -> src/octop/infra/cron/delivery.py:121 run_in_session(agent_id, session_key, _locked)
       ├─ [guard: 会话存在] :95 require_session(agent_id, session_key)
       ├─ [guard: 归属] :96-99 session.user_id != command.user_id -> raise ValueError
       ├─ [if fresh_thread] :100-108 空线程复用，否则 reset_by_session_key(:108)
       ├─ [elif pinned] :110 _bind_pinned_thread(session_key, pinned)
       ├─ [else] :112 _bind_latest_thread(session_key)
       ├─ [dispatch text] :114 -> :115 _publish_fixed() -> :127 投影 ThreadMessage + 本地化标题
       ├─ [dispatch script] :116 -> :117 _deliver_script()
       ├─ [dispatch agent] :118-119 -> _deliver_agent() -> AgentManager.stream 全链路
       └─ [return] :121 会话锁释放，回写 cron_jobs.last_status / last_error
```

触发器集合 `cron` / `date` / `interval` 定义于 `src/octop/infra/cron/trigger.py:9-12`；`misfire_grace_time` 在 `src/octop/infra/cron/manager.py:581` 取作业级 `grace`，默认 `300` 秒（`:758`）。

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 调度器启动 | `src/octop/infra/cron/manager.py:107` | `boot()` 且 `_scheduler.start()` (`:109`) | 未 boot 则作业不触发 | 内存作业表 |
| 时区 | `src/octop/infra/server.py:592` | `timezone=config.default_timezone` | 默认 `Asia/Shanghai`（`src/octop/config.py:137`） | 影响触发时刻 |
| 作业类型合法性 | `src/octop/infra/cron/task_type.py:31-33` | 值不在 `_CRON_TASK_TYPES` (`:18`) | 拒绝写入 | 不改 `cron_jobs` |
| DDL 约束 | `src/octop/infra/db/migrations/001_initial.sql:106` | `CHECK (task_type IN ('text', 'agent'))` | SQLite 层拒绝 `script` 之外的非法值 | 无写入 |
| 会话归属 | `src/octop/infra/cron/delivery.py:96` | `session.user_id != command.user_id` | 抛 `ValueError`（`:97-99`） | 不投递 |
| 新线程判定 | `src/octop/infra/cron/delivery.py:107` | `recovered is None or recovered.last_active > 0` | 真则 `reset_by_session_key` (`:108`) | 重置 `sessions.thread_id` |
| 错过触发窗口 | `src/octop/infra/cron/manager.py:93` (`EVENT_JOB_MISSED` 监听) | `elapsed > misfire_grace_time` | 丢弃而非补跑 | 记录 `last_error` |
| 触发器非法 | `src/octop/infra/errors.py:94` | `CRON_TRIGGER_INVALID` | 拒绝保存作业 | 无写入 |
| 已在运行 | `src/octop/infra/errors.py:95` | `CRON_ALREADY_RUNNING` | 拒绝并发立即运行 | 不重复投递 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> enabled: cron_jobs.enabled=1 (src/octop/infra/db/migrations/001_initial.sql:107)
    enabled --> scheduled: reload_from_db (src/octop/infra/agents/manager.py:117)
    scheduled --> due: APScheduler 到点
    due --> locked: run_in_session 获取会话锁
    locked --> delivered: 投影 + 推送成功
    locked --> failed: 归属校验或下游异常
    delivered --> enabled: 回写 last_run_at / last_status
    failed --> enabled: 回写 last_error
```

- **不可违反的业务不变量**：`cron_jobs.session_key` 必须指向该 `user_id` 拥有的会话（`src/octop/infra/cron/delivery.py:96`），否则投递直接抛错；`task_type` 的列约束与运行期枚举必须保持一致。
- **可靠性边界**：调度器是内存态，`reload_from_db`（`src/octop/infra/cron/manager.py:117`）在启动时依据 `cron_jobs` 行重建，进程重启不会丢失已落库的作业定义。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 同一会话并发两个作业 | `src/octop/infra/cron/delivery.py:121` (`run_in_session`) | 会话键维度串行化，避免并发改写 `thread_id` |
| `fresh_thread` 与恢复线程竞争 | `:100-108` | 仅当恢复线程仍为空才复用，否则重置会话 |
| 固定文案推送本地化失败 | `:137-144` (`resolve_user_locale` + `tr`) | 按用户 locale 取文案，键缺失回退默认语言包 |
| 错过触发窗口 | `src/octop/infra/cron/manager.py:93` | 监听器记录，超 `misfire_grace_time` 丢弃 |
| 配置写入后未重启 | `src/octop/infra/cron/manager.py:117` | 需显式 `reload_from_db` 或进程重启才生效 |
| 遗留时区键 | `src/octop/config.py:630-632` | `cron_timezone` 兼容映射到 `default_timezone`，不新增 `language` 配置键 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 入向参数与权限入口：`src/octop/api/routers/cron.py` 与 [入向接口契约全集](../contracts/api-reference.md)。
2. 作业表与状态字段：`src/octop/infra/db/migrations/001_initial.sql:96-113` 与 [领域模型](domain-models/agent-thread.md)。
3. 类型枚举与分发：`src/octop/infra/cron/task_type.py:9`、`:18` 与 `src/octop/infra/cron/delivery.py:114-119`，新增类型必须同步 DDL 的 `CHECK`。
4. 时区与配置：`src/octop/config.py:137`、`:659`、`:660` 与 [配置手册](../contracts/configuration.md)。
5. 必跑回归：`uv run pytest tests/unit/cron -q`，投递链路另跑 [构建与单测映射](../operations/dev-and-test.md) 的集成用例。
