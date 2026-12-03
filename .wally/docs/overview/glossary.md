---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop/infra/errors.py, src/octop/config.py, src/octop/infra/db/services.py, src/octop/infra/server.py, src/octop/cli/registry.py, src/octop/infra/gateway/slash/catalog.py, src/octop/infra/connectors/catalog.py, src/octop/infra/gateway/process/processor.py]
symbols: [ErrorCode, OctopError, OctopConfig, DatabaseConfig, RepoBundle, SharedServices, OctopServer, AppRuntime, COMMANDS, CATALOG, SlashCommandSpec, ConnectorCatalogEntry, GlobalProcessor]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [business/domain-models/index.md, architecture/index.md]
---

# 领域术语与代码符号精确映射表

消除产品文案、CLI 帮助与底层源码类名之间的命名鸿沟，供 Agent 把自然语言需求翻译成可直读的符号；全站命名约定以 [`architecture/index.md`](../architecture/index.md) 的分层表为准，错误语义见 [`contracts/error-codes.md`](../contracts/error-codes.md)。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/界面常见叫法 | 精确技术与业务定义 | 源码对应类 / 表 / 字段 / 枚举 | 权威定义位置 |
|---|---|---|---|
| 「专家」「智能体」「Agent」 | 一个带独立工作区、Provider、频道与 Cron 的租户级隔离运行单元 | `agents` 表 + `AgentManager` | `src/octop/infra/server.py:288`（`AppRuntime.agent_registry`）、`src/octop/infra/db/services.py:60`（`agent_repo`） |
| 「控制面板数据库」 | 存放用户、专家、会话、频道、定时任务等控制面元数据的库，默认 SQLite WAL，可选 PostgreSQL | `DatabaseConfig` / `DatabasePool` | `src/octop/config.py:41-76`、`src/octop/infra/db/services.py:55` |
| 「工作区」 | 专家私有文件树（SOUL.md、技能、系统态 `.octop/`），由 harness `BackendWorkspace` 代理读写，可与控制面板库分离 | `BackendWorkspace`（外部库） | `src/octop/infra/server.py:537-543`（`AgentManager` 装配） |
| 「线程 / 会话」 | 一段连续对话，`thread_id` 为对外字符串键，`session_key` 用于 IM 去重 | `threads` 表 + `ThreadRepo` | `src/octop/infra/db/services.py:65`、`src/octop/infra/gateway/process/processor.py:922` |
| 「全局消息处理器」 | Web、IM、Cron 三条入口汇聚到的唯一入站编排器 | `GlobalProcessor.__call__` | `src/octop/infra/gateway/process/processor.py:906` |
| 「斜杠命令」 | 以 `/` 开头的会话内控制指令，按 `CATALOG` 声明元数据、`SlashDispatcher` 分发 | `CATALOG` / `SlashCommandSpec` | `src/octop/infra/gateway/slash/catalog.py:71`、`src/octop/infra/gateway/slash/catalog.py:21` |
| 「连接器」 | 一个外部 OAuth / MCP / Token 资源的绑定实例，元数据来自内置目录 | `ConnectorCatalogEntry` | `src/octop/infra/connectors/catalog.py:62` |
| 「CLI 命令」 | Click 惰性加载的根子命令，注册表集中声明 | `COMMANDS` | `src/octop/cli/registry.py:6` |
| 「错误码」 | 跨域传递的稳定枚举，映射到 HTTP 状态与 i18n 文案 | `ErrorCode` / `OctopError` | `src/octop/infra/errors.py:13`、`src/octop/infra/errors.py:381` |
| 「共享服务」 | 进程级 DI 根，聚合全部 repo 与配置，路由通过 `Depends(get_server)` 取得 | `SharedServices` / `RepoBundle` | `src/octop/infra/db/services.py:137`、`src/octop/infra/db/services.py:54` |
| 「配置」 | `config.json` + 环境变量覆盖后的不可变进程配置对象 | `OctopConfig` | `src/octop/config.py:128-155` |

## 2. 易混概念严格辨析

