---
kind: api-contract
scope: admin-system-workspace-api
status: draft
origin: generated
source_paths: [src/octop/api/routers/admin.py, src/octop/api/routers/workspace.py, src/octop/api/routers/backup.py]
symbols: [admin_router, workspace_router, backup_router, filesystem_router, desktop_router]
upstream: [contracts/api-reference.md, INDEX.md]
downstream: [contracts/error-codes.md, contracts/configuration.md]
---

# 管理、系统配置与工作区控制入向接口契约

本组覆盖管理员概览/审计/指标、应用配置、备份、TLS、安全、存储后端、文件系统、工作区与 git 检查点，以及浏览器、远程桌面、移动端三组控制面端点。大部分端点要求 `require_admin`，详见 [API 接入组件](../../architecture/api-service.md)，全站总表见 [入向接口契约全集](../api-reference.md)。

## 1. 公共协议、鉴权与响应包络

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 管理员鉴权 | `require_admin` 校验 `user.is_admin` | `src/octop/api/deps.py:275` |
| 配置读写 | `read_app_config` 脱敏 `database.password`，`save_structured_config` 保留未知键 | `src/octop/infra/app_config.py:87`、`:160`、`:335` |
| 路径安全 | 工作区路径经 `workspace_api_path()` 规范化，拒绝绝对路径与 `..` | `AGENTS.md:238`；`src/octop/api/app.py:373` |
| 移动端条件挂载 | 仅 `capabilities.mobile.enabled` 为真时挂载 `mobile` 路由 | `src/octop/api/app.py:334`、`:338` |
| 审计信号 | `/api/admin/audit-log` 与 `/api/admin/metrics` 提供只读诊断 | `src/octop/api/routers/admin.py:51`、`:79` |

## 2. 全量入向端点索引（本组 129 个）

> 最终路径 = `src/octop/api/app.py:246-332` 挂载表中该模块的前缀 + 下表声明路径；本表逐条列出，不做省略。

