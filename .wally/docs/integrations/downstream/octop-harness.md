---
kind: downstream-contract
scope: octop-harness
status: draft
origin: generated
source_paths: [pyproject.toml, src/octop/infra/gateway/process/harness_request.py, src/octop/infra/gateway/process/processor.py, src/octop/infra/server.py, AGENTS.md]
symbols: [AgentManager, HarnessAgent, build_harness_request, iter_turn_chunks, BackendWorkspace, PluginRegistry, sync_provider_preset_models]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：octop-harness Agent 运行时

`octop-harness`（`pyproject.toml:24`，`>=1.0.13`，extras `all,cubesandbox-native,remote-backends`）是本仓最重要的同进程外部库：承担 Agent 循环、模型路由、工具/技能执行、会话 checkpoint 与工作区 `BackendWorkspace`。本仓只负责用户、控制面板库、HTTP、CLI、Dashboard、Cron 的装配，不重实现运行时行为（`AGENTS.md` §2）。库内实现属黑盒，见 [`../../operations/boundary.md`](../../operations/boundary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 依赖声明 | `octop-harness[all,cubesandbox-native,remote-backends]>=1.0.13` | `pyproject.toml:24` |
| 装配入口 | `AgentManager(repos, paths, config, expert_catalog, plugin_manager)` | `src/octop/infra/server.py:537-543` |
| 注册表 | `PluginRegistry()` 用于插件频道登记 | `src/octop/infra/server.py:20`、`:731`、`:759` |
| 请求组装 | `build_harness_request`（`harness_request.py`）产出 `request` dict | `src/octop/infra/gateway/process/processor.py:63-66` |
| 流消费 | `iter_turn_chunks(msg)` 产出块字典，经 `project_stream` 投影 | `src/octop/infra/gateway/process/processor.py:1214` |
| 工作区 I/O | 内容文件一律经 `HarnessAgent.workspace`（`BackendWorkspace`），禁止 `agent.backend` 或裸 `Path.write_text` | `AGENTS.md` §7、`src/octop/api/common/workspace.py` |
| 成功判定 | 流中出现完成块且无 `_record_stream_error`；工具失败经 `log_failed_tool_results` 记录 | `src/octop/infra/gateway/process/processor.py:2065-2115` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 业务流 | 调用点锚点 |
|---|---|---|---|
| `AgentManager(...)` / `await registry.boot()` | `OctopServer._boot_runtime` | 启动装配 | `src/octop/infra/server.py:537-543`、`:634` |
| `registry.set_cron_manager` / `set_team_processor` / `set_hitl_session_store` | 同装配 | 运行时钩子绑定 | `src/octop/infra/server.py:606-610` |
| `build_harness_request` / `_build_dashboard_request` | `GlobalProcessor` | 每轮对话 | `src/octop/infra/gateway/process/processor.py:1680` |
| `AgentManager.start_agent/stop_agent/reload` | `api/routers/agents.py`、`cli/commands/agent.py` | 专家生命周期 | `src/octop/api/routers/agents.py:604-649` |
| `workspace_for_agent` / `workspace.download_bytes` | 记忆、附件、技能包 | 工作区读写 | `src/octop/api/common/memory_client.py:184-190` |

## 3. 封装方法总清单

| 序号 | 契约 / 方法 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `AgentManager.boot()` | 拉起全部运行中专家 | 读写 | 幂等（已启动跳过） | `src/octop/infra/server.py:634` |
| 2 | `schedule_idle_reclaim_sweep()` | 空闲专家回收 | 读写 | 后台周期任务 | `src/octop/infra/server.py:635` |
| 3 | `build_harness_request(...)` | harness `request` 字典 | 读 | 每轮重建 | `src/octop/infra/gateway/process/harness_request.py` |
| 4 | `iter_turn_chunks(msg)` | harness 流 | 读 | 异步生成器，可 `cancel_agent_stream` 取消 | `src/octop/infra/gateway/process/processor.py:1214`、`:1202` |
| 5 | `BackendWorkspace` 路径 API | 工作区内容 | 读写 | 相对路径，`"."` 与 `"/"` 语义不同 | `AGENTS.md` §7 |

## 4. 请求字典与响应解包契约（Full Dict Schemas）

### 4.1 本仓组装的发往 harness 的 `request` 字典键

| 请求字典键 | 类型 | 值来源与转换 | 组装锚点 |
|---|---|---|---|
| `messages` / 内容块 | `list` | `build_content_from_message` + `content_parts_from_dashboard_turn` | `src/octop/infra/gateway/process/harness_request.py`、`src/octop/api/routers/chat/turn.py:183` |
| `model` / 推理参数 | `str` / `dict` | `_resolve_harness_model_route`（`:793`）与 `reasoning_request_parameters` | `src/octop/infra/gateway/process/processor.py:776-905` |
| MCP / 知识库配置 | `dict` | `resolve_turn_mcp` / `attach_turn_knowledge` / `_resolve_turn_mcp_servers`（`:2016`） | `src/octop/infra/gateway/process/processor.py:36`、`:1992-2064` |
| 附件内容块 | `list` | `inbound_attachments_from_parts` / `content_blocks_need_vision` | `src/octop/infra/gateway/process/processor.py:49-52` |
| `conversation_mode` | `str` | `_sync_and_resolve_conversation_mode` | `src/octop/infra/gateway/process/processor.py:1844-1964` |

### 4.2 harness 返回流字典与解包规则

| 返回键 / 块类型 | 提取 / 兜底 / 转换 | 解包锚点 |
|---|---|---|
| 文本 / 工具调用块 | `project_stream` 投影为 `MessageEvent`，`enrich_tool_stream_chunk` 补附件 | `src/octop/infra/gateway/process/stream_project.py` |
| 工具结果块 | `enrich_tool_result_for_dashboard` / `iter_dashboard_attachment_frames` | `src/octop/infra/gateway/process/processor.py:53-58` |
| 失败块 | `log_turn_failure` / `log_failed_tool_results` | `src/octop/infra/gateway/process/processor.py:94`、`:2065` |
| 完成块 | `_done_chunk(thread_id, duration_ms)` | `src/octop/infra/gateway/process/processor.py:1965-1977` |
| SSE 输出帧 | `format_sse(event, data)` → `event: …\ndata: …\n\n` | `src/octop/api/routers/chat/sse.py:22-32` |

### 4.3 工作区路径契约

`BackendWorkspace` 接收工作区**相对**路径（`SOUL.md`、`skills/foo/SKILL.md`），目录列举默认 `"."`；`"/"` 是后端根路径而非当前目录（`AGENTS.md` §7）。Dashboard 传来的前导 `/` 由 `workspace_api_path()` 归一化后再交给 `BackendWorkspace`（`src/octop/api/common/workspace.py`）。新专家系统态文件在 `{workspace}/.octop/`（`sessions/sqlite`、`skills/agents` 系统树、`.octop/auth`），旧专家 auth 仍在 `{workspace}/.octop-auth`。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **升级 harness 版本**：改 `pyproject.toml:24` 的 pin → 跑 `make all` 与 `tests/unit/agents/`、`tests/unit/gateway/` → 若 `request` 字典或流块形状变化，同步 [`../../architecture/core-engine.md`](../../architecture/core-engine.md) 与 [`../topology-and-mapping.md`](../topology-and-mapping.md) 场景 A。
- **新增工作区文件读写**：一律走 `HarnessAgent.workspace`，禁止 `Path.write_text` / `read_text`（`AGENTS.md` §7）；系统态路径放 `.octop/` 下，避免污染用户可见技能树。
- **特殊协议陷阱**：`"/"` 与 `"."` 在 `BackendWorkspace` 语义不同；聊天附件写 `{workspace}/inbound/` 而非独立 `~/.octop/uploads/`（`src/octop/api/common/attachments.py`）；不要在 Octop 内判断 backend 类型或 `virtual_mode`。
- **行为归属**：Agent 循环、工具、技能、middleware、memory 与 `browser_use` 的 turn wiring 改动必须去 `octop-harness` 仓库，本仓只装配（`AGENTS.md` §2）。
