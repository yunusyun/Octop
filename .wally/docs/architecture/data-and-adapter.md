---
kind: component
scope: data-and-adapter
status: draft
origin: generated
source_paths: [src/octop/infra/db/services.py, src/octop/infra/db/migrations/001_initial.sql, src/octop/infra/backend/adapter.py, src/octop/infra/backend/resolver.py, src/octop/config.py]
symbols: [RepoBundle, SharedServices, build_shared_services, row_to_backend_spec, resolve_agent_backend_spec, DatabaseConfig]
upstream: [architecture/agent-runtime.md, architecture/api-service.md]
downstream: [integrations/index.md, business/domain-models/index.md, operations/deployment-and-runtime.md]
---

# 数据持久化与传输底座组件（控制面 DB / 工作区后端）

本页聚焦**控制面数据库仓储集合、迁移契约与工作区后端解析底座**；各外部下游系统的业务封装层（组装什么请求字典、解包什么返回字段）一律在 [上下游集成总览](../integrations/index.md) 及其 `downstream/` 子页独立展开，禁止在本页省略带过。

## 1. 本地持久化契约（SQL / 文件存储）

| 表名 / 磁盘路径模式 | 主键 / 唯一约束 | 权威读写函数（`路径:行号`） | 事务、锁与安全约束 |
|---|---|---|---|
| SQLite 控制面库 | `~/.octop/octop.db`（默认） | `open_database` (`src/octop/infra/db/factory.py:34`) | WAL 模式；`PRAGMA foreign_keys = ON` (`src/octop/infra/db/migrations/001_initial.sql:12`) |
| PostgreSQL 控制面库 | `postgresql://` 连接串 | `DatabaseConfig.postgresql_conninfo` (`src/octop/config.py:67`) | 密码经 `quote` 转义，禁止明文回显；端口校验 `1-65535` (`src/octop/config.py:390`) |
| `users` | `id` 整数 PK、`username` UNIQUE | `RepoBundle.user_repo` (`src/octop/infra/db/services.py:57`) | 子表引用整数 `user_id`，登录身份为 `username` |
| `agents` | `agent_id` UNIQUE、`UNIQUE(user_id, name)` | `RepoBundle.agent_repo` (`src/octop/infra/db/services.py:60`) | 子表外键引用公开串 `agent_id`（`src/octop/infra/db/migrations/001_initial.sql:32-33`） |
| `sessions` / `threads` | `session_key` / `thread_id` UNIQUE | `session_repo` (`src/octop/infra/db/services.py:64`)、`thread_repo` (`:65`) | 线程复用是行更新，不换 `session_key` |
| `_schema_version` | 单行版本水印 | `run_migrations` (`src/octop/infra/db/migrate.py:2766`) | 当前版本 `26`，断言位于 `tests/unit/db/test_db_pool.py:149` |
| `config.json` | 单实例文件 | `load_config` (`src/octop/config.py:596`) | 损坏文件抛 `ValueError` 且不改写原文件（`:609-618`） |

`RepoBundle` 是冻结 dataclass（`src/octop/infra/db/services.py:53`），由 `from_pool` (`:93`) 构建；`SharedServices` (`:136`) 把 35 个仓储镜像为属性（`:146-272`），并由 `build_shared_services` (`:280`) 装配。路由层禁止在模块级直接 import `infra/db/repos/*`，必须经 `server.services` 取用。

## 2. 连接池、事务与迁移边界

| 机制维度 | 实现细节与常量 | 源码锚点（`路径:行号`） |
|---|---|---|
| 驱动白名单 | `_VALID_DRIVERS = {"sqlite", "postgresql"}` | `src/octop/config.py:22` (`_VALID_DRIVERS`) |
| 默认连接参数 | `driver="sqlite"`、`sqlite_path="octop.db"`、`port=5432` | `src/octop/config.py:45`、`:46`、`:48` |
| 迁移文件布局 | 26 组编号迁移，每组 `.sql` 与 `.pg.sql` 成对，共 52 个文件 | `src/octop/infra/db/migrations/001_initial.sql:1`；版本号见 `src/octop/infra/db/migrations/026_invite_redemptions.sql:22` |
| 配置覆盖优先级 | 单次请求参数 > 环境变量 > `config.json` > 代码默认值 | `src/octop/config.py:628` (`merged = {**file_defaults, **raw}`)、`:638` (`_apply_database_env`) |
| 无统一内容指纹缓存 | 本仓未发现基于 `(mtime_ns, size)` 的全局缓存指纹模块；读路径一致性由 SQLite WAL 与仓储层事务保证 | `src/octop/infra/db/services.py:136` (`SharedServices`) |

## 3. 通用外部传输底座（Transport Base）

| 底座类 / 函数 | 统一鉴权注入 | 超时与重试 | 无外部环境时的行为 | 源码锚点 |
|---|---|---|---|---|
| `safe_request` | 调用方传入 `headers`，内置 SSRF 校验 | 由调用点显式传 `timeout` | 允许列表 `OCTOP_SSRF_ALLOWLIST` 控制可访问目标 | `src/octop/infra/utils/ssrf_guard.py:255`；`httpx.AsyncClient.request` 于 `:280` |
| `row_to_backend_spec` | 按 `storage_backends` 行解析凭据 | 无 | 本地 `filesystem` 适配器为默认 | `src/octop/infra/backend/adapter.py:46` |
| `resolve_agent_backend_spec` | 支持 `named` / `composite` / `postgres` 三类分支 | 无 | 回退到 harness 默认后端规格 | `src/octop/infra/backend/resolver.py:92`（分支 `:104`、`:116`、`:135`） |
| 沙箱规格 | `sandbox_scope` / `sandbox_prefix` 透传键 | 无 | 默认前缀 `octop_sandbox` | `src/octop/infra/backend/docker_spec.py:11`、`:29` |

- **继承/调用本底座的所有下游业务封装清单**：OAuth/MCP、SkillHub、语音、腾讯云、云桥接、备份远端、ACME 与模型重排，逐系统字典契约见 [上下游集成总览](../integrations/index.md) 与 [参数组装映射](../integrations/topology-and-mapping.md)。

## 4. 工作区内容与运行期目录

Agent 工作区内容文件（Markdown、技能、专家模板）只经外部库 `BackendWorkspace` 读写；系统态文件落在 `{workspace}/.octop/`，旧版认证落在 `{workspace}/.octop-auth`。运行期磁盘目录树契约详见 [部署与运行时](../operations/deployment-and-runtime.md)，控制面与工作区的分离边界见 [认知边界声明](../operations/boundary.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增表或字段：写 `NNN_description.sql` 与 `NNN_description.pg.sql` 成对迁移 → 提升 `tests/unit/db/test_db_pool.py:149` 的版本断言 → 补 `src/octop/infra/db/services.py:53` 的 `RepoBundle` 属性 → 更新 [领域模型总览](../business/domain-models/index.md)。
- 修改 SQL 表结构：检查 `src/octop/infra/db/migrate.py:2766` 的 SQLite 幂等 `ALTER` 辅助逻辑，避免重复执行 RENAME 重建。
- 变更数据库配置项：改 `src/octop/config.py:22` 白名单与 `:366` 解析函数 → 同步 `src/octop/infra/app_config.py:26` 环境变量覆盖表 → 跑 `uv run pytest tests/unit/db -q`。
- 新增状态文件时复核 `src/octop/config.py:596` 的默认写入逻辑，防止首启把未知键静默丢弃。
