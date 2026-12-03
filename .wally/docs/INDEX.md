# Octop · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。基准提交：`chore/wally-init-20261203-c57854` @ `7575bbec200899e1660d3b5abdf16a2dd29a2c90`；本轮未发现人工页，故无跳过项。
> 4. **外部权威页**：`apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/` 下既有 SOP 专用文档属外部引用，仅在第 5 节链接，不复制正文、不强加 codewiki 路由头、不计入 `pageOrder`。

Octop 是自托管多用户多 Agent AI 助手：单进程 FastAPI + React Dashboard + Click CLI + IM 网关 + APScheduler，控制面板库默认 SQLite WAL（可选 PostgreSQL），四层运行时库（octop-harness / gateway / memory / browser）同进程组合；全站 684 个 HTTP 路由、77 个路由组、26 个 CLI 命令、25 个斜杠命令汇聚到 `GlobalProcessor` 一条处理管道，凭据与数据全部留在 `~/.octop/`。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游** | [参数组装与字段映射](integrations/topology-and-mapping.md) → `integrations/downstream/<目标下游>.md` → [入向接口参考](contracts/api-reference.md) |
| **新增/修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [API 接入组件](architecture/api-service.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游接口 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → `integrations/downstream/<目标下游>.md` → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务能力总表](business/index.md) → `business/<目标流程>.md` → [核心数据模型](business/domain-models/index.md) |
| **新增/修改定时任务或后台异步队列** | [定时异步组件](architecture/async-job-worker.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **部署 / 运行期目录与端口问题** | [部署与运行时](operations/deployment-and-runtime.md) → [配置手册](contracts/configuration.md) → [认知边界声明](operations/boundary.md) |
| **理解整体分层与启动顺序** | [系统技术架构](overview/system-architecture.md) → [组件技术架构总表](architecture/index.md) → [业务架构全景](overview/business-architecture.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 当用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查对应知识文档；全部顶层与二级源码目录零遗漏，完整 Tier 3 归档见 [组件技术架构总表](architecture/index.md)。

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `src/octop/config.py`、`src/octop/launch.py`、`src/octop/__main__.py` | Composition Root / 配置 | [系统技术架构](overview/system-architecture.md) | [配置手册](contracts/configuration.md) |
| `src/octop/api/`（`app.py`、`deps.py`、`middleware/`、`common/`、`routers/`） | `API Service` | [API 接入组件](architecture/api-service.md) | [入向接口参考](contracts/api-reference.md) |
| `src/octop/api/routers/chat/`、`infra/gateway/process/` | `Core Engine` | [消息处理核心引擎](architecture/core-engine.md) | [聊天轮次流程](business/chat-turn.md) |
| `src/octop/cli/`、`dashboard/src/` | `UI & CLI` | [前端与 CLI 组件](architecture/ui-and-cli.md) | [入向接口参考](contracts/api-reference.md) |
| `src/octop/infra/db/`（`repos/`、`migrations/`、`services.py`） | `Data & Adapter` | [存储与底座组件](architecture/data-and-adapter.md) | [核心数据模型](business/domain-models/index.md) |
| `src/octop/infra/agents/`、`infra/cron/`、`infra/proactive/`、`infra/knowledge/` | `Core Engine / Worker` | [定时异步组件](architecture/async-job-worker.md) | [专家生命周期](business/agent-lifecycle.md) |
| `src/octop/infra/skills/`、`infra/market/`、`infra/connectors/`、`infra/cloud/`、`infra/bridge/` | `Downstream Wrapper` | [上下游集成总览](integrations/index.md) | `integrations/downstream/*.md` |
| `src/octop/infra/gateway/`（含 `slash/`、`hitl/`、`media/`、`ws/`、`bot_creators/`） | `Gateway Adapter` | [octop-gateway 契约](integrations/downstream/octop-gateway.md) | [业务能力总表](business/index.md) |
| `src/octop/infra/auth/`、`infra/users/`、`infra/setup/`、`infra/crypto/`、`infra/errors.py` | `Domain / Setup` | [首启向导流程](business/setup-wizard.md) | [错误码字典](contracts/error-codes.md) |
| `src/octop/infra/backend/`、`infra/control/`、`infra/history/`、`infra/git/`、`infra/utils/`、`infra/migration/`、`infra/voice/`、`infra/agent_mcp/`、`infra/metrics.py`、`infra/extensions.py` | `Tier 3 Utilities` | [组件技术架构总表](architecture/index.md) | [模块依赖矩阵](architecture/module-dep-matrix.md) |
| `src/octop/i18n/`（`loader.py`、`en.json`、`zh.json`、`domains/`） | `I18n` | [领域术语表](overview/glossary.md) | [构建与单测映射](operations/dev-and-test.md) |
| `dashboard/`、`deploy/`、`tests/`、`scripts/`、`docs/`、`plugins/`、`desktop/`、`fnos/` | 构建 / 部署 / 测试 / 文档资产 | [部署与运行时](operations/deployment-and-runtime.md) | [构建与单测映射](operations/dev-and-test.md) |
| `pyproject.toml`、`Makefile`、`AGENTS.md`、`.env.example` | 构建与规约 | [配置手册](contracts/configuration.md) | [关键架构决策](operations/pitfalls-and-adr.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型 | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `http-api` | `API Service` | `src/octop/api/` | `build_app`（`src/octop/api/app.py:110`） | Dashboard / IM Webhook / CLI | `infra/` 全部领域服务 | [查看](architecture/api-service.md) |
| `message-engine` | `Core Engine` | `src/octop/infra/gateway/process/` | `GlobalProcessor.__call__`（`src/octop/infra/gateway/process/processor.py:906`） | Gateway / chat 路由 / Cron | octop-harness / SharedServices | [查看](architecture/core-engine.md) |
| `async-jobs` | `Async/Cron Worker` | `src/octop/infra/cron/` | `CronManager.boot`（`src/octop/infra/cron/manager.py:107`） | `OctopServer._boot_runtime` | Gateway / 磁盘 | [查看](architecture/async-job-worker.md) |
| `data-and-adapter` | `Data & Adapter` | `src/octop/infra/db/` | `RepoBundle.from_pool`（`src/octop/infra/db/services.py:93`） | 全部领域模块 | SQLite / PostgreSQL / 对象存储 | [查看](architecture/data-and-adapter.md) |
| `ui-and-cli` | `UI & CLI` | `src/octop/cli/`、`dashboard/src/` | `cli`（`src/octop/cli/main.py:115`） | 用户终端 / 浏览器 | `http-api` / `launch.py` | [查看](architecture/ui-and-cli.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **组件与契约**：[组件技术架构总表](architecture/index.md) · [模块依赖矩阵](architecture/module-dep-matrix.md) · [上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [聊天轮次](business/chat-turn.md) · [专家生命周期](business/agent-lifecycle.md) · [Cron 调度](business/cron-scheduling.md) · [首启向导](business/setup-wizard.md) · [连接器 OAuth](business/connector-oauth.md) · [核心领域与数据模型](business/domain-models/index.md)
- **逐下游契约**：[octop-harness](integrations/downstream/octop-harness.md) · [octop-gateway](integrations/downstream/octop-gateway.md) · [octop-memory](integrations/downstream/octop-memory.md) · [octop-browser](integrations/downstream/octop-browser.md) · [LLM Provider](integrations/downstream/llm-providers.md) · [SkillHub 市场](integrations/downstream/skillhub-market.md) · [Octop Portal 市场](integrations/downstream/octop-market.md) · [腾讯云](integrations/downstream/tencent-cloud.md) · [连接器 MCP/OAuth](integrations/downstream/connectors-mcp-oauth.md) · [Bridge 对端](integrations/downstream/bridge-peer.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

---

## 5. 外部权威页链接（SOP 专用 / 已有文档，非 codewiki 管理页）

以下页面由 `wally-init` 或人工维护，本轮不改写、不复制正文、不计入 `pageOrder`，仅在此登记供检索：

| 主题 | 路径 | 说明 |
|---|---|---|
| API 目录模板 | [apis/index.md](apis/index.md) / [apis/_template.md](apis/_template.md) | 既有 API 目录与单接口模板 |
| SQL 与 Schema | [sqls/README.md](sqls/README.md) | 数据库 schema、查询规则与迁移说明 |
| 单元测试规范 | [unittest/unittest.md](unittest/unittest.md) | 测试分层、Mock 与覆盖约定 |
| 集成测试规范 | [integration_test/integration_test.md](integration_test/integration_test.md) | IT 命令与验收标准 |
| 开发环境 | [devops/env.md](devops/env.md) | 本地环境配置 |
| 测试环境部署 | [devops/test-env-deploy.md](devops/test-env-deploy.md) | 测试部署与回滚指引 |

---

## 6. 知识库元数据

- **生成模式 / 语言 / 基准**：`FULL` · `zh-CN` · `chore/wally-init-20261203-c57854` @ `7575bbec200899e1660d3b5abdf16a2dd29a2c90`
- **页面规模**：43 篇 codewiki 管理页 + `.wiki-meta.json`；`pageOrder` 与磁盘集合 1:1，`fileToDocs` 聚合全部 `source_paths`。
- **门禁状态**：G1–G5 全绿，详见 `.wiki-meta.json` 的 `verification` 字段与生成时的验收报告。
