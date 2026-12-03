---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [deploy/docker/Dockerfile, deploy/docker/docker-compose.yml, deploy/docker/docker-compose.postgres.yml, deploy/helm/octop/values.yaml, Makefile, pyproject.toml, src/octop/launch.py, src/octop/infra/utils/paths.py, src/octop/config.py]
symbols: [run_foreground, build_listen_plan, resolve_tls_paths, PathLayout, from_env]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md, operations/dev-and-test.md]
---

# 部署产物、进程拓扑与持久化目录契约

镜像/包构建定义、单进程运行期拓扑、宿主机持久化卷与网络边界；配置项权威来源见 [`../contracts/configuration.md`](../contracts/configuration.md)，排障入口见 [`runbook-and-observability.md`](runbook-and-observability.md)。

## 1. 构建资产清单

| 构建文件 | 产物 | 注入内容与运行约束 | 锚点 |
|---|---|---|---|
| `deploy/docker/Dockerfile` | `octop:latest` | 多阶段：阶段 1 构建 React/TS 前端，阶段 2 Python 运行时 + 预构建 SPA；默认 `OCTOP_IMAGE_VARIANT=full` 含虚拟桌面/浏览器/本地向量/OCR | `deploy/docker/Dockerfile:1-40` |
| `deploy/docker/docker-compose.yml` | 单容器服务 | `HOME=/data`、`OCTOP_BIND_HOST=0.0.0.0`、端口 `${OCTOP_PORT:-8088}`、卷 `${OCTOP_DATA:-${HOME:-/root}/.octop}:/data/.octop`、`shm_size=1gb` | `deploy/docker/docker-compose.yml:24-44` |
| `deploy/docker/docker-compose.postgres.yml` | PostgreSQL 变体 | 共享控制面板库 | `deploy/docker/docker-compose.postgres.yml` |
| `deploy/docker/docker-compose.cn.yml` / `cluster.yml` / `mobile.yml` | 国内镜像 / 集群 / 移动变体 | 各自 compose 片段 | `deploy/docker/` |
| `deploy/helm/octop/values.yaml` | K8s Helm chart | 共享 PostgreSQL 与多副本 | `deploy/helm/octop/` |
| `Makefile` → `make build` | wheel + sdist + 前端产物 | `hatchling`，wheel 含 `src/octop/dashboard/`、`library/`、迁移 SQL | `Makefile:92-120`、`pyproject.toml:113-133` |
| `pyproject.toml` 脚本入口 | `octop` 命令 | `octop = "octop.cli.main:cli"` | `pyproject.toml:110-111` |

Docker 构建内存提示：`NODE_MAX_OLD_SPACE_SIZE` 默认 4096，`--shm-size=1g` 是启用桌面所必需（`deploy/docker/Dockerfile:9-10`、`deploy/docker/docker-compose.yml:36-37`）。

## 2. 运行期持久化数据目录树契约

> Agent 编写涉及文件读写的逻辑前，严格对齐 `PathLayout`（`src/octop/infra/utils/paths.py:17-45`）：`root` 由 `OCTOP_HOME` 或 `~/.octop` 解析（`:21-27`）。

```text
~/.octop/  (或 $OCTOP_HOME / Docker 的 /data/.octop)
├── config.json                  # 进程配置（可选 database / tls / backup / capabilities 段）
├── octop.db                     # SQLite 控制面板库（WAL）；PostgreSQL 时不落此文件
├── octop-login.txt              # 首启向导一次性解锁密码
├── env                          # 运行期注入的 env 文件（apply_env_file）
├── secrets/
│   ├── cloud.key / tencent-<uid>.enc / state-<uid>.json  # 云凭据 Fernet 密文
│   └── ...                      # JWT 密钥、频道 token 经 SecretRepo 入库
├── agents/<agent_id>/           # 专家工作区（SOUL.md、skills/、.octop/ 系统态）
│   └── .octop/                  # sessions/sqlite、skills/agents 系统树、.octop/auth
├── security/tool_guard/         # shell 命令 allow/deny 规则
├── logs/octop.log               # 日切 + 100MiB 大小滚动，压缩延迟一周期
├── embedding_models/            # 本地 ONNX 嵌入模型缓存（可选）
├── venv/ + bin/octop            # 安装器布局的隔离 Python 环境
└── plugins/ / published_experts/ / knowledge/  # 插件、发布专家、知识库资产
```

`config.json` 损坏时只抛错不回写（`src/octop/config.py:609-618`）；域名与凭据一律走配置项，禁止硬编码内部平台地址（仓库约定）。

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与端口 / 协议 | 调用模块 | 安全与超时约束 |
|---|---|---|---|
| 入向监听 | `HTTP 8088`（`OCTOP_PORT` 可覆盖），单机或 TLS 双监听 | `run_foreground`（`src/octop/launch.py:67`）、`build_listen_plan`（`:102-108`） | 默认 `127.0.0.1`；Docker 改 `0.0.0.0`；全 `/api/*` JWT 守门 |
| TLS 双端口 | HTTPS + HTTP ACME companion | `resolve_tls_paths`（`src/octop/launch.py:100`）、`:120-153` | 双监听强制 `workers=1` 且禁用 reload（`:110-115`） |
| WebSocket | `ws_max_size=BRIDGE_WS_MAX_BYTES`(32MiB)、`ws_ping_timeout=None` | `src/octop/launch.py:132-134`、`:164-166` | 不因迟到 pong 断链 |
| 本地子进程 | bubblewrap 预置、`tccli`、连接器 CLI、git | `src/octop/launch.py:27-51`、`src/octop/infra/agents/workspace/execute_env.py` | 后台任务失败不阻断启动；固定 argv，独立会话 |
| 出向网络 | HTTPS（市场 / OAuth / LLM / IM / 腾讯云） | [`../integrations/index.md`](../integrations/index.md) | origin 白名单、SSRF 策略、超时与体积上限 |
| 数据卷 | `${OCTOP_DATA:-${HOME:-/root}/.octop}:/data/.octop` | `deploy/docker/docker-compose.yml:44` | `OCTOP_DATA` 未设保持历史默认路径，升级不迁移 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改监听/TLS：`src/octop/launch.py:92-168` → `src/octop/config.py:78-91` tls 段 → [`../contracts/configuration.md`](../contracts/configuration.md) → compose 端口映射。
2. 改数据目录：`src/octop/infra/utils/paths.py:17-45` → `src/octop/infra/server.py:404-412`（`ensure_root` / `apply_env_file`）→ 本页目录树 → `tests/unit/utils/`。
3. 改镜像变体：同步 `deploy/docker/Dockerfile`、`docker_build.sh` 与 compose 的 `environment` 列表（只注入列出的键，`deploy/docker/docker-compose.yml:16-18`）。
4. 改 wheel 打包内容：`pyproject.toml:113-133` 的 `include` / `artifacts` 与 `Makefile:104-120`，避免漏带迁移 SQL 或前端产物。
