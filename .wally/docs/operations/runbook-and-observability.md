---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop/api/routers/health.py, src/octop/api/routers/observability.py, src/octop/api/routers/usage.py, src/octop/infra/server.py, src/octop/api/routers/chat/trajectory.py, src/octop/infra/errors.py, src/octop/infra/skills/skillhub_market.py]
symbols: [health, METRICS, SizeTimedRotatingFileHandler, _setup_logging, channel_health, resume_pending_index_jobs, get_server]
upstream: [contracts/error-codes.md, contracts/configuration.md]
downstream: [operations/pitfalls-and-adr.md, operations/boundary.md]
---

# 可观测性信号与故障定位决策树

系统内建的健康检查、日志、用量/轨迹审计与任务状态读取入口，以及常见异常到源码根因的确定性排查路径；错误码全表见 [`../contracts/error-codes.md`](../contracts/error-codes.md)。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘位置 | 核心诊断字段 | 源码锚点 |
|---|---|---|---|
| 实例存活与就绪 | `GET /api/health`（免 JWT） | `ok`、`started_at`、`db`（是否绑定控制面板库）、`users_loaded`、`agents_running`、`channels[]` | `src/octop/api/routers/health.py:13-35` |
| 通道健康 | `health` 内 `gateway.channel_health()` | 每通道运行状态 | `src/octop/infra/gateway/gateway.py:252-269` |
| 进程日志 | `~/.octop/logs/octop.log`（日切 + 100MiB 大小滚动，压缩延迟一周期） | agent id 后缀、level、message | `src/octop/infra/server.py:56-100`、`:844-881` |
| 消息计数 | `METRICS.inc("messages_total")` | 进程内计数器（延迟 import） | `src/octop/infra/gateway/process/processor.py:907-909` |
| 用量审计 | `GET /api/usage`（`usage_log` 表） | `input_tokens/output_tokens/total_tokens/source` | `src/octop/api/routers/usage.py`、`src/octop/infra/db/migrations/001_initial.sql:181-196` |
| 轮次轨迹 | `GET /api/agents/{id}/chat/trajectory*`（5 条 SSE/JSON 路由） | `trajectory_events` 投影 | `src/octop/api/routers/chat/trajectory.py:239-396` |
| 管理端可观测性 | `/api/admin/observability`（8 条路由） | Langfuse / CLS 开关与状态 | `src/octop/api/routers/observability.py`、`src/octop/api/app.py:289` |
| 知识库索引恢复 | 开机 `resume_pending_index_jobs` / `resume_pending_graph_jobs` | 未完成作业日志 | `src/octop/infra/server.py:705-706` |
| 备份/更新任务 | `/api/admin/backup/*`、`/api/update/*` | 任务状态与版本 | `src/octop/api/routers/backup.py`、`update.py` |

日志脱敏：`_setup_logging` 把 `httpx` / `httpcore` 降到 WARNING，防止 INFO 级完整 URL 的 query 密钥（OAuth `access_token`、`corpsecret`）写入日志文件（`src/octop/infra/server.py:877-881`）；`OctopError` 5xx 保留英文原文便于诊断（`src/octop/api/app.py:91-98`）。

## 2. 症状 → 根因定位与修复决策树

### 症状 A：接口返回 `SETUP_REQUIRED` 503 或控制台一直停在向导

1. 查 `GET /api/health` 的 `db` 字段：为 `false` 说明控制面板库尚未绑定（`src/octop/api/routers/health.py:24`）。
2. 查 `should_defer_control_plane_db`（`src/octop/infra/server.py:443`）：首启无 `config.database` 且无 `OCTOP_DATABASE_*` 时会延迟绑定（`:450-453`）。
3. 走 `POST /api/setup/database` 绑定，或检查 `config.json` 是否损坏（`src/octop/config.py:606-618` 抛 `ValueError` 且拒绝回写）。
4. 核对 `CONFIG_FILE_CORRUPT`(400) 与 `SETUP_TOKEN_INVALID`(401)（`src/octop/infra/errors.py:185`、`:38`）。

