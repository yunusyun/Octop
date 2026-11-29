---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop/api/routers/chat/ws.py, src/octop/infra/gateway/process/processor.py, src/octop/infra/agents/manager.py, src/octop/infra/cron/delivery.py, src/octop/infra/cron/manager.py, src/octop/infra/bridge/manager.py, src/octop/infra/connectors/gateway/cli_runner.py, src/octop/infra/server.py, src/octop/launch.py]
symbols: [dashboard_chat_ws, GlobalProcessor.__call__, AgentManager.stream, run_in_session, CronManager.boot, websockets.connect, subprocess.run]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md, operations/runbook-and-observability.md]
---

# 主干调用链全景

提炼贯穿全仓的 5 条主干执行链路（同步启动链、对话回合链、定时投递链、云桥接链、首装绑定链），以符号级条件调用树与跨进程桥接表供 Agent 快速追踪执行流；静态搜索在线程投递、队列、`subprocess` 与动态工具分发处会断链，本页 §3 显式连接投递点与消费入口。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点（存储 / 下游 / 产物） | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 进程启动与运行时装配 | 同步启动 | `run_foreground`（`src/octop/launch.py:67`） | `AppRuntime` 四个单例（`src/octop/infra/server.py:681`） | [系统技术架构](system-architecture.md) |
| `CC-02` | 对话回合流式链路 | 双向 WebSocket | `dashboard_chat_ws`（`src/octop/api/routers/chat/ws.py:54`） | `thread_messages` 投影 + WS/IM 推送 | [wf-chat-turn.md](../business/wf-chat-turn.md) |
| `CC-03` | 定时作业投递链路 | APScheduler 异步 | `CronManager.boot`（`src/octop/infra/cron/manager.py:107`） | `cron_jobs.last_status` + Gateway 推送 | [wf-cron-delivery.md](../business/wf-cron-delivery.md) |
| `CC-04` | 云协作对端隧道链路 | WebSocket 跨进程 | `websockets.connect`（`src/octop/infra/bridge/manager.py:1112`） | `hello_ack` 后的隧道/回合帧 | [云桥接契约](../integrations/downstream/cloud-bridge.md) |
| `CC-05` | 首装绑定与迁移链路 | 同步请求 | `bind_control_plane`（`src/octop/infra/server.py:460`） | `_schema_version` v26 + `SharedServices` | [wf-setup-wizard.md](../business/wf-setup-wizard.md) |

---

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：进程启动与运行时装配

```text
src/octop/launch.py:183 run_foreground_blocking() -> :86 OctopServer() -> :87 await srv.start()
  ├─ [paths] src/octop/infra/server.py:404 ensure_root()
  ├─ [config] :420 ensure_mobile_capabilities_probed() -> src/octop/config.py:596 load_config()
  ├─ [guard: defer] :443 should_defer_control_plane_db() == True -> :452 记日志并 return（services=None）
  ├─ [db] :479 open_database() -> :481 run_migrations() -> :482 build_shared_services()
  ├─ [runtime] :487 _boot_runtime() -> :537 AgentManager(...) -> :563 Gateway(...) -> :569 gateway.boot()
  ├─ [cron] :588 CronManager(...) -> :595 boot()；:638 UserManager(...) -> :639 boot()
  ├─ [ready] :681 AppRuntime(...) 挂到 server.app_runtime
  └─ [serve] src/octop/launch.py:117 build_app(srv) -> :173-176 MemorySlimControl + uvicorn.Server.serve
       └─ [shutdown] :180 await srv.stop() -> src/octop/infra/server.py:806
```

### `CC-02`：对话回合流式链路

```text
WS /api/agents/{aid}/chat/ws -> src/octop/api/routers/chat/ws.py:54 dashboard_chat_ws(websocket)
  ├─ [guard: token] :63 缺 access_token -> close(4001, "missing token")
  ├─ [guard: auth] :69 认证失败 -> close(4001, "auth: " + code)
  ├─ [if bridge_ref] :74 -> _bridge_chat_ws (:311)（跨实例回合）
  ├─ [guard: gateway] :82 未就绪 -> close(1011, "gateway not ready")
  ├─ [accept] :95 websocket.accept()；:107-108 循环 receive_text()
  ├─ [transform] src/octop/infra/gateway/process/processor.py:922 session_key_from_message(msg)
  │    └─ src/octop/infra/gateway/threads.py:44 make_key -> 四段会话键
  ├─ [build] :1087 build_harness_request(...) -> HarnessRequest
  ├─ [engine] src/octop/infra/agents/manager.py:2245 stream(agent_id, req) -> :2268 _harness_manager.stream(...)
  ├─ [project] :1136 project_stream(...) -> ThreadMessage 投影
  ├─ [cancel] src/octop/api/routers/chat/ws.py:193 agent_registry.cancel_stream(agent_id, thread_id)
  └─ [push] src/octop/infra/gateway/gateway.py:516 push_text_from_session(...)
```

### `CC-03`：定时作业投递链路