| 路由文件 | 行号 | 方法 | 声明路径 | 鉴权级别 | 执行模式 |
|---|---|---|---|---|---|
| `src/octop/api/routers/admin.py:14` | `14` | `GET` | `/overview` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/admin.py:51` | `51` | `GET` | `/audit-log` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/admin.py:79` | `79` | `GET` | `/metrics` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/app_config.py:98` | `98` | `GET` | `` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/app_config.py:107` | `107` | `PUT` | `` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/app_config.py:121` | `121` | `PUT` | `/raw` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:327` | `327` | `GET` | `/backup/list` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:366` | `366` | `GET` | `/backup/status` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:374` | `374` | `GET` | `/backup/auto` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:383` | `383` | `PUT` | `/backup/auto` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:396` | `396` | `POST` | `/backup/auto/run` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:416` | `416` | `POST` | `/backup/create` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:445` | `445` | `GET` | `/backup/files/{filename}` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:484` | `484` | `POST` | `/backup/files/{filename}/restore` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:531` | `531` | `DELETE` | `/backup/files/{filename}` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:549` | `549` | `GET` | `/backup/export` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:593` | `593` | `POST` | `/backup/import` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:612` | `612` | `PUT` | `/backup/remote` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:688` | `688` | `POST` | `/backup/remote/test` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:740` | `740` | `GET` | `/backup/remote/list` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:785` | `785` | `POST` | `/backup/remote/pull` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/backup.py:811` | `811` | `POST` | `/backup/remote/mirror` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/file_checkpoints.py:101` | `101` | `GET` | `/agents/{agent_id}/threads/{thread_id}/files/latest-message` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/file_checkpoints.py:127` | `127` | `GET` | `/agents/{agent_id}/threads/{thread_id}/messages/{message_id}/files/summary` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/file_checkpoints.py:172` | `172` | `GET` | `/agents/{agent_id}/threads/{thread_id}/messages/{message_id}/files/diff` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/file_checkpoints.py:226` | `226` | `GET` | `/agents/{agent_id}/threads/{thread_id}/messages/{message_id}/files/rewind/preview` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/file_checkpoints.py:254` | `254` | `POST` | `/agents/{agent_id}/threads/{thread_id}/messages/{message_id}/files/rewind/apply` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/filesystem.py:78` | `78` | `GET` | `/defaults` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/filesystem.py:136` | `136` | `GET` | `/roots` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/filesystem.py:154` | `154` | `GET` | `/dirs` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/filesystem.py:175` | `175` | `POST` | `/probe` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/filesystem.py:191` | `191` | `POST` | `/ensure-bwrap` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/filesystem.py:207` | `207` | `GET` | `/docker-status` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/filesystem.py:221` | `221` | `POST` | `/ensure-docker` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/filesystem.py:236` | `236` | `POST` | `/mkdir` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/filesystem.py:256` | `256` | `POST` | `/rename` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/observability.py:197` | `197` | `GET` | `/langfuse` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/observability.py:205` | `205` | `PUT` | `/langfuse` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/observability.py:220` | `220` | `POST` | `/langfuse/test` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/observability.py:236` | `236` | `GET` | `/cls` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/observability.py:248` | `248` | `PUT` | `/cls` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/observability.py:277` | `277` | `POST` | `/cls/applications/list` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/observability.py:295` | `295` | `POST` | `/cls/applications` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/observability.py:315` | `315` | `POST` | `/cls/test` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/security.py:63` | `63` | `GET` | `` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/security.py:71` | `71` | `PUT` | `` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/security.py:159` | `159` | `GET` | `/tool-guard/rules` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/security.py:174` | `174` | `GET` | `/tool-guard/rules/raw` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/security.py:183` | `183` | `PUT` | `/tool-guard/rules/raw` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/security.py:204` | `204` | `POST` | `/tool-guard/rules/reset` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/security.py:221` | `221` | `GET` | `/defaults` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:52` | `52` | `GET` | `/settings/timezone` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:65` | `65` | `GET` | `/settings/upload` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:83` | `83` | `GET` | `/settings/hitl` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:109` | `109` | `POST` | `/downloads/local` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:143` | `143` | `POST` | `/downloads/link` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:168` | `168` | `GET` | `/downloads/link/{token}` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:200` | `200` | `GET` | `/settings/capabilities` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:245` | `245` | `GET` | `/settings/captcha` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:263` | `263` | `PUT` | `/settings/captcha` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:304` | `304` | `GET` | `/settings/webauthn` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/settings.py:319` | `319` | `PUT` | `/settings/webauthn` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:130` | `130` | `GET` | `` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:141` | `141` | `POST` | `` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:171` | `171` | `PATCH` | `/{backend_id}` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:276` | `276` | `DELETE` | `/{backend_id}` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:313` | `313` | `POST` | `/probe` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:369` | `369` | `GET` | `/{backend_id}/tree` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:393` | `393` | `GET` | `/{backend_id}/file` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:415` | `415` | `GET` | `/{backend_id}/download` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:448` | `448` | `DELETE` | `/{backend_id}/browse` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:463` | `463` | `POST` | `/{backend_id}/test` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/storage_backends.py:483` | `483` | `GET` | `` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/tls.py:55` | `55` | `GET` | `/status` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/tls.py:66` | `66` | `POST` | `/preflight` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/tls.py:80` | `80` | `POST` | `/issue` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:140` | `140` | `GET` | `/agents/{agent_id}/workspace/tree` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:184` | `184` | `GET` | `/agents/{agent_id}/workspace/file` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:203` | `203` | `PUT` | `/agents/{agent_id}/workspace/file` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:246` | `246` | `POST` | `/agents/{agent_id}/workspace/mkdir` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:276` | `276` | `DELETE` | `/agents/{agent_id}/workspace/file` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:305` | `305` | `POST` | `/agents/{agent_id}/workspace/move` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:336` | `336` | `POST` | `/agents/{agent_id}/workspace/upload` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:361` | `361` | `GET` | `/agents/{agent_id}/workspace/download` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:396` | `396` | `GET` | `/agents/{agent_id}/workspace/doc` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:423` | `423` | `PUT` | `/agents/{agent_id}/workspace/doc` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:455` | `455` | `GET` | `/agents/{agent_id}/media/preview` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:496` | `496` | `GET` | `/agents/{agent_id}/workspace/mention-index` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:521` | `521` | `GET` | `/agents/{agent_id}/workspace/glob` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:557` | `557` | `GET` | `/agents/{agent_id}/workspace/grep` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:582` | `582` | `GET` | `/agents/{agent_id}/workspace/archive` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace.py:606` | `606` | `POST` | `/agents/{agent_id}/workspace/archive` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:172` | `172` | `GET` | `/agents/{agent_id}/git/status` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:214` | `214` | `GET` | `/agents/{agent_id}/git/diff` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:237` | `237` | `GET` | `/agents/{agent_id}/git/log` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:258` | `258` | `POST` | `/agents/{agent_id}/git/stage` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:274` | `274` | `POST` | `/agents/{agent_id}/git/unstage` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:290` | `290` | `POST` | `/agents/{agent_id}/git/discard` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:310` | `310` | `POST` | `/agents/{agent_id}/git/commit` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:347` | `347` | `POST` | `/agents/{agent_id}/git/message` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:373` | `373` | `POST` | `/agents/{agent_id}/git/push` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:396` | `396` | `GET` | `/agents/{agent_id}/git/history` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/workspace_git.py:438` | `438` | `GET` | `/settings/git` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/env.py:99` | `99` | `GET` | `/browser/env-status` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/env.py:128` | `128` | `POST` | `/browser/install` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/harness.py:297` | `297` | `GET` | `/browser/harness-sessions` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/harness.py:303` | `303` | `POST` | `/browser/sessions/{session_id}/handoff` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/harness.py:347` | `347` | `POST` | `/browser/shutdown` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/record_replay.py:142` | `142` | `GET` | `/browser/record-replay/status` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/record_replay.py:154` | `154` | `POST` | `/browser/record-replay/start` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/record_replay.py:174` | `174` | `POST` | `/browser/record-replay/stop` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/record_replay.py:202` | `202` | `POST` | `/browser/record-replay/stop-and-generate-skill` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/record_replay.py:282` | `282` | `POST` | `/browser/record-replay/skill-content` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/record_replay.py:312` | `312` | `POST` | `/browser/record-replay/replay` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/browser/stream.py:387` | `387` | `WEBSOCKET` | `/browser-stream/ws` | 管理员 + JWT | WebSocket 双向流 |
| `src/octop/api/routers/browser/uninstall.py:18` | `18` | `POST` | `/browser/uninstall` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/desktop/install.py:18` | `18` | `POST` | `/desktop/install` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/desktop/settings.py:33` | `33` | `POST` | `/desktop/geometry` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/desktop/settings.py:48` | `48` | `GET` | `/desktop/geometry` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/desktop/status.py:16` | `16` | `GET` | `/desktop/status` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/desktop/stream.py:235` | `235` | `WEBSOCKET` | `/desktop-stream/ws` | 管理员 + JWT | WebSocket 双向流 |
| `src/octop/api/routers/desktop/uninstall.py:18` | `18` | `POST` | `/desktop/uninstall` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/mobile/install.py:18` | `18` | `POST` | `/mobile/install` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/mobile/shell_ws.py:52` | `52` | `WEBSOCKET` | `/mobile/adb/shell/ws` | 管理员 + JWT | WebSocket 双向流 |
| `src/octop/api/routers/mobile/status.py:37` | `37` | `GET` | `/mobile/status` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/mobile/status.py:70` | `70` | `GET` | `/mobile/devices/{device}/info` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/mobile/status.py:90` | `90` | `GET` | `/mobile/agent-control` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/mobile/status.py:97` | `97` | `PUT` | `/mobile/agent-control` | 管理员 + JWT | 同步 JSON |
| `src/octop/api/routers/mobile/stream.py:501` | `501` | `WEBSOCKET` | `/mobile-stream/ws` | 管理员 + JWT | WebSocket 双向流 |

