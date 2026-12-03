---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [src/octop/api/routers/agents.py, src/octop/infra/server.py, src/octop/api/common/workspace.py, src/octop/infra/errors.py]
symbols: [AgentManager, ExpertCatalog, PluginManager, require_agent_owner_row, create_agent, start_agent, stop_agent, schedule_idle_reclaim_sweep]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/octop-harness.md, business/domain-models/index.md, architecture/async-job-worker.md]
---

# WF-02 · 专家（Agent）生命周期流程

专家是带独立工作区、Provider、频道与 Cron 的租户级隔离运行单元；本流程覆盖创建、启动、停止、重载与空闲回收，运行时由 `AgentManager` 委托 `octop-harness`，工作区 I/O 经 `BackendWorkspace`。术语见 [`../overview/glossary.md`](../overview/glossary.md)。

## 1. 符号级端到端执行调用树

```text
Trigger: POST /api/agents (src/octop/api/routers/agents.py:346)
  ├─ [Step 1 归属/配额] require_agent_owner_row + AGENT_QUOTA_EXCEEDED 检查
  ├─ [Step 2 落库] AgentRepo 写 agents 行（id 整数 PK + agent_id 字符串 UNIQUE）
  ├─ [Step 3 工作区种子] AgentManager._start_agent -> BackendWorkspace 写 SOUL.md / skills / .octop/
  ├─ [Step 4 Provider] sync_provider_preset_models (src/octop/infra/server.py:503-507)
  └─ [Step 5 运行态] HarnessAgent + ChannelManager + CronManager 绑定

Trigger: POST /api/agents/{agent_id}/start (:604)
  -> AgentManager.start_agent -> await registry.boot 幂等
Trigger: POST /api/agents/{agent_id}/stop (:619)
  -> AgentManager.stop_agent -> HarnessAgent 释放 -> 保留 DB 行
Trigger: POST /api/agents/{agent_id}/reload (:634)
  -> 重载配置与技能树，不销毁 DB 行
```

启动装配由 `OctopServer._boot_runtime` 统一完成：`AgentManager(repos, paths, config, expert_catalog, plugin_manager)`（`src/octop/infra/server.py:537-543`），随后 `registry.set_cron_manager` / `set_team_processor` / `set_hitl_session_store`（`:606-610`）、`await registry.boot()`（`:634`）与 `registry.schedule_idle_reclaim_sweep()`（`:635`）。

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确条件 / 校验 | 命中分支 | 副作用 |
|---|---|---|---|---|
| 创建重名 | `src/octop/api/routers/agents.py:346` + `src/octop/infra/errors.py:51` | `AGENT_NAME_TAKEN`(409) / `AGENT_ID_TAKEN`(409) | 拒绝创建 | 无写库 |
| ID 合法性 | `AGENT_ID_INVALID`(400)（`src/octop/infra/errors.py:52`） | 非法 `agent_id` 字符串 | 拒绝 | 无写库 |
| 配额 | `AGENT_QUOTA_EXCEEDED`(403)（`src/octop/infra/errors.py:174`） | 超出用户专家配额 | 拒绝 | 无写库 |
| 启动未在库 | `AGENT_NOT_FOUND`(404)（`src/octop/infra/errors.py:39`） | 查不到 agent 行 | 拒绝 | 无状态变更 |
| 重复启动 | `AgentManager.boot` 幂等（`src/octop/infra/server.py:634`） | 已运行 | 跳过 | 无 |
| 停止非运行 | `AGENT_NOT_RUNNING`(409)（`src/octop/infra/errors.py:42`） | 未在运行态 | 拒绝 | 无 |
| 忙状态 | `AGENT_BUSY`(409)（`src/octop/infra/errors.py:47`） | 记忆维护/在途轮次 | 拒绝同步操作 | 无 |
| 模板缺失 | `EXPERT_TEMPLATE_NOT_FOUND`(404)（`src/octop/infra/errors.py:40`） | 专家模板不存在 | 拒绝 | 无 |
| 插件频道登记 | `_apply_plugin_channels`（`src/octop/infra/server.py:746-761`） | 单个插件登记失败 | `logger.exception` 但不阻断启动 | 记录失败 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> created: POST /api/agents
    created --> running: POST /start 或 registry.boot
    running --> idle: schedule_idle_reclaim_sweep 回收
    idle --> running: 新消息唤醒
    running --> stopped: POST /stop
    stopped --> running: POST /reload
    running --> failed: AGENT_FAILED
    failed --> [*]
```

- **不可违反的不变量**：`stop` / `reload` 只切换运行态，**不删除** `agents` 表行；删除走 `DELETE /api/agents/{agent_id}`（`src/octop/api/routers/agents.py:532`）。工作区内容写入一律经 `HarnessAgent.workspace`，禁止 `agent.backend` 或裸 `Path.write_text`（`AGENTS.md` §7，[`../architecture/data-and-adapter.md`](../architecture/data-and-adapter.md)）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 | 源码检测条件 | 保护 / 回滚动作 |
|---|---|---|
| 并发 start/stop | `THREAD_TURN_ACTIVE` / `AGENT_BUSY`（`src/octop/infra/errors.py:44`、`:47`） | 拒绝并发操作，保持原状态 |
| 启动中途失败 | `OctopServer._open_control_plane` 的 `except`（`src/octop/infra/server.py:488-496`） | `await self._teardown_runtime()` 清理并 `db.close()`，可重试干净启动 |
| 工作区路径越界 | `workspace_api_path` 归一化（`src/octop/api/common/workspace.py`） | 前导 `/` 归一，禁止 `..` 逃逸 |
| 历史 v2 遗留 | `has_history_v2`（`src/octop/infra/server.py:444-449`） | 抛 `ValueError("Cannot migrate history v2...")`，禁止静默丢历史 |
| 停机 | `_teardown_runtime`（`src/octop/infra/server.py:826-832`） | 先 proactive → cron → gateway → agent_registry → user_manager |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改专家表字段：`src/octop/infra/db/migrations/00N_*.sql` 与 `.pg.sql` 成对 → `infra/db/repos/agents.py` → `src/octop/api/routers/agents.py` 的响应模型 → [`domain-models/index.md`](domain-models/index.md) → `tests/unit/db/`。
2. 改启动顺序：核对 `src/octop/infra/server.py:498-721`，并更新 [`../overview/system-architecture.md`](../overview/system-architecture.md) 的 Bootstrap 调用树。
3. 改工作区系统态路径：`.octop/` 下的 `sessions/sqlite`、`skills/agents`、`.octop/auth` 由 harness 管理，勿在 Octop 内判断 backend 类型（[`../integrations/downstream/octop-harness.md`](../integrations/downstream/octop-harness.md)）。
4. 必跑回归：`uv run pytest tests/unit/agents tests/unit/api -q`；改插件频道另跑 `tests/unit/connectors/`。
