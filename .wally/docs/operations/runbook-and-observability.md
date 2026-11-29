---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop/api/routers/admin.py, src/octop/api/routers/observability.py, src/octop/api/routers/health.py, src/octop/infra/server.py, src/octop/infra/metrics.py, src/octop/infra/app_config.py, src/octop/config.py, src/octop/launch.py]
symbols: [overview, audit_log, metrics, get_langfuse_config, test_cls_connection, health, METRICS, restart_availability]
upstream: [contracts/error-codes.md, operations/deployment-and-runtime.md]
downstream: [operations/pitfalls-and-adr.md, contracts/configuration.md]
---

# 可观测性信号与故障定位决策树（Agent Runbook）

系统内建的管理概览、审计日志、进程内指标、健康检查与 Langfuse/CLS 可观测性配置，构成确定性排障入口。本页给出「症状 → 源码根因 → 修复动作」的决策树；错误码全表见 [错误码字典](../contracts/error-codes.md)，配置来源见 [配置手册](../contracts/configuration.md)。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件位置 | 核心诊断字段 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 实例概览 | `GET /api/admin/overview` | 用户数、Agent 状态、运行期统计 | `src/octop/api/routers/admin.py:14` |
| 审计日志 | `GET /api/admin/audit-log` | `actor`、`action`、`target`、`payload` | `src/octop/api/routers/admin.py:51`；表定义 `src/octop/infra/db/migrations/001_initial.sql:231` |
| 进程内指标 | `GET /api/admin/metrics` | `METRICS` 计数器 | `src/octop/api/routers/admin.py:79`；`src/octop/infra/metrics.py:10` (`class Metrics`) |
| 健康检查 | `GET /api/health` | 就绪状态，完全免登 | `src/octop/api/routers/health.py:14` |
| Langfuse 配置 | `GET /api/admin/observability/langfuse` | 追踪开关与连通性 | `src/octop/api/routers/observability.py:197`、`:220` |
| 腾讯云 CLS 配置 | `GET /api/admin/observability/cls` | 日志上报配置与测试 | `src/octop/api/routers/observability.py:236`、`:315` |
| 日志滚动 | `~/.octop/logs/` | `OCTOP_LOG_COMPRESS`、`OCTOP_LOG_RETENTION_DAYS`、`OCTOP_LOG_MAX_BYTES` | `src/octop/infra/server.py:171`、`:201`、`:211`；`src/octop/config.py:132` |
| 配置重启可用性 | `restart_availability()` | `OCTOP_DESKTOP`、服务模式 | `src/octop/infra/app_config.py:76`、`:81` |
| 用量记录 | `usage_log` 表 | `input_tokens`、`output_tokens`、`total_tokens`、`source` | `src/octop/infra/db/migrations/001_initial.sql:181-192` |

`METRICS` 是进程内计数器（`src/octop/infra/metrics.py`），按 `AGENTS.md:334` 约定在热路径内延迟导入以避免循环引用；它不是持久化时序库，进程重启即清零。

## 2. 症状 → 根因定位与修复决策树

### 症状 A：接口全部返回 503 且响应体含 `setup_required`

1. 查 `src/octop/api/middleware/setup_lockdown.py:25` 的 `_lockdown()`：仅 `_OPEN_PREFIXES`（`:17` 的 `/api/setup/`、`/api/health/`）放行，其余返回 `:42-45` 的 `503 {"setup_required": True}`。
2. 查 `src/octop/infra/server.py:443` 的 `should_defer_control_plane_db`：greenfield 且 `config.json` 未写 `database` 段时进入延迟绑定分支（`:452-453`）。
3. 按 [首装向导流程](../business/wf-setup-wizard.md) 完成 `POST /api/setup/database`（`src/octop/api/routers/setup.py:359`）后再访问业务接口。

### 症状 B：请求返回 401 或第三方 OAuth 回调被拒

