---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [Makefile, pyproject.toml, tests/conftest.py, tests/integration/conftest.py, .github/workflows/ci.yml, AGENTS.md, mise.toml, .pre-commit-config.yaml]
symbols: [all, lint, typecheck, test, test-fast, _isolated_user_home, tmp_octop_home, pytest_collection_modifyitems]
upstream: [INDEX.md, architecture/dashboard-and-cli.md]
downstream: [operations/deployment-and-runtime.md, contracts/configuration.md]
---

# 构建启动与单测验证手册（Agent Verification Playbook）

运行时基线为 Python 3.12+（`pyproject.toml:11`）、uv 包管理与 Node 20（`mise.toml:13-17`）；默认交付门槛是 `make all` 全绿（`AGENTS.md:34`）。所有命令核实自 `Makefile`、CI 与 `pyproject.toml`，均使用 `uv run pytest`，禁止裸 `pytest`（`AGENTS.md:368`）。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源（`路径:行号`） | 备注 / 前置环境变量 |
|---|---|---|---|
| 安装依赖 | `uv sync` | `Makefile:309`（`install` 目标 `:306`） | Python 3.12+；`mise.toml:13` |
| 安装 Git 钩子 | `make install-hooks` | `Makefile:298`、`:300` | 设置 `core.hooksPath=.githooks`，提交前跑 `make all` |
| 启动服务 | `octop run` | `pyproject.toml:111`；`src/octop/launch.py:183` | CLI 经 `src/octop/cli/registry.py:9` 懒加载 |
| 冒烟自检 | `GET /api/health` | `src/octop/api/routers/health.py:14` | 完全免登；未完成首装时仍放行 |
| 格式化 | `make format-all` | `Makefile:287` | 后端 Ruff + 前端 Prettier 写入 |
| 静态检查 | `make lint` | `Makefile:207`、`:209`、`:211` | `ruff check src tests` + `ruff format --check` |
| 类型检查 | `make typecheck` | `Makefile:220`、`:222` | `mypy src/octop`（`pyproject.toml:149-153` strict） |
| 全量单测 | `make test` | `Makefile:225`、`:227` | `pytest -n $(PYTEST_JOBS) -m "not live"` |
| 快速单测 | `make test-fast` | `Makefile:230`、`:232` | 追加 `and not slow` 过滤 |
| 单文件/单用例 | `uv run pytest tests/unit/agents -x -q` | `AGENTS.md:214` | 改单模块优先跑精准用例 |
| 前端类型检查 | `cd dashboard && npx tsc -b` | `Makefile:277`、`:279` | UI 改动后必跑 |
| 构建前端 | `make build-frontend` | `Makefile:96`、`:98`、`:101` | 产物输出到 `Makefile:19` 的 `src/octop/dashboard` |
| 交付总闸 | `make all` | `Makefile:204` | `format-all + lint + typecheck + test` |

## 2. 源码模块 → 必跑回归测试映射表

| 被修改的源码文件 / 目录 | 必跑测试文件 | 关键测试函数 / 覆盖契约点 | 精确运行命令 |
|---|---|---|---|
| `src/octop/config.py` | `tests/unit/infra/`、`tests/unit/db/test_db_pool.py` | 配置覆盖优先级、损坏文件拒绝、schema 版本 `v == 26` | `uv run pytest tests/unit/db/test_db_pool.py -q` |
| `src/octop/api/deps.py`、`middleware/jwt_auth.py` | `tests/unit/api/test_jwt_auth_middleware.py:24` | 免登白名单、Bearer 提取、滑动续期 | `uv run pytest tests/unit/api/test_jwt_auth_middleware.py -q` |
| `src/octop/api/app.py` | `tests/integration/` 路由用例 | 路由挂载、异常映射、SPA 兜底 | `uv run pytest tests/integration -x -q` |
| `src/octop/infra/agents/manager.py` | `tests/unit/agents/test_agent_registry.py:107` | 生命周期锁、启动前置、热重载脏标记 | `uv run pytest tests/unit/agents -q` |
| `src/octop/infra/cron/` | `tests/unit/cron/` | 触发器校验、会话归属、任务类型分发 | `uv run pytest tests/unit/cron -q` |
| `src/octop/infra/gateway/` | `tests/unit/gateway/` | 会话键拼装、消息投影、IM 归一化 | `uv run pytest tests/unit/gateway -q` |
| `src/octop/infra/connectors/` | `tests/unit/connectors/` | OAuth 字典键、MCP 工具调用、凭据加密 | `uv run pytest tests/unit/connectors -q` |
| `src/octop/infra/db/migrations/` | `tests/unit/db/` | SQLite/PostgreSQL 双方言迁移与版本水印 | `uv run pytest tests/unit/db -q` |
| `src/octop/i18n/`、`dashboard/src/locales/` | `tests/unit/i18n/` | en/zh 键树一致性与 domain helper | `uv run pytest tests/unit/i18n -q` |
| `src/octop/cli/` | `tests/unit/test_cli_main.py:10` | 懒加载命令注册、根选项解析 | `uv run pytest tests/unit/test_cli_main.py -q` |
| `dashboard/` | `dashboard/src/test/` | 前端组件与路由 | `cd dashboard && npx vitest run` |

