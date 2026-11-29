---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [AGENTS.md, docs/adr/001-single-process-model.md, docs/adr/002-database-backends.md, src/octop/infra/app_config.py, src/octop/api/app.py, src/octop/config.py, src/octop/api/routers/chat/routes.py, src/octop/infra/db/repos/connectors.py, src/octop/infra/agents/manager.py, src/octop/infra/users/permissions.py]
symbols: [save_structured_config, save_raw_config, _apply_structured, extension_hooks, polish_prompt, connector_feature_allows, LEGACY_GRANTS]
upstream: [INDEX.md, overview/system-architecture.md, architecture/module-dep-matrix.md]
downstream: [operations/boundary.md, operations/runbook-and-observability.md]
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

汇总决定本仓代码结构的硬性设计权衡，以及 Agent 修改时极易误踩的隐式耦合雷区与**存量未挂载历史代码**。搜到同名函数后直接改，很可能改的是已退役路径，导致修改在运行态完全不生效；动手前先查本页 §3。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | 单进程、无外部队列 | `docs/adr/001-single-process-model.md`；`docs/architecture.md:32-34`；`src/octop/launch.py:86-87` | 禁止引入独立 worker / MQ；Web、IM、CLI、cron 共用同一 `HarnessProcessor` 与控制面 DB |
| `ADR-02` | 控制面双数据库后端 | `docs/adr/002-database-backends.md`；`src/octop/config.py:22` (`_VALID_DRIVERS`)；`src/octop/infra/db/migrations/` 的 `.sql` / `.pg.sql` 成对文件 | 每个 schema 变更必须写两份 DDL；SQLite 无法表达的重建放 `src/octop/infra/db/migrate.py:2766` 的幂等辅助 |
| `ADR-03` | 依赖方向向内 | `AGENTS.md:93`、`:102-121` | `infra/` 禁止 import `api/`、`cli/`、`launch.py`；`api/` 禁止 import `cli/`；路由层保持薄层 |
| `ADR-04` | 唯一装配根 | `AGENTS.md:148`；`src/octop/launch.py:67` (`run_foreground`) | 只有 `launch.py` 可同时 import `infra/server` 与 `api/app` |
| `ADR-05` | 运行时库归外部仓库 | `AGENTS.md:44-54`；`pyproject.toml:24-27` | Agent loop / IM 协议 / 记忆 / CDP 的改动必须落在 `octop-harness`、`octop-gateway`、`octop-memory`、`octop-browser`，禁止复制到 `src/octop/` |
| `ADR-06` | 工作区内容 IO 归 `BackendWorkspace` | `AGENTS.md:228-230`；`src/octop/infra/backend/resolver.py:92` | 禁止 `Path.write_text` / `read_text` 直读 `~/.octop/agents/`，禁止在本仓按后端类型分支 |
| `ADR-07` | 服务端 i18n 单一来源 | `AGENTS.md:274-298`；`src/octop/i18n/` | 用户可见文案走 `en.json` / `zh.json` 与 `tr()`，禁止在 `infra/` 硬编码英文 |
| `ADR-08` | 前端无构建步骤的产物边界 | `AGENTS.md:369`；`Makefile:19` | `src/octop/dashboard/` 是构建产物禁止手改，源码在 `dashboard/` |

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制 | 安全修改标准动作 |
|---|---|---|---|
| `src/octop/infra/app_config.py:176` | `save_raw_config` | **整文件替换**：把传入文本校验后直接 `write_json_atomic`，调用方若只传新增段会清空其余配置 | 先 `read_app_config`（`:87`）取完整存量再拼装；结构化字段优先走 `save_structured_config`（`:160`） |
| `src/octop/infra/app_config.py:334-335` | `_apply_structured` | 从 `dict(existing)` 起步保留未知键，但 `write_json_atomic` 仍是整体写回；并发管理员同时保存会最后写入者胜出 | 配置写操作串行化，或在保存后重读校验 |
| `src/octop/config.py:609-618` | `load_config` | 损坏的 `config.json` 抛 `ValueError` 且**不改写原文件**；把它当空文件处理会丢凭据 | 修 JSON 后重启，禁止删除或覆盖损坏文件 |
| `src/octop/config.py:630-632` | `cron_timezone` 兼容 | 旧键仅在 `default_timezone` 缺失时映射，直接改新键会漏掉老配置 | 同时核对 `OCTOP_CRON_TIMEZONE`（`:660`）与 `src/octop/infra/server.py:592` |
| `src/octop/infra/db/migrations/001_initial.sql:106` | `cron_jobs.task_type` `CHECK` | DDL 只允许 `'text','agent'`，运行期 `src/octop/infra/cron/task_type.py:9` 还含 `script`；两处不一致会让脚本任务落库失败 | 增类型时同步枚举、`src/octop/infra/cron/delivery.py:114-119` 分发与新迁移 |
| `src/octop/api/app.py:345` | `extension_hooks("configure_app")` | 插件可在运行时动态注入 `configure_app` 钩子，静态扫描看不到这些路由 | 排障时结合已安装插件清单，见 [认知边界声明](boundary.md) |
| `src/octop/api/app.py:33`、`:39-47` | `_NO_CACHE_DASHBOARD_NAMES`、`dashboard_cache_control` | `index.html`、`sw.js`、`manifest.json` 强制 `no-cache`，`assets/` 永久缓存；漏更新版本查询参数会让浏览器加载旧模块脚本 | 修改静态资源后同步 `dashboard/index.html` 的版本参数 |
| `src/octop/api/app.py:143-147` | 中间件安装顺序 | Starlette 后加先执行，实际链为 lockdown → JWT → bridge proxy；顺序写反会让未认证请求进入代理 | 新增中间件必须复核该顺序注释 |
| `src/octop/infra/voice/adapters.py:178-187` | `tc3_headers` | TC3 签名把整个 payload 纳入计算，改请求字典却不同步签名步骤会 401 | 字段增删与签名调用成对修改 |
| `src/octop/launch.py:110-115` | 双监听强制 `workers=1` | TLS 双端口模式禁用 reload 与多 worker；HTTP-01 令牌只在进程内存 | 多实例部署不能依赖内存挑战令牌，见 [ACME 契约](../integrations/downstream/tls-acme.md) |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

