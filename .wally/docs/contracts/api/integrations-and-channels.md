---
kind: api-contract
scope: integrations-channels-api
status: draft
origin: generated
source_paths: [src/octop/api/routers/connectors.py, src/octop/api/routers/channels.py, src/octop/api/routers/cron.py]
symbols: [connectors_router, channels_router, cron_router, providers_router, bridge_router]
upstream: [contracts/api-reference.md, INDEX.md]
downstream: [contracts/error-codes.md, contracts/configuration.md]
---

# 连接器、通道、定时与供应商入向接口契约

本组覆盖连接器 OAuth/MCP、IM 通道、云协作桥接、腾讯云、定时任务、模型/语音供应商、技能包与插件、更新与用量。`connectors.py` 34 个、`channels.py` 27 个、`bridge.py` 22 个端点为本组最密集模块。协议总表见 [入向接口契约全集](../api-reference.md)，出向字典见 [上下游集成总览](../../integrations/index.md)。

## 1. 公共协议、鉴权与响应包络

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| OAuth 回调免登 | `/api/connectors/oauth/callback` 必须在 JWT 豁免前缀表中 | `src/octop/api/deps.py:41` |
| SSRF 守卫 | `OCTOP_SSRF_ALLOWLIST`、`OCTOP_SSRF_ALLOW_HTTP` 控制出网白名单 | `src/octop/infra/utils/ssrf_guard.py:39`、`:40` |
| Cron 触发器 | `cron` / `date` / `interval` 三类，时区取 `config.default_timezone` | `src/octop/infra/cron/trigger.py:9-12`；`src/octop/infra/server.py:592` |
| 供应商凭据 | `providers.api_key` 与 `voice_providers.api_key` 加密/脱敏处理 | `src/octop/infra/db/migrations/001_initial.sql:57`、`:72` |
| 错误包络 | `OctopError.to_envelope(locale)` 统一本地化 | `src/octop/api/app.py:100` |

## 2. 全量入向端点索引（本组 220 个）

> 最终路径 = `src/octop/api/app.py:246-332` 挂载表中该模块的前缀 + 下表声明路径；本表逐条列出，不做省略。

