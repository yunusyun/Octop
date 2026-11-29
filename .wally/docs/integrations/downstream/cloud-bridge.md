---
kind: downstream-contract
scope: cloud-bridge-peer
status: draft
origin: generated
source_paths: [src/octop/infra/bridge/manager.py, src/octop/infra/bridge/transport.py, src/octop/infra/bridge/peer_turn.py, src/octop/infra/bridge/local_workspace.py, src/octop/launch.py]
symbols: [BridgeManager, send_json, _send_body_frames, tunnel_request, BRIDGE_WS_MAX_BYTES, _heartbeat_loop]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：云协作对端（Bridge WebSocket 协议）

本仓通过 `infra/bridge/` 与另一个 Octop 实例建立双向 WebSocket 隧道，转发对话回合、工作区调用与 HTTP 隧道请求。本页展开真实帧字典键；对端的服务端实现不在本仓，见 [认知边界声明](../../operations/boundary.md)，整体拓扑见 [上下游集成总览](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 出向连接 | `websockets.connect(url, open_timeout=20, max_size=BRIDGE_WS_MAX_BYTES, ping_interval=None, ping_timeout=None, proxy=None)` | `src/octop/infra/bridge/manager.py:1112-1118` |
| 帧大小上限 | `BRIDGE_WS_MAX_BYTES = 32 * 1024 * 1024` | `src/octop/infra/bridge/transport.py:25` |
| 鉴权头 | `additional_headers={"Authorization": "Bearer " + token}` | `src/octop/infra/bridge/manager.py:1119` |
| 心跳参数 | `HEARTBEAT_INTERVAL_SEC=20.0`、`HEARTBEAT_TIMEOUT_SEC=60.0` | `src/octop/infra/bridge/transport.py:43`、`:45` |
| 心跳帧 | `{"type": "ping"}` / `{"type": "pong"}` | `src/octop/infra/bridge/transport.py:164`、`:227` |
| uvicorn WS 参数 | `ws_ping_interval=20.0`、`ws_ping_timeout=None`、`ws_max_size=BRIDGE_WS_MAX_BYTES` | `src/octop/launch.py:23`、`:24`、`:132-134` |
| 帧发送底座 | `send_json` | `src/octop/infra/bridge/transport.py:205` |

协议判别键是 **`type`**，取值包括 `hello`、`hello_ack`、`ping`、`pong`、`turn.start/chunk/end/error`、`tunnel.request/error`、`workspace.call/result`、`close`、`steer.*`。本仓源码中**不存在**字面键 `action` 或 `payload` 作为协议字段；`payload` 只是 `src/octop/infra/bridge/manager.py:1223` 的局部变量名。

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `BridgeManager` 出向连接 | `src/octop/api/routers/bridge.py` 的连接/探测命令 | 云协作绑定 | `src/octop/infra/bridge/manager.py:1112` |
| `bind_asgi_app` | FastAPI 应用装配时注入对端回合与浏览器流运行器 | `src/octop/api/app.py:153` | `src/octop/api/bridge_peer.py` (`prepare_peer_dashboard_turn`) |
| `send_json` / `_send_body_frames` | 隧道与工作区转发 | `src/octop/api/routers/bridge.py` | `src/octop/infra/bridge/transport.py:205`、`:423` |
| `tunnel_request` | 对端 HTTP 代理 | 云 API 隧道 | `src/octop/infra/bridge/transport.py:457` |

## 3. 逐帧请求字典契约（Outbound Payload Dict）

### 3.1 `hello` 握手帧（`src/octop/infra/bridge/manager.py:1123-1133`）

```json
{
  "type": "hello",
  "protocol_version": 1,
  "connection_id": "{connection_id}",
  "role": "initiator",
  "advertise_base_url": "http://127.0.0.1",
  "advertise_username": "{username}",
  "display_name": "{display_name}",
  "features": []
}
```

| 下游字典键 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `type` | `str` | 必填 | `"hello"` | 常量字面量 | `:1124` |
| `protocol_version` | `int` | 必填 | `PROTOCOL_VERSION` | 常量 | `:1125` |
| `connection_id` | `str` | 必填 | — | `bridge_connections` 行 | `:1126` |
| `role` | `str` | 必填 | `"initiator"` | 出向连接固定 | `:1127` |
| `advertise_base_url` | `str` | 必填 | `http://127.0.0.1` 兜底 | `self._advertise_base_url` | `:1128` |
| `advertise_username` | `str` | 必填 | 空串兜底 | 本地用户 `username` | `:1129` |
| `display_name` | `str` / `None` | 必填 | `None` 兜底 | 连接行 `display_name` | `:1130` |
| `features` | `list[str]` | 必填 | `list(ADVERTISED_BRIDGE_FEATURES)` | 常量集合 | `:1131` |

发送动作 `ws.send(json.dumps(hello, ensure_ascii=False))` 位于 `src/octop/infra/bridge/manager.py:1133`，随后等待 `hello_ack`（`:1305-1307`）才把连接标记为已连接。

### 3.2 分块体帧与隧道帧（`src/octop/infra/bridge/transport.py:423-480`）

| 帧类型 | 字典键 | 类型 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| 通用体帧 | `type`、`id` 及展开的 `**fields` | `dict` | `{"type": frame_type, "id": req_id, **fields}` | `:433` |
| 分块体帧 | `body_b64` | `str` | base64 编码的体分片 | `:435` |
| 分块体帧 | `body_seq`、`body_more` | `int` / `bool` | 分片序号与是否还有后续 | `:447`、`:448` |
| `tunnel.request` | `method`、`path`、`query`、`headers` | `dict` | 代理 HTTP 请求的四要素 | `:474-480` |
| 工作区调用 | `{"type":"workspace.call","id":req_id}` | `dict` | 本地工作区读写入向帧 | `src/octop/infra/bridge/local_workspace.py:70` |
| 本地 shell | `{"type":"local_shell","root_dir","virtual_mode"}` | `dict` | 终端执行上下文 | `src/octop/infra/bridge/local_workspace.py:156` |
| 对端回合 | `out["type"]="user_turn"` | `dict` | 对端回合改写为本地用户回合 | `src/octop/infra/bridge/peer_turn.py:87` |

## 4. 下游返回帧与解包规则表（Response Unpacking）

| 返回帧键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `hello_ack` | `dict` | 收到后才置连接为 connected | `src/octop/infra/bridge/manager.py:1305-1307` |
| `workspace.result` | `dict` | 工作区调用结果回传 | `src/octop/infra/bridge/transport.py:278-279` |
| `tunnel.error` | `dict` | 隧道失败映射为本地错误 | `:324-325` |
| `pong` | `dict` | 心跳保活，超时判定半开连接 | `:227` |
| `error.code` / `error.message` | `dict` | 按本地 `ErrorCode` 翻译 | `src/octop/infra/errors.py:81-93`（BRIDGE_* 系列） |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `hello` 帧字段：改 `src/octop/infra/bridge/manager.py:1123-1132` → 同步对端 `hello_ack` 解析（`:1305`）与 `ADVERTISED_BRIDGE_FEATURES` → 更新 [参数组装映射](../topology-and-mapping.md) → 跑桥接集成测试。
- 修改帧大小或心跳：改 `src/octop/infra/bridge/transport.py:25`、`:43`、`:45` → 同步 `src/octop/launch.py:132-134` 的 uvicorn `ws_max_size` 与 ping 参数，否则大帧会被服务端提前断开。
- 调整隧道请求键：改 `src/octop/infra/bridge/transport.py:474-480` → 核对 `src/octop/api/app.py:145` 的 bridge proxy 中间件消费端。
- 特殊协议陷阱：uvicorn 的 `ws_ping_timeout` 被显式设为 `None`（`src/octop/launch.py:24`），因为忙碌对端会延迟回 pong；应用级心跳 `_heartbeat_loop`（`src/octop/infra/bridge/transport.py:149`）才是半开连接判定者，禁止改回协议层超时。
