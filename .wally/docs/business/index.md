---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [src/octop/api/app.py, src/octop/infra/server.py, src/octop/api/routers/setup.py, src/octop/api/routers/chat/ws.py, src/octop/infra/agents/manager.py, src/octop/infra/cron/delivery.py, src/octop/api/routers/connectors.py, src/octop/infra/knowledge/rerank.py]
symbols: [build_app, OctopServer.start, dashboard_chat_ws, AgentManager.create, CronManager, exchange_oauth_code]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/wf-chat-turn.md, business/wf-setup-wizard.md, business/wf-agent-lifecycle.md, business/wf-cron-delivery.md, business/wf-connector-oauth.md, business/wf-knowledge-rag.md, business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

全量归档本仓对外业务用例与后台自动化闭环（`WF-*`），建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」的结构化索引。单进程无外部队列，全部流程共享同一个控制面 DB 与 `AgentManager` 注册表；定时投递主函数见 `src/octop/infra/cron/delivery.py:121`，重排客户端见 `src/octop/infra/knowledge/rerank.py:113`，架构约束见 [系统技术架构](../overview/system-architecture.md)。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（路由 / 定时器 / 命令 + `路径:行号`） | 串联模块与外部下游链 | 变更的核心实体 / 状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | 对话 | 对话轮次（WebSocket / IM / CLI 三入口归一） | `WS /api/agents/{agent_id}/chat/ws`（`src/octop/api/routers/chat/ws.py:54`） | `WS → GlobalProcessor → AgentManager → octop-harness → 线程投影` | `sessions`、`threads`、`thread_messages` | [wf-chat-turn.md](wf-chat-turn.md) |
| `WF-02` | 初始化 | 首装向导与控制面绑定 | `POST /api/setup/begin`（`src/octop/api/routers/setup.py:404`） | `setup router → bind_control_plane → open_database → migrations → SharedServices` | `users`、`config.json`、`_schema_version` | [wf-setup-wizard.md](wf-setup-wizard.md) |
| `WF-03` | Agent | Agent 创建、启动、停止与热重载 | `POST /api/agents`（`src/octop/api/routers/agents.py:346`） | `agents router → AgentManager → HarnessAgentManager → BackendWorkspace` | `agents.last_state`、`last_error` | [wf-agent-lifecycle.md](wf-agent-lifecycle.md) |
| `WF-04` | 定时 | 定时作业投递与会话绑定 | APScheduler 触发（`src/octop/infra/cron/manager.py:107`） | `CronManager → CronDeliveryCommand → run_in_session → Gateway 推送` | `cron_jobs.last_status`、`sessions.thread_id` | [wf-cron-delivery.md](wf-cron-delivery.md) |
| `WF-05` | 连接器 | OAuth 绑定与 MCP 工具装配 | `GET /api/connectors/oauth/callback`（`src/octop/api/routers/connectors.py:1746`） | `connectors router → OAuth registry → token exchange → 凭据加密落库` | `connectors.credential_blob`、`connector_oauth_states` | [wf-connector-oauth.md](wf-connector-oauth.md) |
| `WF-06` | 知识库 | 知识库检索重排与能力门禁 | `GET /capability`（`src/octop/api/routers/knowledge_bases.py:522`） | `knowledge_bases router → rerank provider → _parse_scores` | `knowledge_bases`、`knowledge_documents` | [wf-knowledge-rag.md](wf-knowledge-rag.md) |

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误码 / 降级标识前缀 | 核心控制配置键 |
|---|---|---|---|---|
| 对话 | `/api/agents/{aid}/chat/*`、`/api/slash/*` | [模型供应商与重排](../integrations/downstream/model-providers-rerank.md) | `THREAD_TURN_ACTIVE`、`AGENT_BUSY`、`AGENT_NOT_RUNNING` | `OCTOP_ACCESS_TOKEN_TTL`、`OCTOP_CHECKPOINT_RETENTION` |
| 初始化 | `/api/setup/*` | 无（本地 DB 绑定） | `SETUP_REQUIRED`、`SETUP_PASSWORD_WRONG`、`DATABASE_NOT_EMPTY` | `OCTOP_REQUIRE_SETUP_PASSWORD`、`OCTOP_DATABASE_*` |
| Agent | `/api/agents/*` | [工作区后端](../architecture/data-and-adapter.md) | `AGENT_NOT_FOUND`、`AGENT_ID_INVALID`、`AGENT_FAILED` | `OCTOP_CUBE_WORKSPACE_BACKUP`、`OCTOP_AGENTOBS_ENABLED` |
| 定时 | `/api/cron/*` | [Gateway 推送](../architecture/gateway-and-cron.md) | `CRON_TRIGGER_INVALID`、`CRON_ALREADY_RUNNING` | `OCTOP_DEFAULT_TIMEZONE`、`OCTOP_CRON_TIMEZONE` |
| 连接器 | `/api/connectors/*`、`/api/internal/mcp/*` | [OAuth 与 MCP](../integrations/downstream/oauth-mcp.md) | `CONNECTOR_*`、`SKILLHUB_SSL_FAILED` | `OCTOP_SSRF_ALLOWLIST`、`OCTOP_SSRF_ALLOW_HTTP` |
| 知识库 | `/api/knowledge/*` | [重排供应商](../integrations/downstream/model-providers-rerank.md) | `KNOWLEDGE_*` 系列 | `KNOWLEDGE_FEATURE_DISABLED` 相关能力开关 |

