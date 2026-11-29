---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [README.md, AGENTS.md, docs/architecture.md, src/octop/api/app.py, src/octop/infra/server.py, src/octop/infra/agents/manager.py, src/octop/infra/gateway/gateway.py, src/octop/infra/cron/manager.py, src/octop/infra/db/services.py]
symbols: [build_app, OctopServer.start, AgentManager, Gateway.boot, CronManager, SharedServices]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md, overview/callchain-panorama.md]
---

# 业务架构全景

Octop 面向家庭与小团队提供自托管的多用户、多专家 AI 助手（`README.md:42`）：一个管理员账号下每位成员可拥有多个专家，每个专家有独立工作区、模型、IM 通道与定时任务；Web 仪表盘、CLI、IM 与定时触发共用同一进程与同一控制面数据库。本仓是单仓工作区，不存在跨仓业务协作，跨实例协作仅通过云桥接（[云协作对端契约](../integrations/downstream/cloud-bridge.md)）完成。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源 (Actors & Triggers)"]
        User["仪表盘用户 (dashboard/src/api/request.ts:432)"]
        Agent["CLI 运维者 (src/octop/cli/main.py:83)"]
        IM["IM 通道用户 (src/octop/infra/gateway/gateway.py:271)"]
        Timer["APScheduler 定时触发 (src/octop/infra/cron/manager.py:75)"]
    end
    subgraph domains ["业务能力域"]
        D1["对话与专家协作"]
        D2["初始化与身份"]
        D3["知识与工具扩展"]
        D4["自动化与运维"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["AgentManager (src/octop/infra/agents/manager.py:574)"]
        C2["SharedServices (src/octop/infra/db/services.py:136)"]
        C3["下游业务封装 (integrations/index.md)"]
    end
    User --> D1
    Agent --> D2
    IM --> D1
    Timer --> D4
    D1 --> C1
    D2 --> C2
    D3 --> C3
    D4 --> C1
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 对话与专家协作（`src/octop/infra/server.py:400` 装配） | 多入口归一对话、专家切换、AgentTeams 多步编排、MBTI 人格 | `sessions`、`threads`、`agents` | `src/octop/infra/gateway/`、`infra/agents/` | 行级归属 + 线程回合互斥 `THREAD_TURN_ACTIVE` | [业务总表](../business/index.md) |
| `DOM-02` | 初始化与身份 | 首装向导、JWT 多用户、角色/用户组、MFA/LDAP/OIDC | `users`、`config.json`、`secrets` | `src/octop/infra/setup/`、`infra/users/`、`api/middleware/` | `require_setup_password` 与登录锁定阈值 | [用户与配置模型](../business/domain-models/user-config.md) |
| `DOM-03` | 知识与工具扩展 | 连接器 OAuth/MCP、知识库 RAG、技能包与专家市场、记忆代理 | `connectors`、`knowledge_bases`、`skill_packages` | `src/octop/infra/connectors/`、`knowledge/`、`skills/` | 能力门禁 `KNOWLEDGE_FEATURE_DISABLED` 与 SSRF 白名单 | [上下游集成总览](../integrations/index.md) |
| `DOM-04` | 自动化与运维 | cron 投递、主动关怀、备份、TLS、可观测性、云桥接 | `cron_jobs`、`care_push_records`、`audit_log` | `src/octop/infra/cron/`、`backup/`、`setup/tls/`、`bridge/` | 会话归属断言 + `misfire_grace_time` | [定时投递流程](../business/wf-cron-delivery.md) |

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（路由 / 定时器 / 命令） | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 对话轮次三入口归一 | `WS /api/agents/{aid}/chat/ws`（`src/octop/api/routers/chat/ws.py:54`） | `WS → GlobalProcessor → AgentManager → octop-harness → 线程投影` | `connected → turn_active → projected → turn_done` | [wf-chat-turn.md](../business/wf-chat-turn.md) |
| `WF-02` | 首装向导与控制面绑定 | `POST /api/setup/begin`（`src/octop/api/routers/setup.py:404`） | `setup router → bind_control_plane → open_database → migrations → SharedServices` | `deferred → locked → db_bound → finished` | [wf-setup-wizard.md](../business/wf-setup-wizard.md) |
| `WF-03` | Agent 生命周期 | `POST /api/agents`（`src/octop/api/routers/agents.py:346`） | `agents router → AgentManager → HarnessAgentManager → BackendWorkspace` | `created → starting → running → stopping` | [wf-agent-lifecycle.md](../business/wf-agent-lifecycle.md) |
| `WF-04` | 定时作业投递 | APScheduler（`src/octop/infra/cron/manager.py:107`） | `CronManager → CronDeliveryCommand → run_in_session → Gateway 推送` | `scheduled → locked → delivered / failed` | [wf-cron-delivery.md](../business/wf-cron-delivery.md) |
| `WF-05` | 连接器 OAuth 绑定 | `GET /api/connectors/oauth/callback`（`src/octop/api/routers/connectors.py:1746`） | `connectors router → OAuth registry → token exchange → 凭据加密落库` | `unbound → pending → bound` | [wf-connector-oauth.md](../business/wf-connector-oauth.md) |
| `WF-06` | 知识库检索重排 | `GET /capability`（`src/octop/api/routers/knowledge_bases.py:522`） | `knowledge_bases router → rerank provider → _parse_scores` | `disabled → enabled → ready → reranked` | [wf-knowledge-rag.md](../business/wf-knowledge-rag.md) |

六条流程的交叉索引（接口组 / 错误码 / 配置键）见 [业务能力与核心流程总清单](../business/index.md) §2。

## 4. 全局业务不变量（不可破坏的业务红线）

1. **权限与资源归属不变量**：`agents.user_id` 必须与调用者匹配，仅 `admin` 豁免 —— 校验锚点 `src/octop/api/deps.py:275`、`AGENTS.md:226`。
2. **读写一致性 / 发布门禁不变量**：控制面未绑定时全站锁定，仅 `/api/setup/` 与 `/api/health/` 放行 —— 校验锚点 `src/octop/api/middleware/setup_lockdown.py:17`、`:42-45`。
3. **幂等与防重入不变量**：同一 `thread_id` 的并发回合被 `THREAD_TURN_ACTIVE` 拒绝，同 `session_key` 的定时投递由 `run_in_session` 串行化 —— 校验锚点 `src/octop/infra/errors.py:44`、`src/octop/infra/cron/delivery.py:121`。
4. **敏感凭据安全不变量**：`providers.api_key`、`secrets.v`、连接器 `credential_blob` 均不明文落库回显，环境变量原始值不进日志 —— 校验锚点 `src/octop/config.py:298-311`、`:165-166`。
5. **单进程状态重建不变量**：`docs/architecture.md:32-34`；重启后调度器由 `cron_jobs` 行重建（`src/octop/infra/cron/manager.py:117`），不存在独立的持久化任务队列。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增业务域：在本页 §2 分配 `DOM-*` → 在 [业务能力与核心流程总清单](../business/index.md) 补 `WF-*` 与专页 → 更新 [系统技术架构](system-architecture.md) 分层表与 [源码反向索引](../INDEX.md)。
- 调整触发角色：同步 `src/octop/api/app.py:246` 路由挂载、`src/octop/cli/registry.py:6` 命令表与 `src/octop/api/deps.py:41` 免登白名单。
- 修改全局不变量：逐条复核 §4 的校验锚点，并跑 [构建与单测映射](../operations/dev-and-test.md) 的对应回归套件；涉及凭据时另核 [认知边界声明](../operations/boundary.md)。
- `WF-*` 编号或专页路径变更后，必须回到本页 §3、[业务总表](../business/index.md) 与各流程页 YAML `upstream` 字段核对，避免站内死链。
