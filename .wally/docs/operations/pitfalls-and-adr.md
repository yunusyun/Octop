---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [docs/adr/001-single-process-model.md, docs/adr/002-database-backends.md, docs/adr/003-skill-package-kb-pg-storage.md, AGENTS.md, src/octop/config.py, src/octop/api/app.py, src/octop/api/routers/chat/routes.py, src/octop/infra/cloud/tencent.py, src/octop/infra/skills/skillhub_market.py, src/octop/infra/market/http.py, src/octop/infra/server.py]
symbols: [load_config, _warn_retired_history_config, corrupt_config_error, polish_prompt, _get_monitor_series, _safe_zip_path, is_market_archive_url, _apply_plugin_channels]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/boundary.md, operations/dev-and-test.md]
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

汇总决定本仓结构的硬性设计权衡、修改时极易误踩的隐式耦合，以及仍能 `Grep` 到但主链路已不挂载的存量历史代码；边界声明见 [`boundary.md`](boundary.md)，验证命令见 [`dev-and-test.md`](dev-and-test.md)。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心机制与锚点 | Agent 硬约束 |
|---|---|---|---|
| `ADR-01` | 单进程模型、无外部队列 | `octop run` 一个进程承载 Dashboard / CLI / IM / Cron，状态全部从控制面板库重建（`docs/adr/001-single-process-model.md`、`README.md:494-508`） | 不要引入独立 MQ 或跨进程共享内存态；`GlobalProcessor` 是唯一入站汇聚点 |
| `ADR-02` | 双数据库后端共享 schema | `docs/adr/002-database-backends.md`；`DatabaseConfig`（`src/octop/config.py:41-76`）；迁移成对 `.sql` / `.pg.sql` | 改表必须同时改两份迁移；`_schema_version` 是水位非变更日志（`AGENTS.md` §7） |
| `ADR-03` | 技能包 / 知识库 PG 存储 | `docs/adr/003-skill-package-kb-pg-storage.md`；`knowledge_repo` / `skill_package_repo`（`src/octop/infra/db/services.py:78`、`:76`） | 凭据与二进制经加密/密封仓储，禁止明文列 |
| `ADR-04` | 分层向内依赖 | `dashboard/ → api/ → infra/`，`cli/ → launch.py → api/ + infra/`（`AGENTS.md` §5） | `infra/` 禁 import `api/`/`cli/`/`launch.py`；只有 `launch.py` 可同时 import `infra.server` 与 `api.app` |
| `ADR-05` | 工作区 I/O 归 harness | `BackendWorkspace` 代理内容文件（`AGENTS.md` §7） | 禁止 `agent.backend`、`resolve_harness_backend` 或裸 `Path.write_text` 操作 `~/.octop/agents/<id>/` |
| `ADR-06` | 错误与文案集中 | `ErrorCode` 枚举 + `_DEFAULT_STATUS` + i18n bundle（`src/octop/infra/errors.py:13-425`） | 新增错误码必须同步状态映射、en/zh 文案与前端 `apiErrors.*` |

## 2. 修改高危雷区与隐式耦合表（Danger Zones）

| 高危位置 | 涉及符号 | 隐蔽陷阱 | 安全修改标准动作 |
|---|---|---|---|
| `src/octop/config.py:701-723` | `capabilities` 解析块 | 同一段 `capabilities = _parse_capabilities_section(...)` + `OCTOP_ENABLE_MOBILE` 覆盖**连续出现两次**（`:701-711` 与 `:713-723`），改一处会被第二次覆盖 | 两处同步修改，或先合并为一段再改 |
| `src/octop/config.py:606-618` | `load_config` | 损坏 `config.json` 若被合并成空字典回写会**清空全部设置**（issue #730） | 保持抛 `ValueError` 且不写回；错误信息只带路径与解析位置 |
| `src/octop/config.py:626-627`、`:591-593` | `_warn_retired_history_config` | 退役键 `history_v2_enabled` / `OCTOP_HISTORY_V2_ENABLED` 仅告警并忽略 | 不要"复活"该键，也不要据其存在改行为 |
| `src/octop/api/app.py:141-147` | 中间件安装顺序 | Starlette **后加的先执行**，`bridge_proxy` 必须在 `jwt_auth` 之后才能读到 `request.state.octop_user` | 调整顺序时同步 [`../architecture/api-service.md`](../architecture/api-service.md) 洋葱链 |
| `src/octop/api/app.py:59-78` | `is_dashboard_asset_path` | `assets/` / `monaco/` 缺失资源若回退 SPA HTML，浏览器会把 HTML 当模块脚本报 MIME 错，掩盖升级后 stale shell 真因 | 保持这两类路径 404，不回退 HTML |
| `src/octop/infra/skills/skillhub_market.py:185-236` | `_safe_zip_path` / `_validate_zip` | ZIP 条目可能路径穿越、符号链接、加密或超高压缩比 | 新增解压逻辑必须复用这套校验，禁止直接 `extractall` |
| `src/octop/infra/market/http.py:58-68` | `is_market_archive_url` | 包体 URL 未过 origin 白名单会形成 SSRF | 私有市场改域名时同步 `remote_base()`，别放宽 host 比对 |
| `src/octop/infra/cloud/tencent.py:783-866` | `_get_monitor_series` | `GetMonitorData` 批中一台实例非法会整批 `InvalidParameterValue`，导致其余几百台"无采样" | 保留二分递归降级与 `BATCH_INSTANCE_LIMIT=50`（`:778`） |
| `src/octop/infra/cloud/tencent.py:1061-1078` | `instance_action` | 写操作（开机/关机/重启）**禁自动重试**，重试会重复下发 | 保持无重试，`stop` 必须带 `StoppedMode="STOP_CHARGING"` |
| `src/octop/api/common/memory_client.py:54-100` | `_MemoryCache` | LRU 指纹 `ns:backend:backend_config` 变化才重建；改配置不失效会复用旧实例 | 改 `backend_config` 或完成维护后调 `invalidate_cached_memory`（`:218`） |
| `src/octop/infra/server.py:443-453` | `should_defer_control_plane_db` | 延迟绑定库时 `_boot_runtime` 未执行，直接访问 `server.services` 会 `None` | 路由经 `require_database`（`src/octop/api/deps.py:102`）先判 `database_bound` |
| `src/octop/infra/server.py:731-744` | `refresh_plugin_channels` | 单插件登记失败被 `_apply_plugin_channels` 吞掉，但 `current_registration_errors` 仍会汇总成 `PLUGIN_INSTALL_FAILED` | 排障同时看 `registration_errors` 明细与返回码 502 |
| `AGENTS.md` §7 | `BackendWorkspace` 路径 | `"/"` 是后端根路径，`"."` 是当前工作区目录，**语义不同** | 传相对路径；Dashboard 前导 `/` 由 `workspace_api_path()` 归一化 |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

