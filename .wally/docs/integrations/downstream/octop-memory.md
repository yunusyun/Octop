---
kind: downstream-contract
scope: octop-memory
status: draft
origin: generated
source_paths: [src/octop/api/common/memory_client.py, src/octop/infra/agents/memory_sharing.py, src/octop/infra/agents/memory/backend.py, pyproject.toml]
symbols: [memory_namespace, memory_db_path, _MemoryCache, call_memory_rpc, service_url, SharingSession, open_memory_kwargs, Bridge]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：octop-memory 记忆服务

`octop-memory`（`pyproject.toml:25`）在本仓有两条边界：一是经 `octop_memory.adapters.bridge.handlers.Bridge` 的**同进程 JSON-RPC 2.0** 调用（`api/common/memory_client.py`），二是经 `httpx` 的**独立服务 admin API**（`infra/agents/memory_sharing.py`，默认 `http://127.0.0.1:8790`）。服务端内部实现不在本仓，见 [`../../operations/boundary.md`](../../operations/boundary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 同进程 Bridge | `Bridge(memory).handle(payload)`，`payload` 为 JSON-RPC 2.0 dict | `src/octop/api/common/memory_client.py:73-88`、`:194-200` |
| 独立服务 URL | `service_url()`：`OCTOP_MEMORY_SERVICE_URL` 或默认 `http://127.0.0.1:8790`，`rstrip("/")` | `src/octop/infra/agents/memory_sharing.py:22-26` |
| 记忆命名空间 | `memory_namespace(agent_id) = f"agent_{agent_id}"` | `src/octop/api/common/memory_client.py:23-28` |
| SQLite 路径 | `.octop/memory.sqlite`（新布局）或根 `memory.sqlite`（旧布局） | `src/octop/api/common/memory_client.py:31-46` |
| 实例缓存 | `_MemoryCache` LRU，`_MAX_CACHED=16`，键含 `fingerprint` | `src/octop/api/common/memory_client.py:54-100` |
| 成功判定 | `response` 不含 `"error"` 键，返回 `response["result"]` | `src/octop/api/common/memory_client.py:200-215` |
| 归属前置 | `require_agent_owner_row(...)` 先校验 agent 归属 | `src/octop/api/common/memory_client.py:160` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 业务流 | 调用点锚点 |
|---|---|---|---|
| `call_memory_rpc` | `api/routers/memory.py`、`memory_sharing.py`、`memory_mcp.py` | 仪表盘记忆管理 | `src/octop/api/common/memory_client.py:151` |
| `_open_memory_for_agent` | `call_memory_rpc` | 实例获取 | `src/octop/api/common/memory_client.py:106` |
| `memory_db_path` / `memory_db_path_for_cfg` | 记忆瘦身控制 | 备份/恢复 | `src/octop/api/common/memory_client.py:31-51` |
| `service_url` / `SharingSession` | `api/routers/memory_sharing.py` | 专家↔空间绑定 | `src/octop/infra/agents/memory_sharing.py:22-36` |
| `invalidate_cached_memory` | 记忆维护完成后 | 缓存失效 | `src/octop/api/common/memory_client.py:218-219` |

## 3. 封装方法总清单

| 序号 | 函数签名 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `call_memory_rpc(*, agent_id, method, params, user, as_user, server) -> Any` | `Bridge.handle` JSON-RPC | 读写 | 缓存 LRU 16，维护期命中 `AGENT_BUSY` 直接拒绝 | `src/octop/api/common/memory_client.py:151-215` |
| 2 | `_open_memory_for_agent(server, agent_id)` | `Memory(namespace=..., backend=..., backend_config=...)` | 读 | 指纹变化才重建实例 | `src/octop/api/common/memory_client.py:106-148` |
| 3 | `open_memory_kwargs(...)` | backend 配置解析 | 纯函数 | SQLite / PostgreSQL 双后端 | `src/octop/infra/agents/memory/backend.py` |
| 4 | `service_url()` | admin API base | 读 | 每次读环境变量 | `src/octop/infra/agents/memory_sharing.py:25-26` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `call_memory_rpc` → `Bridge.handle`

#### A. 发往下游的组装字典表

```json
{"jsonrpc": "2.0", "id": 1, "method": "<method>", "params": {}}
```

| 下游字典键 | 类型 | 必填 | 默认值 / 固定值 | 值来源与转换 | 组装行号 |
|---|---|---|---|---|---|
| `jsonrpc` | `str` | 必填 | `"2.0"` | 常量字面量 | `src/octop/api/common/memory_client.py:195` |
| `id` | `int` | 必填 | `1` | 固定值 | `src/octop/api/common/memory_client.py:196` |
| `method` | `str` | 必填 | — | 上游 `method` 透传 | `src/octop/api/common/memory_client.py:197` |
| `params` | `dict` | 必填 | `{}` | `params or {}` | `src/octop/api/common/memory_client.py:198` |
| `params.manual_documents`（条件） | `dict` | `method=="promote_candidate"` 且候选带 `manual_revision` | — | 从工作区 `USER.md` / `MEMORY.md` 下载字节后解码注入 | `src/octop/api/common/memory_client.py:181-193` |

#### B. 下游返回字典与解包规则表

| 返回键路径 | 类型 | 提取 / 兜底 / 转换 | 解包行号 |
|---|---|---|---|
| `result` | `any` | 无 `error` 时 `return response["result"]` | `src/octop/api/common/memory_client.py:215` |
| `error.code` | `int` | `-32010` → `NOT_FOUND`；`-32602` → `INTERNAL_ERROR(status=400)`；`-32601` → `INTERNAL_ERROR` | `src/octop/api/common/memory_client.py:205-213` |
| `error.message` | `str` | `err.get("message", "memory bridge error")` 兜底 | `src/octop/api/common/memory_client.py:204` |
| 其它 `error.code` | `int` | 统一 `OctopError(INTERNAL_ERROR, message)` | `src/octop/api/common/memory_client.py:214` |

### 4.2 `Memory` 构造参数字典

`_MemoryCache.get_or_open` 以 `Memory(namespace=ns, backend=backend, backend_config=backend_config)` 构造（`src/octop/api/common/memory_client.py:82-87`），三项来自 `open_memory_kwargs(agent_id, cfg, octop_config, workspace_dir)`（`:122-127`）；指纹 `f"{ns}:{backend}:{backend_config}"`，若处于 `restore` 维护阶段追加 `:restore:{job_id}:{phase}`（`:128-133`）。

### 4.3 独立服务会话结构

`SharingSession` 字段：`token`、`space_id`、`scopes`、`expires_at`、`stored_at`（`src/octop/infra/agents/memory_sharing.py:31-36`）；会话按用户存于内存 `_SessionStore`，短时持有，文件注释明确「无长生命周期会话，后续可加而不改接口」（`:1-8`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增 `method`**：核对 `src/octop/api/common/memory_client.py:194-199` 信封不变，只需在调用方传新 `method`；若下游新增错误码，必须在 `:201-214` 补翻译并登记 [`../../contracts/error-codes.md`](../../contracts/error-codes.md) 第 3 节。
- **特殊协议陷阱**：`promote_candidate` 且候选含 `manual_revision` 时会额外注入 `manual_documents`，改工作区文件名（`USER.md` / `MEMORY.md`）会静默丢字段；维护期十个 `phase` 命中即抛 `ErrorCode.AGENT_BUSY`（`:165-179`），不要在此时做同步写。
- **缓存一致性**：改 `backend_config` 或完成记忆维护后必须调 `invalidate_cached_memory`（`:218-219`），否则 LRU 复用旧实例；`MemorySlimControl` 停机顺序见 `src/octop/launch.py:170-179`。
- **回归命令**：`uv run pytest tests/unit/api -q` 与 `tests/unit/memory*`，并核对 [`../topology-and-mapping.md`](../topology-and-mapping.md) 场景 D 信封。
