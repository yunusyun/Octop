---
kind: downstream-contract
scope: voice-and-tencent-cloud
status: draft
origin: generated
source_paths: [src/octop/infra/voice/adapters.py, src/octop/infra/voice/realtime.py, src/octop/infra/utils/tencent_asr_sign.py, src/octop/infra/cloud/tencent.py, src/octop/infra/setup/tls/preflight.py]
symbols: [transcribe_openai, synthesize_openai, transcribe_tencent, synthesize_tencent, transcribe_mimo, build_asr_v2_url, _post_json, fetch_sts]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：语音服务与腾讯云 API

语音转写/合成适配器（`src/octop/infra/voice/adapters.py`）与腾讯云 OAuth/CVM/Monitor 封装（`src/octop/infra/cloud/tencent.py`）是本仓字典最密集的两处出向封装。本页逐键展开请求构造与返回解包；远端服务端实现不在本仓，见 [认知边界声明](../../operations/boundary.md)，下游总表见 [上下游集成总览](../index.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 语音适配器入口 | `transcribe_openai` / `synthesize_openai` / `transcribe_tencent` / `synthesize_tencent` | `src/octop/infra/voice/adapters.py:94`、`:122`、`:159`、`:205` |
| 其他语音后端 | `synthesize_edge`（edge-tts）、`transcribe_mimo`、`synthesize_mimo` | `src/octop/infra/voice/adapters.py:252`、`:357`、`:390` |
| 腾讯云签名头 | `tc3_headers(service, host, action, version, payload, region)` | `src/octop/infra/voice/adapters.py:178-187` |
| 腾讯云 API 主机 | `asr.tencentcloudapi.com` / `tts.tencentcloudapi.com` | `src/octop/infra/voice/adapters.py:181`、`:227` |
| 云 API 客户端 | `urllib.request.Request` + `urlopen` POST JSON | `src/octop/infra/cloud/tencent.py:86-95` |
| 云 SDK 客户端 | `CvmClient` / `MonitorClient` | `src/octop/infra/cloud/tencent.py:531`、`:701` |
| 实时 ASR WebSocket | `websockets.connect`，签名 URL 由 `build_asr_v2_url` 生成 | `src/octop/infra/voice/realtime.py:134`；`src/octop/infra/utils/tencent_asr_sign.py:39` |

## 2. 本仓上游调用方反查表

| 封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| 语音转写/合成适配器 | `src/octop/api/routers/voice.py` | `POST /api/voice/*` | `src/octop/infra/voice/adapters.py:94` |
| `fetch_sts` / `refresh_access_token` | `src/octop/api/routers/cloud.py` | 云资源绑定 | `src/octop/infra/cloud/tencent.py:141`、`:157` |
| `DescribeInstances` / `GetMonitorData` | 云主机与监控查询 | `src/octop/api/routers/cloud.py` | `src/octop/infra/cloud/tencent.py:575`、`:710` |
| `build_asr_v2_url` | 实时转写会话建立 | 语音流式接口 | `src/octop/infra/voice/realtime.py:134` |

## 3. 逐方法请求字典契约（Outbound Payload Dict）

### 3.1 OpenAI 语音（`src/octop/infra/voice/adapters.py:94-151`）

| 下游字典键路径 | 类型 | 必填条件 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|
| `files["file"]` | `bytes` | 转写必填 | 上传音频二进制 | `:105` |
| `data["model"]` | `str` | 转写必填 | provider 配置模型名 | `:106` |
| `data["language"]` | `str` | 可选 | UI locale 映射 | `:108` |
| `Authorization` | `str` 头 | 必填 | `Bearer` + api_key | `:112` |
| `model`、`input`、`voice`、`speed`、`response_format` | `dict` | 合成必填 | TTS 请求体 | `:137-143` |

### 3.2 腾讯云 ASR / TTS（TC3 签名）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `EngSerViceType` | `str` | 必填 | `16k_zh`；英文时 `16k_en` | `extra["eng_service_type"]` 与语言判断 | `:168-171` |
| `SourceType` | `int` | 必填 | `1` | 常量字面量 | `:173` |
| `VoiceFormat` | `str` | 必填 | `_voice_format(mime)` | 音频 MIME 映射 | `:174` |
| `Data` | `str` | 必填 | base64 音频 | `base64.b64encode(audio)` | `:175` |
| `DataLen` | `int` | 必填 | `len(audio)` | 原始字节长度 | `:176` |
| `Text`、`SessionId`、`ModelType`、`VoiceType`、`Codec`、`Speed` | TTS 字典 | 合成必填 | 见源码 | `synthesize_tencent` 请求体 | `:215-222` |
| `action` / `host` / `version` | TC3 签名参数 | 必填 | `SentenceRecognition` / `asr.tencentcloudapi.com` / `2019-06-14` | `:178-187` |
| 实时 ASR 签名查询串 | `secretid`、`timestamp`、`expired`、`nonce`、`engine_model_type`、`voice_id`、`voice_format`、`needvad`、`signature` | 必填 | 见 `build_asr_v2_url` | `src/octop/infra/utils/tencent_asr_sign.py:56-70` |

### 3.3 小米 Mimo 与腾讯云 OAuth 网关

| 下游系统 | 请求字典真实键 | 调用点（`路径:行号`） |
|---|---|---|
| Mimo ASR | `model`、`messages[{role, content[{type:"input_audio", input_audio{data}}]}]`、`asr_options{language}` | `src/octop/infra/voice/adapters.py:357-371`、`:373` |
| Mimo TTS | `model`、`messages`、`audio{format,voice}`、`stream` | `src/octop/infra/voice/adapters.py:406-414`、`:419` |
| 云 OAuth `fetch_sts` | `{"TraceId", "AccessToken", "Site"}` | `src/octop/infra/cloud/tencent.py:144` |
| 云 OAuth `refresh_access_token` | `{"TraceId", "RefreshToken", "OpenId", "Site"}` | `src/octop/infra/cloud/tencent.py:160-165` |
| 授权跳转查询串 | `scope`、`app_id`、`redirect_url`、`state` | `src/octop/infra/cloud/tencent.py:118-122` |
| CVM SDK 请求 | `request.Offset`、`request.Limit`（JSON 体由 SDK 构造） | `src/octop/infra/cloud/tencent.py:573-575` |

`edge_tts.Communicate(text, voice=voice, rate=rate)`（`src/octop/infra/voice/adapters.py:265`）的 WebSocket 帧由外部库构造，本仓不含其字面实现。

## 4. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| OpenAI 转写 `body["text"]` | `str` | `body.get("text")` 兜底 | `src/octop/infra/voice/adapters.py:118` |
| 腾讯 ASR `Response.Error{Code,Message}` | `dict` | 存在即判定失败 | `:197-201` |
| 腾讯 ASR `Response.Result` | `str` | 转写文本 | `:201` |
| 腾讯 TTS `Response.Audio` | `str` | base64 音频解码 | `:246` |
| Mimo ASR `choices[0].message.content` | `str` | 逐层取用 | `:383-386` |
| Mimo TTS SSE `choices`、`delta`、`audio`、`data` | `dict` | 流式解包 | `:447-454` |
| `fetch_sts` 返回 `SecretId`、`SecretKey`、`Token`、`ExpiresAt` | `dict` | 临时凭据四键 | `src/octop/infra/cloud/tencent.py:148-151` |
| `refresh_access_token` 返回 `AccessToken`、`ExpiresAt` | `dict` | 令牌与过期时间 | `:169-170` |

## 5. 下游错误码拦截与翻译

| 下游错误 / 条件 | 本仓拦截位置（`路径:行号`） | 转换后的本仓错误码 / 兜底 |
|---|---|---|---|
| 语音供应商未启用 | `src/octop/infra/errors.py:103` | `VOICE_PROVIDER_DISABLED` |
| 语音能力不匹配 | `src/octop/infra/errors.py:102` | `VOICE_CAPABILITY_MISMATCH` |
| 实时语音不可用 | `src/octop/infra/errors.py:104` | `VOICE_REALTIME_UNAVAILABLE` |
| 网络异常 | `src/octop/infra/errors.py:131` | `NETWORK_ERROR` |
| TLS 预检失败 | `src/octop/infra/setup/tls/preflight.py:107-108` | 报错阻止证书签发流程 |

全量错误码与 HTTP 状态映射见 [错误码字典](../../contracts/error-codes.md)。

## 6. 共变耦合与修改清单（Agent Co-Change Playbook）

- 给腾讯云请求加字段：改 `src/octop/infra/voice/adapters.py:171-177` 字典 → **必须同步 `tc3_headers` 的签名 payload**（`:178-187`），否则 TC3 签名与请求体不一致 → 更新 [参数组装映射](../topology-and-mapping.md)。
- 修改实时 ASR 签名参数：改 `src/octop/infra/utils/tencent_asr_sign.py:56-70` → 复核 `src/octop/infra/voice/realtime.py:134` 的连接 URL 拼装。
- 变更云 OAuth 请求体：改 `src/octop/infra/cloud/tencent.py:144` 或 `:160-165` → 同步 `:148-151` / `:169-170` 解包键 → 跑云相关单测。
- 特殊协议陷阱：腾讯 ASR 的 `DataLen` 是**原始音频字节数**而非 base64 字符串长度；`SourceType` 固定为 `1`；TTS 与 ASR 使用不同 `host` 与 `action`，不可复用同一签名参数。