| 概念 A | 概念 B | 关键差异 | 对照源码锚点 |
|---|---|---|---|
| `OctopServer`（进程编排） | `FastAPI app`（HTTP 适配） | 前者持有领域单例与生命周期，后者只负责路由、鉴权与异常映射；只有 `launch.py` 允许同时 import 二者 | `src/octop/infra/server.py:318` vs `src/octop/launch.py:80` |
| `RepoBundle`（repo 集合） | `SharedServices`（对外门面） | `SharedServices` 用属性逐个转发 `repos.*`，并额外持有 `paths` / `config`，业务代码应注入 `services` 而非直接 `RepoBundle` | `src/octop/infra/db/services.py:142-149` |
| `thread_id`（对外字符串） | 整数 `row.id`（内部主键） | 资源表用整数代理主键加 `{entity}_id` 公开字符串唯一键，子表外键只引用字符串键，禁止外键整数 `id` | `src/octop/infra/db/services.py:57-66` |
| `default_timezone` | `cron_timezone`（已退役） | 用户可见时间统一走 `default_timezone`；`cron_timezone` 仅在文件缺省时兼容回填，已从 `merged` 中剔除 | `src/octop/config.py:629-632` |
| `agent_id`（URL 路径） | `X-Octop-Agent-Id`（请求头） | 多数路由用 `/api/agents/{agent_id}/…`，少数遗留接口（如 MBTI）仍读请求头，改归属校验时两种来源都要覆盖 | `src/octop/api/app.py:264` |

## 3. 代码命名与枚举惯例

- **模块前缀**：`infra/` 为领域核心、`api/` 为 HTTP 适配、`cli/` 为终端、`i18n/` 为文案，`src/octop/dashboard/` 是构建产物禁止手改；目录职责见 [`architecture/index.md`](../architecture/index.md)。
- **状态字面量**：`ErrorCode` 用 `StrEnum` 全大写下划线命名，HTTP 状态集中在 `_DEFAULT_STATUS` 字典，见 `src/octop/infra/errors.py:195-377`。
- **斜杠命令分类**：`Category` 固定为 `core | session | media | system | debug`，触发源 `Origin` 固定为 `all | im | ui | cli`，见 `src/octop/infra/gateway/slash/catalog.py:11-16`。
- **配置字段风格**：`config.json` 用 snake_case，环境变量用 `OCTOP_` 大写前缀，二者在 `load_config` 中合并，见 `src/octop/config.py:596-632`。
- **术语维护**：新增领域名词后先补本表，再在 [`business/domain-models/index.md`](../business/domain-models/index.md) 登记字段字典，避免同一实体两套叫法。

## 4. 术语变更影响与核对清单

| 变更动作 | 必查锚点 | 联动影响 |
|---|---|---|
| 新增 `ErrorCode` 成员 | `src/octop/infra/errors.py:13-192`、`:195-377` | 状态映射、i18n `errors.<CODE>`、前端 `apiErrors.*`、[`contracts/error-codes.md`](../contracts/error-codes.md) |
| 新增 CLI 一级命令 | `src/octop/cli/registry.py:6-45` | `_LazyCLI.get_command`（`src/octop/cli/main.py:65`）、[`contracts/api-reference.md`](../contracts/api-reference.md) 第 3 节 |
| 新增斜杠命令 | `src/octop/infra/gateway/slash/catalog.py:71` | 分发器、handlers、双语键 `slash.catalog.<name>.*` |
| 新增 `config.json` 段 | `src/octop/config.py:128-155`、`:161-168`、`:514-588` | 默认值、校验、`OctopConfig` 字段、[`contracts/configuration.md`](../contracts/configuration.md) |
| 重命名资源实体 | `src/octop/infra/db/services.py:53-133` | 迁移 SQL 对、repo、响应 DTO、`tests/unit/db/` 与 [`architecture/index.md`](../architecture/index.md) Tier 3 表 |

术语与符号对齐后，按 [`operations/dev-and-test.md`](../operations/dev-and-test.md) 的模块→测试映射跑回归，禁止只改叫法不改实现。
