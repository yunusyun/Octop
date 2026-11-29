---
kind: component
scope: dashboard-and-cli
status: draft
origin: generated
source_paths: [dashboard/src/api/request.ts, dashboard/src/api/config.ts, dashboard/src/routes/index.tsx, src/octop/cli/main.py, src/octop/cli/registry.py, Makefile]
symbols: [request, requestBlob, requestStream, requestUpload, getApiUrl, routeConfigs, _LazyCLI, COMMANDS, cli]
upstream: [INDEX.md]
downstream: [contracts/api-reference.md, operations/dev-and-test.md]
---

# 前端视图与 CLI 交互组件（React SPA / Click 命令树）

两种纯客户端表面：无 Python 依赖的 React 18 + TypeScript + Vite 仪表盘，与 Click CLI。二者都只经 `/api` HTTP 访问后端，不直接读控制面数据库，也不 import Python 模块；源码与构建产物的边界见 [组件技术架构总表](index.md)。

## 1. 路由视图与子命令分发表

| Hash 路由 / CLI 命令 | 挂载容器或入口函数 | 源码锚点（`路径:行号`） | 核心交互闭环 | 备注 |
|---|---|---|---|---|
| SPA 路由表 | `routeConfigs: RouteConfig[]` | `dashboard/src/routes/index.tsx:151` | 路径到页面的声明式映射 | `RouteConfig` 接口 `:43`，`pathToKey` `:50`，全屏路径集合 `FULLSCREEN_PATHS` `:104` |
| `GET /api/*` 统一封装 | `request()` | `dashboard/src/api/request.ts:432` | `getApiUrl(path)` (`:438`) → `fetch` (`:442`) → 失败重试 (`:448`) | 503 setup 分支 `:451` |
| 二进制 / 流式下载 | `requestBlob` / `requestStream` / `requestUpload` | `dashboard/src/api/request.ts:488`、`:572`、`:612` | 附件、导出、上传的独立通道 | 鉴权探测 `probeAuthResource` `:537` |
| CLI 根命令 | `@click.group(cls=_LazyCLI)` | `src/octop/cli/main.py:83` | 根选项 `--user` (`:93`)、`--agent` (`:100`)、`--json` (`:107`) | 入口函数 `cli` `:115` |
| CLI 命令注册 | `COMMANDS` 字典（26 项） | `src/octop/cli/registry.py:6`、`:7-44` | 命令名 → 模块路径、属性名、短帮助 | 懒加载 `importlib.import_module` 于 `src/octop/cli/main.py:69` |

CLI 命令全集：`memory`、`init`、`run`、`service`、`config`、`user`、`agent`、`chats`、`channel`、`cron`、`provider`、`models`、`skills`、`admin`、`captcha`、`version`、`completion`、`update`、`clean`、`backup`、`doctor`、`bridge`、`acp`、`plugin`、`cloud`、`migrate`，逐项登记于 `src/octop/cli/registry.py:7-44`；wheel 入口为 `pyproject.toml:111` (`octop = "octop.cli.main:cli"`)。

## 2. 状态容器与动作委托机制

- **请求层常量**：`UNAUTHORIZED_EVENT` (`dashboard/src/api/request.ts:24`)、`ACCESS_TOKEN_RESPONSE_HEADER` (`:29`) 与后端 `src/octop/api/deps.py:36` 的同名头部必须字面一致，否则登录续期失效。
- **基址解析**：`getApiUrl(path)` 由 `dashboard/src/api/config.ts:11` 定义，取 `BASE_URL` 或 `routerBasename()` 后拼 `/api`（`:14-16`）；WebSocket 基址 `getWsUrl` 于 `:26`。
- **CLI 分层**：`src/octop/cli/main.py:57` 的 `_LazyCLI` 只在命令被真正调用时才导入模块，避免启动期加载 harness 依赖；离线命令与嵌入式 `OctopServer` 命令的分流见 `src/octop/cli/registry.py:6` 的命令映射。
- **跨模块跳转**：CLI 通过 `--user` / `--agent` 与 `cli_state.json` 固定作用对象；无 `octop user login`，CLI 信任本地文件系统访问。

## 3. 动作 → 后端 API 绑定矩阵

| UI 动作 / CLI 子命令 | 处理函数（`路径:行号`） | 调用的后端接口 | 异步反馈机制 |
|---|---|---|---|
| 仪表盘任意数据请求 | `request` (`dashboard/src/api/request.ts:432`) | `/api/*` 全量（见 [入向接口契约全集](../contracts/api-reference.md)） | 重试、503 向导跳转、未授权事件广播 |
| 聊天流式回合 | `requestStream` (`dashboard/src/api/request.ts:572`) | `WS /api/agents/{agent_id}/chat/ws`（`src/octop/api/routers/chat/ws.py:54`） | 双向 WebSocket 帧，支持回合内 `/compact` |
| 附件上传 | `requestUpload` (`dashboard/src/api/request.ts:612`) | `/api/*` 上传路由 | 落 `{workspace}/inbound/` |
| `octop run` | `src/octop/cli/registry.py:9` → `src/octop/cli/commands/run.py` | 无 HTTP，直接调 `src/octop/launch.py:183` (`run_foreground_blocking`) | 同进程 uvicorn 服务 |
| `octop chats send` | `src/octop/cli/registry.py:18` | 嵌入式 `OctopServer` | REPL 流式输出 |

## 4. 静态构建与缓存破坏

`Makefile:19` 定义 `DASHBOARD_DEST := $(REPO_ROOT)/src/octop/dashboard`，`make build-frontend`（`Makefile:96`）执行 `npm ci` (`:98`) 与 Vite 构建 (`:101`)。`src/octop/api/app.py:36` (`dashboard_cache_control`) 对 `index.html`、`sw.js`、`manifest.json` 返回 `no-cache`，对内容哈希的 `assets/` 返回一年 immutable；`monaco/` 因未哈希而强制 `no-cache`。修改静态资源后需确认 `dashboard/index.html` 的版本查询参数是否同步，避免浏览器命中旧模块脚本。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增前端路由：改 `dashboard/src/routes/index.tsx:151` → 在 `dashboard/src/api/modules/` 加类型化封装 → 后端补路由并核对 [入向接口契约全集](../contracts/api-reference.md)。
2. 修改鉴权头：同时改 `src/octop/api/deps.py:36` 与 `dashboard/src/api/request.ts:29`，并跑 `uv run pytest tests/unit/api/test_jwt_auth_middleware.py -q`。
3. 新增 CLI 命令：在 `src/octop/cli/registry.py:6` 登记三元组 → 在 `src/octop/cli/commands/` 新建模块 → 补 `tests/unit/test_cli_main.py`。
4. 前端改动后按 [构建与单测映射](../operations/dev-and-test.md) 跑 `make typecheck-frontend` 与 `make build-frontend`，产物目录禁止手工编辑。
