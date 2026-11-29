---
kind: api-contract
scope: auth-users-api
status: draft
origin: generated
source_paths: [src/octop/api/routers/auth.py, src/octop/api/routers/setup.py, src/octop/api/routers/users.py]
symbols: [login, setup_presets, initial_admin, list_users, require_admin]
upstream: [contracts/api-reference.md, INDEX.md]
downstream: [contracts/error-codes.md, contracts/configuration.md]
---

# 认证、用户与首装入向接口契约

本组覆盖登录、多因素认证、设备码、OIDC/OAuth/LDAP、邀请、用户与用户组、首装向导、健康检查与 i18n 端点。全部端点由 `src/octop/api/app.py:246` 的挂载表注册，公共协议见 [入向接口契约全集](../api-reference.md)，错误语义见 [错误码字典](../error-codes.md)。

## 1. 公共协议、鉴权与响应包络

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 认证凭据提取 | `Authorization: Bearer` 或查询参数 `access_token`，滑动续期回写 `X-Octop-Access-Token` | `src/octop/api/deps.py:112`、`:170` |
| 免登白名单 | `/api/setup/`、`/api/health/`、`/api/i18n/`、`/api/connectors/oauth/callback` 等前缀与精确路径 | `src/octop/api/deps.py:41`、`:54` |
| 管理员判定 | `if not user.is_admin` 抛 `FORBIDDEN` | `src/octop/api/deps.py:275`、`:279-280` |
| 标准错误包络 | `{"error": {"code", "message", "details"}}`，本地化 `message` | `src/octop/infra/errors.py:417` |
| 首装锁定 | 未完成向导时非白名单路径返回 `503 {"setup_required": True}` | `src/octop/api/middleware/setup_lockdown.py:42` |

## 2. 全量入向端点索引（本组 97 个）

> 最终路径 = `src/octop/api/app.py:246-332` 挂载表中该模块的前缀 + 下表声明路径；本表逐条列出，不做省略。

