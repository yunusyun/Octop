---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop/infra/db/migrations/001_initial.sql, src/octop/infra/db/services.py, src/octop/infra/db/migrate.py, AGENTS.md]
symbols: [RepoBundle, AgentRepo, ThreadRepo, CronJobRepo, ConnectorRepo, _schema_version]
upstream: [business/index.md, overview/glossary.md]
downstream: [architecture/data-and-adapter.md, business/domain-models/control-plane.md]
---

# 核心领域与数据模型总览

控制面板库的实体、字段与读写归属；权威 DDL 为成对迁移 `infra/db/migrations/00N_*.sql` 与 `.pg.sql`（当前 001–026，`_schema_version` 水位，`src/octop/infra/db/migrations/001_initial.sql:269-270`）。SQL 一律参数化，见 [`../../architecture/data-and-adapter.md`](../../architecture/data-and-adapter.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    USERS ||--o{ AGENTS : owns
    USERS ||--o{ CHANNELS : owns
    USERS ||--o{ CRON_JOBS : owns
    AGENTS ||--o{ SESSIONS : "session_key"
    AGENTS ||--o{ THREADS : "thread_id"
    AGENTS ||--o{ USAGE_LOG : records
    AGENTS ||--o{ CONNECTORS : binds
    THREADS ||--o{ THREAD_MESSAGES : "projection"
    USERS {
        int id PK
        text username UK
        text role
    }
    AGENTS {
        int id PK
        text agent_id UK
        text config_json
    }
```

图中 9 个实体来自 `001_initial.sql` 的真实 `CREATE TABLE`；`thread_messages` / `knowledge_*` / `skill_packages` / `bridge_connections` 等由后续 002–026 迁移增量加入（[`control-plane.md`](control-plane.md) 逐一对账）。

## 2. 精确字段字典（Exact Schema Dictionary）

字段名、类型、默认值 100% 取自 `src/octop/infra/db/migrations/001_initial.sql`，禁止推测未定义字段。

| 表 / 字段 | 类型 | 必填 / 默认值 | 约束与业务含义 | 定义锚点 |
|---|---|---|---|---|
| `users.id` | `INTEGER PK AUTOINCREMENT` | 自增 | 整数代理主键 | `src/octop/infra/db/migrations/001_initial.sql:17` |
| `users.username` | `TEXT UNIQUE NOT NULL` | 必填 | 登录身份 | `:18` |
| `users.password_hash` / `role` / `disabled` / `locale` | `TEXT` / `INTEGER` | `locale='zh'`、`disabled=0` | argon2 哈希、角色、禁用、语言偏好 | `:19-23` |
| `users.login_failed_count` / `login_locked_until` / `preferences_json` | `INTEGER` / `TEXT` | `0` / `0` / `'{}'` | 登录锁定计数与偏好 | `:25-27` |
| `agents.id` / `agents.agent_id` | `INTEGER PK` / `TEXT UNIQUE` | 必填 | 对外字符串键供 API 与子表外键使用 | `:31-32` |
| `agents.user_id` | `INTEGER REFERENCES users(id)` | 可空 | `ON DELETE CASCADE` | `:33` |
| `agents.config_json` / `last_state` / `last_error` / `default_model` | `TEXT` | 可空 | 运行配置与状态快照 | `:37-42` |
| `channels.channel_id` / `agent_id` / `user_id` / `kind` / `config_json` | `TEXT` / `INTEGER` | 必填 | `UNIQUE(agent_id, name)` | `:82-94` |
| `cron_jobs.cron_id` / `schedule_spec` / `prompt` / `session_key` | `TEXT NOT NULL` | 必填 | `task_type CHECK IN ('text','agent')` | `:96-113` |
| `sessions.session_key` / `thread_id` / `channel_type` / `chat_type` | `TEXT` | `chat_type='dm'` | `session_key UNIQUE` | `:115-129` |
| `threads.thread_id` / `title` / `pinned` / `last_active` | `TEXT` / `INTEGER` | `pinned=0` | `thread_id UNIQUE`，按 `last_active` 索引 | `:133-146` |
| `connectors.instance_id` / `mcp_server_name` / `credential_blob` / `status` | `TEXT` / `BLOB` | `status='active'` | `UNIQUE(user_id, kind)`，凭据加密 BLOB | `:150-165` |
| `connector_oauth_states.state` / `code_verifier` / `redirect_after` | `TEXT` | 必填 | PKCE 短期状态 | `:168-177` |
| `usage_log.input_tokens` / `output_tokens` / `total_tokens` / `source` | `INTEGER` / `TEXT` | `0` / `'chat'` | 追加-only 用量日志 | `:181-196` |
| `settings.key` / `value` | `TEXT PRIMARY KEY` | 必填 | KV 配置，初始化写入 STT/TTS provider | `:198-204` |
| `storage_backends.*` | `TEXT` / `INTEGER` | `enabled=1` | 工作区远程后端配置 | `:206-220` |
| `secrets.k` / `v` / `rotated_at` | `TEXT PK` / `BLOB` | 必填 | 加密密钥与凭据 | `:224-229` |
| `audit_log.action` / `actor` / `target` / `payload` | `TEXT` | `action NOT NULL` | 追加-only 审计 | `:231-242` |
| `proactive_care_config.agent_id` / `active_hours_start` / `min_interval_hours` | `TEXT PK` / `TEXT` / `INTEGER` | `'09:00'` / `5` | 1:1 扩展，按 `agent_id` 键 | `:246-254` |
| `_schema_version.version` | `INTEGER` | `1`（初始） | 已应用迁移水位，非变更日志 | `:269-270` |

**资源表约定**（`AGENTS.md` §7）：API 可见实体用整数 `id` 代理 PK + `{entity}_id` 字符串 UNIQUE，子表外键只引用字符串键（如 `channels.agent_id REFERENCES agents(agent_id)`，`:85`）；**例外**：`users` 用整数 `user_id` 外键、名键配置表 `providers/voice_providers/storage_backends`、追加日志 `usage_log/audit_log/care_push_records`、KV `settings/secrets`、1:1 扩展 `proactive_care_config`、临时 `sso_login_states` 不强制此约定。

## 3. 全库存储介质与读写归属矩阵

| 存储载体 | 权威写入方（Writers） | 读取消费方（Readers） | 并发与原子性 |
|---|---|---|---|
| `agents` | `AgentRepo`（`src/octop/infra/db/services.py:60`）、`src/octop/api/routers/agents.py:346` | `GlobalProcessor._agent_repo.get`（`src/octop/infra/gateway/process/processor.py:917`） | 参数化 SQL + 唯一索引 |
| `threads` / `thread_messages` | `ThreadRepo` / `ThreadMessageRepo`（`src/octop/infra/db/services.py:65-66`） | `api/routers/chat/history.py`、`TurnHistoryTracker` | 版本化投影，追加写 |
| `cron_jobs` | `CronJobRepo`（`src/octop/infra/db/services.py:63`） | `CronManager.reload_from_db`（`src/octop/infra/cron/manager.py:117`） | 启动重建调度 |
| `connectors` / `connector_oauth_states` | `ConnectorRepo`（`src/octop/infra/db/services.py:75`） | `src/octop/api/routers/connectors.py:729` | `UNIQUE(user_id, kind)` |
| `secrets` | `SecretRepo.get_or_create`（`src/octop/infra/server.py:885`） | `_decode`（`src/octop/api/deps.py:126`）、`_sign_user_token`（`src/octop/infra/server.py:654`） | BLOB 加密，不回显 |
| `settings` | `SettingsRepo`（`src/octop/infra/db/services.py:72`） | `load_config` 之外的运行期开关 | KV 单键原子替换 |
| `config.json`（磁盘） | `load_config`（`src/octop/config.py:596-632`） | `build_app`（`src/octop/api/app.py:110`） | 损坏文件拒绝回写（`:609-618`） |
| 迁移 SQL | `run_migrations`（`src/octop/infra/server.py:481`） | `tests/unit/db/test_db_pool.py` 版本断言 | 编号对幂等 |

## 4. 字段增删改共变清单（Schema Change Playbook）

1. 成对新增 `src/octop/infra/db/migrations/00N_*.sql` 与 `.pg.sql`，SQLite 无法 `ALTER` 表达的重建写进 `src/octop/infra/db/migrate.py` 且保持幂等（`AGENTS.md` §7）。
2. 更新 `tests/unit/db/test_db_pool.py` 的版本断言（当前 `v == 22` 一类的水位检查），未发布改动折进当前未发布 `00N`，不新开 `00N+1`。
3. 同步 `RepoBundle` 字段与 `SharedServices` 转发属性（`src/octop/infra/db/services.py:53-272`）、响应 DTO、单测 Fixture，并回到本页第 2 节字段字典。
4. 新增状态文件若影响概览/目录状态，同步加入缓存指纹监控列表，避免读取端命中陈旧缓存（[`../../architecture/data-and-adapter.md`](../../architecture/data-and-adapter.md)）。
