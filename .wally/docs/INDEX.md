# Octop · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。基准提交：`chore/wally-init-20261129-c27531` @ `4999b14d41639134e0ad552c5735429624ccdf8f`。本次生成未发现受保护页面；`integrations/index.md` 原为 `wally-init` 的 `thin` 骨架，已按增量规则覆写为真实内容。

单进程自托管 AI 助手平台：FastAPI + uvicorn 暴露 684 个入向端点，React 仪表盘、Click CLI、IM 网关与 APScheduler 定时任务共用同一控制面数据库（SQLite 或 PostgreSQL），Agent 工作区与运行时由外部库 `octop-harness` / `octop-gateway` / `octop-memory` / `octop-browser` 提供。全仓 26 个 `infra/` 子包、88 个含端点路由模块与 179 个 `ErrorCode` 均已纳入本知识库路由。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游**（高频网关/编排需求） | [参数组装与字段映射](integrations/topology-and-mapping.md) → [上下游集成总览](integrations/index.md) → [入向接口契约全集](contracts/api-reference.md) |
| **新增/修改本仓对外接口或命令** | [入向接口契约全集](contracts/api-reference.md) → [API 接入组件](architecture/api-service.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游接口 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → `integrations/downstream/` 对应专页 → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务能力与核心流程总清单](business/index.md) → `business/wf-*.md` 对应流程页 → [核心领域与数据模型总览](business/domain-models/index.md) |
| **新增/修改定时任务或后台异步队列** | [网关入口与定时投递 Worker](architecture/gateway-and-cron.md) → [配置手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **理解整体分层或启动装配** | [系统技术架构](overview/system-architecture.md) → [组件技术架构总表](architecture/index.md) → [主干调用链全景](overview/callchain-panorama.md) |
| **核对概念命名与代码符号** | [领域术语与代码符号精确映射表](overview/glossary.md) → [核心领域与数据模型总览](business/domain-models/index.md) |
| **部署、目录或运行期边界** | [部署与运行时](operations/deployment-and-runtime.md) → [认知边界声明](operations/boundary.md) → [配置手册](contracts/configuration.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 当用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查对应知识文档；全部顶层与二级源码目录均已归档，未映射目录为 `0`。

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `src/octop/api/app.py`、`api/deps.py`、`api/middleware/` | `API Service` | [architecture/api-service.md](architecture/api-service.md) | [contracts/api-reference.md](contracts/api-reference.md) |
| `src/octop/api/routers/` 全部模块 | `Inbound Routes` | [contracts/api-reference.md](contracts/api-reference.md) | `contracts/api/` 五个分组页 |
| `src/octop/infra/server.py`、`launch.py`、`config.py` | `Composition Root` | [overview/system-architecture.md](overview/system-architecture.md) | [architecture/module-dep-matrix.md](architecture/module-dep-matrix.md) |
| `src/octop/infra/agents/`、`gateway/process/` | `Core Engine` | [architecture/agent-runtime.md](architecture/agent-runtime.md) | [business/wf-agent-lifecycle.md](business/wf-agent-lifecycle.md) |
| `src/octop/infra/gateway/`、`cron/` | `Async/Cron Worker` | [architecture/gateway-and-cron.md](architecture/gateway-and-cron.md) | [business/wf-cron-delivery.md](business/wf-cron-delivery.md) |
| `src/octop/infra/db/`、`backend/` | `Data & Adapter` | [architecture/data-and-adapter.md](architecture/data-and-adapter.md) | [business/domain-models/index.md](business/domain-models/index.md) |
| `dashboard/`、`src/octop/cli/` | `UI & CLI` | [architecture/dashboard-and-cli.md](architecture/dashboard-and-cli.md) | [contracts/api-reference.md](contracts/api-reference.md) |
| `src/octop/infra/connectors/` | `Downstream Wrapper` | [integrations/downstream/oauth-mcp.md](integrations/downstream/oauth-mcp.md) | [integrations/topology-and-mapping.md](integrations/topology-and-mapping.md) |
| `src/octop/infra/voice/`、`cloud/` | `Downstream Wrapper` | [integrations/downstream/voice-tencent-cloud.md](integrations/downstream/voice-tencent-cloud.md) | [contracts/error-codes.md](contracts/error-codes.md) |
| `src/octop/infra/skills/`、`market/` | `Downstream Wrapper` | [integrations/downstream/skillhub-market.md](integrations/downstream/skillhub-market.md) | [contracts/configuration.md](contracts/configuration.md) |
| `src/octop/infra/bridge/` | `Downstream Wrapper` | [integrations/downstream/cloud-bridge.md](integrations/downstream/cloud-bridge.md) | [overview/callchain-panorama.md](overview/callchain-panorama.md) |
| `src/octop/infra/backup/remote/` | `Downstream Wrapper` | [integrations/downstream/backup-remote.md](integrations/downstream/backup-remote.md) | [operations/deployment-and-runtime.md](operations/deployment-and-runtime.md) |
| `src/octop/infra/setup/tls/` | `Downstream Wrapper` | [integrations/downstream/tls-acme.md](integrations/downstream/tls-acme.md) | [business/wf-setup-wizard.md](business/wf-setup-wizard.md) |
| `src/octop/infra/knowledge/` | `Downstream Wrapper` | [integrations/downstream/model-providers-rerank.md](integrations/downstream/model-providers-rerank.md) | [business/wf-knowledge-rag.md](business/wf-knowledge-rag.md) |
| `src/octop/infra/errors.py`、`i18n/` | `Cross-Cutting` | [contracts/error-codes.md](contracts/error-codes.md) | [overview/glossary.md](overview/glossary.md) |
| `src/octop/infra/users/`、`auth/`、`setup/` | `Domain` | [business/domain-models/user-config.md](business/domain-models/user-config.md) | [business/wf-setup-wizard.md](business/wf-setup-wizard.md) |
| `src/octop/infra/history/`、`trajectory/`、`proactive/` | `Domain` | [architecture/index.md](architecture/index.md)（Tier 3 归档表） | [overview/callchain-panorama.md](overview/callchain-panorama.md) |
| `src/octop/infra/control/`、`crypto/`、`git/`、`utils/`、`extensions.py`、`metrics.py` | `Tier 3 Utilities` | [architecture/index.md](architecture/index.md)（Tier 3 归档表） | [operations/pitfalls-and-adr.md](operations/pitfalls-and-adr.md) |
| `tests/`、`Makefile`、`pyproject.toml`、`.github/workflows/` | `Build & Verify` | [operations/dev-and-test.md](operations/dev-and-test.md) | [contracts/configuration.md](contracts/configuration.md) |
| `deploy/`、`Dockerfile`、`docker-compose*.yml`、`helm/` | `Deploy` | [operations/deployment-and-runtime.md](operations/deployment-and-runtime.md) | [operations/boundary.md](operations/boundary.md) |
| `docs/`、`AGENTS.md`、`README.md`、`scripts/`、`plugins/`、`desktop/`、`fnos/` | `Reference & Assets` | [operations/boundary.md](operations/boundary.md) | [architecture/index.md](architecture/index.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `api-service` | `API` | `src/octop/api/` | `build_app` (`src/octop/api/app.py:110`) | 仪表盘、CLI、IM、云对端 | `infra/` 领域服务 | [查看](architecture/api-service.md) |
| `agent-runtime` | `Engine` | `src/octop/infra/agents/` | `AgentManager` (`src/octop/infra/agents/manager.py:574`) | API、Gateway、Cron | `octop-harness`、控制面 DB | [查看](architecture/agent-runtime.md) |
| `gateway-and-cron` | `Worker` | `src/octop/infra/gateway/`、`cron/` | `CronManager` (`src/octop/infra/cron/manager.py:75`) | 通道长连接、定时触发 | `GlobalProcessor`、控制面 DB | [查看](architecture/gateway-and-cron.md) |
| `data-and-adapter` | `DAO` | `src/octop/infra/db/`、`backend/` | `SharedServices` (`src/octop/infra/db/services.py:136`) | 全部领域模块 | SQLite / PostgreSQL / 远端存储 | [查看](architecture/data-and-adapter.md) |
| `dashboard-and-cli` | `UI-CLI` | `dashboard/`、`src/octop/cli/` | `cli` (`src/octop/cli/main.py:115`) | 用户终端 | `/api` HTTP | [查看](architecture/dashboard-and-cli.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [入向接口契约全集](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [核心领域与数据模型](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)
- **逐下游字典契约**：[OAuth 与 MCP](integrations/downstream/oauth-mcp.md) · [厂商网关](integrations/downstream/connector-gateway.md) · [SkillHub 与市场](integrations/downstream/skillhub-market.md) · [语音与腾讯云](integrations/downstream/voice-tencent-cloud.md) · [云协作对端](integrations/downstream/cloud-bridge.md) · [远端备份](integrations/downstream/backup-remote.md) · [ACME 与 TLS](integrations/downstream/tls-acme.md) · [模型供应商与重排](integrations/downstream/model-providers-rerank.md)

---

## 5. 分组接口页与外部权威页

| 分组接口页 | 端点数 | 覆盖路由模块数 |
|---|---|---|
| [认证、用户与首装](contracts/api/auth-and-users.md) | 97 | 14 |
| [Agent、对话与团队](contracts/api/agents-and-chat.md) | 112 | 21 |
| [知识库、记忆与内部 MCP](contracts/api/knowledge-and-memory.md) | 126 | 11 |
| [连接器、通道与供应商](contracts/api/integrations-and-channels.md) | 220 | 16 |
| [管理、系统与工作区](contracts/api/admin-system-workspace.md) | 129 | 26 |

**外部权威页（SOP 专用，非 codewiki 管理页）**：以下文件由 `wally-init` 维护，属于外部引用页，本次生成不改写、不强制加生成页 YAML 头，也不计入 `.wiki-meta.json` 的 `pageOrder` / `pageCount`；仅在需要 SOP 上下文时链接查阅。

| 外部页 | 用途 | 排除理由 |
|---|---|---|
| [apis/index.md](apis/index.md)、[apis/_template.md](apis/_template.md) | SOP 接口契约索引与模板 | `wally-init` 管理的权威页，内容由 SOP 流程维护 |
| [sqls/README.md](sqls/README.md) | SOP 数据库与 SQL 文档 | 同上；本套知识库的 SQL 事实改由 [数据与底座](architecture/data-and-adapter.md) 与 [领域模型总览](business/domain-models/index.md) 承载 |
| [unittest/unittest.md](unittest/unittest.md) | SOP 单测规范 | 同上；本套构建命令见 [构建与单测映射](operations/dev-and-test.md) |
| [integration_test/integration_test.md](integration_test/integration_test.md) | SOP 集成测试规范 | 同上 |
| [devops/env.md](devops/env.md)、[devops/test-env-deploy.md](devops/test-env-deploy.md) | SOP 开发环境与测试部署 | 同上；运行期配置见 [配置手册](contracts/configuration.md) |

---

## 6. 维护与增量基线

- 生成模式 `FULL`，语言 `zh-CN`，单仓工作区；元数据与 `pageOrder` / `fileToDocs` / `moduleTree` 见 `.wiki-meta.json`。
- 增量重跑时先比较 `.wiki-meta.json` 的 `commitHash` 到当前工作树，纳入暂存、未暂存与未跟踪源码；`origin: human` 或 `status: verified` 页严禁覆盖，仅输出 `driftWarnings`。
- 每次改路由、错误码、配置键或业务流程后，按 [构建与单测映射](operations/dev-and-test.md) 跑回归，并回到本页核对反向索引与所有站内链接。