| 存量代码位置（`路径:行号`） | 符号 / 配置名 | 当前真实状态 | 当前真正生效的主入口 |
|---|---|---|---|
| `src/octop/api/routers/chat/routes.py:299`、`:301` | `polish_prompt` | `deprecated=True`，是 `POST /api/text/assist` 的兼容别名（`:308`） | `src/octop/api/routers/text_assist.py` |
| `src/octop/api/routers/chat/models.py:75` | `locale` 字段 | 已废弃，注释写明从用户档案读取且设置时被忽略 | 用户档案 locale 解析（`src/octop/infra/utils/locale.py`） |
| `src/octop/infra/db/repos/connectors.py:173`、`:174` | `connector_feature_allows` | 已废弃的特性级开关，永远返回 `True`，可见性按实例判定 | 连接器实例的逐条校验（`src/octop/api/routers/connectors.py`） |
| `src/octop/infra/agents/manager.py:141`、`:147-148` | `_model_retry_on_failure` | 旧版恢复提示词格式化器，仅显式请求时才走 | 现行模型重试由 harness 管线负责 |
| `src/octop/infra/users/permissions.py:465`、`:499`、`:534` | `LEGACY_GRANTS` | 已退役的 umbrella 权限键，会被替换为细分 tab 键；未知键直接拒绝 | 细分权限键 + `admin` 豁免 |
| `src/octop/infra/users/groups.py:20`、`:401` | `STORAGE_FEATURE_KEY = "feature"` | 旧版特性级键，实例摘要中显式忽略 | 按后端名称判定 |
| `src/octop/infra/connectors/gateway/cli_dirs.py:35` | `bot_id` 旧目录 | 注释明确「pre-isolation，运行时不要用」 | 隔离后的按实例目录解析 |
| `src/octop/infra/server.py:339-340` | `user_manager` property | 仅为向后兼容直接暴露，非主生命周期入口 | `AppRuntime`（`src/octop/infra/server.py:284`）与 `server.services` |
| `src/octop/config.py:592-593`、`:626-627` | `history_v2_enabled` / `OCTOP_HISTORY_V2_ENABLED` | 已退役且被忽略，仅告警兼容 | 无；现行消息归档见 `src/octop/infra/history/` |
| `docs/architecture.md:96-101` | SSE `POST /api/agents/{aid}/chat/stream` | 已被双向 WebSocket 取代；仅 `hitl/resume` 仍用 SSE | `src/octop/api/routers/chat/ws.py:54` |
| `src/octop/api/routers/ollama_download_store.py`、`update_store.py`、`chat/models.py`、`chat/serialize.py`、`chat/sse.py`、`chat/turn.py` | 辅助存储/序列化模块 | 磁盘存在但未出现在 `src/octop/api/app.py:246` 的挂载表中，不是入向端点 | 对应主路由模块，详见 [组件技术架构总表](../architecture/index.md) |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改配置写入路径：先读 `src/octop/infra/app_config.py:160`、`:176`、`:334` 三者差异，再决定用结构化合并还是整文件替换；同步 [配置手册](../contracts/configuration.md) 与 [领域模型](../business/domain-models/user-config.md)。
- 调整 DDL 与运行期枚举：按 `ADR-02` 写成对迁移 → 提升 `tests/unit/db/test_db_pool.py:149` 版本断言 → 复核本页 §2 的 `task_type` 一致性行。
- 触碰任何 `deprecated` / `legacy` 符号前，先按 §3 找到真正生效的入口，避免改错地方；若确需删除存量代码，遵循 `AGENTS.md:27` 不主动清理无关死代码的约定。
- 排障时按 [排障 Runbook](runbook-and-observability.md) 的信号入口确认现象是否来自退役路径，再结合 [认知边界声明](boundary.md) 排除仓库外黑盒。
