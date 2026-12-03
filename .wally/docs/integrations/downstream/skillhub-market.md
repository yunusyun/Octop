---
kind: downstream-contract
scope: skillhub-market
status: draft
origin: generated
source_paths: [src/octop/infra/skills/skillhub_market.py, src/octop/infra/skills/skillhub_common.py, src/octop/infra/skills/skills_hub.py]
symbols: [SEARCH_ENDPOINT, RANKING_ENDPOINTS, _http_request, _fetch_search_json, search_skillhub, download_skillhub_package, fetch_skillhub_rankings, parse_skillhub_package, skill_market_failure_status]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：SkillHub 技能市场

SkillHub（默认 origin 由 `SKILL_MARKET_ORIGIN` 提供，另有一套 ClawHub 客户端见 `skills_hub.py`）提供技能检索、榜单与 ZIP 包下载；本仓业务封装为 `src/octop/infra/skills/skillhub_market.py`，协议为原生 `urllib.request` HTTP，成功判定是 `HTTP 200` + 响应结构合法。错误翻译见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 业务封装文件 | `src/octop/infra/skills/skillhub_market.py` | 全文 |
| 底层传输 | `urllib.request.urlopen` + `Request` | `src/octop/infra/skills/skillhub_market.py:89-145` |
| 端点常量 | `SEARCH_ENDPOINT="/api/v1/search"`、`DOWNLOAD_ENDPOINT="/api/v1/download"`、`RANKING_ENDPOINTS` 六类 | `src/octop/infra/skills/skillhub_market.py:33-42` |
| Host 解析 | `_resolve_host` → `skill_market_origin(host)`（`src/octop/infra/skills/skillhub_common.py:30`） | `src/octop/infra/skills/skillhub_market.py:82-86` |
| 公共请求头 | `Accept` + `User-Agent: octop-skillhub-market/1.0` | `src/octop/infra/skills/skillhub_market.py:96-102` |
| 默认超时 | 搜索/榜单 `10.0s`，下载 `30.0s` | `src/octop/infra/skills/skillhub_market.py:348-353`、`:304-309` |
| 体积上限 | JSON `_MAX_JSON_BYTES = 4 MiB`；包 `_MAX_HTTP_BYTES`；ZIP 解压上限 64 MiB | `src/octop/infra/skills/skillhub_market.py:43-50`、`:225-227` |
| 成功判定 | 搜索响应必须是含 `results` 数组的 dict；榜单响应必须是 dict；包必须是含根 `SKILL.md` 的合法 ZIP | `src/octop/infra/skills/skillhub_market.py:166-167`、`:343-344`、`:283-284` |

`RANKING_ENDPOINTS` 六个键：`hot`→`/api/v1/showcase/hot`、`featured`、`newest`、`recommended`、`trending`、`paid`（`src/octop/infra/skills/skillhub_market.py:35-42`）。

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `search_skillhub` | `api/routers/skills.py` 技能市场搜索路由 | 技能浏览/安装 | `src/octop/infra/skills/skillhub_market.py:348` |
| `download_skillhub_package` | 技能包导入（`skill_package_from_skillhub.py`） | 技能安装 | `src/octop/infra/skills/skillhub_market.py:365` |
| `fetch_skillhub_rankings` | `/skills/hub/rankings` 路由 | 榜单展示 | `src/octop/infra/skills/skillhub_market.py:380` |
| `skill_market_failure_status` | 路由异常映射 | 错误翻译 | `src/octop/infra/skills/skillhub_market.py:65-71` |

## 3. 封装方法总清单

| 序号 | 函数签名 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `search_skillhub(query, *, limit=50, host=None, timeout=10.0) -> list[dict]` | `GET /api/v1/search?q=&limit=` | 读 | `limit` 钳制 `1..100`，`asyncio.to_thread` | `src/octop/infra/skills/skillhub_market.py:348-362` |
| 2 | `download_skillhub_package(slug, *, host=None, timeout=30.0) -> list[tuple[str,bytes]]` | `GET /api/v1/download?slug=` | 读 | 包体 `MAX_HTTP_BYTES` 上限，ZIP 校验 | `src/octop/infra/skills/skillhub_market.py:365-377` |
| 3 | `fetch_skillhub_rankings(ranking_type, *, host=None, timeout=10.0) -> dict` | `GET /api/v1/showcase/{type}` | 读 | `all` 时 6 路 `asyncio.gather(return_exceptions=True)` | `src/octop/infra/skills/skillhub_market.py:380-436` |
| 4 | `parse_skillhub_package(payload) -> list[tuple[str,bytes]]` | 本地 ZIP 校验 | 纯函数 | 条目数/压缩比/路径穿越检查 | `src/octop/infra/skills/skillhub_market.py:256-285` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `search_skillhub` → `GET /api/v1/search`

#### A. 发往下游的组装字典表

```json
{"q": "<query 或 'a'>", "limit": 50}
```

