---
kind: downstream-contract
scope: tls-acme
status: draft
origin: generated
source_paths: [src/octop/infra/setup/tls/acme_issue.py, src/octop/infra/setup/tls/challenge.py, src/octop/infra/setup/tls/http_companion.py, src/octop/infra/setup/tls/listeners.py, src/octop/infra/setup/tls/preflight.py, src/octop/api/app.py, src/octop/launch.py]
symbols: [issue_certificate_http01, ChallengeStore, build_http_companion_app, build_listen_plan, ListenPlan, acme_http01_challenge]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Let's Encrypt ACME 与 TLS 监听

`src/octop/infra/setup/tls/` 通过外部 `acme` 库向 Let's Encrypt 申请 HTTP-01 证书，并在本仓内托管验证令牌、HTTP 伴随应用与双端口监听计划。ACME 协议报文由外部库构造，本仓只负责目录发现、订单创建、令牌落地与证书落盘，见 [认知边界声明](../../operations/boundary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 生产 / 暂存目录 URL | `LE_DIRECTORY_PROD`、`LE_DIRECTORY_STAGING` | `src/octop/infra/setup/tls/acme_issue.py:25`、`:26` |
| ACME 库导入 | `from acme import challenges, errors, messages`、`ClientNetwork`、`ClientV2` | `src/octop/infra/setup/tls/acme_issue.py:11-13` |
| 主流程 | `issue_certificate_http01` | `src/octop/infra/setup/tls/acme_issue.py:56` |
| 客户端网络 | `ClientNetwork(account_key, user_agent="octop/0.1")` | `:75` |
| 目录发现 | `messages.Directory.from_json(net.get(directory_url).json())` | `:76` |
| ACME 客户端 | `ClientV2(directory, net=net)` | `:77` |
| 双端口监听计划 | `ListenPlan(bind_host, https_port, http_port, ssl_certfile, ssl_keyfile)` | `src/octop/infra/setup/tls/listeners.py:14`、`:17-21`、`build_listen_plan` `:33` |
| 连通性预检 | `httpx.Client` + `client.get(url)` | `src/octop/infra/setup/tls/preflight.py:107`、`:108` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `issue_certificate_http01` | `src/octop/api/routers/tls.py` 的签发接口 | 管理员 TLS 配置 | `src/octop/infra/setup/tls/manager.py:14` |
| `build_listen_plan` | `run_foreground` 装配监听 | `octop run` 启动 | `src/octop/launch.py:102` |
| `build_http_companion_app` | HTTPS 伴随 HTTP 重定向应用 | 双监听模式 | `src/octop/launch.py:136` |
| `acme_http01_challenge` | FastAPI 挑战路由 | `GET /.well-known/acme-challenge/{token}` | `src/octop/api/app.py:161-166` |

## 3. 逐方法请求字典契约（Outbound Payload Dict）

### 3.1 ACME 账户与订单（`src/octop/infra/setup/tls/acme_issue.py:75-129`）

| 下游字典 / 参数 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `user_agent` | `str` | 必填 | `"octop/0.1"` | 常量字面量 | `:75` |
| `messages.NewRegistration.from_data(email=None, terms_of_service_agreed=True)` | 账户请求 | 必填 | `email=None`、`terms_of_service_agreed=True` | 常量 | `:80-85` |
| `query_registration` | 账户查询 | 必填 | — | ACME 客户端调用 | `:87` |
| `make_csr` | CSR 生成 | 必填 | — | 域名列表生成 | `:98` |
| `client.new_order(csr_pem)` | 订单请求 | 必填 | — | CSR PEM | `:99` |
| `challenges.HTTP01` 选择 | 挑战筛选 | 必填 | `isinstance(chall.chall, challenges.HTTP01)` | `:105` |
| `http01_chall.response(account_key)` / `encode("token")` | 挑战响应 | 必填 | — | `:115`、`:118` |
| `client.answer_challenge(chall_res, response)` | 应答提交 | 必填 | — | 构造好的响应对象 | `:123` |
| `client.poll_and_finalize(order)` / `finalized.fullchain_pem` | 证书获取 | 必填 | — | 轮询订单直至签发 | `:125`、`:129`、`:133` |

**黑盒边界**：ACME `newOrder`、`authorization`、`challenge` 与 CSR 的 HTTP 请求体由外部 `acme` 库构造，本仓源码中没有这些报文字段字典的字面实现；可核实的只有上表列出的调用参数与 `:82-83` 的 `email`、`terms_of_service_agreed` 字面量，见 [认知边界声明](../../operations/boundary.md)。

### 3.2 本地 HTTP-01 令牌存储与伴随应用

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 令牌存储 | `ChallengeStore._responses: dict[str, str]`，键为 token，值为 `key_authorization` | `src/octop/infra/setup/tls/challenge.py:8`、`:13` |
| 写入 / 读取 / 清空 | `set` (`:15-17`)、`get` (`:19-21`)、`clear` (`:23-25`) | `src/octop/infra/setup/tls/challenge.py:15-25` |
| 全局单例 | `challenge_store` | `src/octop/infra/setup/tls/challenge.py:28` |
| 伴随应用路由 | `"/.well-known/acme-challenge/{token}"`，读取 `path_params["token"]` 后查存储 | `src/octop/infra/setup/tls/http_companion.py:36`、`:14-15` |
| 301 重定向 | 非挑战路径重定向到 HTTPS | `src/octop/infra/setup/tls/http_companion.py:24-31` |
| 挑战响应 | 未命中 token 时 `HTTPException(404)`，命中返回 `PlainTextResponse` | `src/octop/api/app.py:164-166` |

## 4. 下游返回与错误解包规则表

| 返回 / 错误条件 | 本仓提取与转换规则 | 解包行号 |
|---|---|---|
| `finalized.fullchain_pem` | 证书链写入 TLS 配置指定路径 | `src/octop/infra/setup/tls/acme_issue.py:129`、`:133` |
| ACME 挑战完成 | `challenge_store.clear()` 清理内存令牌 | `:127` |
| 预检失败 | `httpx` 异常阻止签发 | `src/octop/infra/setup/tls/preflight.py:108` |
| 签发进行中 | `TLS_ISSUE_IN_PROGRESS` | `src/octop/infra/errors.py:107` |
| 域名不匹配 | `TLS_DOMAIN_MISMATCH` | `src/octop/infra/errors.py:108` |
| 资格不满足 | `TLS_NOT_ELIGIBLE` | `src/octop/infra/errors.py:106` |

全量错误码与状态映射见 [错误码字典](../../contracts/error-codes.md)。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 ACME 流程：改 `src/octop/infra/setup/tls/acme_issue.py:75-133` → 同步 `src/octop/infra/setup/tls/challenge.py:15-25` 的令牌生命周期 → 更新 [参数组装映射](../topology-and-mapping.md) 与 [部署与运行时](../../operations/deployment-and-runtime.md)。
- 修改监听计划：改 `src/octop/infra/setup/tls/listeners.py:33` → 同步 `src/octop/launch.py:102-167` 的双监听分支；注意双监听模式强制 `workers=1` 且禁用 reload（`src/octop/launch.py:110-115`）。
- 新增挑战路径：同时改 `src/octop/api/app.py:161` 与 `src/octop/infra/setup/tls/http_companion.py:36`，二者必须字面一致，否则 ACME 校验拿不到令牌。
- 特殊协议陷阱：HTTP-01 令牌只在进程内存中保存（单例 `challenge_store`），多 worker 或进程重启会导致校验失败；这正是双监听模式强制单 worker 的原因之一。