全量入向端点见 [入向接口契约全集](../contracts/api-reference.md)，错误码全表见 [错误码字典](../contracts/error-codes.md)，环境变量见 [配置手册](../contracts/configuration.md)。

## 3. 触发角色与全局业务不变量

| 触发角色 | 入口形态 | 鉴权前置 | 关联流程 |
|---|---|---|---|
| 仪表盘用户 | HTTP `/api` + WebSocket | JWT + 行级归属 | `WF-01`、`WF-03`、`WF-05`、`WF-06` |
| CLI 运维者 | 本地文件系统信任，无 `user login` | 无 JWT，靠 `OCTOP_USER` / `OCTOP_AGENT` 固定作用对象 | `WF-02`、`WF-03`、`WF-04` |
| IM 通道用户 | `octop-gateway` 归一化入站 | 通道会话键 + 用户绑定 | `WF-01` |
| APScheduler | 进程内定时器 | 作业行 `user_id` 归属 | `WF-04` |

不变量一：**归属校验在行级**，`agents.user_id` 与调用者必须匹配，仅管理员可豁免（`src/octop/api/deps.py:275`）。不变量二：**控制面数据库未绑定时全站锁定**，仅 `/api/setup/` 与 `/api/health/` 放行（`src/octop/api/middleware/setup_lockdown.py:17`）。不变量三：**所有流式回合只经一条管线**，`src/octop/infra/agents/manager.py:2245` 是唯一 `stream` 入口。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增业务流程：在本页 §1 分配 `WF-*` ID 并建专页 → 更新 [业务架构全景](../overview/business-architecture.md) 的 `WF-*` 总表 → 在 [入向接口契约全集](../contracts/api-reference.md) 登记触发端点 → 补 [领域模型总览](domain-models/index.md) 的实体/状态。
- 修改流程规则：按专页的「共变耦合与修改清单」逐项联动，尤其要复核 `src/octop/api/app.py:246` 的路由挂载与 `src/octop/infra/server.py:400` 的启动装配顺序。
- 新增错误码或配置键：同步 [错误码字典](../contracts/error-codes.md)、[配置手册](../contracts/configuration.md) 与 i18n 双语键树，禁止只改业务分支。
- 调整 `WF-*` 编号或专页路径时，必须回到本页与各页 YAML `upstream` 字段核对，避免 [源码反向索引](../INDEX.md) 出现死链。