### 症状 B：请求返回 401 / 意外掉登录

1. 核对凭据来源：`Authorization: Bearer` 或 query `access_token`（`src/octop/api/deps.py:112-121`）。
2. 查 `is_jwt_exempt_path`（`:84-88`）与白名单（`:41-81`）：路径是否本应免 JWT。
3. 查 `resolve_user_from_token`（`:137-167`）：`TokenExpired`→`TOKEN_EXPIRED`、`InvalidToken`→`AUTH_FAILED`、`mfa_version/password_version` 不匹配→`AUTH_FAILED`。
4. 查滑动续期：响应头 `X-Octop-Access-Token` 是否在剩余 `< 2/3 TTL` 时下发（`:170-208`）。

### 症状 C：Agent 报 `AGENT_BUSY` 409 或记忆读写被拒

1. 查 `call_memory_rpc` 的十个维护 `phase` 集合（`src/octop/api/common/memory_client.py:165-179`）：`backing_up/inspecting/cleaning/deduplicating/compacting/draining/validating/backing_up_current/restoring/restarting` 命中即拒绝同步写。
2. 查 `MemorySlimControl` 停机与进度（`src/octop/launch.py:170-179`），等维护结束或调 `invalidate_cached_memory`。

### 症状 D：技能市场 / Portal 目录不可用

1. 查 SkillHub 错误翻译（[`../contracts/error-codes.md`](../contracts/error-codes.md) 第 3 节）：404→`SkillHubSkillNotFound`、超时→504、其它→502（`src/octop/infra/skills/skillhub_market.py:132-145`）。
2. 查 `_fetch_search_json` 的 `results` 结构校验（`:166-167`）与 ZIP `SKILL.md` 校验（`:283-284`）。
3. 查 Portal `is_local_network_failure`（`src/octop/infra/market/http.py:71-82`）区分本地断网与目录故障；`OCTOP_PORTAL_ORIGIN` 置空即禁用远程目录（`:30-34`）。

### 症状 E：流式回答中断或工具结果缺失

1. 查 `iter_turn_chunks`（`src/octop/infra/gateway/process/processor.py:1214`）与 `project_stream` 的流投影。
2. 查 `_record_stream_error`（`:2065`）、`log_failed_tool_results` / `log_turn_failure`（`:94`）与 `_persist_incomplete_turn`（`:2254`）。
3. 查 SSE 帧格式 `format_sse`（`src/octop/api/routers/chat/sse.py:22-32`）与前端解析是否成对修改。

## 3. 日志与审计读取纪律

- `SizeTimedRotatingFileHandler`（`src/octop/infra/server.py:56-100`）按日 + 100MiB 双触发滚动，旧明文 gzip 压缩保留 `OCTOP_LOG_RETENTION_DAYS` 天；查历史问题要同时看 `.gz`。
- `usage_log` / `audit_log` / `care_push_records` 是追加-only 日志表（`src/octop/infra/db/migrations/001_initial.sql:181-242`），排障按 `ts` / `actor` / `action` / `target` 索引查，不要按整数 `id` 假设顺序。
- 语言相关报错：客户端文案按 `errors.<CODE>` 本地化，日志保留英文原文（`src/octop/infra/errors.py:392-397`、`src/octop/api/app.py:89-100`），两边文案不同属预期。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改健康检查字段：`src/octop/api/routers/health.py:13-35` → 部署探针与 [`deployment-and-runtime.md`](deployment-and-runtime.md) 冒烟命令 → `tests/unit/api/`。
2. 改错误码或状态映射：同步 [`../contracts/error-codes.md`](../contracts/error-codes.md) 与本页第 2 节决策树。
3. 改日志级别/滚动：`src/octop/infra/server.py:844-881` → [`../contracts/configuration.md`](../contracts/configuration.md) 的 `OCTOP_LOG_*` 键 → 确认 `httpx` 降噪仍在。
4. 新增诊断信号：补本页第 1 节入口表，并在 [`../architecture/index.md`](../architecture/index.md) Tier 3 登记对应源码文件。
