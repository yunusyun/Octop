---
kind: downstream-contract
scope: backup-remote-storage
status: draft
origin: generated
source_paths: [src/octop/infra/backup/remote/providers/s3.py, src/octop/infra/backup/remote/providers/webdav.py, src/octop/infra/backup/remote/providers/dropbox.py, src/octop/config.py]
symbols: [S3Provider, head_bucket, list_objects_v2, WebDavProvider, _client, BackupConfig]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：远端备份存储（S3 / WebDAV）

自动备份把本地 `~/.octop/` 快照推送到 S3 兼容对象存储或 WebDAV 服务器；本页展开 boto3 与 httpx 调用处的真实参数字典与返回解包字段。Dropbox 适配器当前是显式桩，不产生出向请求。存储后端总表见 [数据与底座](../../architecture/data-and-adapter.md)，下游注册见 [上下游集成总览](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| S3 客户端构造 | `boto3.client("s3", endpoint_url, aws_access_key_id, aws_secret_access_key, region_name, config=Config(...))` | `src/octop/infra/backup/remote/providers/s3.py:106`、`:108-119` |
| boto3 重试配置 | `retries={"max_attempts":3,"mode":"standard"}`、`s3={"addressing_style":"virtual","payload_signature_version":"s3v4"}` | `src/octop/infra/backup/remote/providers/s3.py:112-119` |
| WebDAV 客户端 | `httpx.AsyncClient` | `src/octop/infra/backup/remote/providers/webdav.py:132` |
| Dropbox 状态 | 抛 `BACKUP_REMOTE_UNSUPPORTED`，无出向实现 | `src/octop/infra/backup/remote/providers/dropbox.py:11` |
| 备份策略配置 | `BackupConfig`（`auto_enabled`、`schedule`、`retention_count`、六个 `include_*`、`remote_enabled`、`remote_backend_id`） | `src/octop/config.py:94`、`:97-107` |
| 默认值 | `schedule="cron:0 4 * * *"`、`retention_count=7`、`include_chats=False` | `src/octop/config.py:98`、`:99`、`:105` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| S3 / WebDAV provider | `src/octop/api/routers/backup.py` 的备份与恢复接口 | `POST /api/admin/backup/*` | `src/octop/api/routers/backup.py:327` |
| `BackupConfig` 解析 | `load_config` → `_parse_backup_section` | 启动时读取 | `src/octop/config.py:221`、`:725` |
| 环境变量覆盖 | `OCTOP_BACKUP_*` 系列 | 运行期覆盖 | `src/octop/config.py:726-799` |
| 远端开关校验 | `remote_enabled` 要求 `remote_backend_id` | 启动拒绝非法配置 | `src/octop/config.py:800` |

## 3. 逐方法请求字典契约（Outbound Payload Dict）

### 3.1 S3 / boto3 调用参数

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `endpoint_url` | `str` | 必填 | — | `storage_backends.endpoint` | `src/octop/infra/backup/remote/providers/s3.py:108` |
| `aws_access_key_id` / `aws_secret_access_key` | `str` | 必填 | — | 加密凭据解密后注入 | `:109-110` |
| `region_name` | `str` | 必填 | — | `storage_backends.region` | `:111` |
| `config.retries.max_attempts` / `config.retries.mode` | `int` / `str` | 必填 | `3` / `standard` | 常量 | `:112-113` |
| `config.s3.addressing_style` / `config.s3.payload_signature_version` | `str` | 必填 | `virtual` / `s3v4` | 常量 | `:114-119` |
| `Bucket` | `str` | 列举/上传必填 | — | `list_objects_v2(**{"Bucket": ...})` | `:228-234` |
| `Key` | `str` | 上传/下载/删除必填 | — | 对象键 | `:192-193`、`:287`、`:306` |

### 3.2 WebDAV 请求头与动作

| 下游字典键 / 方法 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `PROPFIND` 头 `Depth`、`Content-Type` | `dict` | 探测必填 | `{"Depth":"0","Content-Type":"application/xml; charset=utf-8"}` | `src/octop/infra/backup/remote/providers/webdav.py:184-187` |
| `PUT` 头 `Content-Length` | `str` | 上传必填 | 文件字节长度 | `:251-254` |
| `MOVE` 头 `Destination`、`Overwrite` | `dict` | 改名必填 | `{"Destination":dest,"Overwrite":"T"}` | `:268` |
| `httpx.AsyncClient.request` | 调用 | 必填 | 方法 + base_url + headers | `:181` |

## 4. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `head_bucket` 响应 | `dict` | 仅用于连通性判定 | `src/octop/infra/backup/remote/providers/s3.py:170` |
| `head_object` 响应 | `dict` | 与 `upload_file` 成对校验对象存在 | `:192-193` |
| `Contents[]` | `list[dict]` | 遍历对象列表 | `:235` |
| `Contents[].Key` / `.Size` | `str` / `int` | 对象键与大小 | `:236-237` |
| `IsTruncated` / `NextContinuationToken` | `bool` / `str` | 分页续传令牌 | `:238-264` |
| WebDAV `PROPFIND` XML | `bytes` | 由 httpx 响应体解析 | `src/octop/infra/backup/remote/providers/webdav.py:181` |

**黑盒边界**：S3 兼容服务与 WebDAV 服务端实现不在本仓；S3 的底层 HTTP 请求体由 `boto3`/`botocore` 构造，本仓只记录上述调用参数与解包键，见 [认知边界声明](../../operations/boundary.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 新增备份包含项：改 `src/octop/config.py:97-107` 的 `BackupConfig` → 同步 `_parse_backup_section`（`:221-257`）与 `OCTOP_BACKUP_INCLUDE_*` 环境变量分支（`:743-780`）→ 更新 [配置手册](../../contracts/configuration.md)。
- 修改 S3 客户端参数：改 `src/octop/infra/backup/remote/providers/s3.py:106-119` → 核对 `head_bucket`、列举、上传、下载、删除五个调用点的参数一致性 → 跑备份相关单测。
- 调整 WebDAV 动作头：改 `src/octop/infra/backup/remote/providers/webdav.py:184-268` → 同步 [部署与运行时](../../operations/deployment-and-runtime.md) 的远端存储边界说明。
- 特殊协议陷阱：`remote_enabled=True` 但 `remote_backend_id` 为空会在启动期直接抛 `ValueError`（`src/octop/config.py:800`）；Dropbox 是未实现的桩，调用会返回 `BACKUP_REMOTE_UNSUPPORTED`，禁止按已实现适配器对待。
