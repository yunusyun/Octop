---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [src/octop/api/app.py, src/octop/infra/utils/ssrf_guard.py, src/octop/infra/connectors/oauth/mcp.py, src/octop/infra/voice/adapters.py, src/octop/infra/knowledge/rerank.py, src/octop/infra/bridge/manager.py, src/octop/infra/backup/remote/providers/s3.py, src/octop/infra/skills/skillhub_market.py, src/octop/infra/setup/tls/acme_issue.py, src/octop/infra/cloud/tencent.py, src/octop/infra/market/http.py]
symbols: [safe_request, exchange_authorization_code, transcribe_tencent, boto3.client, _http_request, issue_certificate_http01, _post_json, fetch_json]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/oauth-mcp.md, integrations/downstream/connector-gateway.md, integrations/downstream/skillhub-market.md, integrations/downstream/voice-tencent-cloud.md, integrations/downstream/cloud-bridge.md, integrations/downstream/backup-remote.md, integrations/downstream/tls-acme.md, integrations/downstream/model-providers-rerank.md]
---

# 上下游集成与调用拓扑总览

汇总本仓全部组件「上游被谁调 ↔ 下游调了谁」的双向拓扑，并完整登记所有外部下游依赖系统的业务封装入口。**传输底座与业务封装层严格区分**：底座是 `src/octop/infra/utils/ssrf_guard.py:255` (`safe_request`) 与 `httpx`/`urllib`/`boto3`/`websockets`，业务字典层则在各 `infra/*` 封装模块中单独成篇。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        In1["dashboard / CLI / IM (src/octop/api/app.py:110)"]
        In2["cron / 主动关怀 (src/octop/infra/cron/manager.py:75)"]
    end
    subgraph internal ["本仓编排与业务封装层"]
        Biz["infra/ 领域编排 (src/octop/infra/server.py:400)"]
        Wrap["业务封装 (connectors/, voice/, skills/, knowledge/)"]
        Base["传输底座 safe_request (src/octop/infra/utils/ssrf_guard.py:255)"]
    end
    subgraph outbound ["外部下游系统"]
        D1["OAuth / MCP 授权服务"]
        D2["SkillHub 与门户市场"]
        D3["语音与腾讯云 API"]
        D4["云协作对端与远端备份"]
    end
    In1 --> Biz
    In2 --> Biz
    Biz --> Wrap
    Wrap --> Base
    Base --> D1
    Base --> D2
    Base --> D3
    Base --> D4
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方（符号 + `路径:行号`） | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| `api/` 接入层 | `src/octop/api/app.py:110` | dashboard、CLI、IM、云对端 | `infra/` 全部领域包 | 间接经 `infra/` | [api-service.md](../architecture/api-service.md) |
| `agents/` 运行时 | `src/octop/infra/agents/manager.py:574` | `src/octop/api/routers/chat/ws.py:54`、cron | `db/services.py`、`backend/` | [模型供应商与重排](downstream/model-providers-rerank.md) | [agent-runtime.md](../architecture/agent-runtime.md) |
| `connectors/` | `src/octop/infra/connectors/catalog.py:36` | `src/octop/api/routers/connectors.py:701` | `utils/ssrf_guard.py` | [OAuth 与 MCP](downstream/oauth-mcp.md)、[厂商网关](downstream/connector-gateway.md) | [组件总表](../architecture/index.md) |
| `voice/` | `src/octop/infra/voice/adapters.py:94` | `src/octop/api/routers/voice.py` | `utils/tencent_asr_sign.py` | [语音与腾讯云](downstream/voice-tencent-cloud.md) | [组件总表](../architecture/index.md) |
| `bridge/` | `src/octop/infra/bridge/manager.py:1112` | `src/octop/api/routers/bridge.py:181` | `transport.py` | [云协作对端](downstream/cloud-bridge.md) | [组件总表](../architecture/index.md) |
| `backup/` | `src/octop/infra/backup/remote/providers/s3.py:106` | `src/octop/api/routers/backup.py:327` | `config.py` | [远端备份存储](downstream/backup-remote.md) | [data-and-adapter.md](../architecture/data-and-adapter.md) |
| `setup/tls/` | `src/octop/infra/setup/tls/acme_issue.py:56` | `src/octop/api/routers/tls.py` | `challenge.py`、`listeners.py` | [ACME 与 TLS](downstream/tls-acme.md) | [部署与运行时](../operations/deployment-and-runtime.md) |
| `skills/` 与 `market/` | `src/octop/infra/skills/skillhub_market.py:89` | `src/octop/api/routers/skills.py:250` | `utils/` | [SkillHub 与市场](downstream/skillhub-market.md) | [组件总表](../architecture/index.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

| 下游系统名 | 承担业务职责 | 协议与成功码判定 | 底层传输底座（`路径:行号`） | **本仓业务封装文件（组装参数层）** | 出向字典契约专页 |
|---|---|---|---|---|---|
| 动态 OAuth 授权服务 | 连接器授权码换取令牌 | `POST` 表单 + `raise_for_status()` | `src/octop/infra/utils/ssrf_guard.py:280` | `src/octop/infra/connectors/oauth/mcp.py:213` | [oauth-mcp.md](downstream/oauth-mcp.md) |
| MCP Server（远端/stdio） | 工具发现与调用 | JSON-RPC `tools/call` | `src/octop/infra/connectors/builder.py:190` | `src/octop/infra/connectors/gateway/protocol.py:15` | [oauth-mcp.md](downstream/oauth-mcp.md) |
| 厂商网关（Gitea、RAGFlow、腾讯新闻、微信读书、百度地图等） | 连接器工具数据 | 各家 HTTP 200 + JSON | `src/octop/infra/connectors/gateway/adapters/gitea.py:251` | `src/octop/infra/connectors/gateway/protocol.py:41` | [connector-gateway.md](downstream/connector-gateway.md) |
| SkillHub 技能市场 | 技能搜索、榜单、下载 | `urlopen` + JSON | `src/octop/infra/skills/skillhub_market.py:104` | `src/octop/infra/skills/skillhub_market.py:155`、`:294` | [skillhub-market.md](downstream/skillhub-market.md) |
| 专家/门户市场与联网搜索 | 市场数据、搜索能力探测 | `urlopen` / `httpx` | `src/octop/infra/market/http.py:99` | `src/octop/infra/utils/search_probe.py:100-141` | [skillhub-market.md](downstream/skillhub-market.md) |
| OpenAI / 小米 Mimo / edge-tts | 语音转写与合成 | HTTP 200 / SSE 流 | `src/octop/infra/voice/adapters.py:110`、`:373` | `src/octop/infra/voice/adapters.py:105-108`、`:357-371` | [voice-tencent-cloud.md](downstream/voice-tencent-cloud.md) |
| 腾讯云 ASR / TTS / CVM / Monitor / OAuth | 语音、云资源、临时凭据 | TC3 签名 + `Response.Error` 判定 | `src/octop/infra/voice/adapters.py:190`；`src/octop/infra/cloud/tencent.py:95` | `src/octop/infra/voice/adapters.py:171-177`；`src/octop/infra/cloud/tencent.py:144` | [voice-tencent-cloud.md](downstream/voice-tencent-cloud.md) |
| 云协作对端实例 | 跨实例对话与隧道 | `hello_ack` 握手 + 应用心跳 | `src/octop/infra/bridge/manager.py:1112` | `src/octop/infra/bridge/transport.py:433` | [cloud-bridge.md](downstream/cloud-bridge.md) |
| S3 兼容对象存储 / WebDAV | 远端备份与恢复 | boto3 无异常 / HTTP 2xx | `src/octop/infra/backup/remote/providers/s3.py:106` | `src/octop/infra/backup/remote/providers/webdav.py:184` | [backup-remote.md](downstream/backup-remote.md) |
| Let's Encrypt ACME | HTTPS 证书签发 | `poll_and_finalize` 成功 | `src/octop/infra/setup/tls/acme_issue.py:76` | `src/octop/infra/setup/tls/challenge.py:15` | [tls-acme.md](downstream/tls-acme.md) |
| 重排供应商 | 知识库候选重打分 | `raise_for_status()` + `results[]` | `src/octop/infra/knowledge/rerank.py:113` | `src/octop/infra/knowledge/rerank.py:117-122` | [model-providers-rerank.md](downstream/model-providers-rerank.md) |
| LLM / 记忆 / 浏览器运行时库 | Agent loop、记忆、CDP | 由外部库定义 | `src/octop/infra/agents/manager.py:2268` | 本仓不含请求字典 | [model-providers-rerank.md](downstream/model-providers-rerank.md) |

## 4. 跨仓依赖与传输底座边界

单仓模式，`repo_deps` 为空数组，不存在仓到仓依赖边；上表全部为**仓库外黑盒系统**。传输底座统一的出网口是 `src/octop/infra/utils/ssrf_guard.py:255` (`safe_request`)，其 `httpx.AsyncClient.request` 于 `:280`；但 `urllib`（`src/octop/infra/skills/skillhub_market.py:104`）、`boto3`（`src/octop/infra/backup/remote/providers/s3.py:106`）、`websockets`（`src/octop/infra/bridge/manager.py:1112`）与 `acme`（`src/octop/infra/setup/tls/acme_issue.py:76`）为各自独立的传输通道，不得误认为都经过 `safe_request`。外部黑盒的完整清单与不可见范围见 [认知边界声明](../operations/boundary.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增下游系统：在本页 §3 补一行 → 在 `integrations/downstream/` 独立成篇并展开请求/返回字典表 → 更新 [参数组装映射](topology-and-mapping.md) 与 [错误码字典](../contracts/error-codes.md) → 登记 [认知边界声明](../operations/boundary.md)。
- 修改传输底座行为：改 `src/octop/infra/utils/ssrf_guard.py:255` 后必须逐一复核 §3 全部封装模块的调用点，尤其是未走 `safe_request` 的四类独立通道。
- 调整连接器目录：改 `src/octop/infra/connectors/catalog.json` 的键后同步 `src/octop/infra/connectors/catalog.py:197` (`_parse_entry`) 与 [OAuth 契约](downstream/oauth-mcp.md)。
- 判定覆盖度时用 [源码反向索引](../INDEX.md) 反查每个 `infra/*` 子包是否已有对应字典契约页，避免只登记底座而漏掉业务封装层。