## 3. 测试环境隔离与 Mock / Fixture 编写规范

从 `tests/conftest.py` 与 `tests/integration/conftest.py` 提取的硬约定（新增单测必须复用）：

1. **临时目录隔离**：`_isolated_user_home`（`tests/conftest.py:73`）用 `tmp_path_factory.mktemp("user-home")`（`:83`）并 `monkeypatch.setenv("HOME")`（`:84`）与 `USERPROFILE`（`:85`）；注意隔离靠 `HOME` 而非 `OCTOP_HOME`。`tmp_octop_home`（`:97`）创建 `~/.octop`（`:99-100`）。
2. **慢测自动标记**：`pytest_collection_modifyitems`（`tests/conftest.py:35`）对集成测试自动加 `slow`（`:38`），`_SLOW_TEST_MODULES` 定义于 `:15`。
3. **远端市场静默**：`tests/integration/conftest.py:37` 的 autouse `_disable_remote_market` 用 `monkeypatch.setenv("OCTOP_PORTAL_ORIGIN", "")`（`:39`）阻止集成测试出网。
4. **夹具层级**：`app_client`（`:43`）、`patched_app_client`（`:52`）、`env`（`:61`）、`env_with_provider`（`:81`）、`env_with_agent`（`:91`）、`env_with_channel`（`:199`）、`env_fake_harness`（`:241`）按依赖顺序复用。
5. **Marker 契约**：`live`（`pyproject.toml:221`，真实 LLM/外部服务，默认跳过）、`slow`（`:222`）、`postgresql`（`:223`，需 `OCTOP_TEST_DATABASE_URL`，见 `tests/support/postgresql.py:15-16`）。
6. **跨平台铁律**：POSIX 专属行为用 `@pytest.mark.skipif(os.name != "posix", ...)`，禁止硬编码 POSIX 路径（`AGENTS.md:344-351`）；CI 同时跑 Linux 与 Windows（`.github/workflows/ci.yml:154`）。
7. **提交禁令**：禁止提交测试生成的临时数据库、日志、向量快照或会话记录，也未把 `.wally/docs` 之外的生成物写入源码树。

## 4. CI 与质量门禁

| CI 作业 | 定义位置（`路径:行号`） | 执行命令 | 备注 |
|---|---|---|---|
| `quality` | `.github/workflows/ci.yml:14` | `make install`、`:36` `make lint`、`:39` `make typecheck`、`:42` `make test PYTEST_JOBS=logical` | Python 3.12 矩阵 |
| `dashboard` | `.github/workflows/ci.yml:44` | Node 20 前端构建 | `:57` |
| `command-install` | `.github/workflows/ci.yml:74` | CLI 安装验证 | — |
| `helm` | `.github/workflows/ci.yml:127` | Chart 校验 | — |
| `test-windows` | `.github/workflows/ci.yml:154` | `make install/lint/typecheck/test`（`:167-176`） | 跨平台必过 |
| `live-tests` | `.github/workflows/ci.yml:178` | 真实凭据用例（`:199-215`） | 无 `LIVE_*` Secret 时自动跳过 |

另有 11 个辅助工作流位于 `.github/workflows/`：`codeql.yml`、`docker-publish.yml`、`release.yml`、`sync-main-to-develop.yml` 等；`.pre-commit-config.yaml:2-7` 固定 ruff `v0.4.0`。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改构建脚本：改 `Makefile` 目标后同步 `AGENTS.md:206-217` 的命令清单、本页 §1 与 CI 作业调用，避免文档与脚本漂移。
- 新增依赖：改 `pyproject.toml:13` 后同步 `uv.lock`、[配置手册](../contracts/configuration.md) 与 CI 的 `make install`。
- 新增测试夹具：复用 `tests/conftest.py:73` 的隔离模式，禁止自创破坏 HOME 隔离的写法；涉及 `OCTOP_HOME` 的用例按 `AGENTS.md:351` 显式 `monkeypatch.setenv`。
- schema 变更：成对迁移 + 提升 `tests/unit/db/test_db_pool.py:149` 版本断言，详见 [数据与底座](../architecture/data-and-adapter.md)。
- 交付前按 `AGENTS.md:405` 跑 `make all`，并对照 [高危雷区](pitfalls-and-adr.md) 复核是否有存量死代码导致单测漏测。
