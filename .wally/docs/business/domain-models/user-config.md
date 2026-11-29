---
kind: domain-model
scope: user-and-config-entities
status: draft
origin: generated
source_paths: [src/octop/infra/db/migrations/001_initial.sql, src/octop/infra/db/migrations/009_user_invites.sql, src/octop/infra/db/migrations/014_user_policy.sql, src/octop/infra/db/migrations/018_user_role.sql, src/octop/config.py, src/octop/infra/app_config.py]
symbols: [users, providers, voice_providers, storage_backends, settings, secrets, audit_log, usage_log, OctopConfig, AppConfigSnapshot]
upstream: [business/index.md, business/domain-models/index.md]
downstream: [contracts/configuration.md, contracts/error-codes.md, business/wf-setup-wizard.md]
---

# 聚合实体：用户、凭据与运行时配置

`users` 是登录身份与权限根；`providers`、`storage_backends`、`settings`、`secrets`、`audit_log`、`usage_log` 承载模型、存储、KV 配置、密钥与审计。进程级配置对象 `OctopConfig` 与磁盘 `config.json` 的读写分离见 [配置手册](../../contracts/configuration.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    USERS ||--o{ AUDIT_LOG : "actor"
    USERS ||--o{ USAGE_LOG : "user_id"
    USERS ||--o{ USER_POLICIES : "user_id"
    USERS ||--o{ USER_INVITES : "inviter"
    PROVIDERS ||--o{ USAGE_LOG : "model"
    STORAGE_BACKENDS ||--o{ BACKUP_CONFIG : "remote_backend_id"
    USERS {
        int id PK
        string username UK
        string role
    }
    PROVIDERS {
        string name UK
        string base_url
    }
```

## 2. 精确字段字典（Exact Schema Dictionary）

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `users.id` | `INTEGER PK AUTOINCREMENT` | 自动生成 | 子表引用整数 `user_id` | `src/octop/infra/db/migrations/001_initial.sql:17` |
| `users.username` / `password_hash` | `TEXT UNIQUE NOT NULL` / `TEXT NOT NULL` | 必填 | argon2 哈希，不明文 | `:18-19` |
| `users.role` | `TEXT NOT NULL` | 必填 | admin 判定 `src/octop/api/deps.py:275` | `:20` |
| `users.locale` | `TEXT NOT NULL` | `'zh'` | 支持 `zh` / `en` | `:23` |
| `users.login_failed_count` / `login_locked_until` | `INTEGER NOT NULL` | `0` | 登录锁定计数与时间戳 | `:25-26` |
| `users.preferences_json` | `TEXT NOT NULL` | `'{}'` | 用户偏好 KV | `:27` |
| `providers.name` / `kind` | `TEXT NOT NULL UNIQUE` / `TEXT NOT NULL` | 必填 | 名称键配置表，例外于双键约定 | `:54-55` |
| `providers.base_url` / `api_key` / `models_json` | `TEXT` | 可空 | 凭据不回显、不进日志 | `:56-59` |
| `voice_providers.capability` | `TEXT NOT NULL` | 必填 | 决定转写/合成能力 | `:70` |
| `storage_backends.kind` / `bucket` / `region` | `TEXT` | 可空 | 远端备份与工作区后端 | `:209-214` |
| `usage_log.input_tokens` / `output_tokens` / `total_tokens` | `INTEGER NOT NULL` | `0` | 追加日志 | `:188-190` |
| `usage_log.source` | `TEXT NOT NULL` | `'chat'` | 调用来源 | `:191` |
| `settings.key` / `value` | `TEXT PRIMARY KEY` / `TEXT NOT NULL` | 必填 | KV 配置，初始写入 `active_stt_provider` 与 `active_tts_provider` | `:199-204` |
| `secrets.k` / `v` / `rotated_at` | `TEXT PK` / `BLOB NOT NULL` / `INTEGER` | 必填 | 密钥与轮换时间 | `:225-228` |
| `audit_log.action` / `target` / `payload` | `TEXT` | `action` 必填 | 追加审计 | `:235-237` |
| `config.json` 顶层键 | `OctopConfig` 字段投影 | 见 `_defaults_for_file` | `src/octop/config.py:161` | `src/octop/config.py:129` |
| `database` 段 | `DatabaseConfig` | 默认 `sqlite` / `octop.db` | `src/octop/config.py:45-46` | `src/octop/config.py:366` (`parse_database_config`) |
| `backup` 段 | `BackupConfig` | `schedule='cron:0 4 * * *'`、`retention_count=7` | `src/octop/config.py:97-107` | `src/octop/config.py:221` (`_parse_backup_section`) |
| `tls` / `capabilities` 段 | `TlsConfig` / `CapabilitiesConfig` | 默认关闭 | `src/octop/config.py:79`、`:124` | `src/octop/config.py:171`、`:212` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名或路径 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| `users` | `users` | `initial_admin`（`src/octop/api/routers/setup.py:443`）、`src/octop/infra/users/` | `src/octop/infra/db/services.py:57` (`user_repo`) | `username` UNIQUE |
| `providers` / `voice_providers` | 名称键表 | `src/octop/api/routers/providers.py:349` | `src/octop/infra/db/services.py:61`、`:79` | `name` UNIQUE |
| `storage_backends` | `storage_backends` | `src/octop/api/routers/storage_backends.py` | `src/octop/infra/backend/resolver.py:92` | `name` UNIQUE |
| `settings` | `settings` | `boot_from_services`（`src/octop/infra/server.py:485`） | `src/octop/infra/db/services.py:72` | KV 主键 |
| `secrets` | `secrets` | `_ensure_jwt_secret`（`src/octop/infra/server.py:486`） | `src/octop/infra/db/services.py:69` | BLOB 加密 |
| `audit_log` / `usage_log` | 追加日志表 | `src/octop/api/routers/admin.py:51`、`:79` | `src/octop/infra/db/services.py:70-71` | 仅追加，四个索引（`src/octop/infra/db/migrations/001_initial.sql:193-196`、`:239-242`） |
| `user_policies` | `user_policies`（`src/octop/infra/db/migrations/014_user_policy.sql:6`） | 权限策略 | `src/octop/infra/users/permissions.py:465` (`LEGACY_GRANTS`) | 按用户 |
| `user_role` | `user_role`（`src/octop/infra/db/migrations/018_user_role.sql:6`） | 角色管理 | `src/octop/api/routers/user_roles.py` | 角色键 |
| `user_invites` | `user_invites`（`src/octop/infra/db/migrations/009_user_invites.sql:3`） | 邀请创建 | 兑换流程 | v26 追加兑换表 |
| `config.json` | `~/.octop/config.json` | `save_structured_config`（`src/octop/infra/app_config.py:160`） | `load_config`（`src/octop/config.py:596`） | `_apply_structured`（`:334`）从 `dict(existing)` 起步保留未知键；`write_json_atomic` 整体写回，并发写存在最后写入者胜出风险 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增 `OctopConfig` 字段：改 `src/octop/config.py:129` → 同步 `:161` 默认投影、`:514` 校验、`src/octop/infra/app_config.py:26` 环境变量覆盖白名单 → 更新 [配置手册](../../contracts/configuration.md) 与 [首装向导流程](../wf-setup-wizard.md)。
- 修改 `users` 登录相关字段：同步 `src/octop/config.py:133-135` 的 TTL / 失败次数 / 锁定时长默认值与 `src/octop/infra/errors.py:29` (`LOGIN_LOCKED`)。
- 调整审计或用量表：补 `src/octop/infra/db/services.py:70-71` 仓储映射与索引 DDL，追加日志表禁止改成可变更新。
- `config.json` 保存时经 `_apply_structured`（`src/octop/infra/app_config.py:334`）从存量合并，未知键会保留；但 `save_raw_config`（`:176`）是整文件替换，且两者都用 `write_json_atomic` 整体写回，并发修改仍可能互相覆盖，该陷阱已登记于 [高危雷区](../../operations/pitfalls-and-adr.md)。
