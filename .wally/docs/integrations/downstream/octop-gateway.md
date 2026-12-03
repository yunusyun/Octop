---
kind: downstream-contract
scope: octop-gateway
status: draft
origin: generated
source_paths: [pyproject.toml, src/octop/infra/gateway/gateway.py, src/octop/infra/gateway/process/processor.py, src/octop/api/routers/channels.py, src/octop/api/deps.py]
symbols: [Gateway, InboundMessage, MessageEvent, MessageEventType, TextContent, GlobalProcessor, channel_health, create_channel, ChannelCreateSpec]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：octop-gateway IM 桥接

`octop-gateway`（`pyproject.toml:27`，`>=1.0.5`）把飞书、钉钉、QQ、微信、Telegram、Discord、Slack、WhatsApp、企业微信等平台消息归一化为统一处理管道；本仓 `infra/gateway/` 是它的宿主适配层，协议实现、媒体上传与群组激活属于库仓库（黑盒，见 [`../../operations/boundary.md`](../../operations/boundary.md)）。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 依赖声明 | `octop-gateway>=1.0.5` | `pyproject.toml:27` |
| 入站类型 | `InboundMessage` / `MessageEvent` / `MessageEventType` / `TextContent` | `src/octop/infra/gateway/process/processor.py:15-20` |
| 宿主导航 | `Gateway(agent_manager, repos, trajectory_service, instance_id)` | `src/octop/infra/server.py:563-568` |
| 统一处理器 | `gateway.processor`（`GlobalProcessor`） | `src/octop/infra/gateway/gateway.py:187-191` |
| Webhook 通道 | `/api/channels/webhook/` 前缀免 JWT，靠平台签名 / `verify_token` 校验 | `src/octop/api/deps.py:51-52` |
| 通道注册 | `Gateway.create_channel(ChannelCreateSpec)` / `reload_channels_from_db` | `src/octop/infra/gateway/gateway.py:411`、`:360` |
| 成功判定 | `MessageEvent.completed()` 产出即一轮结束；`channel_health()` 汇总各通道状态 | `src/octop/infra/gateway/gateway.py:252-269` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 业务流 | 调用点锚点 |
|---|---|---|---|
| `Gateway(...)` / `await gateway.boot()` | `OctopServer._boot_runtime` | 启动装配 | `src/octop/infra/server.py:563-569` |
| `gateway.set_slash_meta(version, started_at)` | 启动装配 | `/status` 元数据 | `src/octop/infra/server.py:578` |
| `gateway.refresh_media_backends()` | 启动装配 | 媒体后端 | `src/octop/infra/server.py:636` |
| `gateway.processor.teams` / `hitl_coordinator` | `AgentManager` 钩子绑定 | 团队/HITL | `src/octop/infra/server.py:607-610` |
| `channel_health()` | `GET /api/health` | 健康检查 | `src/octop/api/routers/health.py:22-30` |
| `api/routers/channels.py`（27 条路由） | 控制台通道页 | 通道增删查改 | `src/octop/api/routers/channels.py` |

## 3. 封装方法总清单

| 序号 | 函数签名 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `Gateway.boot(serve_background=True)` | 拉起通道与 ws/cli/steer hub | 读写 | 幂等启动 | `src/octop/infra/gateway/gateway.py:271` |
| 2 | `Gateway.create_channel(spec)` | 注册一个 IM 通道 | 写 | `CHANNEL_NAME_TAKEN`(409) 防重 | `src/octop/infra/gateway/gateway.py:411`、`src/octop/infra/errors.py:69` |
| 3 | `reload_channels_from_db()` | 对齐库内通道 | 写 | 周期/手动触发 | `src/octop/infra/gateway/gateway.py:360` |
| 4 | `reload_plugin_channels(apply, kinds)` | 插件贡献的通道种类 | 写 | 只重放变更 kinds | `src/octop/infra/gateway/gateway.py:345` |
| 5 | `GlobalProcessor.__call__(msg)` | 归一化消息 | 读写 | 每条消息一次 | `src/octop/infra/gateway/process/processor.py:906` |
| 6 | `Gateway.shutdown()` | 停机 | 写 | `_teardown_runtime` 中在 cron 之后调用 | `src/octop/infra/server.py:830` |

