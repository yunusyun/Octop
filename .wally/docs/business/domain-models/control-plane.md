---
kind: domain-model
scope: control-plane-entities
status: draft
origin: generated
source_paths: [src/octop/infra/db/migrations/005_shared_experts_sso_knowledge.sql, src/octop/infra/db/migrations/010_thread_message_projection.sql, src/octop/infra/db/migrations/013_connector_instances.sql, src/octop/infra/db/migrations/016_agent_teams.sql, src/octop/infra/db/migrations/019_bridge_connections.sql, src/octop/infra/db/migrations/025_user_mfa.sql, src/octop/infra/db/repos/knowledge.py, src/octop/infra/db/repos/skill_packages.py, src/octop/infra/db/repos/bridge_connections.py]
symbols: [KnowledgeRepo, SkillPackageRepo, BridgeConnectionRepo, _schema_version]
upstream: [business/domain-models/index.md, business/index.md]
downstream: [architecture/data-and-adapter.md, contracts/api-reference.md]
---

# 控制面板实体族（增补迁移 002–026）

`001_initial.sql` 定义基础实体，后续 002–026 成对迁移增量扩展控制面板；本页按迁移编号登记新增实体与归属，字段字典见 [`index.md`](index.md) 第 2 节，仓储映射见 [`../../architecture/data-and-adapter.md`](../../architecture/data-and-adapter.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    AGENTS ||--o| PROACTIVE_CARE_CONFIG : "agent_id"
    AGENTS ||--o{ KNOWLEDGE_BASES : owns
    KNOWLEDGE_BASES ||--o{ KNOWLEDGE_DOCUMENTS : contains
    AGENTS ||--o{ SKILL_PACKAGES : installs
    USERS ||--o{ BRIDGE_CONNECTIONS : owns
    USERS ||--o{ SSO_LOGIN_STATES : temporary
    AGENTS ||--o{ TEAMS : coordinates
    THREADS ||--o{ TRAJECTORY_EVENTS : records
```

图中 10 个实体对应 010、016、019、025 等迁移引入的表；`SSO_LOGIN_STATES` 为临时表（`AGENTS.md` §7 明确不套用资源表约定）。

## 2. 精确字段字典（增补实体）

| 迁移 / 表 | 关键字段与默认值 | 定义锚点 |
|---|---|---|
| `002_cron_mcp_and_skill_packages.sql` | Cron MCP 配置、`skill_packages` 初始列 | `src/octop/infra/db/migrations/002_cron_mcp_and_skill_packages.sql` |
| `005_shared_experts_sso_knowledge.sql` | `published_experts`、`sso_providers`、`knowledge_bases` / `knowledge_documents` | `src/octop/infra/db/migrations/005_shared_experts_sso_knowledge.sql` |
| `006_user_permissions.sql` | 用户模块权限列 | `src/octop/infra/db/migrations/006_user_permissions.sql` |
| `007_resource_identity_and_profile.sql` | 资源表 `{entity}_id` 字符串键与头像扩展 | `src/octop/infra/db/migrations/007_resource_identity_and_profile.sql` |
| `010_thread_message_projection.sql` | `thread_messages` 版本化投影 | `src/octop/infra/db/migrations/010_thread_message_projection.sql` |
| `012_trajectory_events.sql` | `trajectory_events` 轮次轨迹 | `src/octop/infra/db/migrations/012_trajectory_events.sql` |
| `013_connector_instances.sql` | `connector_instances` 与 MCP 绑定 | `src/octop/infra/db/migrations/013_connector_instances.sql` |
| `016_agent_teams.sql` | AgentTeams 协调者/成员 | `src/octop/infra/db/migrations/016_agent_teams.sql` |
| `019_bridge_connections.sql` | `bridge_connections` 对端连接 | `src/octop/infra/db/migrations/019_bridge_connections.sql` |
| `021_skill_package_download.sql` / `022_skill_package_shared.sql` | 技能包下载与共享标记 | `src/octop/infra/db/migrations/021_skill_package_download.sql`、`022_skill_package_shared.sql` |
| `025_user_mfa.sql` | 用户 MFA / TOTP / WebAuthn / recovery codes | `src/octop/infra/db/migrations/025_user_mfa.sql` |
| `026_invite_redemptions.sql` | 邀请兑换记录 | `src/octop/infra/db/migrations/026_invite_redemptions.sql` |

`_schema_version` 是已应用迁移**水位**，不是每次编辑的变更日志；未发布改动折进当前未发布 `00N`，只在版本已发布或本地库会跳过变化时才新开编号（`AGENTS.md` §7）。

## 3. 读写归属矩阵（增补实体）

| 存储载体 | 权威写入方（Writers） | 读取消费方（Readers） | 并发与原子性 |
|---|---|---|---|
| `knowledge_bases` / `knowledge_documents` | `KnowledgeRepo`（`src/octop/infra/db/repos/knowledge.py`） | `src/octop/api/routers/knowledge_bases.py:802`、RAG 检索 | 参数化 SQL；文档数/体积受 `KNOWLEDGE_DOC_LIMIT` / `KNOWLEDGE_DOC_TOO_LARGE` 约束 |
| `skill_packages` | `SkillPackageRepo`（`src/octop/infra/db/repos/skill_packages.py`） | `api/routers/skill_packages.py`、`infra/skills/` | 名称唯一，`SKILL_PACKAGE_NAME_TAKEN`(409) |
| `bridge_connections` | `BridgeConnectionRepo`（`src/octop/infra/db/repos/bridge_connections.py`） | `BridgeManager`（`src/octop/infra/server.py:673-679`） | 自动重连 best-effort |
| `trajectory_events` | `TrajectoryService`（`src/octop/infra/server.py:558-561`） | `api/routers/chat/trajectory.py` | 追加-only 事件流 |
| `thread_messages` | `TurnHistoryTracker`（`src/octop/infra/gateway/process/processor.py:2265`） | `src/octop/api/routers/chat/history.py:453` | 版本化投影 |
| `published_experts` | `PublishedExpertRepo`（`src/octop/infra/db/services.py:77`） | 专家市场路由 | slug 唯一，`PUBLISHED_EXPERT_SLUG_TAKEN`(409) |
| `sso_login_states` | SSO 流程（`infra/auth/sso/`） | 回调校验 | 临时行，短 TTL |

## 4. 字段增删改共变清单（Schema Change Playbook）

1. 每个迁移必须同时有 `.sql` 与 `.pg.sql` 两份，SQLite 与 PostgreSQL 共享同一 schema（`AGENTS.md` §7）。
2. 新增资源表遵循整数 `id` + 字符串 `{entity}_id` UNIQUE + 子表引用字符串键；`users` 例外仍用整数 `user_id` 外键。
3. 更新 `RepoBundle` 字段与 `SharedServices` 转发属性（`src/octop/infra/db/services.py:53-272`），否则运行时取不到新仓储。
4. 同步 [`index.md`](index.md) 字段字典、[`../../contracts/api-reference.md`](../../contracts/api-reference.md) 对应分组页与 `tests/unit/db/` 版本断言；迁移改动后运行 `uv run pytest tests/unit/db -q`。
