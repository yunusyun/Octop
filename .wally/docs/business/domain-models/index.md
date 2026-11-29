---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop/infra/db/migrations/001_initial.sql, src/octop/infra/db/migrations/005_shared_experts_sso_knowledge.sql, src/octop/infra/db/services.py, src/octop/infra/db/migrations/026_invite_redemptions.sql, AGENTS.md]
symbols: [RepoBundle, SharedServices, users, agents, sessions, threads]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/domain-models/agent-thread.md, business/domain-models/user-config.md, architecture/data-and-adapter.md]
---

# 核心领域与数据模型总览

控制面数据库是单仓唯一的权威持久化源：SQLite（默认）或 PostgreSQL 共享同一套 schema，26 组编号迁移各含 `.sql` 与 `.pg.sql` 两份 DDL，当前版本 `26`（`tests/unit/db/test_db_pool.py:149`）。本页给出实体关系、字段基线与读写归属；分层细节见 [Agent 与会话模型](agent-thread.md)、[用户与配置模型](user-config.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    USERS ||--o{ AGENTS : "user_id"
    USERS ||--o{ SESSIONS : "user_id"
    AGENTS ||--o{ CHANNELS : "agent_id"
    AGENTS ||--o{ CRON_JOBS : "agent_id"
    AGENTS ||--o{ THREADS : "agent_id"
    SESSIONS ||--|| THREADS : "thread_id"
    THREADS ||--o{ THREAD_MESSAGES : "thread_id"
    USERS ||--o{ CONNECTORS : "user_id"
    AGENTS {
        string agent_id PK
        int user_id FK
        string name
        string last_state
    }
    SESSIONS {
        string session_key PK
        string thread_id FK
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

字段名、类型、默认值与约束 100% 取自 `src/octop/infra/db/migrations/001_initial.sql` 的 DDL，禁止推测未定义字段。

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `users.id` | `INTEGER PK AUTOINCREMENT` | 自动生成 | 登录身份是 `username`，不是 `id` | `src/octop/infra/db/migrations/001_initial.sql:17` |
| `users.username` | `TEXT UNIQUE NOT NULL` | 必填 | 唯一登录名 | `:18` |
| `users.role` / `disabled` / `locale` | `TEXT` / `INTEGER` / `TEXT` | `locale='zh'`、`disabled=0` | admin 判定见 `src/octop/api/deps.py:275` | `:20-23` |
| `agents.agent_id` | `TEXT NOT NULL UNIQUE` | 必填 | 公开串，子表外键引用它 | `:32` |
| `agents.user_id` | `INTEGER REFERENCES users(id)` | 必填 | `ON DELETE CASCADE` | `:33` |
| `agents.last_state` / `last_error` | `TEXT` | 可空 | 生命周期状态回写 | `:41-42` |
| `cron_jobs.task_type` | `TEXT NOT NULL DEFAULT 'agent'` | 默认 `agent` | `CHECK (task_type IN ('text','agent'))`；运行期另有 `script` | `:106` |
| `sessions.session_key` | `TEXT NOT NULL UNIQUE` | 必填 | 四段拼装，见 `src/octop/infra/gateway/threads.py:44` | `:117` |
| `sessions.thread_id` | `TEXT NOT NULL` | 必填 | 线程复用是行更新 | `:122` |
| `threads.thread_id` | `TEXT NOT NULL UNIQUE` | 必填 | 归档线程主键 | `:135` |
| `connectors.instance_id` | `TEXT NOT NULL UNIQUE` | 必填 | `UNIQUE(user_id, kind)` | `:152`、`:164` |
| `connectors.credential_blob` | `BLOB` | 可空 | 加密凭据，不明文 | `:158` |
| `settings.key` / `value` | `TEXT PRIMARY KEY` / `TEXT NOT NULL` | 必填 | KV 配置 | `:199-200` |
| `secrets.k` / `v` | `TEXT PRIMARY KEY` / `BLOB NOT NULL` | 必填 | 密钥与 JWT 凭据 | `:225-226` |
| `_schema_version.version` | `INTEGER NOT NULL` | 初始 `1` | 迁移水印，当前 `26` | `:269-270` |

按 `AGENTS.md:255-270` 的约定，资源表统一采用「整数 `id` 代理主键 + `{entity}_id` 公开串 UNIQUE」双键；子表只引用公开串，禁止外键指向整数 `id`。例外包括 `users`、名称键配置表、追加日志、KV 与临时表（`AGENTS.md:267-270`）。

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名或路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| SQLite / PostgreSQL 控制面 | `~/.octop/octop.db`（`src/octop/config.py:46`） | `run_migrations`（`src/octop/infra/server.py:481`）、各 `*_repo` | `SharedServices`（`src/octop/infra/db/services.py:136`） | WAL + `PRAGMA foreign_keys=ON`（`src/octop/infra/db/migrations/001_initial.sql:12`） |
| `agents` 表 | `agents` | `create_agent`（`src/octop/api/routers/agents.py:346`） | `AgentManager`（`src/octop/infra/agents/manager.py:574`） | 唯一索引 `src/octop/infra/db/migrations/001_initial.sql:48` |
| `sessions` / `threads` | `sessions`、`threads` | `run_in_session`（`src/octop/infra/cron/delivery.py:121`） | `GlobalProcessor`（`src/octop/infra/gateway/process/processor.py:906`） | 会话键维度锁 |
| `knowledge_bases` | `knowledge_bases`（`src/octop/infra/db/migrations/005_shared_experts_sso_knowledge.sql:107`） | `create_base`（`src/octop/api/routers/knowledge_bases.py:816`） | 重排链路（`src/octop/infra/knowledge/rerank.py:113`） | 参数化 SQL |
| `user_invite_redemptions` | `src/octop/infra/db/migrations/026_invite_redemptions.sql:8` | 邀请兑换流程 | 邀请审计 | 迁移 v26 新增表 |
| `config.json` | `~/.octop/config.json` | `save_structured_config`（`src/octop/infra/app_config.py:160`） | `load_config`（`src/octop/config.py:596`） | 保留未知键（`src/octop/infra/app_config.py:335`），**注意全量覆盖写** |
| Agent 工作区 | `{workspace}/.octop/` | 外部库 `BackendWorkspace` | 同上 | 本仓禁止 `Path.write_text` 直写 |
| `secrets` 表 | `secrets` | JWT 密钥初始化（`src/octop/infra/server.py:486`） | 认证链路 | BLOB 加密存储 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增或重名字段必须同步更新：`NNN_*.sql` 与 `NNN_*.pg.sql` 成对 DDL → `src/octop/infra/db/migrate.py:2766` 的幂等辅助 → `src/octop/infra/db/services.py:53` 的 `RepoBundle` 属性 → 对外响应 DTO → `tests/unit/db/test_db_pool.py:149` 版本断言 → 单测 Fixture。
- 未发布的 schema 改动折叠进当前未发布的 `00N`，不要急着新开 `00N+1`（`AGENTS.md:247-253`）。
- `config.json` 新增键必须同步 `src/octop/config.py:161` (`_defaults_for_file`) 与 `:514` (`validate_persisted_config`)，否则首启默认值会丢失未知键的校验。
- 字段基线变更后回到 [术语表](../../overview/glossary.md) 与 [系统技术架构](../../overview/system-architecture.md) 复核符号映射是否仍然成立。
