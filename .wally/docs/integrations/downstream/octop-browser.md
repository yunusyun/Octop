---
kind: downstream-contract
scope: octop-browser
status: draft
origin: generated
source_paths: [pyproject.toml, src/octop/infra/control/browser/setup.py, src/octop/api/routers/browser/stream.py, src/octop/api/routers/browser/record_replay.py, src/octop/config.py, .env.example]
symbols: [run_browser_stream_session, configure_browser_idle_timeout, DEFAULT_BROWSER_IDLE_TIMEOUT_MINUTES, browser_idle_timeout_minutes]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：octop-browser CDP 浏览器

`octop-browser`（`pyproject.toml:42`，`>=1.0.0`）提供 CDP 浏览器自动化、持久 profile、DOM 与 `browser_tool`；本仓 `infra/control/browser/` 与 `api/routers/browser/` 只是胶水，负责会话/流 HTTP 面、安装与空闲回收配置。库内实现属黑盒，见 [`../../operations/boundary.md`](../../operations/boundary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 依赖声明 | `octop-browser>=1.0.0`；`playwright>=1.40`、`python-socks>=2.4` 一并声明 | `pyproject.toml:42-44` |
| 前端构建产物 | `src/octop/dashboard/` 内含 `monaco/` 与 `assets/`，命中 404 不回退 HTML | `src/octop/api/app.py:59-78` |
| 空闲超时 | `DEFAULT_BROWSER_IDLE_TIMEOUT_MINUTES=30`，`config.browser_idle_timeout_minutes` 覆盖 | `src/octop/config.py:20`、`:151`、`:689-699` |
| 生效注入 | `configure_browser_idle_timeout(...)` 开机调用 | `src/octop/infra/server.py:531-535` |
| 环境变量 | `OCTOP_BROWSER_IDLE_TIMEOUT_MINUTES`、`PLAYWRIGHT_BROWSERS_PATH`、`BROWSER_USE_PROFILES_DIR`、`BROWSER_USE_SCREENSHOTS_DIR`、`BROWSER_USE_IDLE_TIMEOUT_MINUTES` | `src/octop/config.py:689`、`.env.example`、`src/octop/infra/utils/` |
| 会话流 | `run_browser_stream_session` 作为 Bridge 对端 runner 绑定 | `src/octop/api/app.py:151-156`、`src/octop/api/routers/browser/stream.py` |
| 成功判定 | 浏览器会话建立并产出流块；能力未启用时 `BROWSER_NOT_ENABLED`(409) | `src/octop/infra/errors.py:135` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 业务流 | 调用点锚点 |
|---|---|---|---|
| `run_browser_stream_session` | `build_app` 的 Bridge 绑定 | 对端浏览器会话 | `src/octop/api/app.py:151-156` |
| `configure_browser_idle_timeout` | `OctopServer._boot_runtime` | 启动注入 | `src/octop/infra/server.py:531-535` |
| `dispose_all_browse_sessions` | `_teardown_runtime` | 停机释放 | `src/octop/infra/server.py:833-835` |
| `api/routers/browser/*`（env/harness/stream/record_replay/uninstall） | Dashboard 浏览器页 | 会话与录制 | `src/octop/api/routers/browser/` |
| `BROWSER_USE_*` 环境变量 | 子进程执行环境注入 | 技能运行时 | `src/octop/infra/agents/workspace/execute_env.py` |

## 3. 封装方法总清单

| 序号 | 函数 / 端点 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `run_browser_stream_session` | CDP 会话 WS 流 | 读写 | 会话级，非幂等 | `src/octop/api/routers/browser/stream.py` |
| 2 | `configure_browser_idle_timeout(minutes)` | 全局空闲阈值 | 写 | 开机一次 | `src/octop/infra/server.py:535` |
| 3 | `dispose_all_browse_sessions()` | 全部会话 | 写 | 停机一次 | `src/octop/infra/server.py:835` |
| 4 | `browser/setup.py` / `bundled.py` | 安装与内置浏览器探测 | 读写 | 安装幂等 | `src/octop/infra/control/browser/setup.py` |
| 5 | `record_replay.py`（6 条路由） | 工作流录制/回放 | 读写 | 回放可重复 | `src/octop/api/routers/browser/record_replay.py` |

## 4. 请求字典与响应解包契约（Full Dict Schemas）

### 4.1 浏览器会话配置字典

| 配置键 | 类型 | 默认值 / 约束 | 读取锚点 |
|---|---|---|---|
| `browser_idle_timeout_minutes` | `int` | `30`，`>=0`，`>0` 时按分钟回收空闲会话 | `src/octop/config.py:151`、`:822-830` |
| `enable_dashboard` / `enable_api_docs` | `bool` | `true` / `false` | `src/octop/api/app.py:110-124` |
| `PLAYWRIGHT_BROWSERS_PATH` | `str` | Chromium 安装路径，安装器 `--extras browser` 时下载 | `.env.example`、`README.md:219-221` |
| `python-socks` 依赖 | — | 宿主存在 SOCKS 代理 env 时缺包会导致 CDP attach 失败 | `pyproject.toml:35-38` |

### 4.2 静态资源与流响应字典

`dashboard_cache_control(full_path)` 对 `assets/` 返回 `public, max-age=31536000, immutable`，对 `index.html`/`sw.js`/`manifest.json` 与 `monaco/` 返回 `no-cache`（`src/octop/api/app.py:36-48`）；`is_dashboard_asset_path` 把 `assets/` 与 `monaco/` 缺失资源返回 404 而非 SPA HTML，防止浏览器把 HTML 当模块脚本（`:59-78`）。浏览器流块经 `run_browser_stream_session` 以 WS 帧返回，帧形状与 Bridge 通道共用 `bridge_json_default` 兜底序列化（`src/octop/infra/bridge/transport.py:66-70`）。

### 4.3 错误拦截与翻译

| 条件 | 本仓错误 | 锚点 |
|---|---|---|
| 浏览器能力未启用 | `BROWSER_NOT_ENABLED`(409) | `src/octop/infra/errors.py:135` |
| 桌面抓屏失败 | `DESKTOP_CAPTURE_FAILED`(503) | `src/octop/infra/errors.py:134` |
| 桌面会话数超限 | `DESKTOP_SESSION_LIMIT`(429) | `src/octop/infra/errors.py:133` |
| 本地下载不可用 | `LOCAL_DOWNLOAD_UNAVAILABLE`(403) | `src/octop/infra/errors.py:192` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **升级 `octop-browser`**：改 `pyproject.toml:42` pin → 跑 `make all` 与 `tests/unit/browser/` → 若会话帧形状变化，同步 `src/octop/api/routers/browser/stream.py` 与 [`../bridge-peer.md`](bridge-peer.md) 的 `peer_browser_runner`。
- **改空闲阈值**：`src/octop/config.py:151` 默认值 → `:689-699` 环境变量解析 → `src/octop/infra/server.py:535` 注入 → [`../../contracts/configuration.md`](../../contracts/configuration.md) 配置表，四处缺一即不生效。
- **特殊协议陷阱**：`assets/` 与 `monaco/` 是构建产物路径，改前端构建输出目录必须同步 `src/octop/api/app.py:59-78` 的白名单；`python-socks` 是 SOCKS 代理宿主的必需依赖，勿当可选裁剪。
- **行为归属**：CDP、profile、DOM、`browser_tool` 改动必须去 `octop-browser` 仓库，本仓只做 HTTP 胶水（`AGENTS.md` §2、§5）。