```text
src/octop/infra/cron/manager.py:107 boot() -> :109 _scheduler.start()
  └─ [job fire] CronDeliveryCommand -> src/octop/infra/cron/delivery.py:121 run_in_session(...)
       ├─ [guard: 归属] :96 session.user_id != command.user_id -> raise ValueError (:97-99)
       ├─ [if fresh_thread] :100-108 空线程复用，否则 reset_by_session_key(:108)
       ├─ [elif pinned] :110 _bind_pinned_thread / [else] :112 _bind_latest_thread
       ├─ [dispatch] :114 text -> _publish_fixed(:115) | :116 script -> _deliver_script(:117) | :119 agent -> _deliver_agent
       └─ [return] 回写 cron_jobs.last_status / last_error
```

### `CC-04`：云协作对端隧道链路

```text
src/octop/infra/bridge/manager.py:1112 websockets.connect(url, max_size=BRIDGE_WS_MAX_BYTES)
  ├─ [auth] :1119 additional_headers={"Authorization": "Bearer " + token}
  ├─ [hello] :1123-1132 组装八键帧 -> :1133 ws.send(json.dumps(hello))
  ├─ [wait] :1305-1307 收到 hello_ack 才标记 connected
  ├─ [heartbeat] src/octop/infra/bridge/transport.py:149 _heartbeat_loop -> :164 {"type":"ping"} / :227 pong
  └─ [frames] :423 _send_body_frames -> :433 {"type","id",...} -> :457 tunnel_request(method,path,query,headers)
```

### `CC-05`：首装绑定与迁移链路

```text
POST /api/setup/database -> src/octop/api/routers/setup.py:359 apply_database()
  └─ src/octop/infra/server.py:460 bind_control_plane() -> :469 load_config() -> :471 _open_control_plane()
       ├─ :479 open_database(config, paths)
       ├─ :481 run_migrations(db) -> _schema_version 提升到 26
       ├─ :482 build_shared_services(...) -> SharedServices
       ├─ :486 _ensure_jwt_secret()
       ├─ :487 _boot_runtime(config)
       └─ [fail] :488-495 db.close() 或 _teardown_runtime() 回滚，重试从干净状态开始
```

---

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

| 投递方符号（`路径:行号`） | 桥接机制 | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `src/octop/launch.py:48` (`asyncio.create_task`) | 后台 asyncio 任务 | `src/octop/launch.py:27` (`_ensure_linux_bubblewrap`) | 无参数，Linux 上一次性预置 |
| `src/octop/launch.py:49` (`asyncio.to_thread`) | 线程池卸载 | 同上 | 阻塞 IO 卸载，避免卡事件循环 |
| `src/octop/infra/cron/manager.py:575` (`add_job`) | APScheduler 内存作业表 | `src/octop/infra/cron/delivery.py:121` (`run_in_session`) | `CronDeliveryCommand` |
| `src/octop/infra/server.py:569` (`gateway.boot`) | 同进程异步任务 + WebSocketHub | `src/octop/infra/gateway/process/processor.py:906` (`__call__`) | `InboundMessage` |
| `src/octop/infra/agents/manager.py:2268` (`_harness_manager.stream`) | 外部库调用边界 | 外部 `octop-harness` 运行时 | `HarnessRequest` |
| `src/octop/infra/connectors/gateway/cli_runner.py:38` (`subprocess.run`) | 本地子进程 | CLI 网关可执行程序 | 进程 argv 列表 |
| `src/octop/infra/connectors/gateway/protocol.py:41` (`tools/call`) | 字符串动态分发 | 各厂商适配器（`src/octop/infra/connectors/gateway/adapters/`） | `name`、`arguments`、`kwargs` |
| `src/octop/infra/bridge/manager.py:1133` (`ws.send`) | 跨实例 WebSocket | `src/octop/infra/bridge/transport.py:205` (`send_json`) / `:278` (`workspace.result`) | 以 `type` 判别的帧字典 |
| `src/octop/api/app.py:345` (`extension_hooks`) | 运行期插件钩子 | 各插件 `configure_app` 实现 | `app`、`server` 对象 |

## 4. 静态跳跃断点与弱命中纪律

- 上述桥接点是纯文本 Grep 的盲区：静态 import 图看不到 `add_job` 的消费者、`subprocess` 的被调程序、插件动态注入的路由，以及 MCP 工具名分发表；追踪时必须结合本页 §3 与目标模块源码。
- 语义近邻词弱命中不等于原词覆盖：任何字段名、错误码或字典 Key 在下结论前必须 `Read` 原文核验字面出现；本仓未找到字面实现的地方统一写明「外部黑盒：本仓未包含服务端实现」，见 [认知边界声明](../operations/boundary.md)。
- 图与调用树只从真实源码行号与调用边编译；不把原始 prompt、密钥或本机日志写入文档。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改任一主干链路的入口符号：同步本页 §1 索引、§2 调用树与相关 [业务流程](../business/index.md) 专页，避免 `path:line` 漂移。
- 新增桥接点（线程、队列、子进程、动态分发）：在 §3 补一行，并在 [高危雷区](../operations/pitfalls-and-adr.md) 标注静态分析盲区。
- 调整错误短路出口：按 [错误码字典](../contracts/error-codes.md) 核对状态码与异常类型，再按 [排障 Runbook](../operations/runbook-and-observability.md) 复核诊断入口。
- 跨进程帧协议变更：同步 [参数组装映射](../integrations/topology-and-mapping.md) 与 [云桥接契约](../integrations/downstream/cloud-bridge.md)，并跑桥接集成测试。
