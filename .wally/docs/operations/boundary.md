---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: []
symbols: []
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/index.md, contracts/configuration.md]
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

界定本套 `.wally/docs/` 已核验的源码快照边界、仓库外不可见的黑盒服务与静态分析局限；生成物均为源码提取草稿，Agent 改动核心逻辑前必须按页内锚点回读源码字面。架构分层见 [`overview/system-architecture.md`](../overview/system-architecture.md)，下游清单见 [`integrations/index.md`](../integrations/index.md)。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261203-c57854` @ `7575bbec200899e1660d3b5abdf16a2dd29a2c90`（工作树源码干净）。
- **生成模式与覆盖目录**：`FULL` · 已完整建档 `src/octop/` 下 `api/`、`cli/`、`i18n/`、`infra/`（含 24 个二级子包）、顶层 `config.py` / `launch.py` / `__main__.py`，以及 `dashboard/`（前端源码）、`deploy/`、`tests/`、`scripts/`、`docs/`；逐目录路由见 [`architecture/index.md`](../architecture/index.md)。
- **生成物可信度声明**：除显式标为 `origin: human` / `status: verified` 的人工精修页外，其余自动生成页均为 `status: draft`、`origin: generated`；本轮未发现任何 `origin: human` 或 `status: verified` 页面，故无跳过项。
- **外部权威页（不改写、仅链接）**：`apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/` 下既有 SOP 专用文档属外部引用，在 [`INDEX.md`](../INDEX.md) 中链接，不复制正文、不强加 codewiki 路由头，也不计入 `pageOrder`。
- **源码范围排除规则**：增量比较时排除 `.wally/docs/**` 自身，避免生成循环；依赖锁文件（`uv.lock`）变更仍纳入影响分析。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

以下目标仅在本仓内存在出向调用封装或依赖声明，其服务端内部实现不在本仓库内；出向请求/响应字典契约按本仓代码记录于 [`integrations/`](../integrations/index.md)，远端内部逻辑严禁猜测。

| 外部黑盒目标 | 本仓边界文件 | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| `octop-harness`（Agent 运行时） | `pyproject.toml:24`、`src/octop/infra/server.py:537-543` | 依赖版本下限、`AgentManager` 装配参数、工作区 `BackendWorkspace` 调用约定 | 模型路由、工具/技能执行、会话 checkpoint 内部实现 |
| `octop-gateway`（IM 桥接） | `pyproject.toml:27`、`src/octop/infra/gateway/process/processor.py:15-20` | `InboundMessage` / `MessageEvent` / `TextContent` 入出类型、统一处理管道 | 各 IM 平台协议、媒体上传、群组激活逻辑 |
| `octop-memory`（记忆服务） | `pyproject.toml:25`、`src/octop/api/common/memory_client.py:194-215` | JSON-RPC 2.0 请求字典与错误码翻译、独立服务 URL | 记忆召回/排序/存储 schema 内部实现 |
| `octop-browser`（CDP 浏览器） | `pyproject.toml:42` | 依赖版本下限、`browser_idle_timeout_minutes` 配置 | Chrome CDP、profile、DOM 与 `browser_tool` 实现 |
| LLM / Embedding Provider | `src/octop/infra/db/services.py:61`、`.env.example:45-46` | Provider 表结构、凭据加密封装、端点由控制台配置 | 模型权重、限流配额、计费与真实线上端点 |
| 腾讯云 CVM / CloudMonitor / OAuth | `src/octop/infra/cloud/tencent.py:55-60`、`:86-111` | OAuth 请求字典、STS 解包键、CVM/CloudMonitor SDK 请求字段 | 云端鉴权网关、实例状态机、监控采样后端 |
| SkillHub / ClawHub / Octop Portal 市场 | `src/octop/infra/skills/skillhub_market.py:33-42`、`src/octop/infra/market/http.py:16-17` | 端点路径、查询参数、响应字典键、体积上限 | 远端目录排序、包发布管线、私有市场鉴权 |
| 外部 IM 平台 Webhook | `src/octop/api/deps.py:51-52` | `/api/channels/webhook/` 免 JWT 前缀与签名校验约定 | 平台侧签名算法与回调重试策略 |

## 3. 动态分发与运行期注入边界

| 动态机制位置 | 机制说明 | Agent 注意事项 |
|---|---|---|
| `src/octop/infra/extensions.py:58-85`（`load_extensions` / `extension_hooks`） | 运行期扫描扩展包并注入 `configure_app`、启动/关闭钩子及免鉴权路径 | 扩展包内容不在 Git 仓内，`build_app` 在 SPA 兜底前执行钩子（`:345-346`），排障需结合实装插件目录 |
| `src/octop/api/app.py:343-346` | `extension_hooks("configure_app")` 动态追加路由 | 静态路由表无法覆盖这部分端点，新增/消失的接口以运行期为准 |
| `src/octop/cli/main.py:65-73`（`_LazyCLI.get_command`） | CLI 命令按 `COMMANDS` 注册表 `importlib.import_module` 惰性加载 | 命令实现可能来自扩展，静态分析只保证注册表条目 |
| `src/octop/infra/utils/env_file.py`（`apply_env_file`） | 启动时把 `~/.octop/env` 注入进程环境 | 宿主机 env 文件内容不在 Git 仓内，本地复现须用临时文件模拟 |
| `src/octop/infra/server.py:409-412`（`ensure_cli_path` / `apply_env_file`） | 启动期把用户级 npm bin 目录加入 `PATH`，影响连接器 CLI 探测 | 不同宿主 PATH 差异会导致连接器可用性不同 |
| `src/octop/infra/connectors/gateway/cli_runner.py` | 连接器 CLI 以子进程方式调用，argv 由运行期拼装 | 子进程可执行文件是否安装属运行期事实，不可据源码推断已就绪 |

## 4. 静态分析局限与回读纪律

- 本套文档基于 `src/octop/` 的静态事实与 `git ls-files` 闭包生成，未执行真实 LLM 调用、未连接外部 IM 平台、未启动浏览器/桌面会话；行为类结论（如工具执行结果）一律以运行期为准。
- 语义近邻词命中不等于原词覆盖：下结论前必须 `Read(path, offset, limit)` 复核符号、配置键或字典字段字面存在，详见 [`overview/glossary.md`](../overview/glossary.md) 的命名对照。
- 关键阈值与状态迁移集中在 [`contracts/configuration.md`](../contracts/configuration.md)、[`contracts/error-codes.md`](../contracts/error-codes.md) 与 [`operations/pitfalls-and-adr.md`](pitfalls-and-adr.md)，修改前请按其中 `路径:行号` 回读源码。
