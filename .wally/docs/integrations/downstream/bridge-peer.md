---
kind: downstream-contract
scope: bridge-peer
status: draft
origin: generated
source_paths: [src/octop/infra/bridge/transport.py, src/octop/api/bridge_peer.py, src/octop/api/routers/bridge.py, src/octop/launch.py]
symbols: [BRIDGE_WS_MAX_BYTES, BRIDGE_TUNNEL_MAX_BODY_BYTES, ADVERTISED_BRIDGE_FEATURES, HEARTBEAT_INTERVAL_SEC, peer_feature_set, _frame_body, BridgeManager, prepare_peer_dashboard_turn]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：跨实例 Bridge 对端

`src/octop/infra/bridge/` 实现本仓与另一 Octop 实例之间的 WebSocket 云协作：复用一条 WS 多路复用 HTTP 隧道与会话轮次帧，浏览对端专家、跨实例对话，历史留在专家侧。对端服务端实现不在本仓（同版本 Octop 实例），边界见 [`../../operations/boundary.md`](../../operations/boundary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 帧上限 | `BRIDGE_WS_MAX_BYTES = 32 MiB`，须与 uvicorn `ws_max_size` 同步 | `src/octop/infra/bridge/transport.py:25`、`src/octop/launch.py:132` |
| 隧道体上限 | `BRIDGE_TUNNEL_MAX_BODY_BYTES = 8 MiB`（对端 uvicorn 默认 16 MiB 留余量）；协商 `body_chunks` 后 `100 MiB` | `src/octop/infra/bridge/transport.py:27`、`:40` |
| 协商特性 | `ADVERTISED_BRIDGE_FEATURES = ["body_chunks", "turn_control"]` | `src/octop/infra/bridge/transport.py:29-35` |
| 分块大小 | `BODY_CHUNK_RAW_BYTES = 256 KiB` | `src/octop/infra/bridge/transport.py:37` |
| 心跳 | `HEARTBEAT_INTERVAL_SEC = 20.0`、`HEARTBEAT_TIMEOUT_SEC = 60.0`；应用层数据帧重置 NAT 计时 | `src/octop/infra/bridge/transport.py:42-45` |
| uvicorn ping | `_WS_PING_INTERVAL=20.0`、`_WS_PING_TIMEOUT=None`（不因迟到 pong 断链） | `src/octop/launch.py:17-24`、`:133-134` |
| 处理器类型 | `SendText` / `CloseTransport` / `TunnelHandler` / `TurnHandler` / `BrowserHandler` / `JsonHandler` | `src/octop/infra/bridge/transport.py:17-22` |
| ASGI 绑定 | `BridgeManager.bind_asgi_app(app, peer_turn_runner=..., peer_browser_runner=...)` | `src/octop/api/app.py:149-157` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 业务流 | 调用点锚点 |
|---|---|---|---|
| `BridgeManager.bind_asgi_app` | `build_app` | 启动装配 | `src/octop/api/app.py:153-157` |
| `prepare_peer_dashboard_turn` | 对端会话入站 runner | 跨实例聊天 | `src/octop/api/bridge_peer.py` |
| `run_browser_stream_session` | 对端浏览器 runner | 远程浏览 | `src/octop/api/app.py:151-156` |
| `BridgeManager.resume_auto_connections` | 启动期后台任务 | 自动重连 | `src/octop/infra/server.py:708-713` |
| `api/routers/bridge.py`（22 条路由） | 控制台云协作页 | 连接管理 | `src/octop/api/routers/bridge.py` |
| `api/middleware/bridge_proxy.py` | JWT 内层代理 | 对端请求转发 | `src/octop/api/app.py:141-145` |

## 3. 封装方法总清单

| 序号 | 函数签名 / 帧类型 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `peer_feature_set(payload) -> set[str]` | `hello` / `hello_ack` 帧 | 读 | 过滤非字符串项 | `src/octop/infra/bridge/transport.py:58-63` |
| 2 | `_frame_body(payload) -> bytes` | 隧道帧 | 读 | `body`（bytes）优先，否则 `body_b64` base64 解码 | `src/octop/infra/bridge/transport.py:48-55` |
| 3 | `bridge_json_default(obj)` | 轮次帧序列化 | 纯函数 | 兼容 LangChain / Pydantic 对象 | `src/octop/infra/bridge/transport.py:66-70` |
| 4 | `BridgeManager` | 连接生命周期 | 读写 | `resume_auto_connections` 用 `suppress(Exception)` 尽力而为 | `src/octop/infra/server.py:673-679`、`:709-713` |
| 5 | `http_tunnel.py` / `tunnel_policy.py` | HTTP 隧道与策略 | 读写 | 受 `max_upload_mb` 二次约束 | `src/octop/infra/bridge/transport.py:38-40` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 WS 帧公共字典键

| 帧键路径 | 类型 | 值来源与转换 | 锚点 |
|---|---|---|---|
| `features` | `list[str]` | `hello` / `hello_ack` 声明，经 `peer_feature_set` 转 `set[str]` | `src/octop/infra/bridge/transport.py:58-63` |
| `body` | `bytes` | 原始二进制体，优先于 `body_b64` | `src/octop/infra/bridge/transport.py:49-51` |
| `body_b64` | `str` | base64 编码体，`base64.b64decode(str(encoded))` | `src/octop/infra/bridge/transport.py:52-55` |
| 轮次帧 | `dict` | 镜像 harness stream chunk，经 `bridge_json_default` 兜底序列化 | `src/octop/infra/bridge/transport.py:66-70` |

`bridge_json_default` 与 Dashboard WS 的 `json_chunk_default` 行为一致，保证对端 `turn.chunk` 内嵌 `HumanMessage` / `AIMessage` 不会让 `json.dumps` 崩溃（`src/octop/infra/bridge/transport.py:66-70`、注释 `:1`）。

### 4.2 认证与连接管理

`peer_auth.py` 负责凭据签发与校验，`BridgeManager` 用 `_sign_user_token` 签发访问令牌（含 `sub/uname/role/purpose/ttl_seconds/mfa_version/password_version`，`src/octop/infra/server.py:653-670`），`advertise_base_url` 由 `public_base_url_from_config(bind_host, port)` 生成（`:672`）。`BRIDGE_AUTH_FAILED` 固定映射 400 而非 401，避免控制台误判本地会话失效（`src/octop/infra/errors.py:264-266`）。

### 4.3 错误与降级

| 条件 | 本仓行为 | 锚点 |
|---|---|---|
| 对端不可达 / 隧道失败 | `BRIDGE_PEER_UNREACHABLE` / `BRIDGE_TUNNEL_FAILED`（均 502） | `src/octop/infra/errors.py:83`、`:85` |
| 未连接 | `BRIDGE_NOT_CONNECTED`（503） | `src/octop/infra/errors.py:84` |
| 自动重连 | `_resume_bridges` 包在 `with suppress(Exception)` 中，失败仅记录不阻断启动 | `src/octop/infra/server.py:709-713` |
| 停机 | `_teardown_runtime` 先 `await agently_auth.close()` 再关各运行时 | `src/octop/infra/server.py:823-825` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增 WS 帧键**：改 `src/octop/infra/bridge/transport.py` 的帧构造与消费端 → 核对 `api/bridge_peer.py` 与 `http_tunnel.py` → 更新 `ADVERTISED_BRIDGE_FEATURES`（`:32-35`）做版本协商，老对端须可忽略未知键。
- **特殊协议陷阱**：`ws_max_size` 必须与 `BRIDGE_WS_MAX_BYTES` 在 `src/octop/launch.py:132` / `:164` 同步；`ws_ping_timeout=None` 是为了避免繁忙事件循环下迟到 pong 造成 1011 断链（`src/octop/launch.py:17-24`），不要改回默认 20s；分块上传必须两侧都协商 `body_chunks` 才放开 100 MiB。
- **回归**：改帧协议后跑 `uv run pytest tests/unit/bridge -q`，并核对 [`../../contracts/error-codes.md`](../../contracts/error-codes.md) 的 `BRIDGE_*` 域与 [`../topology-and-mapping.md`](../topology-and-mapping.md)。