## 4. 请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `InboundMessage` 消费的关键字段

| 字段 | 类型 | 本仓使用方式 | 消费锚点 |
|---|---|---|---|
| `tenant_id` | `str` | 作为 `agent_id`；空则 `error_event("No agent (tenant_id) specified")` | `src/octop/infra/gateway/process/processor.py:911-915` |
| `text` | `str` | `parse_slash(msg.text)` 与审批短语匹配 | `src/octop/infra/gateway/process/processor.py:926`、`:949` |
| `channel_type` | `str` | `resolve_user_locale` 的通道语种提示（IM 默认 `zh`，telegram → `en`） | `src/octop/infra/gateway/process/processor.py:923`、`:927-932` |
| `metadata.thread_id` | `str` | `_inbound_thread_id` 提取 Dashboard 线程 | `src/octop/infra/gateway/process/processor.py:114-119` |
| `channel_id` | `str` | `get_or_create_by_key` 的通道键 | `src/octop/infra/gateway/process/processor.py:1027-1033` |

### 4.2 `MessageEvent` 产出字典与解包

| 事件类型 | 产出 / 消费 | 锚点 |
|---|---|---|
| `MessageEvent.error_event(...)` | 无 agent 或流异常时产出 | `src/octop/infra/gateway/process/processor.py:913`、`:122` |
| `MessageEvent.completed()` | 每轮结束标志 | `src/octop/infra/gateway/process/processor.py:914`、`:944`、`:1024` |
| 文本 / 工具事件 | 经 `_MessageEventSink`（`SlashSink`）与 `project_stream` 产出 | `src/octop/infra/gateway/process/processor.py:147-159`、`:73-77` |
| `tool_hint_text` | 本地化工具提示须在 `stream_project.py` 预格式化后传出 | `AGENTS.md` §7 |

### 4.3 通道健康与错误拦截

| 条件 | 本仓行为 | 锚点 |
|---|---|---|
| 不支持的通道类型 | `CHANNEL_KIND_UNSUPPORTED`(400) | `src/octop/infra/errors.py:66` |
| 凭据非法 | `CHANNEL_INVALID_CREDENTIALS`(400) | `src/octop/infra/errors.py:67` |
| 通道选项不支持 | `CHANNEL_OPTIONS_UNSUPPORTED`(400) | `src/octop/infra/errors.py:68` |
| 通道名重复 | `CHANNEL_NAME_TAKEN`(409) | `src/octop/infra/errors.py:69` |
| Webhook 签名校验失败 | 免 JWT 前缀内由平台侧约定拒绝 | `src/octop/api/deps.py:51-52` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增平台通道**：在 `octop-gateway` 库仓库实现协议，本仓只补 `ChannelCreateSpec`（`src/octop/infra/gateway/gateway.py:87-102`）与 `api/routers/channels.py` 路由；禁止在本仓重实现协议（`AGENTS.md` §2）。
- **改入站字段**：核对 `src/octop/infra/gateway/process/processor.py:911-1034` 的字段消费与 `src/octop/infra/gateway/process/message_keys.py` 的 `session_key` 生成，避免会话键漂移。
- **特殊协议陷阱**：服务端文案（工具名、提示行、错误）必须走 `src/octop/i18n/` 后端 bundle，不能硬编码英文（`AGENTS.md` §7）；`channel_type` 参与 locale 解析，改通道类型枚举要同步 `infra/utils/locale.py`。
- **回归**：`uv run pytest tests/unit/gateway -q`，并核对 [`../../contracts/error-codes.md`](../../contracts/error-codes.md) 的 `CHANNEL_*` 域与 [`../topology-and-mapping.md`](../topology-and-mapping.md) 场景 A。