## 3. 分组执行特征与边界

`src/octop/api/routers/admin.py:14` 的 overview、`:51` 的 audit-log、`:79` 的 metrics 是 [排障 Runbook](../../operations/runbook-and-observability.md) 的主要信号源。`src/octop/api/routers/workspace.py` 的 16 个端点统一经 `BackendWorkspace` 读写工作区内容，`workspace_git.py` 与 `file_checkpoints.py` 负责 git 历史与检查点。浏览器/桌面/移动端三组的 CDP、截图与输入流由外部 `octop-browser` 与宿主能力提供，本仓路由仅为胶水层，见 [认知边界声明](../../operations/boundary.md)。

## 4. 错误分支与包络

| 错误码 | 状态码 | 精确触发条件 | 产出位置（`路径:行号`） |
|---|---|---|---|
| `FORBIDDEN` | `403` | 非管理员访问 | `src/octop/infra/errors.py:25` |
| `BACKUP_IN_PROGRESS` | `409` | 备份任务并发 | `src/octop/infra/errors.py:21` |
| `BACKUP_REMOTE_UNSUPPORTED` | `400` | Dropbox 桩未实现 | `src/octop/infra/errors.py:23` |
| `WORKSPACE_ROOT_RESTRICTED` | `403` | 工作区根目录越界 | `src/octop/infra/errors.py:171` |
| `CONFIG_FILE_CORRUPT` | `500` | 配置文件损坏 | `src/octop/infra/errors.py:185` |

全量错误码与 HTTP 状态映射字典见 [错误码字典](../error-codes.md)，环境变量与开关见 [配置手册](../configuration.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增管理端点：在 `src/octop/api/app.py:284` 的 admin 挂载组确认前缀 → 补 `require_admin` 依赖 → 更新 [入向接口契约全集](../api-reference.md) 与 [排障 Runbook](../../operations/runbook-and-observability.md)。
2. 修改 `config.json` 结构：改 `src/octop/config.py:514` 校验 → 同步 `src/octop/infra/app_config.py:26` 覆盖白名单 → 注意该文件为整体覆盖写，详见 [高危雷区](../../operations/pitfalls-and-adr.md)。
3. 新增工作区端点：路径必须经 `workspace_api_path()` 规范化，禁止在路由内直接拼 `~/.octop/agents/`，详见 [数据与底座](../../architecture/data-and-adapter.md)。
4. 必跑回归：`uv run pytest tests/unit/api tests/unit/db -q`，部署相关改动另核 [部署与运行时](../../operations/deployment-and-runtime.md)。

本组共 129 个端点，覆盖 26 个路由模块；任何路径或方法变更都必须同步 [入向接口契约全集](../api-reference.md) 的总表与 [源码反向索引](../../INDEX.md)。
