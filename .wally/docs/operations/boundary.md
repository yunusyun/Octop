---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [AGENTS.md, pyproject.toml, src/octop/infra/agents/manager.py, src/octop/api/app.py, src/octop/config.py, src/octop/infra/extensions.py, src/octop/infra/utils/paths.py, src/octop/infra/setup/tls/acme_issue.py, src/octop/infra/connectors/qcc.py]
symbols: [OctopConfig, extension_hooks, PathLayout, issue_certificate_http01, ClientNetwork]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/pitfalls-and-adr.md, integrations/index.md]
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

界定本套 `.wally/docs/` 已核验的源码快照边界、仓库外不可见的黑盒服务、静态分析局限与生成物可信度等级，防止 Agent 脑补仓外实现或把语义弱命中当字面证据。全站术语见 [术语表](../overview/glossary.md)，出向字典总表见 [上下游集成总览](../integrations/index.md)。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c27531` @ `4999b14d41639134e0ad552c5735429624ccdf8f`。
- **生成模式与覆盖目录**：`FULL`。已完整扫描 `src/octop/`（`api/`、`cli/`、`i18n/`、`infra/` 全部 26 个子包及 `config.py`、`launch.py`）、`dashboard/`、`tests/`、`deploy/`、`docs/`、`scripts/`、`plugins/`、`desktop/`、`fnos/`、`Makefile`、`pyproject.toml`、`.env.example`、`.github/workflows/`、`.wally/`。逐目录对账见 [组件技术架构总表](../architecture/index.md) §3，未映射源码目录为 `0`。
- **生成物可信度声明**：除显式标为 `origin: human` 或 `status: verified` 的人工精修页外，本套文档全部为 `status: draft`、`origin: generated`；Agent 改动核心逻辑前必须按页内 `path:line` 回读源码字面核验。
- **已保护页面**：本次生成未发现 `origin: human` 或 `status: verified` 的既有页面；`.wally/docs/integrations/index.md` 原为 `wally-init` 预留的 `thin` 骨架（`status: draft`、`origin: generated`），按增量规则以真实内容覆写。SOP 权威页（`apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/`）保持原样，仅在 [INDEX.md](../INDEX.md) 中作为外部引用链接。
- **目录与文件名**：`.wally/docs/` 的目录名、YAML 键名、源码符号与字典 Key 保持英文/原样；全部标题、表头、正文与验收报告使用 `zh-CN`。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

以下目标仅在本仓存在出向调用封装或 CLI 调用，其**服务端内部实现不在本仓库内**；出向请求/响应字典契约已按本仓代码逐系统记录于 `integrations/downstream/`，远端内部逻辑严禁猜测。

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| `octop-harness`（Agent loop、工具、技能、检查点） | `src/octop/infra/agents/manager.py:2268` | 仅 `stream(agent_id, req)` 调用签名与生命周期锁 | 模型请求字典、工具 schema、检查点实现 |
| `octop-gateway`（IM 通道协议） | `src/octop/infra/gateway/gateway.py:271` | `Gateway.boot` 装配与会话推送入口 | 各 IM 平台协议、媒体上传、限流 |
| `octop-memory`（记忆召回与排序） | `pyproject.toml:25` | wheel 依赖声明 | 记忆表结构、召回与排序算法 |
| `octop-browser`（CDP、DOM、截图） | `pyproject.toml:42` | wheel 依赖声明 | 浏览器会话与截图实现 |
| Let's Encrypt / ACME CA | `src/octop/infra/setup/tls/acme_issue.py:25`、`:76` | 目录 URL、`ClientV2` 调用参数、挑战令牌落地 | `newOrder` / `authorization` / CSR 报文由外部 `acme` 库构造 |
| QCC MCP 与动态 OAuth MCP 服务 | `src/octop/infra/connectors/qcc.py:90`；`src/octop/infra/connectors/oauth/mcp.py:104` | `tools/call` 参数名、OAuth 表单字典键 | 远端工具实现、授权服务器内部逻辑 |
| 厂商网关（Gitea、RAGFlow、腾讯新闻、微信读书、百度地图等） | `src/octop/infra/connectors/gateway/adapters/gitea.py:251` | 各家请求头与查询参数字面键 | 远端 API 内部字段与限流配额 |
| 腾讯云 ASR / TTS / CVM / Monitor / OAuth | `src/octop/infra/voice/adapters.py:190`；`src/octop/infra/cloud/tencent.py:95` | TC3 签名字段、CVM `Offset`/`Limit`、STS 请求体 | SDK 内部 JSON 报文、真实线上配额 |
| OpenAI / 小米 Mimo / edge-tts | `src/octop/infra/voice/adapters.py:110`、`:265`、`:373` | 请求体字典与 SSE 解包键 | 模型服务端实现与计费口径 |
| SkillHub / Skillset / 门户市场 | `src/octop/infra/skills/skillhub_market.py:104`；`src/octop/infra/market/http.py:99` | `q`、`slug`、`results[]` 等字典键 | 市场索引、榜单与下载服务端逻辑 |
| 云协作对端实例 | `src/octop/infra/bridge/manager.py:1112` | `hello` 八键帧、`type` 判别键、应用心跳 | 对端内部实现与跨实例路由 |
| S3 兼容存储 / WebDAV | `src/octop/infra/backup/remote/providers/s3.py:106` | boto3 调用参数、`PROPFIND`/`MOVE` 头 | 对象存储与 WebDAV 服务端 |
| 重排供应商与 LLM 端点 | `src/octop/infra/knowledge/rerank.py:114` | `model`、`query`、`documents`、`top_n` 与 `results[]` 解包 | 模型内部打分与限流 |
| Web 搜索供应商 | `src/octop/infra/utils/search_probe.py:86` | 探测用 JSON 结构 | 搜索服务端排序与配额 |

按 `AGENTS.md:44-54` 的约定，上述运行时库的行为改动必须落在各自仓库，本仓只负责装配；`pyproject.toml:24-27` 是它们在依赖清单中的唯一锚点。

## 3. 动态分发与运行期注入边界

| 动态机制位置（`路径:行号`） | 机制说明 | Agent 注意事项 |
|---|---|---|
| `src/octop/api/app.py:345` (`extension_hooks("configure_app")`，定义于 `src/octop/infra/extensions.py:74`) | 插件在运行期注入 FastAPI 配置钩子，静态路由表看不到这些端点 | 排障需结合已安装插件目录，勿把缺失路由误判为未实现 |
| `src/octop/api/app.py:334` (`enable_mobile`) | `capabilities.mobile.enabled` 为真才挂载 `mobile` 路由 | 同一份代码在不同实例上路由集合不同 |
| `src/octop/config.py:596` (`load_config`) | 读取宿主机 `~/.octop/config.json`，文件内容不在 Git 仓内 | 测试时用临时文件模拟，禁止硬编码真实配置值 |
| `src/octop/infra/utils/paths.py:24` (`OCTOP_HOME`) | 运行期目录根由环境变量指向宿主文件系统 | 目录树契约见 [部署与运行时](deployment-and-runtime.md)，测试须 `monkeypatch.setenv` |
| `src/octop/cli/main.py:69` (`importlib.import_module`) | CLI 命令按名称懒加载，静态 import 图不完整 | 排查命令缺失时查 `src/octop/cli/registry.py:6` 的注册表而非 import 语句 |
| `src/octop/infra/connectors/gateway/protocol.py:41` (`tools/call`) | MCP 工具名经字符串分发表动态路由 | 新增工具需同时更新目录与适配器，详见 [厂商网关契约](../integrations/downstream/connector-gateway.md) |
| `src/octop/infra/setup/tls/challenge.py:28` (`challenge_store`) | HTTP-01 令牌保存在进程内存单例 | 多 worker 或重启后令牌失效，静态分析无法体现 |

## 4. 静态分析局限与弱命中纪律

- 符号调用树基于真实源码行号与 import 边编译，但跨线程投递、APScheduler 作业、`subprocess` 与动态工具分发处静态搜索会断链；已显式桥接于 [主干调用链全景](../overview/callchain-panorama.md) 与 [定时投递流程](../business/wf-cron-delivery.md)。
- 语义近邻词弱命中不等于原词被覆盖：任何字段名、错误码、字典 Key 在下结论前必须 `Read` 原文核验字面出现；本仓未找到字面实现的地方统一写明「本仓未包含服务端实现」或「由外部库构造」，不拼接猜测。
- 图只从真实 AST / 调用边编译；本套文档不写入原始 prompt、密钥、令牌或本机日志内容。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增外部下游：先在 [上下游集成总览](../integrations/index.md) 登记并独立成篇展开请求/返回字典 → 在本页 §2 补黑盒行 → 更新 [错误码字典](../contracts/error-codes.md) 与 [配置手册](../contracts/configuration.md)。
- 升级 `pyproject.toml:24-27` 的运行时库版本：同步 `uv.lock`、[构建与单测映射](dev-and-test.md) 的 `make all`，并复核本页 §2 的边界描述。
- 新增动态分发点：在本页 §3 登记，并在 [高危雷区](pitfalls-and-adr.md) 标注静态分析盲区。
- 基准快照推进前必须确认工作树源码干净、无未解决漂移且全部 `.wally/docs` 管理页通过 G1–G5；部分更新或含未提交源码时保留旧基线，详见 `.wiki-meta.json` 的 `verification` 字段。
