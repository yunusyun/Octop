---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [src/octop/api/routers/cron.py, src/octop/infra/cron/manager.py, src/octop/infra/cron/trigger.py, src/octop/infra/server.py, src/octop/infra/errors.py]
symbols: [CronManager, CronCreateSpec, CronJob, CronDeliveryService, _execute_claimed, _schedule, _finish_one_shot, _reconcile_loop, CRON_TRIGGER_INVALID]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [architecture/async-job-worker.md, integrations/downstream/octop-gateway.md, contracts/error-codes.md]
---

# WF-03 · Cron 定时调度与投递流程

用户以自然语言或斜杠命令配置定时任务，APScheduler 触发后经 `CronDeliveryService` 推到 IM / UI 会话；全部在单进程内完成，无外部 MQ，重启由控制面板库重建。组件架构见 [`../architecture/async-job-worker.md`](../architecture/async-job-worker.md)。

## 1. 符号级端到端执行调用树

```text
Trigger: POST /api/agents/{agent_id}/cron (src/octop/api/routers/cron.py:129)
  -> CronManager.create(spec) (src/octop/infra/cron/manager.py:180)
     ├─ [guard: 触发器] trigger.py 校验 -> 非法抛 CRON_TRIGGER_INVALID(400)
     ├─ [persist] CronJobRepo 写 cron_jobs 行
     ├─ [schedule] _schedule(row) (:529) -> _make_job(row) (:506) -> APScheduler.add_job
     └─ [return] CronJobRow (201)

Trigger: APScheduler fire
  -> _execute_claimed(row, raise_on_error) (:434)
     ├─ [claim] instance_id 抢占，防多实例重复触发
     ├─ [deliver] CronDeliveryService.deliver -> Gateway -> GlobalProcessor
     ├─ [finish-one-shot] _finish_one_shot(cron_id) (:495) 一次性任务收尾
     └─ [missed] _on_job_missed(event) (:514) 记录漏触发

Trigger: PATCH /api/agents/{agent_id}/cron/{cron_id} (cron.py:193)
  -> CronManager.update -> _schedule_needs_rebuild (:365) 决定是否重建调度
Trigger: POST .../run-now (cron.py:286) -> CronManager.run_now (:397)
```

系统任务（自动备份、TLS 续期）走 `schedule_system_job`（`src/octop/infra/cron/manager.py:745`），由 `install_auto_backup_job` / `install_auto_renewal_job` 在 `OctopServer._boot_runtime` 中注册（`src/octop/infra/server.py:597-604`）。

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确条件 / 阈值 | 命中分支 | 副作用 |
|---|---|---|---|---|
| 触发器校验 | `trigger.py` + `CRON_TRIGGER_INVALID`（`src/octop/infra/errors.py:94`） | 表达式不合法 | 400 拒绝 | 无写库 |
| 并发运行 | `CRON_ALREADY_RUNNING`(409)（`src/octop/infra/errors.py:95`） | 同一任务已在执行 | 拒绝重复触发 | 无 |
| 时区 | `config.default_timezone`（`src/octop/infra/server.py:592`） | IANA 名称，缺省 `Asia/Shanghai` | 决定触发时刻 | 影响所有用户任务 |
| 调度重建 | `_schedule_needs_rebuild`（`src/octop/infra/cron/manager.py:365`） | `schedule` / `trigger` 变更 | 重建 APScheduler job | 旧 job 移除 |
| 邮箱观察 | `reload_mail_watches`（`:657`）/ `sync_mail_watch`（`:665`） | 连接器 mail 源可用 | 注册/停止邮件监听 | 影响邮箱事件任务 |
| 会话键 | `_prepare_session_key`（`:691`）/ `_ensure_session`（`:718`） | 会话不存在 | 先建会话再投递 | `sessions` / `threads` |
| 一次性完成 | `_finish_one_shot`（`:495`） | `run_type` 为一次性 | 标记完成，不再调度 | `cron_jobs` 状态 |
| 漏触发 | `_on_job_missed`（`:514`） | `JobEvent` missed | 记录事件不补偿执行 | 日志/审计 |

## 3. 任务状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> scheduled: create + _schedule
    scheduled --> claimed: APScheduler fire
    claimed --> delivering: _execute_claimed
    delivering --> done: 投递成功
    delivering --> failed: raise_on_error
    claimed --> missed: _on_job_missed
    done --> rescheduled: 周期任务
    rescheduled --> scheduled
    failed --> [*]
```

- **不可违反的不变量**：一次性任务投递后必须 `_finish_one_shot`（`src/octop/infra/cron/manager.py:495`），否则会重复执行；`serve_background=False`（CLI 嵌入式）时不启动后台守护，避免与前台服务双调度（`src/octop/infra/server.py:595`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 | 检测条件 | 保护 / 回滚动作 |
|---|---|---|
| 多实例重复触发 | `instance_id` 参与 claim（`src/octop/infra/server.py:593`） | 只一个进程抢到执行权 |
| 单地域/单任务失败 | `_execute_claimed` 捕获（`src/octop/infra/cron/manager.py:434`） | 记录失败不阻断其它任务 |
| 停机 | `_teardown_runtime`（`src/octop/infra/server.py:826-832`） | 顺序 `proactive_scheduler.shutdown()` → `cron_manager.shutdown()` → `gateway.shutdown()` |
| 库内任务与调度器漂移 | `_reconcile_loop`（`src/octop/infra/cron/manager.py:166`） | 周期对齐，删除孤儿 job / 补注册缺失 job |
| 服务重启 | `reload_from_db`（`:117`） | 从 `cron_jobs` 重建，内存态丢失不丢任务定义 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改触发器语法：`src/octop/infra/cron/trigger.py` → `CronCreateSpec`（`src/octop/infra/cron/manager.py:52-74`）→ [`../contracts/api-reference.md`](../contracts/api-reference.md) 的 cron 分组页 → `tests/unit/cron/`。
2. 改时区：`src/octop/config.py:137` 默认值与 `:659-662` 环境变量 → `CronManager(timezone=...)`（`src/octop/infra/server.py:592`）→ [`../contracts/configuration.md`](../contracts/configuration.md)。
3. 改系统任务：核对 `install_auto_backup_job` / `install_auto_renewal_job`（`src/octop/infra/server.py:597-604`）与 `schedule_system_job`（`src/octop/infra/cron/manager.py:745`），避免与用户任务共用 job id。
4. 必跑回归：`uv run pytest tests/unit/cron -q`；单测用 `serve_background=False` 构造 `OctopServer` 防后台线程竞争临时库。
