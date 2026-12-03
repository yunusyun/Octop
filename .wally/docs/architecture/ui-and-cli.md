---
kind: component
scope: ui-and-cli
status: draft
origin: generated
source_paths: [src/octop/cli/main.py, src/octop/cli/registry.py, src/octop/cli/support/db.py, src/octop/cli/support/embedded_ops.py, src/octop/cli/commands/run.py, src/octop/cli/commands/acp.py, src/octop/__main__.py, dashboard/src/api/request.ts, Makefile, AGENTS.md]
symbols: [cli, _LazyCLI, COMMANDS, open_cli_services, run_foreground_blocking, acp_cmd, _ensure_utf8_stdio]
upstream: [INDEX.md, architecture/index.md]
downstream: [contracts/api-reference.md, operations/dev-and-test.md]
---

# 前端视图与 CLI 交互组件

`ui-and-cli` 由两部分组成：仓库 `dashboard/` 下的 React 18 + TypeScript + Vite 单页应用（构建产物落 `src/octop/dashboard/`），以及 `src/octop/cli/` 下 Click 惰性加载的命令树；二者都只通过 `/api` 或 `launch.py` 触达后端，不直接访问 `infra/`。完整命令清单见 [`contracts/api-reference.md`](../contracts/api-reference.md)。

## 1. 路由视图 / 子命令分发表

| UI 路由 / CLI 命令 | 挂载容器或入口函数 | 源码锚点 | 核心交互闭环 |
|---|---|---|---|
| `python -m octop` | `cli` | `src/octop/__main__.py:1-7` | 透传 Click 根命令 |
| `octop`（Click 根组） | `_LazyCLI` | `src/octop/cli/main.py:57-83`、`:115-126` | 解析 `--user` / `--agent` / `--json` 到 `ctx.obj` |
| 26 个一级子命令 | `COMMANDS` 注册表 | `src/octop/cli/registry.py:6-45` | `_LazyCLI.get_command` 按名 `importlib.import_module` 惰性加载（`:65-73`） |
| `octop run` | `run_foreground_blocking` | `src/octop/cli/commands/run.py`、`src/octop/launch.py:183` | CLI → 装配 `OctopServer` → uvicorn |
| `octop acp` | `acp_cmd` | `src/octop/cli/commands/acp.py` | 以 stdio 暴露本仓 Agent 给 Zed / OpenCode |
| Dashboard 页面路由 | `dashboard/src/routes/` | `dashboard/src/App.tsx` | 聊天、专家、连接器、频道、Cron、知识库、插件、设置 |
| Dashboard API 封装 | `request.ts` + `api/modules/*` | `dashboard/src/api/request.ts` | 统一 fetch `/api`，不直接访问 Python 模块 |

CLI 传输分层（`AGENTS.md` §5）：**Offline** 只读写本地 `~/.octop` SQLite（`src/octop/cli/support/db.py`、`offline_ops.py`）；**Embedded** 需 harness/gateway 运行时，启动短生命周期 `OctopServer`（`src/octop/cli/support/embedded_ops.py`）；**External** 直接对接 OS/守护进程（QR 绑定、Ollama、Feishu bot-creator 子进程）。

## 2. 状态容器与动作委托机制

- **CLI 根状态**：`ctx.obj["as_user"]` / `["agent_id"]` / `["json_out"]`（`src/octop/cli/main.py:123-126`），配合 `--user` 的 `envvar="OCTOP_USER"`、`--agent` 的 `envvar="OCTOP_AGENT"`（`:93-106`）。
- **固定默认值**：`octop config set-user` / `octop agent use` 把 `default_user` / `default_agent` 写入 `cli_state.json`（`src/octop/cli/support/state.py`），由 `acting.py` 解析 `--user` 与固定默认值。
- **UTF-8 强制**：`_ensure_utf8_stdio`（`src/octop/cli/main.py:14-38`）避免 Windows GBK 终端打印 ✅/❌/QR 图时 `UnicodeEncodeError` 终止已完成的工作。
- **Dashboard 状态**：`context/` 提供全局 Agent / Auth 上下文，`hooks/` 提供复用 hooks；页面局部状态留在 `pages/`，见 `AGENTS.md` §5 前端布局表。

## 3. 动作 → 后端 API 绑定矩阵

| UI / CLI 动作 | 处理函数 | 调用的后端接口 | 异步反馈机制 |
|---|---|---|---|
| Dashboard 发消息 | `agentChat.ts` / `octopThreads.ts` | `POST /api/agents/{agent_id}/chat/...`（SSE）/ `WS /api/agents/{agent_id}/chat/ws` | `text/event-stream` 增量块 + `format_sse` 帧 |
| `octop chats send` | `src/octop/cli/repl/turn.py` | Embedded → `GlobalProcessor` | REPL 逐块渲染 |
| `octop agent start/stop` | `src/octop/cli/commands/agent.py` | Embedded → `AgentManager.start_agent` | 同步状态回显 |
| `octop cron list/create` | `src/octop/cli/commands/cron.py` | Offline → `CronJobRepo` | 直出 / `--json` |
| `octop provider test` | `src/octop/cli/commands/provider.py` | Embedded → Provider 连通性探测 | 同步结果 |
| Dashboard 上传附件 | `dashboard/src/api/modules/*` | `POST /api/uploads` → `{workspace}/inbound/` | 上传进度 + 后续流中引用 |
| `octop memory slim` | `src/octop/cli/commands/memory.py` | 经运行宿主 HTTP 代理 | 终端与控制台进度条 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 CLI 子命令：在 `src/octop/cli/registry.py:6-45` 注册 `(module, attr, help)` 三元组 → 在 `cli/commands/` 实现 `click.Command` → 决定走 Offline/Embedded/External 哪层，避免领域逻辑重复进 `cli/` → 跑 `uv run pytest tests/unit/cli -q`。
2. 新增 Dashboard 页面：`dashboard/src/pages/` 加屏、`routes/` 加路由、`api/modules/` 加类型化 fetch 封装；禁止在组件里直接 `fetch`。
3. 前端构建：改 `dashboard/` 后执行 `make build-frontend`（`Makefile:95-102`）把产物写入 `src/octop/dashboard/`，随后 `cd dashboard && npx tsc -b`；`src/octop/dashboard/` 是构建产物，禁止手改。
4. 改 CLI 根选项：同步 `src/octop/cli/main.py:93-126`、`src/octop/cli/support/ctx.py` 与 `state.py` 的固定默认解析，并核对 [`contracts/configuration.md`](../contracts/configuration.md) 的 `OCTOP_USER` / `OCTOP_AGENT` 登记。
