---
kind: downstream-contract
scope: octop-market
status: draft
origin: generated
source_paths: [src/octop/infra/market/http.py, src/octop/infra/market/source.py]
symbols: [portal_base, remote_base, is_market_archive_url, is_local_network_failure, fetch_json, fetch_bytes, cached, _load_portal, PortalMarketError, sort_recent]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Octop Portal 插件/专家市场

`src/octop/infra/market/` 从 Octop Portal 拉取插件/专家目录、从远程对象 origin 下载包体；协议为 `urllib.request` HTTP，成功判定是目录响应 `success == true` 且 `data.items` 为数组。环境变量覆盖见 [`../../contracts/configuration.md`](../../contracts/configuration.md)，错误翻译见 [`../../contracts/error-codes.md`](../../contracts/error-codes.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 目录站点 | `DEFAULT_PORTAL_BASE="https://octop.cloud"`，`OCTOP_PORTAL_ORIGIN` 覆盖（空值禁用远程目录） | `src/octop/infra/market/http.py:17`、`:30-34` |
| 对象站点 | `DEFAULT_REMOTE_BASE="https://download.octop.cloud"`，`OCTOP_MARKET_REMOTE_ORIGIN` 覆盖（仅保留 origin） | `src/octop/infra/market/http.py:16`、`:37-55` |
| 目录端点 | `GET {portal}/api/market/{plugins\|experts}` | `src/octop/infra/market/source.py:48-64` |
| 公共请求头 | `Accept: application/json` + `User-Agent: Octop` | `src/octop/infra/market/http.py:94-97` |
| 超时与上限 | `FETCH_TIMEOUT_SECONDS=8.0`、`MAX_INDEX_BYTES=1 MiB`、`MAX_ARCHIVE_BYTES=32 MiB`、`READ_CHUNK=64 KiB` | `src/octop/infra/market/http.py:19-22` |
| 成功判定 | `payload` 是 dict、`payload["success"] is True`、`data["items"]` 是 list | `src/octop/infra/market/source.py:58-63` |
| 包 URL 白名单 | `is_market_archive_url` 只放行与 `remote_base()` 同 scheme/host/port 的 URL | `src/octop/infra/market/http.py:58-68` |
| 目录缓存 | `_CACHE_TTL_SECONDS=30.0`，双槽加锁 | `src/octop/infra/market/source.py:16-45` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 业务流 | 调用点锚点 |
|---|---|---|---|
| `cached("plugins")` / `cached("experts")` | `market/plugins.py`、`market/experts.py` | 市场列表 | `src/octop/infra/market/source.py:31-45` |
| `fetch_json` / `fetch_bytes` | `market/install.py`、`source.py` | 目录与包下载 | `src/octop/infra/market/http.py:85-127` |
| `is_market_archive_url` | `market/install.py` | 安装前 URL 校验 | `src/octop/infra/market/http.py:58-68` |
| `is_local_network_failure` | 路由错误分类 | 断网 vs 目录故障 | `src/octop/infra/market/http.py:71-82` |

## 3. 封装方法总清单

| 序号 | 函数签名 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `fetch_json(url, *, limit) -> Any` | 任意目录 URL | 读 | `utf-8-sig` 解码，`MAX_INDEX_BYTES` 上限 | `src/octop/infra/market/http.py:85-90` |
| 2 | `fetch_bytes(url, *, limit) -> bytes` | 包体 URL | 读 | 分块累计 `>limit` 抛 `"response too large"` | `src/octop/infra/market/http.py:93-127` |
| 3 | `cached(scope) -> list[dict]` | `/api/market/{scope}` | 读 | 30s 进程内缓存，`clear_market_cache` 可清 | `src/octop/infra/market/source.py:23-45` |
| 4 | `_load_portal(scope) -> list[dict]` | `/api/market/{scope}` | 读 | `sort_recent` 按时间排序，过滤非 dict 项 | `src/octop/infra/market/source.py:48-64` |
| 5 | `remote_base()` / `portal_base()` | 配置解析 | 纯函数 | origin 归一化，带路径会被剥离 | `src/octop/infra/market/http.py:30-55` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 目录响应（`GET /api/market/plugins` 与 `/experts`）

#### A. 发往下游的组装项

请求为无 body 的 GET，仅注入固定头：`Accept=application/json`、`User-Agent=Octop`（`src/octop/infra/market/http.py:94-97`）；URL 由 `f"{base}/api/market/{scope}"` 拼装（`src/octop/infra/market/source.py:52`），无查询参数字典。

#### B. 下游返回字典与解包规则表

| 返回键路径 | 类型 | 提取 / 兜底 / 转换 | 解包行号 |
|---|---|---|---|
| `success` | `bool` | 必须 `is True`，否则 `PortalMarketError("portal catalog is invalid")` | `src/octop/infra/market/source.py:58-59` |
| `data` | dict | 非 dict 时 `items=None` → 抛错 | `src/octop/infra/market/source.py:60-61` |
| `data.items` | `list` | 非 list 抛错；逐项 `isinstance(item, dict)` 过滤 | `src/octop/infra/market/source.py:61-64` |
| `data.items[]` | dict | 经 `sort_recent` 排序后原样返回给调用方 | `src/octop/infra/market/source.py:64`、`normalize.py` |

### 4.2 `fetch_bytes` 响应与错误拦截

| 响应条件 | 本仓行为 | 代码行号 |
|---|---|---|
| `status == 404` | `PortalMarketError("not found", status=404)` | `src/octop/infra/market/http.py:101-102` |
| `status >= 400` | `PortalMarketError(f"http {status}", status=status)` | `src/octop/infra/market/http.py:103-104` |
| 累计字节 `> limit` | `PortalMarketError("response too large")` | `src/octop/infra/market/http.py:111-113` |
| `HTTPError` | `PortalMarketError(f"http {exc.code}", status=exc.code)` | `src/octop/infra/market/http.py:118-119` |
| `URLError` | `PortalMarketError(f"unreachable: {reason}", network=is_local_network_failure(exc))` | `src/octop/infra/market/http.py:120-125` |
| `TimeoutError` | `PortalMarketError("timeout", network=True)` | `src/octop/infra/market/http.py:126-127` |

`is_local_network_failure` 只把 `socket.gaierror`、`TimeoutError` 与 errno 集合 `ENETUNREACH/ENETDOWN/EHOSTUNREACH/EHOSTDOWN/ENONET` 判为本地断网，HTTP 响应与 TLS 失败不算（`src/octop/infra/market/http.py:23-27`、`:71-82`）。

### 4.3 私有市场兼容

`OCTOP_MARKET_REMOTE_ORIGIN` 允许私有市场把包体托管在自有 origin，`is_market_archive_url` 逐项比对 scheme/host/port（`src/octop/infra/market/http.py:64-68`）；`OCTOP_PORTAL_ORIGIN` 置空即完全禁用远程目录（`src/octop/infra/market/http.py:31-34`）。人写契约见 `docs/private-market.md`。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **给目录响应新增字段**：改 `src/octop/infra/market/source.py:58-64` 的校验与 `normalize.py` 的 `sort_recent` → 核对 `market/plugins.py` / `experts.py` 消费点 → 更新 [`../topology-and-mapping.md`](../topology-and-mapping.md) → 跑 `uv run pytest tests/unit/market -q`。
- **特殊协议陷阱**：`fetch_json` 用 `utf-8-sig` 解码（容忍 BOM）；包 URL 必须过 origin 白名单，否则 SSRF 风险；`cached` 只缓存**成功**结果，失败不写缓存（`src/octop/infra/market/source.py:39-45`）。
- **配置联动**：新增 origin 变量时同步 [`../../contracts/configuration.md`](../../contracts/configuration.md) 第 2.2 节、`deploy/docker/docker-compose.yml` 的 `environment` 列表与 `.env.example`。
