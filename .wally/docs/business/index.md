---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [src/octop/infra/gateway/process/processor.py, src/octop/api/routers/setup.py, src/octop/api/routers/connectors.py, src/octop/api/routers/knowledge_bases.py]
symbols: [GlobalProcessor, AgentManager, CronManager, ProactiveCareService, BridgeManager, UserManager]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

全量归档本仓对外业务用例与后台自动化闭环（`WF-*`），建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」的结构化索引；术语对照见 [`../overview/glossary.md`](../overview/glossary.md)，错误码交叉见 [`../contracts/error-codes.md`](../contracts/error-codes.md)。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口 | 串联模块与外部下游链 | 变更的核心实体 / 状态 | 专页 |
|---|---|---|---|---|---|---|
| `WF-01` | 会话 | Dashboard / IM / CLI 聊天轮次 | `POST /api/agents/{agent_id}/chat/...`（`src/octop/api/routers/chat/routes.py`）、WS、IM Webhook | `api/routers/chat` → `GlobalProcessor` → `octop-harness` → `SharedServices` → SSE/WS | `threads` / `thread_messages` / `usage_log` | [`chat-turn.md`](chat-turn.md) |
| `WF-02` | 专家 | 专家创建 / 启动 / 停止 / 重载 | `POST /api/agents`（`src/octop/api/routers/agents.py:346`）、`/start`（`:604`）、`/stop`（`:619`）、`/reload`（`:634`） | `api/routers/agents` → `AgentManager` → `BackendWorkspace` → `agents` 表 | 专家行 `running/idle`、工作区 `.octop/` | [`agent-lifecycle.md`](agent-lifecycle.md) |
| `WF-03` | 定时 | Cron 创建 / 触发 / 投递 / 一次性收尾 | `POST /api/agents/{agent_id}/cron`（`src/octop/api/routers/cron.py:129`）、APScheduler fire | `CronManager` → `CronDeliveryService` → `Gateway` → `GlobalProcessor` | `cron_jobs`、`care_push_records` | [`cron-scheduling.md`](cron-scheduling.md) |
| `WF-04` | 安装 | 首启向导与控制面板库绑定 | `POST /api/setup/database`（`src/octop/api/routers/setup.py:359`）、`/finish`（`:528`） | `setup` 路由 → `OctopServer.bind_control_plane` → `UserManager` → `config.json` | `users` / `secrets` / `config.json` | [`setup-wizard.md`](setup-wizard.md) |
| `WF-05` | 连接器 | OAuth 授权 / MCP 工具绑定 | `POST /api/connectors/oauth/start`（`src/octop/api/routers/connectors.py:1706`）、`/callback`（`:1743`） | `connectors` 路由 → PKCE → 下游 token 端点 → `ConnectorRepo` | `connector_instances` / `secrets` | [`connector-oauth.md`](connector-oauth.md) |
| `WF-06` | 知识库 | 知识库创建 / 文档索引 / RAG 检索 | `POST /api/knowledge`（`src/octop/api/routers/knowledge_bases.py:815`） | `knowledge_bases` 路由 → `infra/knowledge` → 嵌入 Provider → 向量索引 | `knowledge_bases` / `knowledge_documents` | [`../architecture/async-job-worker.md`](../architecture/async-job-worker.md) |
| `WF-07` | 云协作 | Bridge 对端连接与跨实例会话 | `POST /api/bridge/*`（`src/octop/api/routers/bridge.py`） | `BridgeManager` → WS `transport.py` → 对端 Octop | `bridge_connections` | [`../integrations/downstream/bridge-peer.md`](../integrations/downstream/bridge-peer.md) |
| `WF-08` | 用户 | 登录 / MFA / 邀请 / 角色 | `POST /api/auth/login`（`src/octop/api/deps.py:58` 免 JWT 精确路径） | `auth*` 路由 → `UserManager` / `MfaService` → JWT 签发 | `users` / `sessions` / `invites` | [`../contracts/api-reference.md`](../contracts/api-reference.md) |
| `WF-09` | 技能 | 技能市场检索 / 安装 / 启用 | `GET /api/skills/hub/*`（`src/octop/api/routers/skills.py`） | `skills` 路由 → `skillhub_market.py` → `BackendWorkspace` | `skill_packages` / 工作区 `skills/` | [`../integrations/downstream/skillhub-market.md`](../integrations/downstream/skillhub-market.md) |
| `WF-10` | 主动关怀 | 定时关怀挑选与推送 | `ProactiveCareScheduler.start_all`（`src/octop/infra/server.py:640`） | `ProactiveCareService` → `Gateway` → 会话 / IM | `care_push_records` / `proactive_care_config` | [`../architecture/async-job-worker.md`](../architecture/async-job-worker.md) |

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误码前缀 | 核心控制配置键 |
|---|---|---|---|---|
| 会话 | `/api/agents/{id}/chat`、`/api/slash` | [`../integrations/downstream/octop-harness.md`](../integrations/downstream/octop-harness.md)、[`../integrations/downstream/llm-providers.md`](../integrations/downstream/llm-providers.md) | `THREAD_*` / `AGENT_BUSY` / `ATTACHMENT_*` / `SLASH_*` | `config_json.model`、`reasoning` |
| 专家 | `/api/agents`、`/api/experts`、`/api/teams` | `octop-harness` | `AGENT_*` / `EXPERT_*` / `TEAM_*` | `default_timezone`、`max_upload_mb` |
| 定时 | `/api/agents/{id}/cron`、`/api/cron/settings` | `octop-gateway` | `CRON_*` | `backup.schedule`、`default_timezone` |
| 安装 | `/api/setup/*` | PostgreSQL / 本地磁盘 | `SETUP_*` / `DATABASE_NOT_EMPTY` / `CONFIG_FILE_CORRUPT` | `OCTOP_DATABASE_*`、`require_setup_password` |
| 连接器 | `/api/connectors/*`、`/api/connector-instances/*`、`/api/internal/mcp/*` | [`../integrations/downstream/connectors-mcp-oauth.md`](../integrations/downstream/connectors-mcp-oauth.md) | `CONNECTOR_*` / `CHANNEL_*` | `OCTOP_PORTAL_ORIGIN`、HTTPS 强制策略 |
| 知识库 | `/api/knowledge*`、`/api/knowledge-bases*` | 嵌入 / 重排 Provider | `KNOWLEDGE_*` | `KNOWLEDGE_FEATURE_DISABLED` 对应 settings 键 |
| 云协作 | `/api/bridge/*`、`/api/internal/mcp/*` | [`../integrations/downstream/bridge-peer.md`](../integrations/downstream/bridge-peer.md) | `BRIDGE_*` | `OCTOP_PUBLIC_BASE_URL` |
| 技能市场 | `/api/skills/*`、`/api/skill-packages/*` | [`../integrations/downstream/skillhub-market.md`](../integrations/downstream/skillhub-market.md) | `SKILL_*` / `SKILLHUB_SSL_FAILED` | `SKILL_MARKET_ORIGIN`、`OCTOP_SKILLS_HUB_*` |

