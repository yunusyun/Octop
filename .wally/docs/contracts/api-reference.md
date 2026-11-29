---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop/api/app.py, src/octop/api/deps.py, src/octop/api/openapi_meta.py, src/octop/api/routers/health.py, src/octop/infra/errors.py, src/octop/cli/main.py, src/octop/cli/registry.py, pyproject.toml]
symbols: [build_app, _mount_routers, get_server, current_user, require_admin, is_jwt_exempt_path, health, _LazyCLI, COMMANDS]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [contracts/api/auth-and-users.md, contracts/api/agents-and-chat.md, contracts/api/knowledge-and-memory.md, contracts/api/integrations-and-channels.md, contracts/api/admin-system-workspace.md, contracts/error-codes.md, integrations/topology-and-mapping.md]
---

# 入向接口契约全集（Inbound API / RPC / MCP / CLI Reference）

本仓对外暴露三类入向接口：FastAPI HTTP/WebSocket 路由、内部 MCP JSON-RPC 网关、Click CLI 命令树。全仓共 **684 个 HTTP/WS 端点**，分布于 `src/octop/api/routers/` 的 88 个含端点模块；因总数超过 20，本页保留公共协议与全量路由总表，逐接口字典按业务组拆到 `contracts/api/` 的 5 个子页，本页不做省略。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 应用工厂与路由注册 | `build_app(server)` 装配 FastAPI，`_mount_routers` 批量挂载 | `src/octop/api/app.py:110`、`:81`、挂载表 `:246-332` |
| 统一路由前缀 | 绝大多数模块挂 `/api`，少数挂 `/api/auth`、`/api/agents`、`/api/admin` 等专属前缀 | `src/octop/api/app.py:249-330` |
| 认证凭据提取 | `Authorization: Bearer` 或查询参数 `access_token`；滑动续期回写 `X-Octop-Access-Token` | `src/octop/api/deps.py:112`、`:117-120`、`:170` |
| 免登白名单 | `_JWT_EXEMPT_PREFIXES`（`:41-53`）与 `_JWT_EXEMPT_EXACT`（`:54-81`）两张表 | `src/octop/api/deps.py:41`、`:54`、`:84`、`:91` |
| 管理员判定 | `require_admin` 检查 `user.is_admin`，否则 `FORBIDDEN` | `src/octop/api/deps.py:275`、`:279-280` |
| 标准成功/错误包络 | `OctopError.to_envelope(locale)` 产出 `{"error": {"code", "message", "details"}}` | `src/octop/infra/errors.py:417`；`src/octop/api/app.py:100` |
| 未捕获异常 | 统一映射 `ErrorCode.INTERNAL_ERROR`（HTTP 500） | `src/octop/api/app.py:102-107` |
| 交互式文档 | `enable_api_docs` 为真时挂 Scalar `/api/docs` 与 `/api/openapi.json` | `src/octop/api/app.py:122`、`:350-357`；`src/octop/api/openapi_meta.py` |
| 健康检查 | 唯一完全豁免的业务探针 `GET /api/health` | `src/octop/api/routers/health.py:14`；`src/octop/api/deps.py:55` |
| CLI 入口 | wheel 脚本 `octop = "octop.cli.main:cli"`；懒加载命令组 `_LazyCLI` | `pyproject.toml:111`；`src/octop/cli/main.py:57`、`:83` |

## 2. 全量入向接口路由总表（Master Inbound Inventory）

| 分组 | 挂载前缀（代表） | 路由模块数 | 端点数 | 鉴权级别 | 执行模式 | 逐接口字典 |
|---|---|---|---|---|---|---|
| 认证、用户与首装 | `/api/auth`、`/api/users`、`/api/setup`、`/api/health` | 14 | 97 | 匿名白名单 + JWT + 管理员 | 同步 JSON | [auth-and-users.md](api/auth-and-users.md) |
| Agent、对话与团队 | `/api/agents`、`/api`（chat/slash/acp 等） | 21 | 112 | JWT + 行级归属 | 同步 JSON / WebSocket 双向流 / SSE | [agents-and-chat.md](api/agents-and-chat.md) |
| 知识库、记忆与内部 MCP | `/api`（knowledge/memory/internal-mcp） | 11 | 126 | JWT + 能力门禁 + 内部 MCP 免登例外 | 同步 JSON / 流式 | [knowledge-and-memory.md](api/knowledge-and-memory.md) |
| 连接器、通道与供应商 | `/api`（connectors/channels/cron/voice 等） | 16 | 220 | JWT + 归属 + OAuth 回调免登例外 | 同步 JSON / 202 异步 / WebSocket | [integrations-and-channels.md](api/integrations-and-channels.md) |
| 管理、系统与工作区 | `/api/admin`、`/api/filesystem`、`/api/workspace` 等 | 26 | 129 | 管理员 + JWT | 同步 JSON / 流 / 下载 | [admin-system-workspace.md](api/admin-system-workspace.md) |
| **合计** | — | **88** | **684** | — | — | 5 个分组页 |

端点最密的五个模块：`knowledge_bases.py` 38 个（`src/octop/api/routers/knowledge_bases.py:522`）、`connectors.py` 34 个（`src/octop/api/routers/connectors.py:701`）、`channels.py` 27 个（`src/octop/api/routers/channels.py:189`）、`internal_mcp.py` 24 个（`src/octop/api/routers/internal_mcp.py:50`）、`skill_packages.py` 与 `memory.py` 各 22 个（`src/octop/api/routers/skill_packages.py:372`；`src/octop/api/routers/memory.py:352`）。另有 `ollama_download_store.py`、`update_store.py`、`chat/models.py`、`chat/serialize.py`、`chat/sse.py`、`chat/turn.py` 等磁盘上存在但未在 `src/octop/api/app.py:246` 挂载表中注册的辅助模块，属于存储/序列化层而非入向端点，已登记于 [组件技术架构总表](../architecture/index.md)。

