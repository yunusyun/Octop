---
kind: downstream-contract
scope: skillhub-and-market
status: draft
origin: generated
source_paths: [src/octop/infra/skills/skillhub_market.py, src/octop/infra/skills/skillhub_common.py, src/octop/infra/market/http.py, src/octop/infra/utils/search_probe.py, src/octop/infra/errors.py]
symbols: [_http_request, _fetch_search_json, _download_skillhub_package, _fetch_ranking_json, fetch_json, looks_like_ssl_error]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：SkillHub / 专家市场 / 联网搜索探测

三类同源的出向 HTTP 客户端：技能市场 `SkillHub`（`https://api.skillhub.cn`）、专家/门户市场（`OCTOP_PORTAL_ORIGIN` 等）与联网搜索能力探测。本页展开真实请求字典键与返回解包字段；市场服务端实现不在本仓，见 [认知边界声明](../../operations/boundary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| SkillHub 搜索端点 | `"/api/v1/search"` | `src/octop/infra/skills/skillhub_market.py:33` |
| SkillHub 下载端点 | `"/api/v1/download"` | `src/octop/infra/skills/skillhub_market.py:34` |
| 榜单端点集合 | `hot` / `featured` / `newest` / `recommended` / `trending` / `paid` | `src/octop/infra/skills/skillhub_market.py:35-42` |
| 默认主机常量 | `DEFAULT_SKILLHUB_HOST="https://api.skillhub.cn"` | `src/octop/infra/skills/skillhub_common.py:14` |
| 市场源环境变量 | `SKILL_MARKET_ORIGIN`、`SKILLSET_ORIGIN` | `src/octop/infra/skills/skillhub_common.py:30`、`:40` |
| 门户市场环境变量 | `OCTOP_PORTAL_ORIGIN`、`OCTOP_MARKET_REMOTE_ORIGIN` | `src/octop/infra/market/http.py:33`、`:44` |
| HTTP 客户端 | `urllib.request.Request` + `urlopen`（带超时） | `src/octop/infra/skills/skillhub_market.py:96`、`:104`；`src/octop/infra/market/http.py:99` |
| 请求头 | `Accept`、`User-Agent: octop-skillhub-market/1.0` | `src/octop/infra/skills/skillhub_market.py:99`、`:100` |
| 门户市场请求头 | `Accept: application/json`、`User-Agent: Octop` | `src/octop/infra/market/http.py:94-97` |

本仓源码中**没有**字面名为 `SKILLHUB*` 的环境变量，市场地址由上述常量与 `SKILL_MARKET_ORIGIN` 等键提供；`SKILLHUB_SSL_FAILED` 是错误码枚举值而非环境变量（`src/octop/infra/errors.py:132`）。

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `_fetch_search_json` | 技能市场搜索路由 | `GET /api/skills/market/search` | `src/octop/infra/skills/skillhub_market.py:148` |
| `_download_skillhub_package` | 技能包导入 | `src/octop/api/routers/skill_packages.py:341` | `src/octop/infra/skills/skillhub_market.py:288` |
| `_fetch_ranking_json` | 榜单聚合 | `fetch_skillhub_rankings` | `src/octop/infra/skills/skillhub_market.py:318`、`:433` |
| `fetch_json` | 专家市场/门户数据 | `src/octop/api/routers/experts.py:527` | `src/octop/infra/market/http.py:85`、`:99` |
| 搜索能力探测 | 模型/搜索供应商探测 | `src/octop/infra/utils/search_probe.py:86` | `src/octop/infra/utils/search_probe.py:100-141` |

## 3. 逐方法请求字典契约（Outbound Payload Dict）

### 3.1 技能搜索（`src/octop/infra/skills/skillhub_market.py:148-180`）

| 下游字典键 / 查询参数 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `q` | `str` | 必填 | — | 上游搜索关键词 `query` | `:155` |
| `limit` | `int` | 必填 | 常量上限 | 单页条数 | `:155` |
| `Accept` | `str` 头 | 必填 | `application/json` | 统一头 | `:99` |
| `User-Agent` | `str` 头 | 必填 | `octop-skillhub-market/1.0` | 统一头 | `:100` |

### 3.2 技能下载（`src/octop/infra/skills/skillhub_market.py:288-297`）

| 下游字典键 / 查询参数 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `slug` | `str` | 必填 | 榜单/搜索结果条目的 `slug` | `:294` |
| 完整 URL | `str` | 必填 | `DOWNLOAD_ENDPOINT` 与 `slug` 拼接 | `:296` |
| `Accept` | `str` 头 | 必填 | 下载响应类型 | `:297` |

### 3.3 门户市场与联网搜索探测

| 下游目标 | 请求字典 / 头的真实键 | 调用点（`路径:行号`） |
|---|---|---|
| 门户 / 远端市场 | `Accept: application/json`、`User-Agent: Octop`、`FETCH_TIMEOUT_SECONDS` | `src/octop/infra/market/http.py:94-97`、`:99` |
| 联网搜索供应商 | 按供应商构造的 JSON 探测体（Tavily、Brave、DeepSeek、Google、Kimi、Yuanbao） | `src/octop/infra/utils/search_probe.py:86`、`:100-141` |
| Skillset 市场 | `looks_like_ssl_error` 判定 SSL 类失败 | `src/octop/infra/agents/experts/skillhub_market.py:533` |

## 4. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `data["results"]` | `list[dict]` | 缺失时 `data.get("results")`，再次取 `data["results"]` | `src/octop/infra/skills/skillhub_market.py:166`、`:170` |
| `results[].slug` | `str` | 主键，去重与下载入参 | `:173`、`:177` |
| `results[].displayName` / `name` | `str` | 回退到 `name` | `:178` |
| `results[].summary` / `description` | `str` | 回退到 `description` | `:179` |
| `results[].version` | `str` | 版本号透传 | `:180` |
| 榜单响应 | `dict` | 聚合为 `{"rankings": ...}`，异常聚合为 `{"errors": ...}` | `:433`、`:435` |
| 门户响应 | `dict` | 读 `success`、`data`、`items` | `src/octop/infra/market/source.py:58-61` |

## 5. 下游错误码拦截与翻译

| 下游错误 / 条件 | 本仓拦截位置（`路径:行号`） | 转换后的本仓错误码 / 兜底返回值 |
|---|---|---|
| SSL 握手失败 | `src/octop/infra/agents/experts/skillhub_market.py:533` (`looks_like_ssl_error`) | `SSL_ERROR="ssl_error"` (`:101`) → `SKILLHUB_SSL_FAILED` |
| 市场请求异常 | `src/octop/infra/errors.py:132` | `SKILLHUB_SSL_FAILED`，HTTP 502（`:316`） |
| 技能导入 URL 不受信 | `src/octop/infra/errors.py:110` | `SKILL_IMPORT_UNSUPPORTED_URL` |
| 技能包下载被拒 | `src/octop/infra/errors.py:117` | `SKILL_PACKAGE_DOWNLOAD_DENIED` |

错误文案键在 `src/octop/i18n/en.json:508` 与 `src/octop/i18n/zh.json:508` 同步维护；全量映射见 [错误码字典](../../contracts/error-codes.md)。

## 6. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增市场查询字段：改 `src/octop/infra/skills/skillhub_market.py:155` 参数字典 → 核对 `:166-180` 解包链 → 更新 [参数组装映射](../topology-and-mapping.md) → 跑技能包相关单测。
- 变更市场地址：改 `src/octop/infra/skills/skillhub_common.py:14` 默认常量或 `src/octop/infra/market/http.py:33` 环境变量读取 → 同步 [配置手册](../../contracts/configuration.md) 的市场源小节。
- 新增错误码：按 `src/octop/infra/errors.py:13` 枚举 → `:195` 状态字典 → i18n 双语键的顺序修改，禁止只改一处。
- 特殊协议陷阱：SkillHub 用 `urllib` 而非 `httpx`；`slug` 是下载唯一键；榜单接口失败以 `errors` 聚合而非抛异常，上游必须检查该键。