> 以下符号 `Grep` 能搜到，但主链路已不再使用或仅作历史兼容回退；**改错地方在运行态完全不生效**。

| 存量位置 | 符号 / 配置名 | 当前真实状态 | 真正生效的主入口 |
|---|---|---|---|
| `src/octop/api/routers/chat/routes.py:296-317` | `polish_prompt` | 已标 `deprecated=True` 的兼容别名 | `POST /api/text/assist` with `kind="chat.prompt"`（`text_assist.py`） |
| `src/octop/config.py:629-632` | `cron_timezone` | 仅当文件缺省 `default_timezone` 时兼容回填，已从 `merged` 剔除 | `OctopConfig.default_timezone`（`:137`） |
| `src/octop/config.py:591-593`、`:626-627` | `history_v2_enabled` / `OCTOP_HISTORY_V2_ENABLED` | 退役，仅告警并忽略 | 无（不要新代码引用） |
| `src/octop/infra/cloud/tencent.py:437-450` | `_credential_from_stored` 的 plaintext 分支 | 仅兼容加密前遗留明文 JSON 行 | Fernet 解密分支为当前路径 |
| `src/octop/infra/server.py:103-142` | `_LEGACY_ROTATED_LOG` / `_migrate_legacy_rotated_logs` | 仅把旧 `octop.log.YYYY-MM-DD` 改名成新格式 | `_dated_log_namer`（`:103-113`）产出新命名 |
| `AGENTS.md` §8 | `octop.agents.*` / `octop.channels.*` / `octop.db.*` / `octop.users.*` / `octop.utils.*` / `octop.errors` / `octop.server` / `octop.shared` | 遗留顶层 import 路径，禁止新代码使用 | `octop.infra.agents.*` / `octop.infra.gateway.*` / `octop.infra.db.*` 等 |
| `AGENTS.md` §7 | `{workspace}/.octop-auth` | 旧专家 auth 存放位置 | 新专家统一 `{workspace}/.octop/auth` |
| `AGENTS.md` §7 | `X-Octop-Agent-Id` 请求头 | 少数遗留接口（如 MBTI）仍读 | 主流 `/api/agents/{agent_id}/…` 路径参数 |
| `src/octop/infra/skills/skills_hub.py` | ClawHub（`OCTOP_SKILLS_HUB_*`）客户端 | 与 `skillhub_market.py`（`SKILL_MARKET_ORIGIN`）是**两套独立配置键** | 按路由实际调用的封装选择，勿混用环境变量 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 触碰第 2 节任一雷区：先读对应源码全文（`path:行号`），再跑 [`dev-and-test.md`](dev-and-test.md) 第 2 节映射的回归目录。
2. 删除/重命名存量符号前：确认无 `Grep` 调用点，且不在 `AGENTS.md` §8 兼容清单内；不确定时保留并只加注释说明。
3. 新增 ADR 或改分层红线：同步 `docs/adr/` 人写文档、本页第 1 节、[`../overview/system-architecture.md`](../overview/system-architecture.md) 与 [`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md)。
4. 新增退役配置：仿照 `_warn_retired_history_config` 仅告警并忽略，登记本页第 3 节，避免下次生成误判为有效开关。
