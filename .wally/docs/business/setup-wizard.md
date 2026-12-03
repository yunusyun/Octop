---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [src/octop/api/routers/setup.py, src/octop/infra/setup/completion.py, src/octop/infra/server.py, src/octop/config.py, deploy/docker/docker-compose.yml, .env.example]
symbols: [WizardTokenStore, bind_control_plane, _open_control_plane, _emit_wizard_password, seal_setup_wizard_if_installed, SETUP_REQUIRED, corrupt_config_error]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [contracts/configuration.md, contracts/error-codes.md, operations/deployment-and-runtime.md]
---

# WF-04 · 首启向导与控制面板库绑定

首次启动完成数据库选择、管理员创建与 JWT 密钥生成；未绑定库时 `setup_lockdown` 只放行向导路径，控制面板库一旦绑定即 `bind_control_plane` 热装配运行时。环境变量引导见 [`../contracts/configuration.md`](../contracts/configuration.md)，部署注入见 [`../operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md)。

## 1. 符号级端到端执行调用树

```text
Trigger: octop run / Docker 首启 (src/octop/launch.py:67)
  -> OctopServer.start() (src/octop/infra/server.py:400)
     ├─ [guard: 延迟绑定] should_defer_control_plane_db (:443) -> True 时仅发向导密码并 return (:450-453)
     └─ [正常路径] _open_control_plane(config) (:477)
          ├─ open_database -> run_migrations -> build_shared_services -> _ensure_jwt_secret (:479-486)
          └─ _boot_runtime(config) (:498) 完整装配

Trigger: POST /api/setup/database (src/octop/api/routers/setup.py:359)
  -> 探测连接 -> 持久化 config.database -> server.bind_control_plane() (server.py:460)
       ├─ if database_bound: return（幂等）
       ├─ load_config(self.paths.config) (:469)
       └─ await self._open_control_plane(config) (:471)

Trigger: POST /api/setup/verify-password (:421) / initial-admin (:443) / finish (:528)
  -> WizardTokenStore(ttl_seconds=300) (src/octop/infra/server.py:328) 校验短时令牌
  -> seal_setup_wizard_if_installed (src/octop/infra/setup/completion.py / server.py:715-717)
```

Docker 快捷路径：`OCTOP_DEFAULT_PASSWORD` 合法时由 `octop init` 直接创建管理员，非法或留空则启动 Web 向导，解锁密码写 `/data/.octop/octop-login.txt`（`deploy/docker/docker-compose.yml:19-21`、`.env.example:21-29`）。

## 2. 分阶段业务规则与分支判定表

| 阶段 | 负责函数 | 精确条件 / 阈值 | 命中分支 | 副作用 |
|---|---|---|---|---|
| 密码策略 | `.env.example:22` / `README.md:300` | 至少 8 位且含字母与数字 | 弱密码被策略拒绝 → 走向导 | 不创建管理员 |
| 向导密码 | `_emit_wizard_password`（`src/octop/infra/server.py:763-804`） | `require_setup_password == True` | 生成一次性密码打印横幅并写 `octop-login.txt` | `~/.octop/octop-login.txt` |
| 令牌时效 | `WizardTokenStore(ttl_seconds=300)`（`src/octop/infra/server.py:328`） | 超 300 秒 | `SETUP_TOKEN_INVALID`(401)（`src/octop/infra/errors.py:38`） | 拒绝 |
| 密码错误 | `src/octop/api/routers/setup.py:421` | 不匹配 | `SETUP_PASSWORD_WRONG`(401)（`src/octop/infra/errors.py:36`） | 拒绝 |
| 频率限制 | `setup.py` + `SETUP_RATE_LIMITED`(429)（`src/octop/infra/errors.py:37`） | 尝试过频 | 429 | 锁定 |
| 库非空 | `bind_control_plane`（`src/octop/infra/server.py:460-471`） | 已绑定 | `DATABASE_NOT_EMPTY`(409)（`src/octop/infra/errors.py:18`） | 拒绝重复绑定 |
| 库未就绪 | `require_database`（`src/octop/api/deps.py:102-109`） | `database_bound == False` | `SETUP_REQUIRED`，`status=503` | 阻断业务写 |
| 配置损坏 | `load_config`（`src/octop/config.py:606-618`） | `JSONDecodeError` / 非 dict | 抛 `ValueError` 且**不回写**任何设置 | 无写入 |
| 历史遗留 | `has_history_v2`（`src/octop/infra/server.py:444-449`） | 延迟绑定且检测到 v2 | 抛 `ValueError` 阻断启动 | 保护历史 |

## 3. 状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> unbound: 首启且无 config.database
    unbound --> probing: POST /api/setup/test-database
    probing --> bound: POST /api/setup/database 成功
    unbound --> bound: 已有 config.database 直接 _open_control_plane
    bound --> sealed: POST /api/setup/finish
    sealed --> [*]
    probing --> unbound: 探测失败
```

- **不可违反的不变量**：`_open_control_plane` 失败时必须回滚——若 `services is None` 则 `db.close()`，否则 `_teardown_runtime()` 清理（`src/octop/infra/server.py:488-496`）；`load_config` 遇损坏配置绝不合并空字典回写（`src/octop/config.py:609-618`，issue #730）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 | 检测条件 | 保护 / 回滚动作 |
|---|---|---|
| 重复绑定 | `database_bound`（`src/octop/infra/server.py:397-398`） | `bind_control_plane` 直接 return |
| 热切换 DB | `AppRuntime.replace_services`（`src/octop/infra/server.py:296-315`） | 仅在 `user_count == 0` 时重绑定，逐个 retarget 单例 |
| 凭据安全 | `corrupt_config_error`（`src/octop/infra/errors.py:428-439`） | 错误信息只带路径与解析位置，绝不回显文件内容 |
| JWT 密钥 | `_ensure_jwt_secret`（`src/octop/infra/server.py:883-885`） | `secret_repo.get_or_create("jwt", os.urandom(32))` 幂等 |
| 退役配置 | `_warn_retired_history_config`（`src/octop/config.py:591-593`） | 仅告警并忽略，不改变任何值 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改 `config.json` 段：必须同步 `src/octop/config.py:161-168` 默认值、`:514-588` 校验、`deploy/docker/docker-compose.yml:45-68` 注入列表与本页第 2 节条件表。
2. 改向导端点：`src/octop/api/routers/setup.py` 10 条路由 → `WizardTokenStore` TTL → [`../contracts/api-reference.md`](../contracts/api-reference.md) 的 setup 分组页 → `tests/unit/setup/`。
3. 改绑定顺序：核对 `src/octop/infra/server.py:477-496` 与 `AppRuntime.replace_services`（`:296-315`），保证失败可干净重试。
4. 必跑回归：`uv run pytest tests/unit/setup tests/unit/db -q`；跨版本升级另核 `README.md:360-368` 的备份与迁移提示。
