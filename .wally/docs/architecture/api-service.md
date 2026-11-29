---
kind: component
scope: api-service
status: draft
origin: generated
source_paths: [src/octop/api/app.py, src/octop/api/deps.py, src/octop/api/middleware/jwt_auth.py, src/octop/api/middleware/setup_lockdown.py, src/octop/api/routers/health.py]
symbols: [build_app, _mount_routers, _install_exception_handlers, get_server, current_user, require_admin, is_jwt_exempt_request]
upstream: [contracts/api-reference.md]
downstream: [architecture/agent-runtime.md, architecture/data-and-adapter.md, integrations/index.md]
---

# API 接入组件（FastAPI / HTTP / WebSocket 适配层）

单进程 FastAPI 应用，由 `build_app` 装配；挂载于 `/api` 前缀下的 77 个路由模块、JWT 中间件与 setup 锁定中间件构成全部外部入口。路由层只做鉴权、参数校验与异常映射，业务规则一律下沉到 `infra/`，详见 [组件技术架构总表](index.md) 与 [入向接口契约全集](../contracts/api-reference.md)。

## 1. 请求处理洋葱链（Middleware & Dispatch Call Tree）

```text
Incoming Request (HTTP / WS)
  ├─ [1. setup-lockdown] src/octop/api/app.py:147 install_setup_lockdown()
  │    └─ 未完成初始化且非 /api/setup/ 与 /api/health/ -> 503 {"setup_required": True}
  ├─ [2. jwt-gate]       src/octop/api/app.py:146 install_jwt_auth()
  │    └─ src/octop/api/middleware/jwt_auth.py:44 非豁免路径未认证 -> 401
  │    └─ src/octop/api/middleware/jwt_auth.py:52 写入 request.state.octop_user
  ├─ [3. bridge-proxy]   src/octop/api/app.py:145 install_bridge_proxy()
  ├─ [4. validation]     src/octop/api/app.py:83 include_router -> Pydantic 请求模型校验 -> 422
  ├─ [5. execution]      src/octop/api/app.py:110 build_app -> Depends(get_server) 同步/异步协程直出
  └─ [6. error-map]      src/octop/api/app.py:86 _install_exception_handlers()
       └─ OctopError -> exc.to_envelope(locale) (src/octop/api/app.py:100)
       └─ 未捕获异常 -> ErrorCode.INTERNAL_ERROR (src/octop/api/app.py:106)
```

Starlette 按「后加先执行」运行中间件，因此实际顺序是 lockdown → JWT → bridge proxy；`src/octop/api/app.py:143` 的注释明确记录了这一约束。

## 2. 路由分组与并发执行模型表

逐个端点的入参/出参字段字典统一查 [入向接口契约全集](../contracts/api-reference.md) 与 `contracts/api/` 分组页；本表聚焦架构执行特征。

| 路由组前缀 | 挂载模块数 | 鉴权依赖 | 执行模型 | 关联失效动作 | 下游模块 |
|---|---|---|---|---|---|
| `/api/auth` | 6 | 免登白名单 `src/octop/api/deps.py:41` | 同步 JSON，登录成功回写 `X-Octop-Access-Token` | JWT 滑动续期 `src/octop/api/middleware/jwt_auth.py:69` | `infra/users/` |
| `/api/agents` | 1 + 3 个 `/api` 辅助 | `current_user` + 行级归属 | 协程直出；流式对话走 WebSocket | Agent 重载 `_reload_dirty` | [Agent 运行时](agent-runtime.md) |
| `/api/admin` | 10 | `require_admin`（`src/octop/api/deps.py:275`） | 同步 JSON / 审计日志写入 | 配置写后重启生效 | [数据与底座](data-and-adapter.md) |
| `/api/health` | 1 | 完全豁免（`src/octop/api/deps.py:55`） | 轻量探针 | 无 | `src/octop/api/routers/health.py:14` |
| `/{full_path:path}` | SPA 兜底 | 静态资源免登 | `FileResponse`，`assets/` 永久缓存 | 内容哈希文件名 | `src/octop/api/app.py:364` |

## 3. 核心源码文件与符号表

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `src/octop/api/app.py` | `build_app` (`:110`)、`_mount_routers` (`:81`)、`_install_exception_handlers` (`:86`) | 工厂、路由挂载表 `:246-332`、异常到协议状态映射 |
| `src/octop/api/deps.py` | `get_server` (`:95`)、`current_user` (`:221`)、`require_admin` (`:275`)、`ACCESS_TOKEN_RESPONSE_HEADER` (`:36`) | JWT 提取、租户身份、权限判定、豁免路径表 `:41-81` |
| `src/octop/api/middleware/jwt_auth.py` | `install` (`:33`)、`_jwt_auth` (`:39`)、`authenticate_request` (`src/octop/api/deps.py:211`) | 每请求认证与滑动续期 |
| `src/octop/api/middleware/setup_lockdown.py` | `_OPEN_PREFIXES` (`:17`)、`_lockdown` (`:25`) | 首装向导完成前锁定全站，仅放行 setup/health |
| `src/octop/api/routers/health.py` | `health` (`:14`) | 健康检查，无就绪端点（就绪信息由 `/api/admin/overview` 承担） |

全仓共有 684 处入向端点装饰器，集中在 `src/octop/api/routers/` 的 99 个 Python 文件中；其中 `knowledge_bases.py` 38 个、`connectors.py` 34 个、`channels.py` 27 个为端点最密的三个模块。

## 4. 上下游调用关系

- **上游调用方**：`dashboard/src/api/request.ts:432` (`request`)、`src/octop/cli/main.py:83` (Click 根命令)、IM 网关与云协作对端。
- **下游被调模块**：`infra/` 领域服务经 `server.services`（`src/octop/infra/db/services.py:136`）注入；外部封装详见 [上下游集成总览](../integrations/index.md)。
- **横向契约**：错误码全量字典见 [错误码字典](../contracts/error-codes.md)，环境变量与开关见 [配置手册](../contracts/configuration.md)。

## 5. 共变耦合与新增接口清单（Agent Co-Change Playbook）

1. 定义请求/响应 Schema 并加 `summary` 与 `tags`：`src/octop/api/openapi_meta.py` 标签表须同步，OpenAPI UI 由 `src/octop/api/app.py:350` 的 `enable_api_docs` 控制。
2. 在 `src/octop/api/app.py:246` 的挂载表注册 `_RouterMount`；若路径需免登，加入 `src/octop/api/deps.py:41` 前缀表或 `:54` 精确表。
3. 阻塞 IO（SQLite、磁盘、子进程）必须走 `run_in_executor`，禁止在 async 处理函数内直接阻塞事件循环。
4. 新增错误语义时先在 `src/octop/infra/errors.py:13` 定义 `ErrorCode`，再由 `src/octop/api/app.py:86` 统一映射，禁止在路由内自造 HTTP 错误包络。
5. 补齐路由回归单测并跑 `make test`，改动后按 [构建与单测映射](../operations/dev-and-test.md) 选择精准用例。
