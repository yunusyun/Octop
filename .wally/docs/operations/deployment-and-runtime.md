---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [deploy/docker/Dockerfile, deploy/docker/docker-compose.yml, deploy/helm/octop/Chart.yaml, deploy/helm/octop/values.yaml, .dockerignore, Makefile, pyproject.toml, src/octop/launch.py, src/octop/config.py, AGENTS.md]
symbols: [run_foreground, build_listen_plan, OctopConfig, PathLayout]
upstream: [INDEX.md, contracts/configuration.md, operations/dev-and-test.md]
downstream: [operations/runbook-and-observability.md, operations/boundary.md]
---

# 部署产物、进程拓扑与持久化目录契约

单 wheel 交付：FastAPI 后端 + React 构建产物 + Click CLI，全部运行在一个 `octop run` 进程内，默认监听 8088，数据落在 `~/.octop/`（容器内为 `/data/.octop`）。镜像、Compose 与 Helm Chart 定义见 `deploy/`，运行时策略见 [配置手册](../contracts/configuration.md)。

## 1. 构建资产清单

| 构建文件（`路径`） | 构建产物 | 注入的关键目录与运行用户约束 |
|---|---|---|
| `deploy/docker/Dockerfile` | 主服务镜像 `octop:latest` | 前端构建阶段 `FROM node:20-slim`（`:47`），运行阶段 `FROM python:3.12-slim`（`:76`）；`ENV OCTOP_PORT=8088`（`:88`）、`EXPOSE 8088`（`:195`）、`ENTRYPOINT ["docker-entrypoint.sh"]`（`:200`） |
| `deploy/docker/docker-compose.yml` | 单服务 Compose 栈 | 服务 `octop`（`:25`）、镜像 `:29`、端口 `${OCTOP_PORT:-8088}:${OCTOP_PORT:-8088}`（`:39`）、卷 `${OCTOP_DATA:-${HOME:-/root}/.octop}:/data/.octop`（`:44`） |
| `deploy/docker/docker_build.sh` | 本地镜像构建 | `docker build -t ...`（`:54`） |
| `deploy/helm/octop/`（`deploy/helm/octop/Chart.yaml:1` 声明 `apiVersion: v2`） | Kubernetes Helm Chart | `Chart.yaml`、`values.yaml`、`templates/deployment.yaml`、`service.yaml`、`ingress.yaml`、`pdb.yaml`、`postgres-statefulset.yaml` |
| `Makefile` | wheel 与前端产物 | `make build-frontend`（`Makefile:96`）→ `src/octop/dashboard/`（`Makefile:19`）；`make build-wheel`（`:105`）→ `uv build`（`:117`） |
| `pyproject.toml` | wheel 打包清单 | `packages = ["src/octop"]`（`:114`）、`include`（`:117-130`）、`artifacts` 为 dashboard 产物（`:131-133`） |

`.dockerignore` 共 50 行，排除 `.git`（`:2`）、`tests`（`:26`）、`src/octop/dashboard`（`:33`，改用构建阶段产物）、`.env` / `.env.*`（`:39-40`）与 `marketplace`（`:44`）。`deploy/k8s/` 只有 README，无独立 YAML 清单；集群部署走 Helm Chart。

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

```text
OCTOP_HOME/                          # 默认 ~/.octop；容器内 /data/.octop
├── config.json                        # 进程配置（src/octop/config.py:596 读取）
├── octop.db                           # 默认 SQLite 控制面（src/octop/config.py:46）
├── secrets/                           # 密钥与 JWT 凭据（PathLayout）
├── agents/{agent_id}/                 # Agent 工作区内容文件，只经 BackendWorkspace
│   └── .octop/                        # 系统态文件：sessions、skills、auth tokens
├── logs/                              # 运行日志，按 OCTOP_LOG_* 滚动
├── backups/                           # 本地备份产物（BackupConfig）
├── plugins/                           # 已安装插件
└── expert_market/                     # 专家市场缓存
```

