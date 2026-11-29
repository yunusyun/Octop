---
kind: workflow
scope: WF-03-agent-lifecycle
status: draft
origin: generated
source_paths: [src/octop/api/routers/agents.py, src/octop/infra/agents/manager.py, src/octop/infra/server.py, src/octop/infra/db/migrations/001_initial.sql, src/octop/infra/backend/resolver.py, src/octop/infra/errors.py]
symbols: [AgentManager.create, AgentManager.start, AgentManager.stop, AgentManager.reload, _start_agent, boot, resolve_agent_backend_spec]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [architecture/agent-runtime.md, business/domain-models/agent-thread.md, integrations/downstream/model-providers-rerank.md]
---

# WF-03 · Agent 创建、启动、停止与热重载

Agent 是用户拥有的独立 AI 角色实体，拥有 `agent_id` 公开串、工作区、模型、通道与定时任务。生命周期由进程级 `AgentManager` 统一编排；本仓不实现 harness 内部 loop，见 [Agent 运行时](../architecture/agent-runtime.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
POST /api/agents -> src/octop/api/routers/agents.py:346 create_agent(...)
  ├─ [guard: 归属/配额] src/octop/api/deps.py:221 current_user + :275 require_admin 判定
  ├─ [guard: 命名] src/octop/infra/errors.py:51 AGENT_NAME_TAKEN / :52 AGENT_ID_INVALID / :53 AGENT_ID_TAKEN
  ├─ [persist] agents 表写入 (src/octop/infra/db/migrations/001_initial.sql:30)
  └─ src/octop/infra/agents/manager.py:938 AgentManager.create()

POST /api/agents/{agent_id}/start -> src/octop/infra/agents/manager.py:1450 start()
  ├─ [lock] :1458 _lifecycle_lock_for(agent_id) 单 agent 互斥
  ├─ [guard: boot] :4133 assert boot() 已执行
  ├─ [resolve backend] src/octop/infra/backend/resolver.py:92 resolve_agent_backend_spec()
  ├─ [build runtime] src/octop/infra/agents/manager.py:4130 _start_agent() -> HarnessAgentRuntime
  └─ [state] 回写 agents.last_state / last_error (src/octop/infra/db/migrations/001_initial.sql:41-42)

POST /api/agents/{agent_id}/stop -> :1485 stop() -> 释放 harness runtime 与工具缓存
POST /api/agents/{agent_id}/reload -> :2407 reload() / :2411 reload_all() / :2594 _reload_agents()
```

`AgentManager` 由 `src/octop/infra/server.py:537` 构造，`boot` 于 `src/octop/infra/agents/manager.py:753`；进程结束时 `shutdown` (`:813`) 负责回收。`_harness_manager` 注册表在 `:625`，`_lock` 在 `:627`。

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 创建准入 | `src/octop/api/routers/agents.py:346` | 同用户名下 `UNIQUE(user_id, name)`（`src/octop/infra/db/migrations/001_initial.sql:48`） | 冲突 → `AGENT_NAME_TAKEN` | 不写行 |
| ID 合法性 | `src/octop/infra/errors.py:52` | `AGENT_ID_INVALID` 校验 | 非法 ID 直接拒绝 | 不写行 |
| 启动前置 | `src/octop/infra/agents/manager.py:4133` | `boot()` 未执行 | 断言失败，不启动 | 无 |
| 运行中状态 | `src/octop/infra/errors.py:42`、`:47` | `AGENT_NOT_RUNNING` / `AGENT_BUSY` | 拒绝不可用状态下的调用 | 不改 `last_state` |
| 并发互斥 | `src/octop/infra/agents/manager.py:630` (`_agent_lifecycle_locks`)、`:635` (`_thread_execution_locks`) | 同 agent / 同 thread 双重锁粒度 | 第二个操作等待或拒绝 | 避免重复 runtime |
| 热重载触发 | `src/octop/infra/agents/manager.py:647` (`_reload_dirty`)、`:648` (`_reload_worker_running`) | 供应商配置或技能树变更置脏标记 | 后台 worker 串行重建 runtime | 更新 `_mcp_tool_cache` (`:689`) |
| 启动超时 | `src/octop/infra/agents/manager.py:180` (`_AGENT_BOOT_START_TIMEOUT`) | 超过阈值 | 标记 `AGENT_FAILED`（`src/octop/infra/errors.py:46`） | 回写 `last_error` |
| 并发重载上限 | `src/octop/infra/agents/manager.py:178` (`_PROVIDER_RELOAD_CONCURRENCY`) | 限制并行重建数 | 排队执行 | 防止瞬时打满模型供应商 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> created: POST /api/agents (src/octop/api/routers/agents.py:346)
    created --> starting: start() (src/octop/infra/agents/manager.py:1450)
    starting --> running: _start_agent 成功 (src/octop/infra/agents/manager.py:4130)
    starting --> failed: 超时 / AGENT_FAILED
    running --> stopping: stop() (src/octop/infra/agents/manager.py:1485)
    stopping --> created: runtime 释放
    running --> reloading: reload() (src/octop/infra/agents/manager.py:2407)
    reloading --> running: 重建完成
    running --> failed: 运行时异常
```

- **不可违反的业务不变量**：`agents` 子表外键引用公开串 `agent_id` 而非整数 `id`（`src/octop/infra/db/migrations/001_initial.sql:33`）；级联删除 `ON DELETE CASCADE` 保证通道、定时任务、会话一并清理。
- **工作区 IO 不变量**：内容文件只经外部库 `BackendWorkspace` 读写（`src/octop/infra/backend/resolver.py:92`），系统态文件在 `{workspace}/.octop/`，禁止在本仓按后端类型分支。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 同名重复创建 | `src/octop/infra/db/migrations/001_initial.sql:48` 唯一索引 | `AGENT_NAME_TAKEN` 拒绝，不产生半行 |
| 重复 start | `src/octop/infra/agents/manager.py:1458` 生命周期锁 | 串行化，避免双 runtime |
| 模型配置变更中途失败 | `src/octop/infra/agents/manager.py:182` (`_AGENT_STATES_NEEDING_MODEL_RELOAD`) | 仅对需重载状态重建，旧 runtime 继续服务 |
| 工作区备份 | `src/octop/infra/agents/manager.py:4398`、`:4408` (`OCTOP_CUBE_WORKSPACE_BACKUP*`) | 变更前快照，异常可回滚 |
| 进程停止 | `src/octop/infra/agents/manager.py:813` (`shutdown`) | 回收全部 runtime 与 `_team_jobs` (`:619`) |
| 归属越权 | `src/octop/api/deps.py:275` (`require_admin`) | 管理员豁免，普通用户仅能操作自己 `user_id` 的行 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 入向参数与权限入口：`src/octop/api/routers/agents.py:266`（列表）、`:346`（创建）、`:432`（详情）、`:456`（更新）、`:532`（删除），对照 [入向接口契约全集](../contracts/api-reference.md)。
2. 状态与持久化：`src/octop/infra/db/migrations/001_initial.sql:30-47` 的 `agents` 表与 [领域模型](domain-models/agent-thread.md)。
3. 运行时与下游：`src/octop/infra/agents/manager.py:4130` (`_start_agent`)、`:2407` (`reload`) 与 [模型供应商契约](../integrations/downstream/model-providers-rerank.md)。
4. 错误码与前端展示：`src/octop/infra/errors.py:39-53` 与 [错误码字典](../contracts/error-codes.md)，仪表盘状态徽章需同步枚举。
5. 必跑回归：`uv run pytest tests/unit/agents -q`，启动链路另跑 `tests/integration` 中的 boot 用例。
