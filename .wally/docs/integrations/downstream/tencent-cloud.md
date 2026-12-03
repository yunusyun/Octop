---
kind: downstream-contract
scope: tencent-cloud
status: draft
origin: generated
source_paths: [src/octop/infra/cloud/tencent.py]
symbols: [_post_json, build_authorization, decode_ticket, fetch_sts, refresh_access_token, CloudCredential, CloudCredentialStore, list_regions, list_instances, query_metrics, query_latest_metrics, instance_action, mirror_to_tccli]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：腾讯云（OAuth / CVM / CloudMonitor）

`src/octop/infra/cloud/tencent.py` 为 Workbench 云工作台提供腾讯云 OAuth 票据换 STS、CVM 实例列举/操作与 CloudMonitor 指标查询；协议为 `urllib.request` JSON POST + `tencentcloud-sdk-python` SDK，成功判定是响应可解析且不含 `Error` 字段。凭据加密与回退见 [`../../contracts/configuration.md`](../../contracts/configuration.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 业务封装文件 | `src/octop/infra/cloud/tencent.py` | 全文 |
| OAuth 端点 | `_AUTH_URL="https://cloud.tencent.com/open/authorize"`、`_REDIRECT_URL="https://cli.cloud.tencent.com/oauth"`、`_API_ENDPOINT="https://cli.cloud.tencent.com"` | `src/octop/infra/cloud/tencent.py:55-57` |
| 常量 | `_APP_ID=100038427476`、`_SITE="cn"`、`_LANG="zh-CN"`、`STATE_TTL_S=600`、`CRED_REFRESH_SAFE_S=300`、`ACCESS_REFRESH_SAFE_S=300` | `src/octop/infra/cloud/tencent.py:58-66` |
| 底层传输 | `urllib.request`（OAuth/STS）+ `tencentcloud.*` SDK（CVM/监控） | `src/octop/infra/cloud/tencent.py:86-111`、`:31-38` |
| 默认超时 | `_post_json` / `_profile` 均 `20s` | `src/octop/infra/cloud/tencent.py:95`、`:503-506` |
| 成功判定 | `parsed` 是 dict 且不含 `Error`；否则 `CloudError(json.dumps(parsed["Error"]))` | `src/octop/infra/cloud/tencent.py:107-111` |
| 凭据存储 | SQLite：Fernet 加密 `~/.octop/secrets/cloud/tencent-<uid>.enc`；PostgreSQL：共享 `secrets` 表 | `src/octop/infra/cloud/tencent.py:294-339`、`:425-432` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块 | 业务流 | 调用点锚点 |
|---|---|---|---|
| `build_authorization` / `decode_ticket` / `credential_from_ticket` | `api/routers/cloud.py` OAuth 登录回调 | 云账号授权 | `src/octop/infra/cloud/tencent.py:114-138`、`:222-236` |
| `require_credential` / `list_regions` / `list_instances` | `api/routers/cloud.py` 工作台列表 | CVM 机群概览 | `src/octop/infra/cloud/tencent.py:492-500`、`:524-540`、`:603-630` |
| `query_metrics` / `query_latest_metrics` / `query_cluster_trend` | 云监控图表路由 | 指标与趋势 | `src/octop/infra/cloud/tencent.py:728-774`、`:869-921`、`:958-1051` |
| `instance_action` | 实例开关机/重启路由 | 运维操作 | `src/octop/infra/cloud/tencent.py:1061-1078` |
| `mirror_to_tccli` / `credential_from_tccli` | `cli/commands/cloud.py` 与 ops expert 技能 | tccli 凭据镜像 | `src/octop/infra/cloud/tencent.py:1108-1153`、`:1156-1178` |

## 3. 封装方法总清单

| 序号 | 函数签名 | 下游目标 | 读写 | 幂等 / 重试 / 上限 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `fetch_sts(access_token, site="cn") -> dict` | `POST /get_temp_cred` | 读 | SDK Credential 临时凭证，到期自动续 | `src/octop/infra/cloud/tencent.py:141-154` |
| 2 | `refresh_access_token(refresh_token, open_id, site="cn") -> dict` | `POST /refresh_user_token` | 读 | 剩余 `<300s` 才触发 | `src/octop/infra/cloud/tencent.py:157-173` |
| 3 | `list_regions(credential, *, nocache=False) -> list[dict]` | `CvmClient.DescribeRegions` | 读 | `_REGION_CACHE` TTL 300s | `src/octop/infra/cloud/tencent.py:524-540` |
| 4 | `list_instances(credential, regions, *, nocache=False) -> dict` | `CvmClient.DescribeInstances` | 读 | 16 地域并发 + 30s 缓存，单地域重试 2 次 | `src/octop/infra/cloud/tencent.py:603-630`、`:543-564` |
| 5 | `query_metrics(...)` / `query_latest_metrics(...)` / `query_cluster_trend(...)` | `MonitorClient.GetMonitorData` | 读 | 6 指标并发、`BATCH_INSTANCE_LIMIT=50`、二分降级 | `src/octop/infra/cloud/tencent.py:728-774`、`:869-921`、`:958-1051` |
| 6 | `instance_action(credential, *, region, instance_id, action) -> dict` | `CvmClient.Start/Stop/RebootInstances` | 写 | **禁自动重试** | `src/octop/infra/cloud/tencent.py:1061-1078` |
| 7 | `mirror_to_tccli(...) -> str` | 本地 `~/.tccli/<profile>.credential` | 写 | 原子 `os.replace` + 0600，返回 `ok/skipped/failed` | `src/octop/infra/cloud/tencent.py:1108-1153` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `fetch_sts` → `POST /get_temp_cred`

#### A. 发往下游的组装字典表

```json
{"TraceId": "<uuid4>", "AccessToken": "<accessToken>", "Site": "cn"}
```

| 下游字典键 | 类型 | 必填 | 默认值 / 固定值 | 值来源与转换 | 组装行号 |
|---|---|---|---|---|---|
| `TraceId` | `str` | 必填 | `str(uuid.uuid4())` | 每次新建 | `src/octop/infra/cloud/tencent.py:144` |
| `AccessToken` | `str` | 必填 | — | `decode_ticket` 校验票据含 `accessToken` | `src/octop/infra/cloud/tencent.py:136-137`、`:144` |
| `Site` | `str` | 必填 | `"cn"` | 票据 `site` 或 `_SITE` | `src/octop/infra/cloud/tencent.py:144`、`:224` |
| `Content-Type` | header | 必填 | `application/json` | 常量 | `src/octop/infra/cloud/tencent.py:91` |

#### B. 下游返回字典与解包规则表

| 返回键路径 | 类型 | 提取 / 兜底 / 转换 | 解包行号 |
|---|---|---|---|
| `SecretId` | `str` | `str(payload["SecretId"])`，缺失抛 `CloudError("临时凭证响应缺少字段")` | `src/octop/infra/cloud/tencent.py:148`、`:153-154` |
| `SecretKey` | `str` | 同上 | `src/octop/infra/cloud/tencent.py:149` |
| `Token` | `str` | `str(payload.get("Token") or "")` 允许空 | `src/octop/infra/cloud/tencent.py:150` |
| `ExpiresAt` | `float` | `float(payload["ExpiresAt"])` | `src/octop/infra/cloud/tencent.py:151` |
| `Error`（顶层） | object | 存在即抛 `CloudError(json.dumps(...))` | `src/octop/infra/cloud/tencent.py:109-110` |

### 4.2 `refresh_access_token` → `POST /refresh_user_token`

请求字典 `{"TraceId", "RefreshToken", "OpenId", "Site"}`（`src/octop/infra/cloud/tencent.py:159-165`）；返回解包 `AccessToken → access_token`、`ExpiresAt → access_expires_at`（`:168-171`）。

### 4.3 CVM / CloudMonitor SDK 请求字段

| 方法 | 请求对象字段（真实赋值） | 返回解包键 | 锚点 |
|---|---|---|---|
| `DescribeInstancesRequest` | `Offset=0`、`Limit=100` 循环翻页 | `InstanceSet[].InstanceId/InstanceName/Placement.Zone/InstanceState/OsName/PublicIpAddresses/PrivateIpAddresses/CreatedTime/CPU/Memory`、`TotalCount` | `src/octop/infra/cloud/tencent.py:567-600` |
| `GetMonitorDataRequest` | `Namespace="QCE/CVM"`、`MetricName`、`Period`、`StartTime`、`EndTime`、`Instances=[{"Dimensions":[{"Name":"InstanceId","Value":id}]}]` | `DataPoints[].Timestamps/Values/Dimensions` | `src/octop/infra/cloud/tencent.py:701-725`、`:805-814` |
| `Start/Stop/RebootInstancesRequest` | `InstanceIds=[instance_id]`；`stop` 额外 `StoppedMode="STOP_CHARGING"` | `{"instance_id", "action", "accepted": True}` | `src/octop/infra/cloud/tencent.py:1054-1078` |

`_METRICS` 字典把本仓键映射到云监控指标名：`cpu→CpuUsage`、`mem→MemUsage`、`load→CpuLoadavg`、`disk_usage→CvmDiskUsage`、`net_in→LanIntraffic`、`net_out→LanOuttraffic`（`src/octop/infra/cloud/tencent.py:70-79`）；`query_metrics` 返回骨架 `{"instance_id", "region", "series", "fetched_at", "cached"}`（`:766-772`）。

### 4.4 `mirror_to_tccli` 写出的凭证文件字典

| 键路径 | 类型 | 来源 | 行号 |
|---|---|---|---|
| `type` | `str` | 固定 `"oauth"` | `src/octop/infra/cloud/tencent.py:1129` |
| `secretId` / `secretKey` / `token` / `expiresAt` | `str`/`float` | `CloudCredential` | `src/octop/infra/cloud/tencent.py:1130-1133` |
| `oauth.openId` / `accessToken` / `expiresAt` / `refreshToken` / `site` | `str`/`float` | 同对象 | `src/octop/infra/cloud/tencent.py:1134-1140` |

`credential_from_tccli` 反向读回时要求 `type == "oauth"` 且 `secretId/secretKey` 非空（`:1162-1177`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **给该下游方法新增入参键**：改 `src/octop/infra/cloud/tencent.py:142-145` 的 `_post_json` body → 核对 `api/routers/cloud.py` 与 `cli/commands/cloud.py` 调用点 → 更新 [`../topology-and-mapping.md`](../topology-and-mapping.md) 场景 B → 跑 `uv run pytest tests/unit/cloud -q`。
- **特殊协议陷阱**：`GetMonitorData` 单批最多 50 实例（`BATCH_INSTANCE_LIMIT`，`:778`），批内一台非法会整批失败，故 `_get_monitor_series` 用二分递归降级（`:783-866`）；`stop` 必须带 `StoppedMode="STOP_CHARGING"`；写操作 `instance_action` 禁止自动重试。
- **凭据安全**：`_write_private` 强制 0600（`:43-52`），`CloudCredentialStore` 在 PostgreSQL 下走共享 `secrets` 表并 `adopt_local` 一次性导入本地密文（`:389-423`）；远端内部实现属黑盒，见 [`../../operations/boundary.md`](../../operations/boundary.md)。