目录根由 `src/octop/infra/utils/paths.py:24` 的 `OCTOP_HOME` 决定（默认 `~/.octop`），`PathLayout.ensure_root()` 在 `src/octop/infra/server.py:404` 调用。`config.json` 的 `database` 段可把控制面切到 PostgreSQL（`src/octop/config.py:366`），此时 `octop.db` 不再使用；Agent 记忆 DDL 由外部 `octop-memory` 库拥有。工作区内容文件**禁止**用 `Path.write_text` / `read_text` 直读（`AGENTS.md:228`），系统态 `.octop/` 与旧版 `.octop-auth` 的边界见 [数据与底座](../architecture/data-and-adapter.md)。

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与端口/协议 | 调用模块（`路径:行号`） | 安全与超时约束 |
|---|---|---|---|
| 入向监听 | `HTTP/HTTPS 8088`（双监听时另有 80） | `src/octop/launch.py:102` (`build_listen_plan`)、`:155-168` (`uvicorn.Config`) | JWT 鉴权；`enable_dashboard` 控制 SPA 兜底（`src/octop/api/app.py:359`） |
| TLS 双监听 | HTTPS + HTTP 伴随重定向 | `src/octop/launch.py:120-153` | 强制 `workers=1` 且禁用 reload（`:110-115`） |
| WebSocket | `/api/agents/{aid}/chat/ws`、云桥接 | `src/octop/api/routers/chat/ws.py:54`；`src/octop/infra/bridge/manager.py:1112` | `ws_max_size=BRIDGE_WS_MAX_BYTES`（`src/octop/launch.py:132`）、`ws_ping_timeout=None`（`:134`） |
| 本地子进程 | `git`、CLI 网关、终端 shell | `src/octop/infra/connectors/gateway/cli_runner.py:38`；`src/octop/infra/git/binary.py:107` | 固定 argv 列表，独立会话超时强杀 |
| 出向网络 | HTTPS / WebSocket | `src/octop/infra/utils/ssrf_guard.py:255` (`safe_request`) | `OCTOP_SSRF_ALLOWLIST` 白名单（`src/octop/infra/utils/ssrf_guard.py:39`） |
| 容器数据卷 | `/data/.octop` | `deploy/docker/docker-compose.yml:44` | 宿主目录挂载，备份策略见 [远端备份契约](../integrations/downstream/backup-remote.md) |

启动装配顺序：`src/octop/launch.py:86` 构造 `OctopServer` → `:87` `await srv.start()`（内部序列见 `src/octop/infra/server.py:400`）→ `:117` `build_app(srv)` → `:173-180` 启动与关闭内存控制。停机时 `:180` 调用 `srv.stop()`（`src/octop/infra/server.py:806`）。

## 4. 桌面、移动端与 fnOS 打包边界

`desktop/`、`fnos/` 与 `deploy/docker/docker-compose.mobile.yml` 提供原生客户端与 fnOS 打包资产；`capabilities.mobile.enabled`（`src/octop/config.py:117`）为真是移动端路由挂载的前提（`src/octop/api/app.py:334`）。`src/octop/infra/desktop.py:18` 的 `OCTOP_DESKTOP_SHELL` 决定是否启用桌面壳单监听模式（`src/octop/launch.py:94`），此时忽略持久化的 TLS 双端口配置。浏览器 CDP、远程桌面截图与移动端 ADB 的服务端实现属于宿主能力或外部库，见 [认知边界声明](boundary.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改端口或监听计划：同步 `src/octop/config.py:130-131`、`deploy/docker/Dockerfile:88`、`:195`、`deploy/docker/docker-compose.yml:39`、`.env.example:7` 与 `src/octop/launch.py:102`，任一处遗漏都会导致容器不可达。
- 新增运行期目录：在 `src/octop/infra/utils/paths.py` 的 `PathLayout` 登记并复核 `src/octop/infra/server.py:404` 的 `ensure_root()`，同时检查 [配置手册](../contracts/configuration.md) 是否需新增环境变量。
- 修改 wheel 打包清单：改 `pyproject.toml:117-133` 后必须重建前端产物（`Makefile:96`），否则镜像内缺少 `src/octop/dashboard/`。
- 调整 Compose 卷或环境变量：同步 `deploy/helm/octop/values.yaml` 与 [排障 Runbook](runbook-and-observability.md) 的诊断入口，避免容器与 Helm 配置漂移。
