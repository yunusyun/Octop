---
kind: component
scope: async-jobs
status: draft
origin: generated
source_paths: [src/octop/infra/cron/manager.py, src/octop/infra/cron/trigger.py, src/octop/infra/cron/delivery.py, src/octop/infra/proactive/scheduler.py, src/octop/infra/proactive/service.py, src/octop/infra/backup/auto.py, src/octop/infra/setup/tls/renewal.py, src/octop/infra/server.py]
symbols: [CronManager, CronJob, CronCreateSpec, CronDeliveryService, ProactiveCareScheduler, ProactiveCareService, install_auto_backup_job, install_auto_renewal_job, resume_pending_index_jobs, _execute_claimed, _reconcile_loop]
upstream: [architecture/index.md, contracts/configuration.md]
downstream: [architecture/core-engine.md, business/cron-scheduling.md, operations/runbook-and-observability.md]
---

# 定时调度 / 异步后台任务组件

`async-jobs` 用 APScheduler 承载 Cron 定时任务、自动备份、TLS 证书续期、主动关怀与知识库索引恢复；全部在单进程内调度，无外部消息队列，重启后由控制面板库重建。流程细节见 [`business/cron-scheduling.md`](../business/cron-scheduling.md)，配置开关见 [`contracts/configuration.md`](../contracts/configuration.md)。

## 1. 后台任务类型全集（Job Registry）

| 任务标识（Kind） | 触发源 | 间隔 / 超时阈值 | 执行主函数 | 最终状态 / 产物落点 |
|---|---|---|---|---|
| 用户 Cron 任务 | `cron_jobs` 表 + APScheduler trigger | `trigger` 表达式 / `CronManager._on_job_missed` | `_execute_claimed`（`src/octop/infra/cron/manager.py:434`） | 经 `CronDeliveryService` 推到 IM/UI 会话 |
| 一次性任务 | `cron` + `run_type` | 触发后 `_finish_one_shot` | `_finish_one_shot`（`:495`） | 任务行标记完成 |
| 邮箱事件观察 | 连接器 mail watch | `reload_mail_watches` 周期 | `_run_mail_event`（`:621`） | 生成会话提醒 |
| 自动系统备份 | `install_auto_backup_job`（`src/octop/infra/backup/auto.py`） | `config.backup.schedule`（默认 `cron:0 4 * * *`） | `CronManager.schedule_system_job`（`:745`） | `~/.octop/` 备份归档 / 远端后端 |
| TLS 证书自动续期 | `install_auto_renewal_job`（`src/octop/infra/setup/tls/renewal.py`） | 系统任务 | `schedule_system_job`（`:745`） | `config.tls` 证书路径 |
| 主动关怀 | `ProactiveCareScheduler` | `start_all` 全量拉起 | `src/octop/infra/proactive/scheduler.py` | `care_push_records` 推送记录 |
| 知识库索引 / 图谱恢复 | 启动期 `resume_pending_index_jobs` / `resume_pending_graph_jobs` | 开机一次性 | `src/octop/infra/server.py:705-706` | 索引快照 / 图谱作业 |

## 2. 执行流与并发控制调用树

```text
OctopServer._boot_runtime (src/octop/infra/server.py:498)
  ├─ [boot cron] CronManager.boot(serve_background) (src/octop/infra/cron/manager.py:107)
  │    ├─ reload_from_db() (:117) -> 读取 cron_jobs 全部行
  │    ├─ reconcile_user_jobs() (:142) -> _reconcile_loop (:166) 周期对齐
  │    └─ for row: _schedule(row) (:529) -> _make_job(row) (:506) -> APScheduler.add_job
  ├─ [system jobs] install_auto_renewal_job + install_auto_backup_job (src/octop/infra/server.py:597-604)
  ├─ [proactive] ProactiveCareScheduler(...) + await start_all() (:619-640)
  └─ [resume] resume_pending_index_jobs / resume_pending_graph_jobs (:705-706)

APScheduler fire -> _execute_claimed(row, raise_on_error) (:434)
  ├─ [claim] 抢占执行权，避免多实例重复触发（instance_id 参与）
  ├─ [deliver] CronDeliveryService.deliver -> Gateway -> 会话/IM
  ├─ [finish] 一次性任务 _finish_one_shot (:495)
  └─ [missed] _on_job_missed (:514) 记录漏触发事件
```

并发控制：`CronManager` 用 `instance_id`（`src/octop/infra/server.py:593`）标识进程，`_reconcile_loop`（`src/octop/infra/cron/manager.py:166-175`）周期对齐库内任务与调度器内作业；系统任务用 `schedule_system_job` 单独注册（`:745-767`），不与用户任务混用。

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> scheduled: reload_from_db
    scheduled --> claimed: APScheduler fire
    claimed --> delivering: _execute_claimed
    delivering --> done: 投递成功
    delivering --> failed: raise_on_error 或投递异常
    claimed --> missed: _on_job_missed
    done --> [*]
    failed --> [*]
```

| 状态存储与轮询机制 | 实现细节 | 源码锚点 |
|---|---|---|
| 任务定义与状态 | `cron_jobs` 表经 `CronJobRepo` 持久化，重启 `reload_from_db` 重建 | `src/octop/infra/cron/manager.py:117-130`、`src/octop/infra/db/services.py:63` |
| 触发表达式 | `CronCreateSpec` / `trigger.py` 校验，非法抛 `CRON_TRIGGER_INVALID` | `src/octop/infra/cron/manager.py:52-74`、`src/octop/infra/errors.py:94` |
| 进程重启影响 | 内存调度器清空，任务行仍在库；`serve_background=False`（CLI 嵌入式）时不启动后台守护 | `src/octop/infra/server.py:595`、`src/octop/infra/cron/manager.py:107-115` |
| 停机序列 | `OctopServer._teardown_runtime` 先 `await rt.proactive_scheduler.shutdown()` 再 `await rt.cron_manager.shutdown()` | `src/octop/infra/server.py:826-832` |

## 4. 上下游调用关系

- **上游**：`OctopServer._boot_runtime`（`src/octop/infra/server.py:588-604`）、`api/routers/cron.py` 的增删查改、`cli/commands/cron.py`（Offline 传输）。
- **下游**：`CronDeliveryService` → `Gateway` → `GlobalProcessor`（`src/octop/infra/cron/delivery.py`），`ProactiveCareService`（`src/octop/infra/proactive/service.py`）、`SharedServices` 的各 repo。
- **外部**：无 MQ/队列服务；TLS 续期与对象存储备份为出向网络调用，见 [`integrations/index.md`](../integrations/index.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增任务类型：改 `src/octop/infra/cron/task_type.py` 枚举 → `CronCreateSpec`（`src/octop/infra/cron/manager.py:52`）→ `_make_job` / `_schedule`（`:506-584`）→ [`contracts/api-reference.md`](../contracts/api-reference.md) 的 `/api/agents/{agent_id}/cron` 分组页。
2. 修改触发表达式校验：同步 `src/octop/infra/cron/trigger.py`、`CRON_TRIGGER_INVALID` 文案（[`contracts/error-codes.md`](../contracts/error-codes.md)）与 `tests/unit/cron/`。
3. 改 `config.backup.schedule`：核对 `src/octop/config.py:98` 默认值、`install_auto_backup_job` 注册时机与 [`contracts/configuration.md`](../contracts/configuration.md) 备份键表。
4. 单测隔离铁律：测试用 `serve_background=False` 构造 `OctopServer`（`src/octop/infra/server.py:400`），避免后台调度线程竞争 `tmp_path` 下的临时库，跑 `uv run pytest tests/unit/cron -q`。
