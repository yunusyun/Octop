---
kind: domain-model
scope: agent-and-thread-entities
status: draft
origin: generated
source_paths: [src/octop/infra/db/migrations/001_initial.sql, src/octop/infra/db/migrations/010_thread_message_projection.sql, src/octop/infra/db/migrations/012_trajectory_events.sql, src/octop/infra/gateway/threads.py, src/octop/infra/db/services.py]
symbols: [agents, channels, cron_jobs, sessions, threads, thread_messages, trajectory_events, ThreadRegistry]
upstream: [business/index.md, business/domain-models/index.md]
downstream: [business/wf-chat-turn.md, business/wf-cron-delivery.md, architecture/agent-runtime.md]
---

# 聚合实体：Agent 与会话线程

`agents` 是用户拥有的 AI 角色聚合根；`channels`、`cron_jobs`、`sessions`、`threads` 均以公开串 `agent_id` 外键引用它。会话键与线程 ID 的关系是本仓最易混淆的概念，辨析见 [术语表](../../overview/glossary.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    AGENTS ||--o{ CHANNELS : "agent_id"
    AGENTS ||--o{ CRON_JOBS : "agent_id"
    AGENTS ||--o{ SESSIONS : "agent_id"
    AGENTS ||--o{ THREADS : "agent_id"
    SESSIONS ||--|| THREADS : "thread_id"
    THREADS ||--o{ THREAD_MESSAGES : "thread_id"
    THREADS ||--o{ TRAJECTORY_EVENTS : "thread_id"
    AGENTS {
        string agent_id PK
        string name
        string last_state
    }
    SESSIONS {
        string session_key PK
        string channel_type
        string chat_type
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `agents.agent_id` | `TEXT NOT NULL UNIQUE` | 必填 | 公开串，创建后不变 | `src/octop/infra/db/migrations/001_initial.sql:32` |
| `agents.user_id` | `INTEGER REFERENCES users(id)` | 必填 | `ON DELETE CASCADE` | `:33` |
| `agents.name` | `TEXT NOT NULL` | 必填 | `UNIQUE(user_id, name)` 部分索引 | `:34`、`:48` |
| `agents.persona_mbti` / `default_model` / `system_prompt` | `TEXT` | 可空 | 人格、模型与提示词 | `:36-38` |
| `agents.enabled` | `INTEGER NOT NULL` | `1` | 布尔以 0/1 存储 | `:39` |
| `agents.config_json` | `TEXT` | 可空 | 后端规格与扩展配置 | `:40` |
| `agents.last_state` / `last_error` | `TEXT` | 可空 | 启动/停止状态与失败原因 | `:41-42` |
| `channels.channel_id` | `TEXT NOT NULL UNIQUE` | 必填 | 公开串 | `:84` |
| `channels.kind` / `config_json` | `TEXT NOT NULL` | 必填 | 通道类型与凭据配置 | `:87`、`:89` |
| `cron_jobs.cron_id` | `TEXT NOT NULL UNIQUE` | 必填 | 公开串 | `:98` |
| `cron_jobs.schedule_spec` / `prompt` / `session_key` | `TEXT NOT NULL` | 必填 | 调度、提示词与会话键 | `:101-103` |
| `cron_jobs.fresh_thread` | `INTEGER NOT NULL` | `0` | 是否强制新线程 | `:105` |
| `cron_jobs.task_type` | `TEXT NOT NULL` | `'agent'` | `CHECK IN ('text','agent')` | `:106` |
| `sessions.session_key` | `TEXT NOT NULL UNIQUE` | 必填 | 四段拼装模板 | `:117`；`src/octop/infra/gateway/threads.py:44` |
| `sessions.channel_type` / `chat_type` | `TEXT NOT NULL` | `chat_type='dm'` | 来源不编码在 `thread_id` 里 | `:120-121` |
| `sessions.thread_id` | `TEXT NOT NULL` | 必填 | 复用时行更新 | `:122` |
| `sessions.unread_count` | `INTEGER NOT NULL` | `0` | 未读计数 | `:127` |
| `threads.thread_id` | `TEXT NOT NULL UNIQUE` | 必填 | 归档线程主键 | `:135` |
| `threads.pinned` / `last_active` | `INTEGER NOT NULL` | `pinned=0` | 置顶与活跃时间 | `:141-142` |
| `thread_messages` 表 | `src/octop/infra/db/migrations/010_thread_message_projection.sql:7` | — | 消息投影表 | `src/octop/infra/db/migrations/010_thread_message_projection.sql:7` |
| `trajectory_events` 表 | `src/octop/infra/db/migrations/012_trajectory_events.sql:3` | — | 轨迹事件 | `src/octop/infra/db/migrations/012_trajectory_events.sql:3` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| `agents` | `agents` | `create_agent`（`src/octop/api/routers/agents.py:346`）、`AgentManager.create`（`src/octop/infra/agents/manager.py:938`） | `src/octop/infra/db/services.py:60` (`agent_repo`) | 唯一索引 + 生命周期锁（`src/octop/infra/agents/manager.py:630`） |
| `channels` | `channels` | `src/octop/api/routers/channels.py:189` | `src/octop/infra/db/services.py:62` (`channel_repo`) | `UNIQUE(agent_id, name)`（`src/octop/infra/db/migrations/001_initial.sql:93`） |
| `cron_jobs` | `cron_jobs` | `CronManager.add_job`（`src/octop/infra/cron/manager.py:575`） | `reload_from_db`（`:117`） | `last_status` / `last_error` 回写 |
| `sessions` | `sessions` | `run_in_session`（`src/octop/infra/cron/delivery.py:121`）、Gateway | `require_session`（`:95`）、`ThreadRegistry`（`src/octop/infra/gateway/threads.py:36`） | `session_key` UNIQUE + 会话锁 |
| `threads` | `threads` | `project_stream`（`src/octop/infra/gateway/process/processor.py:1136`） | `src/octop/infra/db/services.py:65` (`thread_repo`) | 索引 `idx_threads_agent_active`（`:145`） |
| `thread_messages` | `thread_messages` | 消息投影 | `src/octop/infra/db/services.py:66` (`thread_message_repo`) | 追加写 |
| `trajectory_events` | `trajectory_events` | `TrajectoryService`（`src/octop/infra/server.py:558`） | `src/octop/infra/db/services.py:68` | 追加写 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- `session_key` 拼装模板变更必须同步 `src/octop/infra/gateway/threads.py:44`、`src/octop/infra/cron/delivery.py:95` 的归属断言与 [对话轮次流程](../wf-chat-turn.md)。
- 新增 `agents` 字段：写成对迁移 → 补 `src/octop/infra/db/services.py:60` 仓储映射 → 更新 [Agent 运行时](../../architecture/agent-runtime.md) 与仪表盘详情视图 → 跑 `tests/unit/agents`。
- 修改 `cron_jobs.task_type` 约束：同步 `src/octop/infra/cron/task_type.py:9` 枚举与 `src/octop/infra/cron/delivery.py:114-119` 分发分支，禁止只改 DDL。
- 线程归档字段变更时复核 `src/octop/infra/gateway/process/processor.py:1136` 的投影逻辑，避免历史消息丢失。