1. 查 `src/octop/api/middleware/jwt_auth.py:44` 的豁免判定与 `src/octop/api/deps.py:41`、`:54` 两张白名单表。
2. 若失败路径是 `/api/connectors/oauth/callback`，确认它仍在 `_JWT_EXEMPT_PREFIXES` 中（`:41`）；按 [连接器绑定流程](../business/wf-connector-oauth.md) 复核。
3. 核对 `ACCESS_TOKEN_RESPONSE_HEADER`（`src/octop/api/deps.py:36`）与 `dashboard/src/api/request.ts:29` 字面是否一致，不一致会导致滑动续期失效。

### 症状 C：定时作业未触发或状态为 failed

1. 查 `src/octop/infra/cron/manager.py:107` 的 `boot()` 与 `:109` 的 `_scheduler.start()`；配置保存后需 `:117` 的 `reload_from_db` 或重启才生效。
2. 查 `src/octop/infra/cron/manager.py:93` 的 `EVENT_JOB_MISSED` 监听与 `:581`、`:758` 的 `misfire_grace_time`，判断是错过窗口被丢弃还是作业本身失败。
3. 查 `cron_jobs.last_status` / `last_error`（`src/octop/infra/db/migrations/001_initial.sql:108-110`）与 `src/octop/infra/cron/delivery.py:96` 的会话归属断言。
4. 时区错配时核对 `src/octop/config.py:137` 与 `src/octop/infra/server.py:592`，详见 [定时投递流程](../business/wf-cron-delivery.md)。

### 症状 D：知识库检索不命中或重排结果全零

1. 查 `src/octop/api/routers/knowledge_bases.py:522` 的 `capability()`，确认特性开关未被 `KNOWLEDGE_FEATURE_DISABLED`（`src/octop/infra/errors.py:140`）拦截。
2. 查 `src/octop/infra/knowledge/rerank.py:113` 的超时与 `:126` 的 `raise_for_status()`，再核 `:128` 的 `_parse_scores` 是否因返回字段命名不同而解包为空。
3. 按 [知识库检索重排](../business/wf-knowledge-rag.md) 与 [模型供应商契约](../integrations/downstream/model-providers-rerank.md) 复核 `model`、`query`、`documents`、`top_n` 四个键。

### 症状 E：云协作连接频繁闪断

1. 查 `src/octop/launch.py:23-24`：协议层 `ws_ping_timeout` 被设为 `None`，应用级心跳才是半开连接判定者（`src/octop/infra/bridge/transport.py:149`、`:164`）。
2. 查 `src/octop/infra/bridge/manager.py:1133` 的 `hello` 帧与 `:1305-1307` 的 `hello_ack` 等待，详见 [云协作对端契约](../integrations/downstream/cloud-bridge.md)。

## 3. 日志与审计的确定性边界

| 边界 | 实现位置（`路径:行号`） | Agent 注意事项 |
|---|---|---|
| 5xx 日志保留原始英文消息 | `src/octop/api/app.py:91-98` | 客户端消息已本地化，排障需读日志原文 |
| 审计表只追加 | `src/octop/infra/db/migrations/001_initial.sql:231-242` | 四个索引按 `ts`、`actor`、`action`、`target` 建立 |
| 用量表只追加 | `:181-196` | 四个索引按 `ts`、`user`、`agent`、`thread` 建立 |
| 凭据不进日志 | `src/octop/config.py:298-311` | `_coerce_int` / `_coerce_bool` 明确不回显原始环境变量值 |
| bubblewrap 预置降级 | `src/octop/launch.py:38-39` | `status == "degraded"` 只告警，不阻断进程 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增诊断端点：在 `src/octop/api/app.py:284` 的 admin 挂载组确认前缀 → 补 `require_admin` → 更新本页 §1 与 [入向接口契约全集](../contracts/api-reference.md)。
- 修改错误码或状态码：同步 [错误码字典](../contracts/error-codes.md) 与本页 §2 各症状的判定行号，避免排障文档指向旧分支。
- 调整日志滚动参数：改 `src/octop/infra/server.py:171`、`:201`、`:211` 对应的环境变量读取 → 同步 [配置手册](../contracts/configuration.md) 与 [部署与运行时](deployment-and-runtime.md) 的目录树。
- 排查前先按 [认知边界声明](boundary.md) 确认目标是否属于仓库外黑盒，禁止猜测远端内部实现；再用 [高危雷区](pitfalls-and-adr.md) 排除存量死代码导致的假信号。
