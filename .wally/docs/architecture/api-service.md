---
kind: component
scope: http-api
status: draft
origin: generated
source_paths: [src/octop/api/app.py, src/octop/api/deps.py, src/octop/api/middleware/jwt_auth.py, src/octop/api/middleware/setup_lockdown.py, src/octop/api/middleware/bridge_proxy.py, src/octop/api/openapi_meta.py, src/octop/infra/errors.py, src/octop/api/routers/health.py]
symbols: [build_app, _mount_routers, _install_exception_handlers, get_server, current_user, require_admin, is_jwt_exempt_path, install, health]
upstream: [contracts/api-reference.md, architecture/index.md]
downstream: [architecture/core-engine.md, architecture/data-and-adapter.md, contracts/error-codes.md]
---

# HTTP API 接入组件（FastAPI 服务）

`http-api` 用 FastAPI + uvicorn 暴露统一 `/api` 前缀，负责协议解析、JWT 守门、SSE/WS 流式分发与异常映射；领域规则一律下沉 `infra/`，完整端点见 [`contracts/api-reference.md`](../contracts/api-reference.md)，分层红线见 [`architecture/index.md`](index.md)。

## 1. 请求处理洋葱链（Middleware & Dispatch Call Tree）

```text
Incoming Request (HTTP / WS / SSE)
  ├─ [1. CORS] src/octop/api/app.py:129-139 CORSMiddleware（仅当 cors_origins 非空）
  ├─ [2. setup lockdown] src/octop/api/middleware/setup_lockdown.py:23 未完成时仅放行向导路径
  ├─ [3. JWT gate] src/octop/api/middleware/jwt_auth.py:38-74
  │    ├─ 非 /api/ 或命中 is_jwt_exempt_path -> 放行
  │    ├─ authenticate_request -> request.state.octop_user（失败直接 JSONResponse）
  │    └─ 响应阶段 maybe_sliding_renew_token 注入 X-Octop-Access-Token
  ├─ [4. bridge proxy] src/octop/api/middleware/bridge_proxy.py（位于 JWT 内层，依赖 octop_user）
  ├─ [5. routing] src/octop/api/app.py:81-83 include_router(prefix, tags)
  ├─ [6. validation] Pydantic 请求模型 / Depends(current_user)
  ├─ [7. execution] 协程直出 | StreamingResponse(text/event-stream) | WebSocket | asyncio.to_thread
  └─ [8. error-map] src/octop/api/app.py:86-107 OctopError / Exception 处理器
```

中间件顺序要点：Starlette 后加的先执行，`bridge_proxy` 必须装在 `jwt_auth` 之后才能读到 `request.state.octop_user`（`src/octop/api/app.py:143-147` 注释明确）。

## 2. 路由分组与并发执行模型表

| 路由组前缀 | 端点数（源码计数） | 鉴权依赖 | 并发/IO 模型 | 下游模块 |
|---|---|---|---|---|
| `/api/auth`、`/api/auth/*`（MFA/OIDC/OAuth/LDAP/设备） | 见分组页 | `is_jwt_exempt_path` 白名单 + `current_user` | 同步 + `to_thread` 卸载 argon2 校验 | `infra/users`、`infra/auth` |
| `/api/agents`、`/api`（agent_tools/acp/agent_mcp） | 13（agents.py） | `current_user` + `_assert_agent_owner` | 直出 / 204；启动停止走 `await registry.*` | `infra/agents/manager.py` |
| `/api`（chat、slash、uploads） | 见分组页 | `current_user` + 归属校验 | `StreamingResponse("text/event-stream")`、WebSocket、SSE 增量日志 | [`core-engine.md`](core-engine.md) |
| `/api/connectors`、`/api/connector-instances`、`/api/internal/mcp` | 34 + 24 | `current_user` / 部分免 JWT | `to_thread` 卸载 HTTP/CLI 探测 | `infra/connectors/` |
| `/api/knowledge`、`/api/knowledge-bases` | 38 | `current_user` | 202 异步索引任务 + 轮询 | `infra/knowledge/` |
| `/api/admin/*`（backup/providers/voice/observability/tls/security/storage） | 见分组页 | `require_admin` / `require_permission` | 直出 | `SharedServices` |
| `/api/health` | 1 | 免 JWT（`_JWT_EXEMPT_EXACT`） | 同步直出，返回 `db/users_loaded/agents_running/channels` | `src/octop/api/routers/health.py:13-35` |
| `/api/setup/*` | 10 | 免 JWT + `WizardTokenStore` | 同步；`bind_control_plane` 热切换 DB | `infra/setup/` |
| `/{full_path:path}`（SPA 兜底） | 1 | 静态 | `FileResponse`；`assets/`/`monaco/` 缺失返回 404 不回退 HTML | `src/octop/api/app.py:359-382` |

