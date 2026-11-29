---
kind: api-contract
scope: agents-chat-api
status: draft
origin: generated
source_paths: [src/octop/api/routers/agents.py, src/octop/api/routers/chat/ws.py, src/octop/api/routers/experts.py]
symbols: [create_agent, dashboard_chat_ws, list_experts, teams_router, acp_ask]
upstream: [contracts/api-reference.md, INDEX.md]
downstream: [contracts/error-codes.md, contracts/configuration.md]
---

# Agent、对话与团队协作入向接口契约

本组覆盖 Agent 生命周期、专家库与团队、ACP、MCP 代理、聊天历史/分享/轨迹、WebSocket 回合、上传、终端、MBTI 与主动关怀。全部端点经 [API 接入组件](../../architecture/api-service.md) 的 JWT 中间件，逐接口协议见 [入向接口契约全集](../api-reference.md)。

## 1. 公共协议、鉴权与响应包络

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 行级归属 | Agent 路由统一取 `/api/agents/{agent_id}/…`，加载行后校验 `user_id` | `AGENTS.md:226` |
| 流式协议 | WebSocket `/api/agents/{agent_id}/chat/ws` 双向帧；旧 SSE 已退役 | `src/octop/api/routers/chat/ws.py:54`；`docs/architecture.md:96` |
| HITL 续跑 | 仅 `hitl/resume` 仍使用 SSE 流 | `docs/architecture.md:99` |
| 附件落地 | 上传写入 `{workspace}/inbound/`，不走独立上传目录 | `AGENTS.md:240` |
| 错误包络 | `OctopError` 由全局异常处理器统一映射 | `src/octop/api/app.py:86` |

## 2. 全量入向端点索引（本组 112 个）

> 最终路径 = `src/octop/api/app.py:246-332` 挂载表中该模块的前缀 + 下表声明路径；本表逐条列出，不做省略。