## 3. 内部 MCP 网关与 CLI 命令树

### 3.1 MCP JSON-RPC 工具协议

| 维度 | 精确键 | 源码锚点（`路径:行号`） |
|---|---|---|
| 入向包络 | `method`、`id`、`params` | `src/octop/infra/connectors/gateway/protocol.py:21-23` |
| `tools/call` 参数 | `name`、`arguments`、`kwargs` | `src/octop/infra/connectors/gateway/protocol.py:41-45` |
| 返回结果 | `content[{"type":"text","text"}]` 与 `isError` | `src/octop/infra/connectors/gateway/protocol.py:56` |
| 成功/错误包络 | `_ok` 的 `jsonrpc`、`id`、`result`；`_err` 的 `error{code,message}` | `src/octop/infra/connectors/gateway/protocol.py:71`、`:74`、`:77-78` |

### 3.2 CLI 子命令全集（26 项）

| 命令名 | 注册行（`路径:行号`） | 传输层 |
|---|---|---|
| `memory`、`init`、`run`、`service` | `src/octop/cli/registry.py:7-10` | 离线 / 嵌入式 `OctopServer` |
| `config`、`user`、`agent`、`chats`、`channel`、`cron`、`provider`、`models`、`skills`、`admin`、`captcha` | `src/octop/cli/registry.py:15-25` | 离线 / 嵌入式 / 外部 CLI |
| `version`、`completion`、`update`、`clean`、`backup`、`doctor`、`bridge`、`acp`、`plugin`、`cloud`、`migrate` | `src/octop/cli/registry.py:30-40` | 离线 / 桥接 / 外部进程 |

`COMMANDS` 字典定义于 `src/octop/cli/registry.py:6`，每项为「命令名 → 模块路径、属性名、短帮助」三元组；懒加载 `importlib.import_module` 位于 `src/octop/cli/main.py:69`，根选项 `--user`（envvar `OCTOP_USER`，`:93`）、`--agent`（`OCTOP_AGENT`，`:100`）、`--json`（`:107`）。CLI 无 `user login`，信任本地文件系统访问。

## 4. 典型端点精确契约示例

### `[GET] /api/health` — 健康检查

- **入口**：`src/octop/api/routers/health.py:14` (`health`)，挂载于 `src/octop/api/app.py:259`。
- **入参**：无；完全免登，白名单见 `src/octop/api/deps.py:55` 与 `src/octop/api/middleware/setup_lockdown.py:33`。
- **出参**：`200` 就绪状态 JSON（函数体 `src/octop/api/routers/health.py:28-35`）。
- **错误分支**：无业务错误分支；全站未完成时由 `src/octop/api/middleware/setup_lockdown.py:19` 放行 `/api/health/` 前缀。

### `[POST] /api/setup/database` — 绑定控制面数据库

- **入口与编排链**：`src/octop/api/routers/setup.py:359` (`apply_database`) → `src/octop/infra/server.py:460` (`bind_control_plane`) → `:471` (`_open_control_plane`)，关联 [首装向导流程](../business/wf-setup-wizard.md)。
- **入参**：数据库驱动与连接配置（校验见 `src/octop/config.py:366` `parse_database_config`）。
- **错误分支**：`DATABASE_NOT_EMPTY`（`src/octop/infra/errors.py:18`）、`CONFIG_FILE_CORRUPT`（`:185`）。

### `[WS] /api/agents/{agent_id}/chat/ws` — 双向对话流

- **入口与编排链**：`src/octop/api/routers/chat/ws.py:54` → `src/octop/infra/gateway/process/processor.py:906` → `src/octop/infra/agents/manager.py:2245`，关联 [对话轮次流程](../business/wf-chat-turn.md)。
- **入参**：查询参数 `access_token`、路径参数 `agent_id`、双向文本帧。
- **错误分支**：`4001`（缺 token 或认证失败，`src/octop/api/routers/chat/ws.py:63`、`:69`）、`1011`（网关未就绪，`:82`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增路由：在 `src/octop/api/app.py:246` 挂载表注册并选好前缀 → 在 `src/octop/api/openapi_meta.py` 补 tag 与 `summary` → 判断是否加入 `src/octop/api/deps.py:41` 免登表 → 更新对应 `contracts/api/` 分组页与本页 §2 计数。
2. 新增 CLI 命令：在 `src/octop/cli/registry.py:6` 登记三元组 → 在 `src/octop/cli/commands/` 新建模块 → 补 `tests/unit/test_cli_main.py` → 更新本页 §3.2。
3. 修改错误语义：先在 `src/octop/infra/errors.py:13` 定义枚举，再经 `src/octop/api/app.py:86` 映射，禁止在路由内自造错误包络；同步 [错误码字典](error-codes.md)。
4. 修改鉴权头或免登路径：同时核对 `src/octop/api/deps.py:36` 与 `dashboard/src/api/request.ts:29` 的常量，并跑 `uv run pytest tests/unit/api/test_jwt_auth_middleware.py -q`。
5. 端点增减后必须重算本页 §2 的 684 端点总数与 88 模块数，并复核 [源码反向索引](../INDEX.md) 与 `.wiki-meta.json` 的 `fileToDocs` 映射。
