---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [pyproject.toml, src/octop/infra/server.py, src/octop/infra/skills/skillhub_market.py, src/octop/infra/market/http.py, src/octop/api/common/memory_client.py, src/octop/infra/connectors/gateway/protocol.py, src/octop/infra/cloud/tencent.py, src/octop/infra/bridge/transport.py]
symbols: [search_skillhub, fetch_bytes, call_memory_rpc, handle_mcp_request, fetch_sts, BRIDGE_WS_MAX_BYTES, service_url]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 上下游集成与调用拓扑总览

汇总本仓「上游被谁调 ↔ 下游调了谁」的双向拓扑，并完整登记全部外部下游依赖的业务封装入口；逐系统字典契约在 [`downstream/`](downstream/) 独立成篇，字段映射见 [`topology-and-mapping.md`](topology-and-mapping.md)，错误翻译见 [`contracts/error-codes.md`](../contracts/error-codes.md)。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        I1["Dashboard / HTTP"]
        I2["IM Webhook / Cron"]
    end
    subgraph internal ["本仓编排与封装层"]
        BIZ["api/routers + infra/gateway"]
        WRAP["skills / market / connectors / cloud / bridge"]
        BASE["urllib / httpx / SDK / WS"]
    end
    subgraph outbound ["外部下游"]
        D1["octop-harness / gateway / memory / browser"]
        D2["SkillHub / Octop Portal / 腾讯云"]
        D3["LLM Provider / IM 平台"]
    end
    I1 --> BIZ
    I2 --> BIZ
    BIZ --> WRAP
    BIZ --> D1
    WRAP --> BASE
    BASE --> D2
    BASE --> D3
