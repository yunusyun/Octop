---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop/infra/gateway/process/processor.py, src/octop/api/routers/chat/turn.py, src/octop/infra/cron/manager.py, src/octop/infra/cron/delivery.py, src/octop/infra/bridge/transport.py, src/octop/infra/server.py, src/octop/launch.py, src/octop/infra/agents/workspace/execute_env.py]
symbols: [GlobalProcessor, prepare_dashboard_turn, iter_turn_chunks, _execute_claimed, CronDeliveryService, run_browser_stream_session, _frame_body, run_foreground]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

提炼贯穿全仓的 4 条主干执行链路（同步聊天请求、定时投递、启动装配、跨实例桥接），以符号级条件调用树与跨线程/队列/子进程桥接表供 Agent 快速追踪执行流；组件细节见 [`../architecture/index.md`](../architecture/index.md)。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号 | 终点落点 | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 聊天轮次同步请求链 | 同步 + 流式 | `GlobalProcessor.__call__`（`src/octop/infra/gateway/process/processor.py:906`） | `thread_messages` / `usage_log` / SSE/WS 帧 | [`../business/chat-turn.md`](../business/chat-turn.md) |
| `CC-02` | 定时任务投递链 | 异步后台 | `CronManager._execute_claimed`（`src/octop/infra/cron/manager.py:434`） | IM / UI 会话 | [`../business/cron-scheduling.md`](../business/cron-scheduling.md) |
| `CC-03` | 进程启动装配链 | 启动 / 停机 | `run_foreground`（`src/octop/launch.py:67`） | uvicorn serve / `db.close()` | [`system-architecture.md`](system-architecture.md) |
| `CC-04` | 跨实例 Bridge 链 | WS 多路复用 | `BridgeManager.bind_asgi_app`（`src/octop/api/app.py:153`） | 对端 Octop 会话 | [`../integrations/downstream/bridge-peer.md`](../integrations/downstream/bridge-peer.md) |

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：聊天轮次

```text
POST/WS /api/agents/{agent_id}/chat/... -> src/octop/api/routers/chat/turn.py:254 prepare_dashboard_turn(req)
  ├─ [guard: 内容] :154 turn_has_content(turn) -> 空则拒绝
  ├─ [transform] :183 content_parts_from_dashboard_turn(turn) -> list[ContentPart]
  ├─ [inbound] :355 build_dashboard_inbound(...) -> InboundMessage
  └─ src/octop/infra/gateway/process/processor.py:906 GlobalProcessor.__call__(msg)
       ├─ [guard: tenant_id] :911-915 空 -> error_event + completed 短路
       ├─ [shortcut: 斜杠/HITL/审批短语] :926-1025 -> completed 短路，不建线程
       ├─ [thread] :1027 get_or_create_by_key(session_key) -> thread_id
       ├─ [request] harness_request.build_harness_request(...) -> request dict
       ├─ [outbound: harness] :1214 iter_turn_chunks -> project_stream -> SSE/WS 帧
       │    └─ err -> :2065 _record_stream_error + :2254 _persist_incomplete_turn
       └─ [commit + return] :2236 _record_turn_usage + :2265 _record_turn_history + :2116 _touch_thread_after_turn
```

### `CC-02`：定时任务投递

```text
APScheduler fire -> src/octop/infra/cron/manager.py:434 _execute_claimed(row, raise_on_error)
  ├─ [claim] instance_id 抢占，防重复
  ├─ [deliver] src/octop/infra/cron/delivery.py CronDeliveryService.deliver -> Gateway -> GlobalProcessor
  ├─ [one-shot] :495 _finish_one_shot(cron_id) -> 标记完成
  ├─ [missed] :514 _on_job_missed(event) -> 记录漏触发
  └─ [error] raise_on_error 为真上抛，否则记录 failed
```

### `CC-03`：启动与停机

