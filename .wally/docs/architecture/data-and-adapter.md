---
kind: component
scope: data-and-adapter
status: draft
origin: generated
source_paths: [src/octop/infra/db/services.py, src/octop/infra/db/pool.py, src/octop/infra/db/factory.py, src/octop/infra/db/migrate.py, src/octop/infra/backend/resolver.py, src/octop/config.py]
symbols: [RepoBundle, SharedServices, DatabasePool, open_database, run_migrations, SealedProviderRepo, SealedBackendRepo, SecretRepo, resolve_backend, _base]
upstream: [architecture/index.md, overview/system-architecture.md]
downstream: [integrations/index.md, business/domain-models/index.md, operations/pitfalls-and-adr.md]
---

# 数据持久化、缓存与传输底座组件

`data-and-adapter` 封装控制面板数据库（SQLite WAL / PostgreSQL）、参数化仓储、凭据加密、工作区存储后端解析与远程探测；具体外部下游业务字典契约一律在 [`integrations/downstream/`](../integrations/index.md) 独立展开，本页只讲本地持久化与通用底座。字段字典见 [`business/domain-models/index.md`](../business/domain-models/index.md)。

## 1. 本地持久化契约（SQL / 文件存储）

| 存储载体 | 主键 / 唯一约束 | 权威读写函数 | 事务、锁与安全约束 |
|---|---|---|---|
| SQLite `octop.db` | 资源表 `id` 整数 PK + `{entity}_id` 字符串 UNIQUE | `DatabasePool`（`src/octop/infra/db/pool.py`）、`RepoBundle.from_pool`（`src/octop/infra/db/services.py:93-133`） | 同步 `sqlite3` + WAL；全部 SQL 参数化；`_base.py` 统一占位符 |
| PostgreSQL | 同上（迁移文件 `*.pg.sql` 成对） | `open_database`（`src/octop/infra/db/factory.py`）、`psycopg_pool` | 与 SQLite 共享同一 schema；`config.database` 或 `OCTOP_DATABASE_URL` 选择 |
| 迁移 `00N_*.sql` / `.pg.sql` | `_schema_version` 水位 | `run_migrations`（`src/octop/infra/db/migrate.py`）、`src/octop/infra/server.py:481` | 编号对为 v(N-1)→vN 权威 DDL；`migrate.py` helper 必须幂等 |
| `~/.octop/config.json` | 单文件 | `load_config`（`src/octop/config.py:596-632`）、`validate_persisted_config`（`:514`） | 损坏文件抛错且**绝不回写空字典**（`:609-618`），密钥不进错误信息 |
| `~/.octop/secrets/` | JWT 密钥 / 频道 token | `SecretRepo.get_or_create("jwt", os.urandom(32))`（`src/octop/infra/server.py:883-885`） | 明文不落日志；文件权限 0600（`src/octop/infra/cloud/tencent.py:43-52`） |
| `~/.octop/agents/<id>/` | 专家工作区 | `BackendWorkspace`（外部库）经 `resolve_backend`（`src/octop/infra/backend/resolver.py`） | 内容读写禁止用 `agent.backend` 或裸 `Path.write_text`（`AGENTS.md` §7） |

`RepoBundle` 聚合 38 个按表仓储（`src/octop/infra/db/services.py:15-49` 的 import 清单），`SharedServices` 用属性逐个转发（`:142-272`）；`SealedProviderRepo` / `SealedBackendRepo` / `SealedVoiceProviderRepo` 用同一 `SecretRepo` 包装凭据字段（`:102`、`:114`、`:120`）。

## 2. 缓存指纹与失效机制

| 缓存维度 | 实现细节与常量 | 源码锚点 |
|---|---|---|
| 目录市场缓存 | `_CACHE_TTL_SECONDS = 30.0`，双槽 `_plugin_cache` / `_expert_cache` 加线程锁 | `src/octop/infra/market/source.py:16-45` |
| 云资源列表缓存 | `REGION_CACHE_TTL_S = 300`、`INSTANCE_CACHE_TTL_S = 30`、指标 `METRIC_CACHE_TTL_S = 15` | `src/octop/infra/cloud/tencent.py:513-516`、`:637-639` |
| 记忆实例 LRU | `_MAX_CACHED = 16`，键含 `ns:backend:backend_config` 指纹 | `src/octop/api/common/memory_client.py:54-100` |
| 写后失效入口 | `invalidate_cached_memory(agent_id)` | `src/octop/api/common/memory_client.py:218-219` |

## 3. 通用外部传输底座（Transport Base）

| 底座类 / 函数 | 统一鉴权注入 | 默认超时与重试 | 无外部环境时的兜底 | 源码锚点 |
|---|---|---|---|---|
| `_http_request`（SkillHub） | `Accept` + `User-Agent: octop-skillhub-market/1.0` | `timeout=10/30s`，分块读取 + 体积上限 | 抛 `SkillHubMarketError` / `Timeout`，不写残缺包 | `src/octop/infra/skills/skillhub_market.py:89-145` |
| `fetch_bytes`（Portal 市场） | `Accept: application/json` + `User-Agent: Octop` | `FETCH_TIMEOUT_SECONDS = 8.0`，`MAX_INDEX_BYTES = 1 MiB` | `PortalMarketError` 标记 `network` 布尔 | `src/octop/infra/market/http.py:19-22`、`:93-127` |
| `_post_json`（腾讯云 OAuth） | `Content-Type: application/json` | `timeout=20s` | `CloudError("腾讯云 OAuth 网关不可达")` | `src/octop/infra/cloud/tencent.py:86-111` |
| `_http_get`（Skills Hub） | `GITHUB_TOKEN`/`GH_TOKEN` 仅对 `api.github.com` 注入 Bearer | 指数退避 `_compute_backoff_seconds` | 403 降级 + 重试 | `src/octop/infra/skills/skills_hub.py:135-138`、`:178-210` |

- **继承/调用本底座的业务封装清单**：`integrations/downstream/skillhub-market.md`、`octop-market.md`、`tencent-cloud.md`、`octop-memory.md`，完整索引见 [`integrations/index.md`](../integrations/index.md)；`resolve_backend` 解析出的远程存储（COS/S3/TOS/Docker/PostgreSQL）另见同页。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增/改表结构：必须成对新增 `src/octop/infra/db/migrations/00N_*.sql` 与 `.pg.sql`，更新 `tests/unit/db/test_db_pool.py` 的版本断言，再跑 `uv run pytest tests/unit/db -q`。
2. 新增 repo：在 `src/octop/infra/db/services.py:15-49` 补 import、`:53-92` 加字段、`:93-133` 构造、`:142-272` 加转发属性；缺一处会导致 `SharedServices` 无该属性。
3. 新增持久化状态文件：若影响概览/目录状态，同步加入对应缓存指纹监控列表，否则读取端长期命中陈旧缓存。
4. 改工作区后端：核对 `src/octop/infra/backend/resolver.py` 与 `probe.py` 的协议分支，并更新 [`operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) 的「禁止直接 `Path.write_text`」雷区。