```

图中 11 节点、12 边均对应真实装配或出向调用：`OctopServer._boot_runtime` 构造 Gateway / AgentManager（`src/octop/infra/server.py:563-569`、`:537-543`），`build_app` 把请求交给 `infra/`（`src/octop/api/app.py:246-332`）。

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方 | 调用的仓内下游模块 | 调用的外部下游 | 组件页 |
|---|---|---|---|---|---|
| `http-api` | `src/octop/api/` | Dashboard / IM Webhook / CLI | `infra/` 全部 | 无直接出向 | [`../architecture/api-service.md`](../architecture/api-service.md) |
| `message-engine` | `src/octop/infra/gateway/process/` | `Gateway` / chat 路由 / `CronDeliveryService` | `SharedServices` | octop-harness、octop-memory、LLM | [`../architecture/core-engine.md`](../architecture/core-engine.md) |
| SkillHub 客户端 | `src/octop/infra/skills/skillhub_market.py` | `api/routers/skills.py` | 无 | SkillHub 市场 HTTP | [`downstream/skillhub-market.md`](downstream/skillhub-market.md) |
| Portal 市场客户端 | `src/octop/infra/market/http.py` | `market/source.py`、`plugins.py`、`experts.py` | 无 | Octop Portal / 远程对象 origin | [`downstream/octop-market.md`](downstream/octop-market.md) |
| 记忆 RPC 代理 | `src/octop/api/common/memory_client.py` | `api/routers/memory*.py` | `SharedServices` | octop-memory JSON-RPC Bridge | [`downstream/octop-memory.md`](downstream/octop-memory.md) |
| 连接器 MCP 网关 | `src/octop/infra/connectors/gateway/protocol.py` | `api/routers/internal_mcp.py` | `gateway/registry.py` | 32 种连接器 MCP / OAuth | [`downstream/connectors-mcp-oauth.md`](downstream/connectors-mcp-oauth.md) |
| 腾讯云适配 | `src/octop/infra/cloud/tencent.py` | `api/routers/cloud.py` | `CloudCredentialStore` | 腾讯云 OAuth / CVM / CloudMonitor | [`downstream/tencent-cloud.md`](downstream/tencent-cloud.md) |
| Bridge 传输 | `src/octop/infra/bridge/transport.py` | `BridgeManager` | `http_tunnel.py` | 对端 Octop 实例 WebSocket | [`downstream/bridge-peer.md`](downstream/bridge-peer.md) |
| IM 入站 | `src/octop/infra/gateway/gateway.py` | Webhook / Socket | `GlobalProcessor` | octop-gateway 与各 IM 平台 | [`downstream/octop-gateway.md`](downstream/octop-gateway.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

> 强制区分传输底座与业务封装层：下列每行都给出「组装请求字典的具体业务封装文件」，不以下层 urllib/SDK 冒充业务层。

| 下游系统 | 承担业务职责 | 协议与成功判定 | 底层传输 | **本仓业务封装（组装参数层）** | 契约专页 |
|---|---|---|---|---|---|
| `octop-harness` | Agent 运行时：模型路由、工具、技能、checkpoint | 同进程 Python 调用 | `pyproject.toml:24` 依赖 | `infra/gateway/process/harness_request.py` / `AgentManager` | [`downstream/octop-harness.md`](downstream/octop-harness.md) |
| `octop-gateway` | 多平台 IM 归一化入站 | 同进程 `InboundMessage` | `pyproject.toml:27` 依赖 | `infra/gateway/gateway.py` / `process/processor.py` | [`downstream/octop-gateway.md`](downstream/octop-gateway.md) |
| `octop-memory` | 记忆服务与 JSON-RPC Bridge | `jsonrpc 2.0` 响应含 `result` | `pyproject.toml:25` + httpx | `src/octop/api/common/memory_client.py:194-215` | [`downstream/octop-memory.md`](downstream/octop-memory.md) |
| `octop-browser` | CDP 浏览器自动化 | 同进程 Python 调用 | `pyproject.toml:42` 依赖 | `infra/control/browser/` + `api/routers/browser/` | [`downstream/octop-browser.md`](downstream/octop-browser.md) |
| LLM Provider | 对话/嵌入/重排模型 | OpenAI 兼容 HTTP | provider 配置驱动 | `infra/agents/providers/` / `reasoning.py` | [`downstream/llm-providers.md`](downstream/llm-providers.md) |
| SkillHub 市场 | 技能检索/榜单/包下载 | `HTTP 200` + `results` 数组 / 合法 ZIP | `urllib.request` | `src/octop/infra/skills/skillhub_market.py:33-42` | [`downstream/skillhub-market.md`](downstream/skillhub-market.md) |
| Octop Portal 市场 | 插件/专家目录、对象包 | `success == true` + `data.items` | `urllib.request` | `src/octop/infra/market/http.py`、`source.py` | [`downstream/octop-market.md`](downstream/octop-market.md) |
| 腾讯云 | CVM 列表/操作 + CloudMonitor + OAuth STS | SDK 响应对象 / `SecretId` 字段 | `tencentcloud-sdk-python` + urllib | `src/octop/infra/cloud/tencent.py:86-111`、`:524-630` | [`downstream/tencent-cloud.md`](downstream/tencent-cloud.md) |
| 连接器 MCP / OAuth | 32 种外部资源工具 | MCP `tools/call` 返回 `content` | MCP / urllib / 子进程 CLI | `src/octop/infra/connectors/gateway/protocol.py:15-68`、`catalog.json` | [`downstream/connectors-mcp-oauth.md`](downstream/connectors-mcp-oauth.md) |
| Bridge 对端 | 跨实例专家浏览与会话 | WS 帧 `hello`/`hello_ack` | `websockets` / uvicorn | `src/octop/infra/bridge/transport.py:25-45` | [`downstream/bridge-peer.md`](downstream/bridge-peer.md) |
| 远程工作区存储 | COS/S3/TOS/PostgreSQL/Docker 后端 | 后端探测成功 | boto3 / 各 SDK | `src/octop/infra/backend/resolver.py`、`probe.py` | [`../architecture/data-and-adapter.md`](../architecture/data-and-adapter.md) |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增下游系统：先在 `pyproject.toml:13-60` 登记依赖，确定业务封装文件，再在 [`downstream/`](downstream/) 独立成篇并按 `downstream-contract` 模板展开完整请求/返回字典键，最后回填本表与 [`topology-and-mapping.md`](topology-and-mapping.md)。
2. 改下游返回解包：核对 [`contracts/error-codes.md`](../contracts/error-codes.md) 第 3 节翻译矩阵与 [`operations/runbook-and-observability.md`](../operations/runbook-and-observability.md) 的失败决策树。
3. 凭据类改动：一律走 `SecretRepo` / `SealedProviderRepo`（`src/octop/infra/db/services.py:95-120`），禁止明文回显或写日志，见 [`contracts/configuration.md`](../contracts/configuration.md) 第 4 节。
4. 运行期黑盒边界：以上多数目标服务端实现不在本仓，详见 [`operations/boundary.md`](../operations/boundary.md)，严禁据弱命中猜测远端字段。
