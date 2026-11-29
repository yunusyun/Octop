---
kind: component
scope: agent-runtime
status: draft
origin: generated
source_paths: [src/octop/infra/agents/manager.py, src/octop/infra/gateway/process/processor.py, src/octop/infra/server.py, src/octop/infra/backend/resolver.py]
symbols: [AgentManager, GlobalProcessor, _start_agent, build_harness_request, resolve_agent_backend_spec, HarnessAgentManager]
upstream: [architecture/api-service.md, architecture/gateway-and-cron.md]
downstream: [architecture/data-and-adapter.md, business/wf-chat-turn.md, integrations/downstream/model-providers-rerank.md]
---

# Agent 运行时引擎（核心领域引擎 / 会话管线组件）

本仓不实现 Agent loop、工具、技能与对话检查点，这些能力由外部库 `octop-harness` 提供；本页描述的是本仓自有的**编排引擎**：全局 `AgentManager` 注册表、`GlobalProcessor` 会话投影与工作区后端解析。引擎的输入是 `InboundMessage` 与 `HarnessRequest`，输出是流式 turn chunk 与落库线程消息。

## 1. 引擎核心不变量（Hard Invariants）

1. **单进程全局注册表不变量**：`AgentManager` 每进程仅一份，按 `agents` 行的 `user_id` 做归属校验，不再按用户拆分注册表。`src/octop/infra/server.py:537` (`AgentManager`) 构造，`src/octop/infra/server.py:681` (`AppRuntime`) 持有。
2. **工作区内容 IO 必经 `BackendWorkspace` 不变量**：禁止 `Path.write_text` / `read_text` 直读 `~/.octop/agents/`，也禁止在 Octop 内按 backend 类型分支；路径规则归外部库管。`src/octop/infra/backend/resolver.py:92` (`resolve_agent_backend_spec`) 负责解析后端规格。
3. **流式执行不变量**：所有 turn 经 `AgentManager.stream` 转发到 harness，禁止在路由层复制一份对话管线。`src/octop/infra/agents/manager.py:2245` (`stream`) → `:2268` (`self._harness_manager.stream`)。
4. **启动前必须 boot 不变量**：`_start_agent` 断言 `boot()` 已执行，否则拒绝启动。`src/octop/infra/agents/manager.py:4130` (`_start_agent`)，断言位于 `:4133`。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class OctopServer {
        +start()
        +AppRuntime app_runtime
    }
    class AgentManager {
        +boot()
        +start(agent_id)
        +stop(agent_id)
        +stream(agent_id, req)
        +reload()
    }
    class GlobalProcessor {
        +__call__(msg)
        +iter_turn_chunks()
    }
    class HarnessAgentManager {
        +stream(agent_id, req)
    }
    OctopServer --> AgentManager
    OctopServer --> GlobalProcessor
    AgentManager --> HarnessAgentManager