阻塞 IO 纪律：磁盘/SQLite/Git 调用必须 `asyncio.to_thread` 或 `run_in_executor`，禁止在 async 路由里直接跑（`AGENTS.md` §8）。

## 3. 核心源码文件与符号表

| 源码文件 | 核心符号 | 职责边界 |
|---|---|---|
| `src/octop/api/app.py` | `build_app`（`:110`）、`_mount_routers`（`:81`）、`_install_exception_handlers`（`:86`）、`dashboard_cache_control`（`:36`）、`spa_fallback`（`:365`） | 工厂、路由注册、静态挂载、异常映射；不含 SQL |
| `src/octop/api/deps.py` | `get_server`（`:95`）、`current_user`（`:221`）、`require_permission`（`:236`）、`require_admin`（`:275`）、`is_jwt_exempt_path`（`:84`） | DI、鉴权、JWT 白名单与滑动续期阈值（`:37`） |
| `src/octop/api/middleware/jwt_auth.py` | `install` / `_jwt_auth`（`:33-74`） | 全 `/api/*` 守门，绕过 FastAPI 异常处理器直接返回 |
| `src/octop/api/middleware/setup_lockdown.py` | `install`（`:23`） | 向导未完成时锁定其它端点 |
| `src/octop/api/middleware/bridge_proxy.py` | `install` | 云协作对端请求代理 |
| `src/octop/api/openapi_meta.py` | `OPENAPI_TAGS` / `configure_openapi` | Scalar `/api/docs` 标签与简介 |
| `src/octop/infra/errors.py` | `OctopError.to_envelope`（`:417`） | 统一错误包络，见 [`contracts/error-codes.md`](../contracts/error-codes.md) |

## 4. 上下游调用关系

- **上游调用方**：`dashboard/src/api/*` 的 fetch 封装、IM 平台 Webhook（`src/octop/api/deps.py:51-52` 免 JWT 前缀）、CLI 嵌入式 HTTP、外部 ACP client。
- **下游被调模块**：`infra/agents`、`infra/gateway`、`infra/connectors`、`infra/knowledge`、`infra/db/services.py`（经 `server.services`），外部封装详见 [`integrations/index.md`](../integrations/index.md)。
- **装配来源**：`src/octop/launch.py:117` 调 `build_app(srv)`，并注入 `app.state.octop_server`（`src/octop/api/app.py:126`）。

## 5. 共变耦合与新增接口清单（Agent Co-Change Playbook）

1. 定义请求/响应 Pydantic Schema 并给 `Field(description=...)`；在 `src/octop/api/app.py:168-244` 补 import，在 `:246-332` 注册 `_RouterMount(prefix, tags)`。
2. 绑定鉴权依赖（`Depends(current_user)` 或 `require_admin`），并在 `src/octop/api/deps.py:41-81` 判断是否需要加免 JWT 白名单。
3. 阻塞磁盘/SQLite/Git IO 走 `asyncio.to_thread`；写接口完成后检查是否需要失效读缓存。
4. 同步补 `src/octop/api/openapi_meta.py` 标签、[`contracts/api-reference.md`](../contracts/api-reference.md) 对应分组页、[`contracts/error-codes.md`](../contracts/error-codes.md) 错误分支，并跑 `uv run pytest tests/unit/api -q`；改后人工看 `/api/docs` 卡片是否可读。
