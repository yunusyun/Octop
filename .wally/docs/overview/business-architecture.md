---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [src/octop/infra/gateway/process/processor.py, src/octop/infra/errors.py, src/octop/api/deps.py, README.md]
symbols: [GlobalProcessor, AgentManager, CronManager, ProactiveCareService, BridgeManager, UserManager, ErrorCode, require_database]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

Octop 面向家庭与小团队的多用户自托管 AI 助手：一个管理员账号下，每位用户拥有可切换的专家团队，通过 Web Dashboard、IM 平台、CLI、HTTP/SSE/WebSocket、ACP 或定时任务触发对话，全部经同一 `HarnessProcessor` 处理，数据留在本地 `~/.octop/`。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源"]
        U["用户 / Dashboard"]
        A["AI Agent / ACP / MCP"]
        T["Cron / 主动关怀"]
        W["IM 平台 Webhook"]
    end
    subgraph domains ["业务能力域"]
        D1["会话与推理"]
        D2["专家与团队"]
        D3["知识与技能"]
        D4["集成与运营"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["GlobalProcessor"]
        C2["SharedServices"]
        C3["octop-harness / gateway"]
    end
    U --> D1
    A --> D1
    T --> D1
    W --> D1
    D1 --> C1
    D2 --> C1
    D3 --> C2
    D4 --> C2
    C1 --> C3
```

图中 11 节点、12 边均来自真实装配：三条入口在 `GlobalProcessor.__call__` 汇聚（`src/octop/infra/gateway/process/processor.py:906`），领域服务经 `SharedServices` 注入（`src/octop/infra/db/services.py:137`）。

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 会话与推理 | 多轮对话、斜杠命令、HITL 审批、流投影、用量与历史 | `threads` / `thread_messages` / `usage_log` | `infra/gateway/process/`、`api/routers/chat/` | `THREAD_TURN_ACTIVE`(409)、`TOKEN_QUOTA_EXCEEDED`(403) | [`../business/index.md`](../business/index.md) |
| `DOM-02` | 专家与团队 | 专家创建/启停、MBTI 人格、AgentTeams 协调、专家市场 | `agents` / `published_experts` / `teams` | `infra/agents/`、`api/routers/agents.py` | `AGENT_QUOTA_EXCEEDED`(403)、`AGENT_BUSY`(409) | [`../business/agent-lifecycle.md`](../business/agent-lifecycle.md) |
| `DOM-03` | 知识与技能 | RAG 文档库、技能包、SkillHub 市场、插件 | `knowledge_bases` / `skill_packages` | `infra/knowledge/`、`infra/skills/` | `KNOWLEDGE_DOC_LIMIT`(409)、`SKILL_PACKAGE_LOCKED`(403) | [`../integrations/downstream/skillhub-market.md`](../integrations/downstream/skillhub-market.md) |
| `DOM-04` | 集成与运营 | 连接器 OAuth/MCP、IM 通道、云工作台、Bridge 协作、备份/更新 | `connectors` / `channels` / `bridge_connections` | `infra/connectors/`、`infra/cloud/`、`infra/bridge/` | `CONNECTOR_*`、`BRIDGE_*` 域 | [`../integrations/index.md`](../integrations/index.md) |
| `DOM-05` | 身份与安全 | JWT、MFA、LDAP/SSO、邀请、角色、审计 | `users` / `sessions` / `invites` / `audit_log` | `infra/users/`、`infra/auth/`、`api/routers/auth*` | `LOGIN_LOCKED`(429)、`MFA_*` | [`../contracts/api-reference.md`](../contracts/api-reference.md) |
| `DOM-06` | 安装与配置 | 首启向导、控制面板库、TLS、系统服务 | `config.json` / `_schema_version` / `secrets` | `infra/setup/`、`config.py` | `SETUP_REQUIRED`(503)、`CONFIG_FILE_CORRUPT`(400) | [`../business/setup-wizard.md`](../business/setup-wizard.md) |

## 3. 全量业务流程主索引（`WF-*`）

> 按演进活跃度标注：🔥 持续迭代 / 🏛️ 稳定基石 / ⚠️ 高危热点 / 🧊 存量低频；长期冰封且零入度的存量接口折叠标明。

| 流程 ID | 流程名称 | 活跃度 | 触发入口 | 串联组件与下游 | 关键状态迁移 | 专页 |
|---|---|---|---|---|---|---|
| `WF-01` | 聊天轮次 | 🔥 持续迭代 | `POST/WS /api/agents/{id}/chat` | `chat → GlobalProcessor → octop-harness → SharedServices` | `inbound → threaded → streaming → committed` | [`../business/chat-turn.md`](../business/chat-turn.md) |
| `WF-02` | 专家生命周期 | 🏛️ 稳定基石 | `POST /api/agents` | `AgentManager → BackendWorkspace → agents` | `created → running → stopped` | [`../business/agent-lifecycle.md`](../business/agent-lifecycle.md) |
| `WF-03` | Cron 调度 | 🏛️ 稳定基石 | `POST /api/agents/{id}/cron` | `CronManager → CronDeliveryService → Gateway` | `scheduled → claimed → done` | [`../business/cron-scheduling.md`](../business/cron-scheduling.md) |
| `WF-04` | 首启向导 | ⚠️ 高危热点 | `POST /api/setup/database` | `setup → bind_control_plane → _boot_runtime` | `unbound → bound → sealed` | [`../business/setup-wizard.md`](../business/setup-wizard.md) |
| `WF-05` | 连接器 OAuth | 🔥 持续迭代 | `POST /api/connectors/oauth/start` | PKCE → 下游 token → `ConnectorRepo` → MCP | `catalog → authorized → bound` | [`../business/connector-oauth.md`](../business/connector-oauth.md) |
| `WF-06` | 知识库 RAG | 🔥 持续迭代 | `POST /api/knowledge` | `knowledge_bases → 嵌入 Provider → 索引` | `created → indexed` | [`../business/index.md`](../business/index.md) |
| `WF-07` | Bridge 云协作 | 🏛️ 稳定基石 | `POST /api/bridge/*` | `BridgeManager → WS → 对端 Octop` | `disconnected → connected` | [`../integrations/downstream/bridge-peer.md`](../integrations/downstream/bridge-peer.md) |
| `WF-08` | 登录与 MFA | ⚠️ 高危热点 | `POST /api/auth/login` | `auth* → UserManager/MfaService → JWT` | `anonymous → authenticated` | [`../contracts/api-reference.md`](../contracts/api-reference.md) |
| `WF-09` | 技能市场安装 | 🧊 存量低频 | `GET /api/skills/hub/search` | `skillhub_market → HTTP → ZIP → workspace` | `searched → installed` | [`../integrations/downstream/skillhub-market.md`](../integrations/downstream/skillhub-market.md) |
| `WF-10` | 主动关怀 | 🏛️ 稳定基石 | `ProactiveCareScheduler.start_all` | `ProactiveCareService → Gateway → 会话/IM` | `idle → pushed` | [`../business/index.md`](../business/index.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **权限与资源归属不变量**：所有 `/api/agents/{agent_id}/…` 先 `load agent row → _assert_agent_owner(row, user)` 或 admin 豁免 —— 校验锚点 `src/octop/api/deps.py:221-283`、`AGENTS.md` §7。
2. **读写一致性 / 发布门禁不变量**：控制面板库未绑定时 `require_database` 抛 `SETUP_REQUIRED` 503（`src/octop/api/deps.py:102-109`），向导完成前禁止业务写。
3. **幂等与防重入不变量**：`THREAD_TURN_ACTIVE` / `AGENT_BUSY` / `CRON_ALREADY_RUNNING` 均为 409（`src/octop/infra/errors.py:44`、`:47`、`:95`），同一资源并发触发直接拒绝。
4. **敏感凭据安全不变量**：全部凭据经 `SecretRepo` / `SealedProviderRepo` 加密，异常信息不回显明文（`src/octop/config.py:294-300`、`src/octop/infra/db/services.py:95-120`）。
5. **本地优先不变量**：配置、会话、工作区与凭据均落在 `~/.octop/`（`README.md:473-487`），外部下游只经配置项连接，禁止硬编码内部平台地址。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增业务域：本页第 2 节登记 `DOM-*` → [`../business/index.md`](../business/index.md) 补 `WF-*` → [`../contracts/api-reference.md`](../contracts/api-reference.md) 分组页 → [`../business/domain-models/index.md`](../business/domain-models/index.md) 字段字典。
2. 改业务规则阈值：同步 [`../contracts/configuration.md`](../contracts/configuration.md) 与 [`../contracts/error-codes.md`](../contracts/error-codes.md) 第 2 节。
3. 改活跃度标注：结合近 500 条 `git log -n 500 --no-merges -U0` 的方法级热度复核，避免把长期零改动接口误标为 🔥。
4. 全局回归：`make all`（[`../operations/dev-and-test.md`](../operations/dev-and-test.md)），改流程闭环另跑对应 `tests/unit/<domain>/`。