| 路由文件 | 行号 | 方法 | 声明路径 | 鉴权级别 | 执行模式 |
|---|---|---|---|---|---|
| `src/octop/api/routers/bridge.py:181` | `181` | `POST` | `/bridge/probe` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:203` | `203` | `POST` | `/bridge/connections/{connection_id}/probe` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:227` | `227` | `GET` | `/bridge/connections` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:237` | `237` | `POST` | `/bridge/connections` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:276` | `276` | `GET` | `/bridge/connections/{connection_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:287` | `287` | `POST` | `/bridge/connections/{connection_id}/connect` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:301` | `301` | `POST` | `/bridge/connections/{connection_id}/disconnect` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:366` | `366` | `PATCH` | `/bridge/connections/{connection_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:428` | `428` | `DELETE` | `/bridge/connections/{connection_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:446` | `446` | `POST` | `/bridge/connections/{connection_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:472` | `472` | `GET` | `/bridge/connections/{connection_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:485` | `485` | `DELETE` | `/bridge/connections/{connection_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:501` | `501` | `GET` | `/bridge/connections/{connection_id}/agents` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:516` | `516` | `GET` | `/bridge/connections/{connection_id}/providers/resolved` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:532` | `532` | `GET` | `/bridge/connections/{connection_id}/providers/active-model` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:550` | `550` | `GET` | `/bridge/connections/{connection_id}/knowledge-bases` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:566` | `566` | `GET` | `/bridge/connections/{connection_id}/knowledge-bases/capability` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:584` | `584` | `GET` | `/bridge/connections/{connection_id}/browser/env-status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:602` | `602` | `GET` | `/bridge/connections/{connection_id}/browser/harness-sessions` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:625` | `625` | `POST` | `/bridge/connections/{connection_id}/browser/sessions/{session_id}/handoff` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/bridge.py:650` | `650` | `WEBSOCKET` | `/bridge/connections/{connection_id}/browser-stream/ws` | JWT + 行级归属 | WebSocket 双向流 |
| `src/octop/api/routers/bridge.py:740` | `740` | `WEBSOCKET` | `/bridge/ws` | JWT + 行级归属 | WebSocket 双向流 |
| `src/octop/api/routers/channels.py:189` | `189` | `GET` | `/channels/plugin-kinds` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:204` | `204` | `GET` | `/agents/{agent_id}/channels` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:219` | `219` | `POST` | `/agents/{agent_id}/channels` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:246` | `246` | `GET` | `/agents/{agent_id}/channels/{channel_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:264` | `264` | `PATCH` | `/agents/{agent_id}/channels/{channel_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:298` | `298` | `DELETE` | `/agents/{agent_id}/channels/{channel_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:313` | `313` | `POST` | `/agents/{agent_id}/channels/{channel_id}/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:335` | `335` | `POST` | `/agents/{agent_id}/channels/probe` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:562` | `562` | `POST` | `/agents/{agent_id}/channels/dingtalk/qrcode/generate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:604` | `604` | `POST` | `/agents/{agent_id}/channels/dingtalk/qrcode/poll` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:707` | `707` | `POST` | `/agents/{agent_id}/channels/wecom/qrcode/generate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:725` | `725` | `POST` | `/agents/{agent_id}/channels/wecom/qrcode/poll` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:748` | `748` | `POST` | `/agents/{agent_id}/channels/qq/qrcode/generate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:769` | `769` | `POST` | `/agents/{agent_id}/channels/qq/qrcode/poll` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:808` | `808` | `POST` | `/agents/{agent_id}/channels/weixin/qrcode/generate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:834` | `834` | `POST` | `/agents/{agent_id}/channels/weixin/qrcode/poll` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:889` | `889` | `POST` | `/agents/{agent_id}/channels/feishu/bot-creator/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:945` | `945` | `POST` | `/agents/{agent_id}/channels/feishu/bot-creator/poll` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:999` | `999` | `POST` | `/agents/{agent_id}/channels/feishu/bot-creator/stop` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:1037` | `1037` | `POST` | `/agents/{agent_id}/channels/yuanbao/bot-creator/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:1094` | `1094` | `POST` | `/agents/{agent_id}/channels/yuanbao/bot-creator/poll` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:1159` | `1159` | `POST` | `/agents/{agent_id}/channels/yuanbao/bot-creator/stop` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:1185` | `1185` | `POST` | `/agents/{agent_id}/channels/whatsapp/qrcode/generate` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:1211` | `1211` | `POST` | `/agents/{agent_id}/channels/whatsapp/qrcode/poll` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:1246` | `1246` | `GET` | `/channels/webhook/whatsapp/{channel_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:1267` | `1267` | `POST` | `/channels/webhook/whatsapp/{channel_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/channels.py:1302` | `1302` | `POST` | `/channels/webhook/slack/{channel_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:94` | `94` | `GET` | `/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:127` | `127` | `POST` | `/authorize` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:137` | `137` | `POST` | `/callback` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:168` | `168` | `POST` | `/refresh` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:194` | `194` | `DELETE` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:202` | `202` | `GET` | `/regions` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:218` | `218` | `GET` | `/instances` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:247` | `247` | `GET` | `/metrics` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:276` | `276` | `POST` | `/metrics/batch` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:300` | `300` | `POST` | `/metrics/cluster-trend` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:331` | `331` | `POST` | `/action` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cloud.py:353` | `353` | `POST` | `/import-from-tccli` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:701` | `701` | `GET` | `/connectors/catalog` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:720` | `720` | `GET` | `/connectors/weknora/detect-local` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:729` | `729` | `GET` | `/connector-instances` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:758` | `758` | `GET` | `/connectors/custom-mcp` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:768` | `768` | `PUT` | `/connectors/custom-mcp` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:803` | `803` | `PATCH` | `/connectors/custom-mcp/servers/{server_name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:837` | `837` | `POST` | `/connectors/custom-mcp/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:884` | `884` | `POST` | `/connectors/custom-mcp/servers/{server_name}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:915` | `915` | `DELETE` | `/connectors/custom-mcp/servers/{server_name}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:937` | `937` | `GET` | `/connectors/custom-mcp/avatars/{avatar_key}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:954` | `954` | `GET` | `/connector-instances/{instance_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:989` | `989` | `POST` | `/connector-instances` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1075` | `1075` | `PATCH` | `/connector-instances/{instance_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1217` | `1217` | `DELETE` | `/connector-instances/{instance_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1300` | `1300` | `POST` | `/connector-instances/{instance_id}/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1347` | `1347` | `POST` | `/connectors/test-credentials` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1387` | `1387` | `GET` | `/connectors/{kind}/cli-status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1408` | `1408` | `POST` | `/connectors/{kind}/install-cli` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1429` | `1429` | `POST` | `/connectors/feishu-cli/user-auth/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1456` | `1456` | `POST` | `/connectors/feishu-cli/user-auth/complete` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1488` | `1488` | `POST` | `/connector-instances/{instance_id}/agently-auth/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1509` | `1509` | `GET` | `/connector-instances/{instance_id}/agently-auth/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1533` | `1533` | `POST` | `/connector-instances/{instance_id}/agently-auth/logout` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1556` | `1556` | `POST` | `/connector-instances/{instance_id}/agently-auth/refresh` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1577` | `1577` | `POST` | `/connector-instances/{instance_id}/feishu-user-auth/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1598` | `1598` | `POST` | `/connector-instances/{instance_id}/feishu-user-auth/complete` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1626` | `1626` | `POST` | `/connector-instances/{instance_id}/refresh` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1644` | `1644` | `GET` | `/connectors/auth/{kind}/info` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1661` | `1661` | `GET` | `/connectors/auth/{kind}/authorize-url` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1675` | `1675` | `POST` | `/connectors/auth/{kind}/exchange-code` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1706` | `1706` | `POST` | `/connectors/oauth/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1725` | `1725` | `POST` | `/connectors/oauth/{kind}/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1743` | `1743` | `GET` | `/connectors/oauth/callback` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/connectors.py:1892` | `1892` | `GET` | `/connectors/oauth/pending/{state_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cron.py:82` | `82` | `GET` | `/cron/settings` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cron.py:91` | `91` | `GET` | `/agents/{agent_id}/cron/examples` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cron.py:113` | `113` | `GET` | `/agents/{agent_id}/cron` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cron.py:129` | `129` | `POST` | `/agents/{agent_id}/cron` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cron.py:177` | `177` | `GET` | `/agents/{agent_id}/cron/{cron_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cron.py:193` | `193` | `PATCH` | `/agents/{agent_id}/cron/{cron_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cron.py:269` | `269` | `DELETE` | `/agents/{agent_id}/cron/{cron_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/cron.py:286` | `286` | `POST` | `/agents/{agent_id}/cron/{cron_id}/run-now` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/envs.py:73` | `73` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/envs.py:82` | `82` | `PUT` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/envs.py:119` | `119` | `DELETE` | `/{key}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/media_generation.py:118` | `118` | `GET` | `/presets` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/media_generation.py:139` | `139` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/media_generation.py:155` | `155` | `PUT` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/media_generation.py:178` | `178` | `POST` | `/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/ollama_models.py:73` | `73` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/ollama_models.py:148` | `148` | `POST` | `/download` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/ollama_models.py:214` | `214` | `GET` | `/download-status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/ollama_models.py:227` | `227` | `DELETE` | `/download/{task_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/ollama_models.py:245` | `245` | `DELETE` | `/{name:path}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/ollama_models.py:319` | `319` | `GET` | `/service` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/ollama_models.py:339` | `339` | `PUT` | `/service` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/onnx_models.py:82` | `82` | `GET` | `/catalog` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/onnx_models.py:97` | `97` | `GET` | `/models/{model_name:path}/meta` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/onnx_models.py:113` | `113` | `GET` | `/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/onnx_models.py:121` | `121` | `PUT` | `/config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/onnx_models.py:164` | `164` | `POST` | `/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/onnx_models.py:183` | `183` | `POST` | `/download` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/onnx_models.py:197` | `197` | `GET` | `/download-status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/onnx_models.py:204` | `204` | `DELETE` | `/local/{model_name:path}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:104` | `104` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:114` | `114` | `POST` | `/reload` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:143` | `143` | `POST` | `/install` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:172` | `172` | `POST` | `/upload` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:224` | `224` | `GET` | `/market` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:235` | `235` | `POST` | `/market/{plugin_id}/install` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:283` | `283` | `GET` | `/market/{plugin_id}/ui/{file_path:path}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:332` | `332` | `PATCH` | `/{plugin_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:372` | `372` | `DELETE` | `/{plugin_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:388` | `388` | `GET` | `/{plugin_id}/ui/{file_path:path}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:475` | `475` | `GET` | `/agents/{agent_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:490` | `490` | `PATCH` | `/agents/{agent_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:524` | `524` | `GET` | `/agents/{agent_id}/tools` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/plugins.py:575` | `575` | `PATCH` | `/agents/{agent_id}/tools` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:349` | `349` | `GET` | `/presets` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:357` | `357` | `GET` | `/resolved` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:379` | `379` | `GET` | `/active-model` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:389` | `389` | `PUT` | `/active-model` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:402` | `402` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:437` | `437` | `GET` | `/magpie/discovery` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:458` | `458` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:469` | `469` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:504` | `504` | `PATCH` | `/{provider_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:534` | `534` | `DELETE` | `/{provider_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:566` | `566` | `POST` | `/test-draft` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:605` | `605` | `POST` | `/fetch-models` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:685` | `685` | `POST` | `/codex-oauth/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:724` | `724` | `GET` | `/codex-oauth/pending/{state_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:743` | `743` | `DELETE` | `/codex-oauth` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/providers.py:760` | `760` | `POST` | `/{provider_id}/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:372` | `372` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:402` | `402` | `GET` | `/hub/search` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:423` | `423` | `GET` | `/hub/rankings` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:446` | `446` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:491` | `491` | `POST` | `/from-skillhub` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:522` | `522` | `GET` | `/{package_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:548` | `548` | `PATCH` | `/{package_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:613` | `613` | `DELETE` | `/{package_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:634` | `634` | `POST` | `/{package_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:666` | `666` | `GET` | `/{package_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:681` | `681` | `DELETE` | `/{package_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:702` | `702` | `GET` | `/{package_id}/skills` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:715` | `715` | `GET` | `/{package_id}/skills/{slug}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:732` | `732` | `GET` | `/{package_id}/skills/{slug}/tree` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:751` | `751` | `GET` | `/{package_id}/skills/{slug}/file` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:771` | `771` | `GET` | `/{package_id}/skills/{slug}/download` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:812` | `812` | `GET` | `/{package_id}/export` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:846` | `846` | `POST` | `/{package_id}/skills` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:874` | `874` | `PUT` | `/{package_id}/skills/{slug}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:909` | `909` | `DELETE` | `/{package_id}/skills/{slug}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:964` | `964` | `POST` | `/{package_id}/skills/import` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skill_packages.py:1044` | `1044` | `POST` | `/{package_id}/skills/hub/install` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:250` | `250` | `GET` | `/agents/{agent_id}/skills` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:289` | `289` | `GET` | `/agents/{agent_id}/skill-packages` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:322` | `322` | `PUT` | `/agents/{agent_id}/skill-packages` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:391` | `391` | `POST` | `/agents/{agent_id}/skill-packages/{package_id}/copy` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:451` | `451` | `POST` | `/agents/{agent_id}/skills/{name}/push-to-package` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:493` | `493` | `GET` | `/agents/{agent_id}/skills/{name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:531` | `531` | `GET` | `/agents/{agent_id}/skills/{name}/export` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:570` | `570` | `POST` | `/agents/{agent_id}/skills/export` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:672` | `672` | `POST` | `/agents/{agent_id}/skills` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:717` | `717` | `PUT` | `/agents/{agent_id}/skills/{name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:812` | `812` | `POST` | `/agents/{agent_id}/skills/copy` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:851` | `851` | `POST` | `/agents/{agent_id}/skills/import` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:942` | `942` | `DELETE` | `/agents/{agent_id}/skills/{name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:1006` | `1006` | `POST` | `/agents/{agent_id}/skills/{name}/enable` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:1022` | `1022` | `POST` | `/agents/{agent_id}/skills/{name}/disable` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:1091` | `1091` | `GET` | `/skills/hub/search` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:1101` | `1101` | `GET` | `/skills/hub/rankings` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:1110` | `1110` | `GET` | `/agents/{agent_id}/skills/hub/search` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:1128` | `1128` | `GET` | `/agents/{agent_id}/skills/hub/rankings` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/skills.py:1149` | `1149` | `POST` | `/agents/{agent_id}/skills/hub/install` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/update.py:193` | `193` | `GET` | `/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/update.py:212` | `212` | `POST` | `/check` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/update.py:240` | `240` | `PATCH` | `/settings` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/update.py:331` | `331` | `POST` | `/upgrade` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/update.py:370` | `370` | `GET` | `/progress` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/update.py:450` | `450` | `POST` | `/restart` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/usage.py:268` | `268` | `GET` | `/usage/summary` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/usage.py:291` | `291` | `GET` | `/usage/export.xlsx` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/usage.py:320` | `320` | `GET` | `/usage/summary` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/usage.py:345` | `345` | `GET` | `/usage/export.xlsx` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:135` | `135` | `GET` | `/presets` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:140` | `140` | `GET` | `/providers` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:149` | `149` | `GET` | `/active` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:157` | `157` | `PUT` | `/active` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:168` | `168` | `POST` | `/stt` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:189` | `189` | `POST` | `/tts` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:277` | `277` | `WEBSOCKET` | `/stt-stream` | JWT + 行级归属 | WebSocket 双向流 |
| `src/octop/api/routers/voice.py:356` | `356` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:364` | `364` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:389` | `389` | `PATCH` | `/{provider_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:415` | `415` | `DELETE` | `/{provider_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:434` | `434` | `POST` | `/{provider_id}/test` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/voice.py:447` | `447` | `POST` | `/test-configuration` | JWT + 行级归属 | 同步 JSON |

## 3. 分组执行特征与边界

连接器回调 `src/octop/api/routers/connectors.py:1746` 读取 `code`、`:1747` 读取 `state`，`:1792` 调用 `exchange_oauth_code`，完整字典见 [OAuth 与 MCP 契约](../../integrations/downstream/oauth-mcp.md)。技能包与技能市场端点把 `slug` 透传给 `src/octop/infra/skills/skillhub_market.py:294`。`cron` 端点写入 `cron_jobs` 行后由 `src/octop/infra/cron/manager.py:117` 的 `reload_from_db` 重建调度器，详见 [定时投递流程](../../business/wf-cron-delivery.md)。

## 4. 错误分支与包络

| 错误码 | 状态码 | 精确触发条件 | 产出位置（`路径:行号`） |
|---|---|---|---|
| `CONNECTOR_NOT_FOUND` | `404` | 目录无此连接器 | `src/octop/infra/errors.py:70` |
| `CONNECTOR_MCP_HTTPS_REQUIRED` | `400` | MCP URL 非 HTTPS | `src/octop/infra/errors.py:75` |
| `CHANNEL_KIND_UNSUPPORTED` | `400` | 通道类型不支持 | `src/octop/infra/errors.py:66` |
| `CRON_TRIGGER_INVALID` | `400` | 调度表达式非法 | `src/octop/infra/errors.py:94` |
| `SKILLHUB_SSL_FAILED` | `502` | 市场 SSL 握手失败 | `src/octop/infra/errors.py:132` |

全量错误码与 HTTP 状态映射字典见 [错误码字典](../error-codes.md)，环境变量与开关见 [配置手册](../configuration.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增连接器端点：改 `src/octop/api/routers/connectors.py` → 同步 `src/octop/infra/connectors/catalog.py:197` 的目录解析 → 更新 [OAuth 契约](../../integrations/downstream/oauth-mcp.md) 与 [参数组装映射](../../integrations/topology-and-mapping.md)。
2. 调整 OAuth 回调路径：必须同步 `src/octop/api/deps.py:41` 的免登前缀，否则第三方回调返回 401。
3. 新增 Cron 类型：改 `src/octop/infra/cron/task_type.py:9`、`:18` → 补 `src/octop/infra/cron/delivery.py:114-119` 分发分支 → 对齐 DDL 的 `CHECK`（`src/octop/infra/db/migrations/001_initial.sql:106`）。
4. 必跑回归：`uv run pytest tests/unit/connectors tests/unit/cron tests/unit/gateway -q`，配置项对照 [配置手册](../configuration.md)。

本组共 220 个端点，覆盖 16 个路由模块；任何路径或方法变更都必须同步 [入向接口契约全集](../api-reference.md) 的总表与 [源码反向索引](../../INDEX.md)。
