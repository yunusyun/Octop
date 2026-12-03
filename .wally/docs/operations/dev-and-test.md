---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [Makefile, pyproject.toml, conftest.py, AGENTS.md, .githooks/pre-commit]
symbols: [make_all, PYTEST_JOBS, testpaths, markers, filterwarnings]
upstream: [INDEX.md, architecture/index.md]
downstream: [operations/deployment-and-runtime.md, contracts/configuration.md]
---

# 构建启动与单测验证手册

运行期版本约束、本地启动验证闭环与修改代码后的回归选型；全部命令核实自 `Makefile`、`pyproject.toml` 与 `AGENTS.md` §6，禁止裸 `pytest`（一律 `uv run pytest`）。分层与模块归属见 [`../architecture/index.md`](../architecture/index.md)，配置项见 [`../contracts/configuration.md`](../contracts/configuration.md)，部署验证见 [`deployment-and-runtime.md`](deployment-and-runtime.md)。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源 | 备注 |
|---|---|---|---|
| 安装依赖 | `make install-dev`（`uv sync` 或 `pip install -e ".[dev]"`） | `Makefile:84-85` | Python 3.12+、Node 18+、uv |
| 安装 git 钩子 | `make install-hooks` | `Makefile:82` | 指向 `.githooks`，提交时跑 `make all` + 前端 build |
| 本地启动 | `make dev`（前后端 auto-reload）或 `octop run` | `Makefile:52-54`、`README.md:262-269` | 默认 `127.0.0.1:8088` |
| 前端 dev | `make dev-frontend` / `cd dashboard && npx tsc -b` | `Makefile:53`、`AGENTS.md` §6 | Vite `:5173` |
| 前端产物 | `make build-frontend` | `Makefile:95-102` | 输出 `src/octop/dashboard/` |
| 打包 | `make build`（frontend + wheel） | `Makefile:92-93` | hatchling，见 `pyproject.toml:1-3` |
| 冒烟自检 | `curl http://127.0.0.1:8088/api/health` | `src/octop/api/routers/health.py:13-35` | 预期 `{"ok": true, ...}`，免 JWT |
| 全量单测 | `uv run pytest -m "not live"` 或 `make test` | `pyproject.toml:217-224`、`Makefile:67` | 跳过 live / slow |
| 单元子集 | `uv run pytest tests/unit -x -q` | `AGENTS.md` §6 | 改单模块优先精准用例 |
| 静态检查 | `make lint`（ruff）、`make typecheck`（mypy --strict） | `pyproject.toml:135-153` | `line-length=100`、`python_version=3.12` |
| 军用门槛 | `make all` | `Makefile:62` | `format-all + lint + typecheck + test` |
| CI 完整门槛 | `make check-all` | `Makefile:79` | 含前端 lint/typecheck |

`pyproject.toml:220-224` 声明三个 marker：`live`（真实 LLM/外部服务，缺省跳过）、`slow`（集成/真实 harness/浏览器）、`postgresql`（需 `OCTOP_TEST_DATABASE_URL`）。`filterwarnings`（`:230-232`）静默 starlette fork 的 `StarletteDeprecationWarning`。

## 2. 源码模块 → 必跑回归测试映射表

| 被修改源码 | 必跑测试目录 | 覆盖契约点 | 精确命令 |
|---|---|---|---|
| `src/octop/config.py` | `tests/unit/test_config.py`（或 `tests/unit/infra/`） | 环境变量覆盖、损坏配置不回写、密钥不回显 | `uv run pytest tests/unit -k config -q` |
| `src/octop/infra/db/` | `tests/unit/db/` | `_schema_version` 水位、迁移幂等、参数化 SQL | `uv run pytest tests/unit/db -q` |
| `src/octop/infra/gateway/` | `tests/unit/gateway/` | 斜杠短路、会话键、流投影 | `uv run pytest tests/unit/gateway -q` |
| `src/octop/infra/agents/` | `tests/unit/agents/` | 专家生命周期、工作区路径 | `uv run pytest tests/unit/agents -q` |
| `src/octop/infra/cron/` | `tests/unit/cron/` | 触发器校验、任务状态机 | `uv run pytest tests/unit/cron -q` |
| `src/octop/infra/connectors/` | `tests/unit/connectors/` | 目录解析、MCP 帧、OAuth | `uv run pytest tests/unit/connectors -q` |
| `src/octop/api/routers/` | `tests/unit/api/` | 鉴权、归属、错误映射 | `uv run pytest tests/unit/api -q` |
| `src/octop/cli/` | `tests/unit/cli/` | Offline/Embedded 分层 | `uv run pytest tests/unit/cli -q` |
| `src/octop/i18n/` | `tests/unit/i18n/` | en/zh 键 parity、domain helper | `uv run pytest tests/unit/i18n -q` |
| `src/octop/infra/skills/` | `tests/unit/skills/` | ZIP 校验、字典键拼装 | `uv run pytest tests/unit/skills -q` |
| `src/octop/infra/market/` | `tests/unit/market/` | 目录缓存与错误分类 | `uv run pytest tests/unit/market -q` |
| `src/octop/infra/bridge/` | `tests/unit/bridge/` | WS 帧协商与错误翻译 | `uv run pytest tests/unit/bridge -q` |
| `dashboard/` | `cd dashboard && npx tsc -b`、`npm run lint` | 前端类型与风格 | `make check-all` |

## 3. 测试环境隔离与 Mock / Fixture 规范

1. **临时目录隔离**：涉及 `OCTOP_HOME` 的测试用 `monkeypatch.setenv("OCTOP_HOME", str(tmp_path))`，断言用 `Path` 拼接而非 `~/.octop/...` 字符串形状（`AGENTS.md` §7 跨平台规范）。
2. **后台守护静默**：构造 `OctopServer` 传 `serve_background=False`（`src/octop/infra/server.py:400`），避免 Cron / Proactive 守护线程并发读写临时库。
3. **跨平台**：POSIX-only 行为加 `@pytest.mark.skipif(os.name != "posix", reason="…")`；禁止硬编码 `/`、`/proc`、`~` 等路径，用 `tests/support/fakes.py` 的 `fake_bin_path` 与 `tmp_path`。
4. **Fixture 复用**：`tests/support/`（`fakes`、`auth`、`http`、`scenarios`、`app`）、`tests/integration/conftest.py` 提供共享夹具，新增单测禁止自创破坏隔离的写法。
5. **提交禁令**：不提交测试生成的临时数据库、日志、向量快照或会话记录（`AGENTS.md` 仓库约定）；`make all` 由 `.githooks/pre-commit` 在提交时强制执行。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增源码子包：在 `tests/unit/<同名>/` 补测试目录，并更新本页第 2 节映射表。
2. 改 Schema：同步迁移 SQL 对、repo、`tests/unit/db/` 与 [`../business/domain-models/index.md`](../business/domain-models/index.md)。
3. 改路由：跑 `uv run pytest tests/unit/api -q` 并人工看 `/api/docs` 卡片可读（需 `enable_api_docs=true`）。
4. 改 i18n：`uv run pytest tests/unit/i18n -q` 校验后端与前端键一致。