```

| 核心符号（类 / 函数） | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `AgentManager` | `src/octop/infra/agents/manager.py:574` (类)、`:597` (`__init__`) | `_harness_manager` (`:625`)、`_lock` (`:627`)、`_agent_lifecycle_locks` (`:630`)、`_thread_execution_locks` (`:635`)、`_active_invocations` (`:636`)、`_reload_dirty` (`:647`) | 进程级单例；按需懒加载 harness runtime |
| `GlobalProcessor` | `src/octop/infra/gateway/process/processor.py:173` (类)、`:906` (`__call__`) | 会话键、投影状态 | IM/WebSocket/CLI 三条入口汇聚到同一 turn 管线 |
| `AppRuntime` | `src/octop/infra/server.py:284` | `agent_registry`、`gateway`、`cron_manager`、`user_manager` | 四个活体单例，路由层经 `server.app_runtime` 取用 |
| `resolve_agent_backend_spec` | `src/octop/infra/backend/resolver.py:92` | 命名后端引用集合 | 把 agent 配置解析为 harness `BackendProtocol` 规格 |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
InboundMessage -> src/octop/infra/gateway/process/processor.py:906 GlobalProcessor.__call__(msg)
  ├─ [Stage 1: 会话键] :922 session_key_from_message(msg) -> "{aid}:{channel}:{subject}:{chat_type}"
  ├─ [Stage 2: 归属与准入] :922 之后校验 user_id / agent 行所有权 -> 不满足抛 OctopError
  ├─ [Stage 3: 组装 harness 请求] :1087 build_harness_request(...) -> HarnessRequest
  ├─ [Stage 4: 核心执行] src/octop/infra/agents/manager.py:2245 stream(agent_id, req)
  │    └─ :2268 self._harness_manager.stream(agent_id, req) -> 外部 octop-harness
  └─ [Stage 5: 投影与回推] :1136 project_stream(...) -> ThreadMessage 投影 + WS/IM 推送
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| `_AGENT_BOOT_START_TIMEOUT` | 启动超时常量 | `src/octop/infra/agents/manager.py:180` | 限制 boot 期单 agent 启动等待，调小会导致慢模型启动失败 |
| `_PROVIDER_RELOAD_CONCURRENCY` | 并发重载上限 | `src/octop/infra/agents/manager.py:178` | 供应商配置变更时并发重建 runtime 的并行度 |
| `_AGENT_STATES_NEEDING_MODEL_RELOAD` | 状态集合 | `src/octop/infra/agents/manager.py:182` | 决定哪些 agent 状态必须触发模型热重载 |

生命周期方法锚点：`boot` `src/octop/infra/agents/manager.py:753`、`start` `:1450`、`stop` `:1485`、`reload` `:2407`、`shutdown` `:813`、`create` `:938`。延迟导入（函数体内 import，规避启动顺序与循环引用）示例：`src/octop/infra/agents/manager.py:608`、`src/octop/infra/backend/resolver.py:23`。

## 4. 上游调用方与下游落点

- **上游**：[API 接入组件](api-service.md) 的 `/api/agents/{agent_id}/chat/ws`、`src/octop/api/routers/chat/ws.py:54`；[定时投递 Worker](gateway-and-cron.md) 的 `CronDeliveryCommand`；IM 网关 `src/octop/infra/gateway/gateway.py:516` (`push_text_from_session`)。
- **下游**：控制面仓储经 `src/octop/infra/db/services.py:136` (`SharedServices`) 注入；工作区文件经 [数据与底座](data-and-adapter.md) 的后端适配器；模型调用经 [模型供应商与重排契约](../integrations/downstream/model-providers-rerank.md)。
- **外部黑盒边界**：Agent loop、工具执行、技能装载、检查点的真实实现位于 `octop-harness` 仓库，本仓不含其服务端实现，详见 [认知边界声明](../operations/boundary.md)。

## 5. 共变耦合与扩展清单（Agent Co-Change Playbook）

- 新增执行策略或校验规则：改 `src/octop/infra/agents/manager.py:182` 状态集合 → 同步 `:2407` 的 `reload` 分支 → 复核 `src/octop/infra/server.py:537` 构造参数 → 运行 `uv run pytest tests/unit/agents -q`。
- 修改会话键或投影格式：改 `src/octop/infra/gateway/process/processor.py:922` → 同步 `:1136` `project_stream` 与 `src/octop/infra/gateway/threads.py:44` → 更新 [对话轮次流程](../business/wf-chat-turn.md) 与 [领域模型](../business/domain-models/agent-thread.md)。
- 调整工作区后端解析：改 `src/octop/infra/backend/resolver.py:92` → 同步 `src/octop/infra/backend/adapter.py:46` (`row_to_backend_spec`) 与 `docker_spec.py` 沙箱键 → 跑相关集成测试。
- 上述任一改动都必须回到 `src/octop/infra/server.py:400` 的启动装配顺序复核，避免单例尚未 boot 即被调用。