## 3. 全局业务不变量（跨流程红线）

1. **租户归属不变量**：所有 `/api/agents/{agent_id}/…` 路由先 `load agent row → _assert_agent_owner(row, user)`（或 admin 豁免），见 [`../architecture/api-service.md`](../architecture/api-service.md)。
2. **单入口汇聚不变量**：Web / IM / Cron 三条入口统一经 `GlobalProcessor`（`src/octop/infra/gateway/process/processor.py:906`），禁止旁路直连 harness。
3. **读前发布不变量**：控制面板库未绑定时 `require_database` 抛 `SETUP_REQUIRED` 503（`src/octop/api/deps.py:102-109`），向导完成前不放行业务写。
4. **凭据安全不变量**：全部凭据经 `SecretRepo` / `SealedProviderRepo` 加密，异常信息不回显明文（`src/octop/config.py:294-300`、`src/octop/infra/db/services.py:95-120`）。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增业务流程：先在本表登记 `WF-*` 与触发入口 → 补对应 `business/<workflow>.md` 专页 → 更新 [`../contracts/api-reference.md`](../contracts/api-reference.md) 分组页与 [`../overview/business-architecture.md`](../overview/business-architecture.md) 主索引。
2. 改业务规则阈值：同步 [`../contracts/configuration.md`](../contracts/configuration.md) 与 [`../contracts/error-codes.md`](../contracts/error-codes.md)，再跑对应 `tests/unit/<domain>/`。
3. 流程涉及的数据模型变更必须回到 [`domain-models/index.md`](domain-models/index.md) 的字段字典与 Writer/Reader 归属表。