| 路由文件 | 行号 | 方法 | 声明路径 | 鉴权级别 | 执行模式 |
|---|---|---|---|---|---|
| `src/octop/api/routers/setup.py:288` | `288` | `GET` | `/setup/presets` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/setup.py:294` | `294` | `GET` | `/setup/validate-token` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/setup.py:308` | `308` | `GET` | `/setup/status` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/setup.py:335` | `335` | `POST` | `/setup/test-database` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/setup.py:359` | `359` | `POST` | `/setup/database` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/setup.py:404` | `404` | `POST` | `/setup/begin` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/setup.py:421` | `421` | `POST` | `/setup/verify-password` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/setup.py:443` | `443` | `POST` | `/setup/initial-admin` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/setup.py:506` | `506` | `POST` | `/setup/test-provider` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/setup.py:528` | `528` | `POST` | `/setup/finish` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth.py:95` | `95` | `GET` | `/captcha` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth.py:186` | `186` | `POST` | `/login` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth.py:230` | `230` | `POST` | `/logout` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth.py:237` | `237` | `GET` | `/me` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth.py:245` | `245` | `POST` | `/change-password` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth.py:269` | `269` | `PATCH` | `/me` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth.py:296` | `296` | `POST` | `/me/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth.py:318` | `318` | `DELETE` | `/me/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:101` | `101` | `POST` | `/mfa/reauth` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:125` | `125` | `POST` | `/mfa/verify` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:146` | `146` | `POST` | `/mfa/passkey/options` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:158` | `158` | `GET` | `/passkey/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:172` | `172` | `POST` | `/passkey/login/options` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:180` | `180` | `POST` | `/passkey/login/verify` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:197` | `197` | `GET` | `/mfa/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:211` | `211` | `POST` | `/mfa/totp/begin` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:222` | `222` | `POST` | `/mfa/totp/confirm` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:235` | `235` | `DELETE` | `/mfa/totp` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:249` | `249` | `POST` | `/mfa/passkey/register/options` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:261` | `261` | `POST` | `/mfa/passkey/register/verify` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:281` | `281` | `DELETE` | `/mfa/passkey/{credential_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_mfa.py:299` | `299` | `POST` | `/mfa/recovery/regenerate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_device.py:136` | `136` | `POST` | `/device/register` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_device.py:164` | `164` | `POST` | `/device/token` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_device.py:213` | `213` | `POST` | `/device/revoke` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_oidc.py:92` | `92` | `GET` | `/oidc/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_oidc.py:98` | `98` | `POST` | `/oidc/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_oidc.py:125` | `125` | `GET` | `/oidc/callback` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_oidc.py:151` | `151` | `POST` | `/oidc/exchange` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_oidc.py:159` | `159` | `GET` | `/oidc/config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_oidc.py:169` | `169` | `PUT` | `/oidc/config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_oidc.py:183` | `183` | `POST` | `/oidc/config/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_oauth.py:86` | `86` | `GET` | `/oauth/status` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth_oauth.py:92` | `92` | `POST` | `/oauth/start` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth_oauth.py:120` | `120` | `GET` | `/oauth/callback` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth_oauth.py:148` | `148` | `POST` | `/oauth/exchange` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth_oauth.py:156` | `156` | `POST` | `/oauth/bind/start` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth_oauth.py:190` | `190` | `POST` | `/oauth/unbind` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth_oauth.py:203` | `203` | `GET` | `/oauth/providers/{kind}` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth_oauth.py:217` | `217` | `PUT` | `/oauth/providers/{kind}` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth_oauth.py:242` | `242` | `POST` | `/oauth/providers/{kind}/test` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/auth_ldap.py:150` | `150` | `GET` | `/ldap/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_ldap.py:160` | `160` | `GET` | `/ldap/config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_ldap.py:172` | `172` | `PUT` | `/ldap/config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/auth_ldap.py:196` | `196` | `POST` | `/ldap/config/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/invites.py:124` | `124` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/invites.py:134` | `134` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/invites.py:174` | `174` | `POST` | `/{invite_id}/revoke` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/invites.py:187` | `187` | `PATCH` | `/{invite_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/invites.py:204` | `204` | `GET` | `/{invite_id}/users` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/invites.py:219` | `219` | `POST` | `/validate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/invites.py:229` | `229` | `POST` | `/redeem` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/preferences.py:158` | `158` | `GET` | `/preferences` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/preferences.py:167` | `167` | `PATCH` | `/preferences` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/i18n.py:24` | `24` | `GET` | `/i18n/tools` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/i18n.py:36` | `36` | `GET` | `/i18n/skills` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/health.py:14` | `14` | `GET` | `` | 免登 + JWT 例外 | 同步 JSON |
| `src/octop/api/routers/users.py:311` | `311` | `GET` | `/permissions` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:337` | `337` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:362` | `362` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:508` | `508` | `POST` | `/batch` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:558` | `558` | `GET` | `/{user_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:575` | `575` | `PATCH` | `/{user_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:648` | `648` | `POST` | `/{user_id}/unlock-login` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:661` | `661` | `DELETE` | `/{user_id}/mfa` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:675` | `675` | `POST` | `/{user_id}/reset-password` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:688` | `688` | `DELETE` | `/{user_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:703` | `703` | `POST` | `/{user_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:722` | `722` | `GET` | `/{user_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/users.py:736` | `736` | `DELETE` | `/{user_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_roles.py:254` | `254` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_roles.py:262` | `262` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_roles.py:293` | `293` | `PATCH` | `/{user_role_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_roles.py:362` | `362` | `DELETE` | `/{user_role_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_roles.py:390` | `390` | `POST` | `/{user_role_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_roles.py:410` | `410` | `GET` | `/{user_role_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_roles.py:423` | `423` | `DELETE` | `/{user_role_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:165` | `165` | `GET` | `/audience` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:180` | `180` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:200` | `200` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:229` | `229` | `PATCH` | `/{user_group_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:261` | `261` | `DELETE` | `/{user_group_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:272` | `272` | `GET` | `/{user_group_id}/members` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:284` | `284` | `PUT` | `/{user_group_id}/members` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:305` | `305` | `POST` | `/{user_group_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:321` | `321` | `GET` | `/{user_group_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/user_groups.py:331` | `331` | `DELETE` | `/{user_group_id}/avatar` | JWT + 行级归属 | 同步 JSON |

## 3. 分组执行特征与边界

登录与首装是本组唯一允许完全匿名访问的入口；`src/octop/api/routers/setup.py:288` 的 presets、`:308` 的 status、`:404` 的 begin、`:421` 的 verify-password、`:359` 的 database、`:443` 的 initial-admin、`:506` 的 test-provider、`:528` 的 finish 构成顺序不可颠倒的八步向导。用户与用户组端点一律要求 JWT，管理员端点额外要求 `require_admin`。

## 4. 错误分支与包络

| 错误码 | 状态码 | 精确触发条件 | 产出位置（`路径:行号`） |
|---|---|---|---|
| `AUTH_FAILED` | `401` | 凭据无效 | `src/octop/infra/errors.py:14` |
| `LOGIN_LOCKED` | `429` | 失败次数超过 `login_max_attempts` | `src/octop/infra/errors.py:29` |
| `SETUP_REQUIRED` | `409` | 向导未完成 | `src/octop/infra/errors.py:17` |
| `SETUP_TOKEN_INVALID` | `400` | 向导令牌过期 | `src/octop/infra/errors.py:38` |
| `INVITE_EXPIRED` | `400` | 邀请码过期 | `src/octop/infra/errors.py:166` |

全量错误码与 HTTP 状态映射字典见 [错误码字典](../error-codes.md)，环境变量与开关见 [配置手册](../configuration.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增认证端点：在 `src/octop/api/app.py:246` 挂载表补 `_RouterMount` → 若需匿名访问，加入 `src/octop/api/deps.py:41` 前缀表或 `:54` 精确表 → 更新 [入向接口契约全集](../api-reference.md)。
2. 修改向导步骤顺序：同步 `src/octop/api/middleware/setup_lockdown.py:17` 的开放前缀与 `src/octop/infra/server.py:460` 的绑定时机，详见 [首装向导流程](../../business/wf-setup-wizard.md)。
3. 新增错误码：按 `src/octop/infra/errors.py:13` 枚举 → `:195` 状态字典 → i18n 双语键树的顺序修改，禁止只改一处。
4. 必跑回归：`uv run pytest tests/unit/api/test_jwt_auth_middleware.py tests/integration/test_setup_database.py -q`，并按 [构建与单测映射](../../operations/dev-and-test.md) 选择精准用例。

本组共 97 个端点，覆盖 14 个路由模块；任何路径或方法变更都必须同步 [入向接口契约全集](../api-reference.md) 的总表与 [源码反向索引](../../INDEX.md)。
