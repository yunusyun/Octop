---
kind: workflow
scope: WF-02-setup-wizard
status: draft
origin: generated
source_paths: [src/octop/api/routers/setup.py, src/octop/api/middleware/setup_lockdown.py, src/octop/infra/server.py, src/octop/config.py, src/octop/infra/db/migrations/001_initial.sql, src/octop/infra/errors.py]
symbols: [begin_setup, apply_database, initial_admin, finish, should_defer_control_plane_db, bind_control_plane, _open_control_plane, WizardTokenStore]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [architecture/data-and-adapter.md, contracts/configuration.md, contracts/error-codes.md]
---

# WF-02 · 首装向导与控制面绑定

首次启动时控制面数据库可延迟到向导选择后端后再绑定；向导完成前全站被锁定，仅 `/api/setup/` 与 `/api/health/` 放行。最终产物是 `config.json` 的 `database` 段、初始管理员用户与迁移到 v26 的控制面库。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
octop run -> src/octop/launch.py:86 OctopServer() -> :87 await srv.start()
  ├─ [defer 判定] src/octop/infra/server.py:443 should_defer_control_plane_db(config, paths)
  │    ├─ [if has_history_v2] :446 -> raise ValueError("Cannot migrate history v2 ...")
  │    └─ [defer] :450-453 置 _started=True、发向导密码、记录日志并 return（services 仍为 None）
  ├─ [锁定守门] src/octop/api/middleware/setup_lockdown.py:25 _lockdown()
  │    └─ 非 _OPEN_PREFIXES (:17) -> :42-45 返回 503 {"setup_required": True}
  ├─ [WizardTokenStore] src/octop/infra/server.py:328 ttl_seconds=300（5 分钟令牌）
  ├─ [Step 1] POST /api/setup/begin -> src/octop/api/routers/setup.py:404 begin_setup()
  ├─ [Step 2] POST /api/setup/verify-password -> :421 verify_password()
  ├─ [Step 3] POST /api/setup/test-database -> :335 test_database()
  ├─ [Step 4] POST /api/setup/database -> :359 apply_database()
  │    └─ src/octop/infra/server.py:460 bind_control_plane() -> :469 load_config -> :471 _open_control_plane
  ├─ [Step 5] src/octop/infra/server.py:479 open_database() -> :481 run_migrations() -> :482 build_shared_services()
  ├─ [Step 6] POST /api/setup/initial-admin -> src/octop/api/routers/setup.py:443 initial_admin()
  ├─ [Step 7] POST /api/setup/test-provider -> :506 test_provider_draft()
  └─ [Step 8] POST /api/setup/finish -> :528 finish() -> 置向导完成，解除锁定
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 是否需要向导 | `should_defer_control_plane_db` (`src/octop/infra/server.py:443`) | greenfield 且 `config.json` 未写 `database` | 延迟绑定，`services=None` (`:452-453`) | 仅发出向导密码 |
| 向导开放判定 | `_enforce_wizard_open` (`src/octop/api/routers/setup.py:153`) | 已完成初始化则拒绝 | `SETUP_REQUIRED` 类错误 | 不改数据库 |
| 密码强度 | `_resolve_admin_password` (`src/octop/api/routers/setup.py:124`) | `OCTOP_REQUIRE_SETUP_PASSWORD` 与 `require_setup_password`（`src/octop/config.py:143`） | 不满足抛 `SETUP_PASSWORD_WRONG` / 限流 `SETUP_RATE_LIMITED` | 不写用户表 |
| 数据库非空 | `apply_database` (`src/octop/api/routers/setup.py:359`) | 目标库已有数据 | `DATABASE_NOT_EMPTY`（`src/octop/infra/errors.py:18`） | 不覆盖既有控制面 |
| 令牌时效 | `WizardTokenStore` (`src/octop/infra/server.py:328`) | `ttl_seconds=300` | 过期令牌 → `SETUP_TOKEN_INVALID`（`src/octop/infra/errors.py:38`） | 令牌内存态失效 |
| 迁移水位 | `run_migrations` (`src/octop/infra/server.py:481`) | `_schema_version` 当前值 | 逐号应用到 v26（`tests/unit/db/test_db_pool.py:149`） | 更新 `_schema_version`（`src/octop/infra/db/migrations/001_initial.sql:269`） |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> deferred: 启动时未绑定控制面 (src/octop/infra/server.py:443)
    deferred --> locked: 全站 503 (src/octop/api/middleware/setup_lockdown.py:42)
    locked --> token_issued: verify-password 通过
    token_issued --> db_bound: apply_database 成功 (src/octop/infra/server.py:471)
    db_bound --> admin_created: initial_admin 成功
    admin_created --> finished: finish 完成
    deferred --> running: 已有 config.json database 段，直接绑定
```

- **不可违反的业务不变量**：`bind_control_plane` 是幂等的，已绑定时直接返回（`src/octop/infra/server.py:467-468`）；切换正在运行的库必须走 `rebind_control_plane` 且要求 `user_count == 0`（`:464-465` 注释约束）。
- **失败回滚不变量**：`_open_control_plane` 内任意异常会关闭 DB 或拆卸运行时（`src/octop/infra/server.py:488-495`），保证重试从干净状态开始。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 未完成向导访问业务 API | `src/octop/api/middleware/setup_lockdown.py:25` | 503 `{"setup_required": True}`，不触发任何领域逻辑 |
| 损坏的 config.json | `src/octop/config.py:609-618` | 抛带路径与行列号的 `ValueError`，**不改写原文件** |
| 目标库已有数据 | `src/octop/infra/errors.py:18` | `DATABASE_NOT_EMPTY` 拒绝覆盖 |
| 绑定过程异常 | `src/octop/infra/server.py:488-495` | `db.close()` 或 `_teardown_runtime()` 回滚 |
| 历史 v2 数据未带原库 | `src/octop/infra/server.py:446-449` | 直接抛错阻止迁移，避免静默丢数据 |
| 预置项查询 | `GET /api/setup/presets`（`src/octop/api/routers/setup.py:288`）、`GET /api/setup/status`（`:308`） | 只读，不产生写入 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 入向参数与权限入口：`src/octop/api/routers/setup.py:288-529` 八个端点与 [入向接口契约全集](../contracts/api-reference.md)。
2. 配置持久化：`src/octop/config.py:596` (`load_config`)、`:514` (`validate_persisted_config`) 与 `src/octop/infra/app_config.py:160` (`save_structured_config`)，详见 [配置手册](../contracts/configuration.md)。
3. 数据库绑定与迁移：`src/octop/infra/server.py:477` (`_open_control_plane`)、[数据与底座](../architecture/data-and-adapter.md) 的双方言迁移纪律。
4. 错误码与锁定白名单：`src/octop/infra/errors.py:17-38`、`src/octop/api/middleware/setup_lockdown.py:17`、[错误码字典](../contracts/error-codes.md)。
5. 必跑回归：`uv run pytest tests/integration/test_setup_database.py -q`，并按 [构建与单测映射](../operations/dev-and-test.md) 补 postgres 分支用例。
