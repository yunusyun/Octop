---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop/config.py, src/octop/infra/errors.py, src/octop/infra/server.py, src/octop/infra/db/services.py, src/octop/infra/cron/task_type.py, src/octop/infra/gateway/threads.py, src/octop/infra/db/migrations/001_initial.sql]
symbols: [OctopConfig, ErrorCode, OctopError, AppRuntime, RepoBundle, SharedServices, CronTaskType, ThreadRegistry]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md, contracts/error-codes.md]
---

# 领域术语与代码符号精确映射表

消除需求话术、界面文案与底层类名、字段名、枚举字面量之间的命名鸿沟；本表是全站术语基线，[系统技术架构](system-architecture.md) 与 [核心领域与数据模型](../business/domain-models/index.md) 均沿用此处锁定的符号名。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求常见叫法（含别名） | 精确技术与业务定义 | 源码对应类 / 表 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 助手、专家、Agent | 一位可切换的 AI 角色，拥有独立工作区、模型、通道与定时任务的业务实体 | `agents` 表、`agent_id` 公开串 | `src/octop/infra/db/migrations/001_initial.sql:30` (`CREATE TABLE agents`) |
| 用户、成员、管理员 | 控制面登录身份；`role` 判定管理员，`user_id` 为整数主键 | `users` 表、`username`、`role` | `src/octop/infra/db/migrations/001_initial.sql:16` (`CREATE TABLE users`) |
| 会话、对话窗口、Session | 通道侧会话状态行，由 `session_key` 唯一标识并绑定 `thread_id` | `sessions` 表、`session_key` | `src/octop/infra/db/migrations/001_initial.sql:115` (`CREATE TABLE sessions`) |
| 话题、Thread | 归档消息的版本化线程，与 Session 多对一 | `threads` 表、`thread_id` | `src/octop/infra/db/migrations/001_initial.sql:133` (`CREATE TABLE threads`) |
| 定时任务、Cron | APScheduler 作业，落库为 `cron_jobs` 行，按 `task_type` 分发 | `CronTaskType`、`cron_jobs.task_type` | `src/octop/infra/cron/task_type.py:9` (`CronTaskType`) |
| 报错码、错误码 | 领域错误枚举，1:1 映射到 HTTP 状态码字典 | `ErrorCode`、`OctopError`、`_DEFAULT_STATUS` | `src/octop/infra/errors.py:13` (`class ErrorCode`) |
| 配置、config.json | 进程级持久化配置，允许环境变量覆盖 | `OctopConfig`、`load_config` | `src/octop/config.py:129` (`class OctopConfig`) |
| 运行时单例、AppRuntime | 启动后挂到 `OctopServer` 上的四个活体单例集合 | `AppRuntime` | `src/octop/infra/server.py:284` (`class AppRuntime`) |
| 数据访问层、Repo | 每表一个仓储，统一由 `RepoBundle` / `SharedServices` 暴露 | `RepoBundle`、`SharedServices` | `src/octop/infra/db/services.py:53` (`class RepoBundle`) |
| 会话键、session_key | 由 `agent_id:channel_type:channel_subject_id:channel_chat_type` 拼装 | `ThreadRegistry.make_key` | `src/octop/infra/gateway/threads.py:36` (`make_key`) |

## 2. 易混概念严格辨析

| 概念 A（源码符号） | 概念 B（源码符号） | 关键差异（粒度 / 读写时机 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `id`（整数代理主键） | `agent_id` / `cron_id`（公开串） | 子表外键必须引用公开串，误用整数 `id` 会破坏 API 路径与级联语义 | `src/octop/infra/db/migrations/001_initial.sql:31` vs `:32` |
| `OctopConfig` | `AppConfigSnapshot` | 前者是运行时生效值（含 env 覆盖），后者是读写 `config.json` 时的展示快照且脱敏 | `src/octop/config.py:129` vs `src/octop/infra/app_config.py:54` |
| `RepoBundle` | `SharedServices` | 前者是纯仓储集合，后者额外持有工厂与运行期服务，路由层只能经 `server.services` 取用 | `src/octop/infra/db/services.py:53` vs `:136` |
| `ErrorCode` | `OctopError` | 前者是 179 个字符串枚举值，后者是携带 `status`、`message`、`details` 的异常实例 | `src/octop/infra/errors.py:13` vs `:381` |
| `session_key` | `thread_id` | 前者标识通道会话，后者标识消息归档线程；线程复用是行更新而非换键 | `src/octop/infra/db/migrations/001_initial.sql:117` vs `:135` |

## 3. 代码命名与枚举惯例

- **模块分层前缀**：`src/octop/infra/` 为领域核心，`src/octop/api/` 为 HTTP 适配，`src/octop/cli/` 为终端命令，`dashboard/` 为前端源码，`src/octop/dashboard/` 是禁止直接编辑的构建产物（`Makefile:19`）。
- **公开 ID 约定**：资源表统一使用 `{entity}_id` 字符串唯一键，例如 `channel_id`（`src/octop/infra/db/migrations/001_initial.sql:84`）、`cron_id`（`:98`）、`instance_id`（`:152`）。
- **状态字面量集合**：`cron_jobs.task_type` 的 `CHECK` 约束为 `'text' | 'agent'`（`src/octop/infra/db/migrations/001_initial.sql:106`）；运行期另有 `script` 分支，见 `src/octop/infra/cron/task_type.py:9`。
- **错误码枚举全量**：`ErrorCode` 共 179 项，逐行定义于 `src/octop/infra/errors.py:14-192`，HTTP 状态映射字典位于 `src/octop/infra/errors.py:195` (`_DEFAULT_STATUS`)。

## 4. 状态与协议字面量总表

| 字面量类别 | 真实取值（源码原词） | 产出位置（`路径:行号`） |
|---|---|---|
| 数据库驱动 | `sqlite`、`postgresql` | `src/octop/config.py:22` (`_VALID_DRIVERS`) |
| 移动端后端能力 | `physical`、`redroid`、`emulator`、`none` | `src/octop/config.py:110` (`_VALID_MOBILE_BACKENDS`) |
| Cron 任务类型 | `text`、`agent`、`script` | `src/octop/infra/cron/task_type.py:9` (`CronTaskType`) |
| 会话键拼装模板 | `{agent_id}:{channel_type}:{channel_subject_id}:{channel_chat_type}` | `src/octop/infra/gateway/threads.py:36` (`make_key`) |
| 错误响应包络 | `{"error": {"code", "message", "details"}}` | `src/octop/infra/errors.py:417` (`to_envelope`) |

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增或重命名 `ErrorCode` 成员：改 `src/octop/infra/errors.py:13` 枚举 → 同步 `_DEFAULT_STATUS`（`:195`）→ 补 `src/octop/i18n/en.json` 与 `zh.json` 的 `errors.*` 键 → 跑 `uv run pytest tests/unit/i18n -q`。
2. 调整 `session_key` 拼装：改 `src/octop/infra/gateway/threads.py:44` → 复核 `src/octop/infra/cron/delivery.py:95` 的会话归属断言 → 更新 [主干调用链全景](callchain-panorama.md) 与 [定时任务投递流程](../business/wf-cron-delivery.md)。
3. 变更 `OctopConfig` 字段：改 `src/octop/config.py:129` → 同步 `validate_persisted_config`（`:514`）与 `src/octop/infra/app_config.py:26` 的环境变量覆盖白名单 → 更新 [配置手册](../contracts/configuration.md)。
4. 术语表变更时必须同步复核上述全部锚点字面是否仍然成立，避免 Agent 按旧符号名检索到不存在的实现。