| 路由文件 | 行号 | 方法 | 声明路径 | 鉴权级别 | 执行模式 |
|---|---|---|---|---|---|
| `src/octop/api/routers/acp.py:166` | `166` | `GET` | `/acp` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:176` | `176` | `GET` | `/acp/session-modes` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:192` | `192` | `PUT` | `/acp` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:206` | `206` | `POST` | `/acp/probe` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:227` | `227` | `POST` | `/acp/ask` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:245` | `245` | `POST` | `/acp/install` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:266` | `266` | `GET` | `/acp/{runner_name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:279` | `279` | `PUT` | `/acp/{runner_name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:298` | `298` | `DELETE` | `/acp/{runner_name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:315` | `315` | `GET` | `/agents/{agent_id}/acp` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:328` | `328` | `PUT` | `/agents/{agent_id}/acp` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:347` | `347` | `PUT` | `/agents/{agent_id}/acp/tool` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:362` | `362` | `GET` | `/agents/{agent_id}/acp/{runner_name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:373` | `373` | `PUT` | `/agents/{agent_id}/acp/{runner_name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/acp.py:385` | `385` | `DELETE` | `/agents/{agent_id}/acp/{runner_name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:77` | `77` | `GET` | `/agents/{agent_id}/memory/strong` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:98` | `98` | `PUT` | `/agents/{agent_id}/memory/strong` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:118` | `118` | `GET` | `/agents/{agent_id}/memory/user` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:139` | `139` | `PUT` | `/agents/{agent_id}/memory/user` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:170` | `170` | `POST` | `/agents/{agent_id}/memory/manual-review` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:187` | `187` | `GET` | `/agents/{agent_id}/memory/manual-review` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:255` | `255` | `GET` | `/agents/{agent_id}/heartbeat-config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:273` | `273` | `PUT` | `/agents/{agent_id}/heartbeat-config` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:308` | `308` | `GET` | `/agents/{agent_id}/memory/daily` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:348` | `348` | `GET` | `/agents/{agent_id}/memory/daily/{filename}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_files.py:366` | `366` | `DELETE` | `/agents/{agent_id}/memory/daily/{filename}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_mcp.py:33` | `33` | `POST` | `/mcp/agents` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_mcp.py:68` | `68` | `GET` | `/mcp/agents` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_mcp.py:89` | `89` | `DELETE` | `/mcp/agents` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_tools.py:183` | `183` | `GET` | `/{agent_id}/tool-settings` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_tools.py:251` | `251` | `PUT` | `/{agent_id}/tool-settings` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agent_tools.py:286` | `286` | `PATCH` | `/{agent_id}/tool-settings/{tool_name}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:266` | `266` | `GET` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:346` | `346` | `POST` | `` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:414` | `414` | `POST` | `/{agent_id}/read` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:432` | `432` | `GET` | `/{agent_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:456` | `456` | `PATCH` | `/{agent_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:532` | `532` | `DELETE` | `/{agent_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:547` | `547` | `POST` | `/{agent_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:571` | `571` | `GET` | `/{agent_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:590` | `590` | `DELETE` | `/{agent_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:604` | `604` | `POST` | `/{agent_id}/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:619` | `619` | `POST` | `/{agent_id}/stop` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:634` | `634` | `POST` | `/{agent_id}/reload` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/agents.py:649` | `649` | `GET` | `/{agent_id}/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:223` | `223` | `GET` | `/agents/{agent_id}/threads` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:302` | `302` | `GET` | `/agents/{agent_id}/history-migration/status` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:318` | `318` | `POST` | `/agents/{agent_id}/history-migration/start` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:370` | `370` | `POST` | `/agents/{agent_id}/threads` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:412` | `412` | `GET` | `/agents/{agent_id}/threads/{thread_id}/context-usage` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:453` | `453` | `GET` | `/agents/{agent_id}/threads/{thread_id}/history` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:545` | `545` | `POST` | `/agents/{agent_id}/threads/{thread_id}/read` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:563` | `563` | `POST` | `/agents/{agent_id}/threads/{thread_id}/cancel` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:595` | `595` | `POST` | `/agents/{agent_id}/threads/{thread_id}/fork` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:635` | `635` | `PATCH` | `/agents/{agent_id}/session` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:654` | `654` | `PATCH` | `/agents/{agent_id}/threads/{thread_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/history.py:779` | `779` | `DELETE` | `/agents/{agent_id}/threads/{thread_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/notify_ws.py:23` | `23` | `WEBSOCKET` | `/notifications/ws` | JWT + 行级归属 | WebSocket 双向流 |
| `src/octop/api/routers/chat/routes.py:42` | `42` | `GET` | `/agents/{agent_id}/chat/welcome` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/routes.py:227` | `227` | `POST` | `/agents/{agent_id}/chat/hitl/resume` | JWT + 行级归属 | SSE 流 |
| `src/octop/api/routers/chat/routes.py:296` | `296` | `POST` | `/agents/{agent_id}/chat/polish` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/share.py:266` | `266` | `GET` | `/agents/{agent_id}/threads/{thread_id}/share` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/share.py:285` | `285` | `POST` | `/agents/{agent_id}/threads/{thread_id}/share` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/share.py:321` | `321` | `DELETE` | `/agents/{agent_id}/threads/{thread_id}/share` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/share.py:338` | `338` | `GET` | `/shares/{share_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/trajectory.py:239` | `239` | `GET` | `/agents/{agent_id}/threads/{thread_id}/trajectory` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/trajectory.py:286` | `286` | `GET` | `/agents/{agent_id}/threads/{thread_id}/trajectory/events/{event_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/trajectory.py:307` | `307` | `GET` | `/agents/{agent_id}/threads/{thread_id}/trajectory/metrics` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/trajectory.py:326` | `326` | `GET` | `/agents/{agent_id}/threads/{thread_id}/trajectory/stream` | JWT + 行级归属 | SSE 流 |
| `src/octop/api/routers/chat/trajectory.py:366` | `366` | `GET` | `/agents/{agent_id}/threads/{thread_id}/trajectory/export` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/chat/ws.py:54` | `54` | `WEBSOCKET` | `/agents/{agent_id}/chat/ws` | JWT + 行级归属 | WebSocket 双向流 |
| `src/octop/api/routers/experts.py:586` | `586` | `GET` | `/experts/published` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:598` | `598` | `GET` | `/experts/published/{expert_id}/avatar` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:616` | `616` | `GET` | `/experts/published/{expert_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:658` | `658` | `POST` | `/agents/{agent_id}/publish-expert` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:695` | `695` | `POST` | `/experts/published/{expert_id}/refresh` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:739` | `739` | `DELETE` | `/experts/published/{expert_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:755` | `755` | `POST` | `/experts/published/{expert_id}/install` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:824` | `824` | `GET` | `/experts` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:835` | `835` | `GET` | `/experts/hub` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:868` | `868` | `GET` | `/experts/hub/{slug}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:896` | `896` | `POST` | `/experts/hub/{slug}/install` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:996` | `996` | `GET` | `/experts/default-prompt-files` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:1022` | `1022` | `GET` | `/experts/{expert_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/experts.py:1035` | `1035` | `POST` | `/agents/from-expert/{expert_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/managed.py:133` | `133` | `GET` | `/managed-agents/template` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/managed.py:141` | `141` | `POST` | `/managed-agents` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/mbti.py:155` | `155` | `GET` | `/current` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/mbti.py:178` | `178` | `GET` | `/types` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/mbti.py:191` | `191` | `GET` | `/types/{code}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/mbti.py:208` | `208` | `GET` | `/preview/{code}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/mbti.py:593` | `593` | `GET` | `/test/questions` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/mbti.py:680` | `680` | `POST` | `/test/submit` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/mbti.py:746` | `746` | `POST` | `/apply` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/proactive_care.py:97` | `97` | `GET` | `/agents/{agent_id}/proactive-care` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/proactive_care.py:112` | `112` | `PUT` | `/agents/{agent_id}/proactive-care` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/slash.py:40` | `40` | `GET` | `/slash/commands` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/subagents.py:103` | `103` | `GET` | `/subagent-catalog/divisions` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/subagents.py:112` | `112` | `GET` | `/subagent-catalog` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/subagents.py:134` | `134` | `GET` | `/subagent-catalog/{slug}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/subagents.py:155` | `155` | `GET` | `/agents/{agent_id}/subagents` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/subagents.py:168` | `168` | `POST` | `/agents/{agent_id}/subagents/install` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/teams.py:113` | `113` | `GET` | `/teams` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/teams.py:122` | `122` | `POST` | `/teams` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/teams.py:169` | `169` | `GET` | `/teams/template` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/teams.py:186` | `186` | `GET` | `/teams/{team_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/teams.py:196` | `196` | `PATCH` | `/teams/{team_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/teams.py:246` | `246` | `DELETE` | `/teams/{team_id}` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/terminal.py:445` | `445` | `GET` | `/agents/{agent_id}/terminal/context` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/terminal.py:500` | `500` | `WEBSOCKET` | `/agents/{agent_id}/terminal/ws` | JWT + 行级归属 | WebSocket 双向流 |
| `src/octop/api/routers/text_assist.py:46` | `46` | `POST` | `/text/assist` | JWT + 行级归属 | 同步 JSON |
| `src/octop/api/routers/uploads.py:59` | `59` | `POST` | `/agents/{agent_id}/upload` | JWT + 行级归属 | 同步 JSON |

## 3. 分组执行特征与边界

`src/octop/api/routers/agents.py:266` 列表、`:346` 创建、`:432` 详情、`:456` 更新、`:532` 删除构成资源 CRUD；`:547`、`:571`、`:590` 为头像读写删。对话主链路只有一个流式入口 `src/octop/api/routers/chat/ws.py:54`，CLI 与 IM 入口汇聚到同一 `GlobalProcessor`（`src/octop/infra/gateway/process/processor.py:906`）。`src/octop/api/routers/chat/routes.py:299` 的 `polish_prompt` 标记 `deprecated=True`，是文本助手的兼容别名，详见 [高危雷区](../../operations/pitfalls-and-adr.md)。

## 4. 错误分支与包络

| 错误码 | 状态码 | 精确触发条件 | 产出位置（`路径:行号`） |
|---|---|---|---|
| `AGENT_NOT_FOUND` | `404` | agent_id 不存在 | `src/octop/infra/errors.py:39` |
| `AGENT_NOT_RUNNING` | `409` | 未启动即调用 | `src/octop/infra/errors.py:42` |
| `THREAD_TURN_ACTIVE` | `409` | 同一线程并发回合 | `src/octop/infra/errors.py:44` |
| `AGENT_BUSY` | `409` | 运行时不可服务 | `src/octop/infra/errors.py:47` |
| `ATTACHMENT_TOO_LARGE` | `413` | 超过 `max_upload_mb` | `src/octop/infra/errors.py:99` |

全量错误码与 HTTP 状态映射字典见 [错误码字典](../error-codes.md)，环境变量与开关见 [配置手册](../configuration.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增 Agent 端点：改 `src/octop/api/routers/agents.py` 请求模型 → 在 `src/octop/api/app.py:264` 确认挂载前缀 → 补 `src/octop/api/openapi_meta.py` 标签 → 更新 [入向接口契约全集](../api-reference.md)。
2. 修改 WebSocket 帧协议：同步 `src/octop/api/routers/chat/ws.py:97` (`send_frame`) 与仪表盘帧解析器，详见 [对话轮次流程](../../business/wf-chat-turn.md)。
3. 工作区文件读写一律走外部库 `BackendWorkspace`，禁止在路由内用 `Path.write_text`（`AGENTS.md:228`）。
4. 必跑回归：`uv run pytest tests/unit/agents tests/integration -q`，流式链路另核 [Agent 运行时](../../architecture/agent-runtime.md) 的状态机。

本组共 112 个端点，覆盖 21 个路由模块；任何路径或方法变更都必须同步 [入向接口契约全集](../api-reference.md) 的总表与 [源码反向索引](../../INDEX.md)。