| 下游键 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换 | 组装行号 |
|---|---|---|---|---|---|
| `q` | `str` | 必填 | `query.strip() or "a"` | 入参去空白，空串回退 `"a"` | `src/octop/infra/skills/skillhub_market.py:359` |
| `limit` | `int` | 必填 | `50` | `max(1, min(limit, 100))` 钳制 | `src/octop/infra/skills/skillhub_market.py:155` |
| `Accept` | header | 必填 | `application/json` | 常量 | `src/octop/infra/skills/skillhub_market.py:99` |
| `User-Agent` | header | 必填 | `octop-skillhub-market/1.0` | 常量 | `src/octop/infra/skills/skillhub_market.py:100` |

#### B. 下游返回字典与解包规则表

| 返回键路径 | 类型 | 提取 / 兜底 / 转换 | 解包行号 |
|---|---|---|---|
| `results` | `list` | 非 list 抛 `SkillHubMarketError("response must contain a results array")` | `src/octop/infra/skills/skillhub_market.py:166-167` |
| `results[i].slug` | `str` | `str(raw.get("slug") or "").strip()`，空则跳过该元素 | `src/octop/infra/skills/skillhub_market.py:173-175` |
| `results[i].name` | `str` | `displayName` → `name` → `slug` 依次兜底 | `src/octop/infra/skills/skillhub_market.py:178` |
| `results[i].description` | `str` | `summary` → `description` → `""` | `src/octop/infra/skills/skillhub_market.py:179` |
| `results[i].version` | `str` | `version` → `""` | `src/octop/infra/skills/skillhub_market.py:180` |

结果结构由 `item = dict(raw)` 复制后覆写 `slug/name/description/version` 四个键（`src/octop/infra/skills/skillhub_market.py:176-181`），其余远端键原样透传。

### 4.2 `download_skillhub_package` → `GET /api/v1/download`

| 请求键 | 类型 | 值来源 | 组装行号 |
|---|---|---|---|
| `slug` | `str` | `urlencode({"slug": slug})` | `src/octop/infra/skills/skillhub_market.py:294` |
| `Accept` | header | `application/zip,application/octet-stream,*/*` | `src/octop/infra/skills/skillhub_market.py:297` |

返回解包是二进制 ZIP：`_validate_zip` 拒绝绝对路径、`..` 部件、盘符前缀、符号链接、加密条目与超高压缩比（`src/octop/infra/skills/skillhub_market.py:185-236`）；若唯一顶层目录下含 `SKILL.md`，自动剥离该层前缀（`:274-282`）；最终必须存在根 `SKILL.md`，否则抛 `SkillHubPackageError`（`:283-284`）。文本文件内容经 `coerce_utf8_text_bytes` 强制 UTF-8（`:266`）。

### 4.3 `fetch_skillhub_rankings("all")`

`all` 模式对六个 `RANKING_ENDPOINTS` 并发拉取，逐节成功写入 `rankings[name]`，失败写入 `errors[name]=str(row)` 并 `logger.warning`（`src/octop/infra/skills/skillhub_market.py:401-425`）；全部失败时若都是超时抛 `SkillHubMarketTimeout`，否则抛 `SkillHubMarketError`（`:427-431`）。返回骨架 `{"rankings": {...}, "errors": {...}}`（`:433-436`），`errors` 为对旧客户端兼容的可选附加键。

### 4.4 下游错误码拦截与翻译

| 下游条件 | 本仓转换 | 代码行号 |
|---|---|---|
| `HTTPError 404` | `SkillHubSkillNotFound` → `skill_market_failure_status` = 404 | `src/octop/infra/skills/skillhub_market.py:132-136`、`:67-68` |
| `URLError` reason 是 `TimeoutError` / 裸 `TimeoutError` | `SkillHubMarketTimeout` → 504 | `src/octop/infra/skills/skillhub_market.py:138-143`、`:69-70` |
| 其它 `HTTPError` / `HTTPException` / `OSError` | `SkillHubMarketError` → 502 | `src/octop/infra/skills/skillhub_market.py:137-145`、`:71` |
| 响应声明 `Content-Length` 超限或分块累计超限 | `SkillHubPackageTooLarge` | `src/octop/infra/skills/skillhub_market.py:106-128` |
| JSON 解析失败 / `results` 结构非法 | `SkillHubMarketError("Invalid JSON…")` / `"must contain a results array"` | `src/octop/infra/skills/skillhub_market.py:162-167` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **给该下游方法新增入参键**：改 `src/octop/infra/skills/skillhub_market.py:155` 的 `urlencode` 字典 → 核对 `api/routers/skills.py` 调用点传参 → 更新 [`../topology-and-mapping.md`](../topology-and-mapping.md) 场景 C → 更新单测 `tests/unit/skills/` 并执行 `uv run pytest tests/unit/skills -q`。
- **特殊协议陷阱**：布尔/数值参数一律走 `urlencode`；`limit` 上限硬钳制 100；ZIP 条目路径必须过 `_safe_zip_path`，否则目录穿越；`all` 榜单用 `return_exceptions=True`，单节失败不拖垮整页。
- **另有一套 ClawHub 客户端** `src/octop/infra/skills/skills_hub.py:143-170`（`OCTOP_SKILLS_HUB_*` 路径与指数退避），与本篇不是同一封装，修改时勿混用配置键。