```text
src/octop/launch.py:67 run_foreground()
  ├─ [domain] :86-87 OctopServer() + await srv.start() -> server.py:400
  │    └─ [db+runtime] :477 _open_control_plane -> :498 _boot_runtime -> AppRuntime(:681)
  ├─ [listen] :102 build_listen_plan + :117 build_app(srv)
  ├─ [workers] :170-176 MemorySlimControl.start + asyncio.gather(uvicorn.Server.serve)
  └─ [shutdown] :177-180 finally: memory_control.close / _cancel_background_task / srv.stop
       └─ src/octop/infra/server.py:815 _teardown_runtime -> :838 db.close()
```

### `CC-04`：跨实例 Bridge

```text
src/octop/api/app.py:153 BridgeManager.bind_asgi_app(app, peer_turn_runner, peer_browser_runner)
  ├─ [hello] src/octop/infra/bridge/transport.py:58 peer_feature_set(payload) -> body_chunks / turn_control
  ├─ [tunnel] :48 _frame_body(payload) -> body 或 body_b64 解码 -> http_tunnel 转发
  ├─ [turn] src/octop/api/bridge_peer.py prepare_peer_dashboard_turn -> GlobalProcessor
  └─ [resume] src/octop/infra/server.py:709-713 _resume_bridges -> bridge_mgr.resume_auto_connections
```

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

静态搜索在线程投递、队列、`subprocess`、动态分发处会断链；下表显式连接投递点与消费入口。

| 投递方符号 | 桥接机制 | 实际接收执行入口 | 载荷结构 |
|---|---|---|---|
| `asyncio.create_task`（`src/octop/launch.py:48-51`、`src/octop/infra/server.py:713`） | 后台 asyncio Task | `_ensure_linux_bubblewrap` / `_resume_bridges` | 无参 / 协程 |
| `asyncio.to_thread`（`src/octop/infra/server.py:503`、`:548`、`src/octop/infra/skills/skillhub_market.py:356`） | 线程池卸载阻塞 IO | `sync_provider_preset_models` / `migrate_history_v2` / `_fetch_search_json` | 函数参数 |
| `ThreadPoolExecutor`（`src/octop/infra/cloud/tencent.py:621`、`:750`、`:917`） | 地域/指标并发 | `_list_region_instances` / `_fetch_metric_series` | `region` / `task` 元组 |
| APScheduler `add_job`（`src/octop/infra/cron/manager.py:529`） | 调度器触发 | `_execute_claimed`（`:434`） | `cron_jobs` 行 |
| `_LazyCLI.get_command`（`src/octop/cli/main.py:65-73`） | `importlib.import_module` 动态分发 | `COMMANDS` 注册表里的命令对象 | Click 参数 |
| `extension_hooks("configure_app")`（`src/octop/api/app.py:345-346`） | 运行期插件钩子 | 扩展包 `configure(app, server)` | `(app, server)` |
| `subprocess` / `execute_env`（`src/octop/infra/agents/workspace/execute_env.py:89-93`、`:143-150`） | 子进程 + 注入环境 | `tccli` / 连接器 CLI | `OCTOP_HOME` / `OCTOP_TCCLI_PROFILE` |
| WS 帧多路复用（`src/octop/infra/bridge/transport.py:17-22`） | `TunnelHandler` / `TurnHandler` / `JsonHandler` | `http_tunnel.py` / `bridge_peer.py` | `dict` 帧 |
| SSE `StreamingResponse`（`src/octop/api/routers/chat/routes.py:234`、`:293`） | 异步生成器 | `format_sse` 帧消费者 | `event/data` 文本 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改主干链路节点：同步 [`system-architecture.md`](system-architecture.md) 第 3 节启动树、[`../architecture/module-dep-matrix.md`](../architecture/module-dep-matrix.md) 调用边表与对应业务流专页。
2. 新增静态断链点：在本页第 3 节登记投递方与消费入口，避免 Agent 静态搜索漏掉 `create_task` / `to_thread` / 动态 import。
3. 改流帧或 WS 帧：`stream_project.py`、`src/octop/api/routers/chat/sse.py:22-32`、`src/octop/infra/bridge/transport.py` 三处成对核，并跑 `tests/unit/gateway tests/unit/bridge -q`。
4. 错误短路出口变化：同步 [`../contracts/error-codes.md`](../contracts/error-codes.md) 与 [`../operations/runbook-and-observability.md`](../operations/runbook-and-observability.md) 决策树。
