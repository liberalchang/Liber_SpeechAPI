# Liber Speech

独立语音服务。文字转语音用 Chatterbox，语音转文字用 faster-whisper 或 Qwen3-ASR。主服务只发 HTTP 请求，不在自己的进程里加载这些权重。

**后端仓库**：https://github.com/liberalchang/Liber_SpeechAPI  
**维护镜像仓**：https://github.com/liberalchang/liber_openclaw （子模块路径 `Liber_SpeechAPI/`）

默认本机连接地址：`http://127.0.0.1:5555`

OpenClaw 侧插件见 [liber-speech-provider](https://github.com/liberalchang/liber_openclaw/tree/main/plugins/liber-speech-provider)（ClawHub：[`liber-speech-provider`](https://clawhub.ai/liberalchang/liber-speech-provider)）。

## Agent / 运维：安装后端

Windows / Linux 均可（需 Docker + 推荐 NVIDIA Container Toolkit）。

```bash
# 1. 克隆
git clone https://github.com/liberalchang/Liber_SpeechAPI.git
cd Liber_SpeechAPI

# 或作为 liber_openclaw 子模块：
# git clone --recurse-submodules https://github.com/liberalchang/liber_openclaw.git
# cd liber_openclaw/Liber_SpeechAPI

# 2. 环境变量（不要把填了密钥的 .env 提交进仓库）
cp .env.example .env
# 按需改 LIBER_SPEECH_API_KEY / LIBER_SPEECH_DEVICE / LIBER_SPEECH_MODELS_DIR 等

# 3. 构建并启动（默认端口 5555）
docker compose build
docker compose up -d

# 4. 探活
curl http://127.0.0.1:5555/api/v1/health
curl http://127.0.0.1:5555/api/v1/models
```

PowerShell 等价：

```powershell
git clone https://github.com/liberalchang/Liber_SpeechAPI.git
cd Liber_SpeechAPI
Copy-Item .env.example .env
docker compose build
docker compose up -d
Invoke-RestMethod http://127.0.0.1:5555/api/v1/health
Invoke-RestMethod http://127.0.0.1:5555/api/v1/models
```

`docker-compose.yml` 把宿主机的入口 `server.py`、`speech_service/` 包与 `third_party/` 只读挂进容器。改这些文件后重启容器即可，不必每次重建镜像。改 `Dockerfile` 或 `requirements.txt` 才需要 `docker compose build`。

默认端口是 `5555`。`NVIDIA_VISIBLE_DEVICES` 决定容器能看见哪一张卡。远程客户端把 OpenClaw 插件的 `baseUrl` 改成 `http://<主机IP>:5555`。

## 硬件要求

| 项 | 建议 |
| --- | --- |
| GPU | **推荐 NVIDIA GPU（CUDA）**。`LIBER_SPEECH_DEVICE=cpu` 可跑，但 ASR/TTS/VC 明显更慢，不适合实时听写 |
| 显存 | 服务按请求加载模型，结束后释放（见下方「显存」）。单卡 **≥12GB** 更稳妥跑齐 ASR + TTS + VC；**24GB** 余量大。仅 turbo ASR + 轻量 TTS 时 8GB 级也可能勉强，但高峰与多能力切换更易吃紧 |
| 磁盘 | 模型权重体积大（数十 GB 量级，视启用能力而定），**SSD 推荐**。主要权重见「离线权重」表与 `LIBER_SPEECH_MODELS_DIR`（容器内 `/models`） |
| 网络 | **首次**拉取 Hugging Face / 权重需联网；可离线预置 `models` 后设 `HF_HUB_OFFLINE=1` / `TRANSFORMERS_OFFLINE=1` |

粗算占用方向（非精确峰值，因精度/并发/框架缓存而异）：

- ASR `large-v3`：显存需求高于 `large-v3-turbo`；实时听写冷启动优先考虑 turbo
- TTS `multilingual_v3`（Chatterbox）：与 ASR 不会同请求常驻，但仍建议为切换留余量
- VC（Chatterbox / Seed-VC）+ 可选 Demucs：额外权重与临时占用，12GB+ 更从容

## 本机插件

在 LiberAstra「资源 → 插件」里安装并启用「Liber Speech」时：

- 仓库里的 `services/speech` 由插件页安装后启动：`python -m uvicorn server:app`，端口 `5555`。语音和深度共用一份 Python 环境（含 PyTorch）。开发时在 `%LOCALAPPDATA%\LiberAstra\plugin-runtime`，安装包在 `%LOCALAPPDATA%\LiberAstra\data\plugins\runtime`。已经装过就不再重装。权重目录是 `data/plugins/speech/models`（Windows 安装包是 `%LOCALAPPDATA%\LiberAstra\data\plugins\speech\models`）。第一次合成时由服务自己下载到这个目录。
- 已发布的 LiberSpeech 安装包在 `C:\Program Files\LiberSpeech`，用 `docker compose` 启动，权重留在安装包自己的 Docker 卷里。

## 启动（补充）

装过 `qwen-asr` 之后需要重新构建镜像，再 `docker compose up -d`。

## 环境变量

| 变量 | 作用 |
| --- | --- |
| `LIBER_SPEECH_API_KEY` | 接口密钥。留空则不校验 |
| `LIBER_SPEECH_DEVICE` | `cuda` 或 `cpu` |
| `LIBER_SPEECH_ASR_MODEL` | 请求不传 `model` 时的识别模型。可选 `large-v3`、`large-v3-turbo`、`qwen3-asr-1.7b` |
| `LIBER_SPEECH_QWEN_ALIGNER_MODEL` | Qwen3-ASR 时间戳模型路径或仓库名。留空则自动查找本地缓存 |
| `LIBER_SPEECH_TTS_MODEL` | 请求不传 `model` 时的合成模型，默认 `multilingual_v3` |
| `LIBER_SPEECH_VC_MODEL` | 请求不传 `model` 时的换音模型，默认 `chatterbox`；可选 `seed-vc` |
| `LIBER_SPEECH_SEEDVC_DIR` | Seed-VC 主权重目录，默认 `/models/Seed-VC` |
| `LIBER_SPEECH_WHISPER_SMALL_DIR` | Seed-VC 的 Whisper 编码器目录，默认 `/models/whisper-small` |
| `LIBER_SPEECH_CAMPPLUS_DIR` | CAMPPlus 说话人编码器目录，默认 `/models/campplus` |
| `LIBER_SPEECH_BIGVGAN_DIR` | BigVGAN 声码器目录，默认 `/models/bigvgan_v2_22khz_80band_256x` |
| `LIBER_SPEECH_DEMUCS_DIR` | Demucs 权重目录，默认 `/models/demucs` |
| `LIBER_SPEECH_MODELS_DIR` | 宿主机权重目录，挂到容器 `/models` |
| `TORCH_HOME` | 设为 `/models`，Demucs 的本地缓存也会落在 `/models/hub` |
| `HF_HUB_OFFLINE` / `TRANSFORMERS_OFFLINE` | 设为 `1` 时不再联网下载 |

请求里的 `model` 会覆盖上面的默认值。`multilingual` 仍然是 `multilingual_v2` 的别名，只有不传 `model` 时才读 `LIBER_SPEECH_TTS_MODEL`。

识别模型别名不区分大小写。`turbo`、`faster-whisper-large-v3-turbo` 都会变成 `large-v3-turbo`。`qwen3-asr` 和 `Qwen/Qwen3-ASR-1.7B` 都会变成 `qwen3-asr-1.7b`。以 `/` 开头的路径按本地目录加载：目录里有 `model.bin` 走 faster-whisper，有 `config.json` 走 Qwen3-ASR。

`qwen3-asr-1.7b` 不支持 `task=translate`。语音翻译请改用 `large-v3`。

## 离线权重

把下载好的 Hugging Face 缓存目录放进宿主机 `models`，容器里就是 `/models`。

| 缓存目录 | 用途 |
| --- | --- |
| `models--ResembleAI--*` | Chatterbox 的 11 个模型包 |
| `models--Systran--faster-whisper-large-v3` | `large-v3` |
| `models--mobiuslabsgmbh--faster-whisper-large-v3-turbo` | `large-v3-turbo`。Systran 没有发布这个仓库 |
| `models--Qwen--Qwen3-ASR-1.7B` | `qwen3-asr-1.7b` |
| `models--Qwen--Qwen3-ForcedAligner-0.6B` | Qwen3-ASR 的字词时间戳 |
| `models--ResembleAI--chatterbox/snapshots/*/s3gen.safetensors` | Chatterbox VC 声码器；同目录的 `conds.pt` 可选，本服务每次都会传参考音频 |
| `/models/Seed-VC/` | Seed-VC V1 主权重和配置 yml |
| `/models/whisper-small/` | Seed-VC 的 Whisper 编码器 |
| `/models/campplus/campplus_cn_common.bin` | Seed-VC 的说话人编码器 |
| `/models/bigvgan_v2_22khz_80band_256x/` | Seed-VC 的 BigVGAN 声码器 |
| `/models/demucs/htdemucs-*.th` | Demucs 背景音分离；启动时会归一化到 `$TORCH_HOME/hub/checkpoints/` |

也可以不用缓存结构，直接放平铺目录：

- `/models/faster-whisper-large-v3/model.bin`
- `/models/faster-whisper-large-v3-turbo/model.bin`
- `/models/Qwen3-ASR-1.7B/config.json`
- `/models/Qwen3-ForcedAligner-0.6B/config.json`

## 接口

- `GET /api/v1/models`：返回 `tts_models`（11 个合成包）、`asr_models`、`vc_models`、`default_tts_model`、`default_asr_model`、`default_vc_model`、`separate_available`
- `POST /api/v1/tts/synthesize`：表单字段 `text`、`model`、`language`、`format`，参考音频字段名是 `prompt`
- `POST /api/v1/asr/transcribe`：上传音频，可选 `model`、`language`、`task`
- `POST /api/v1/vc/convert`：表单字段 `file`（音频）、`prompt`（目标音色参考音频）、`model`（`chatterbox` / `seed-vc`）、`segments`（JSON `[{start, end}]`，可选）；返回 `audio_url`
- `POST /api/v1/audio/separate`：上传音频，返回 `vocals_url`、`accompaniment_url`

返回的 `chunks` 都是句子级：`start`、`end`、`text`。Qwen3-ASR 原始结果是字或词，服务会按标点或超过 0.6 秒的停顿收成句子，主服务导出 SRT / VTT 不用另写解析。

## v2 JSON 接口

v2 用于新接入：先上传文件拿 `file_id`，再用 JSON 调用。旧的 `/api/v1` multipart 接口继续保留。

- `POST /api/v2/files`：multipart 上传，返回 `file_id`、`filename`、`size`、`sha256`、`expires_at`。分块写盘，默认不限制大小。
- `DELETE /api/v2/files/{file_id}`：删除上传文件。
- `GET /api/v2/help`：全部功能、端点、错误码和运行时版本。
- `GET /api/v2/help/{function}`：功能级参数（`tts` / `asr` / `vc`）。
- `GET /api/v2/help/{function}/{model}`：模型级参数、默认值、范围、不支持原因和示例。支持 `?include=common,model,examples,errors,unsupported` 和 `?format=markdown`。
- `GET /api/v2/models`：模型目录，含 `params_url`、`supports`、`unsupported`。
- `POST /api/v2/tts/synthesize`：JSON，字段见 `/api/v2/help/tts/{model}`。
- `POST /api/v2/asr/transcribe`：JSON，字段见 `/api/v2/help/asr/{model}`。
- `POST /api/v2/vc/convert`：JSON，字段见 `/api/v2/help/vc/{model}`。

示例：

```bash
# 1. 上传
curl -X POST http://speech:5555/api/v2/files -F file=@input.wav

# 2. TTS
curl -X POST http://speech:5555/api/v2/tts/synthesize \
  -H 'Content-Type: application/json' \
  -d '{"text":"你好","model":"multilingual_v3","language":"zh","exaggeration":0.7,"speed":0.9}'

# 3. ASR
curl -X POST http://speech:5555/api/v2/asr/transcribe \
  -H 'Content-Type: application/json' \
  -d '{"file_id":"f_xxx","model":"large-v3","timestamps":"word","vad_filter":true}'

# 4. VC
curl -X POST http://speech:5555/api/v2/vc/convert \
  -H 'Content-Type: application/json' \
  -d '{"file_id":"f_xxx","prompt_file_id":"f_ref","model":"seed-vc","diffusion_steps":20,"seed":42}'
```

服务端默认不限制音频时长或上传大小；`LIBER_SPEECH_MAX_UPLOAD_BYTES` 与 `LIBER_SPEECH_MAX_MEDIA_SECONDS` 只在运维显式设置时生效（默认 0 = 不限制）。参考音频上限、Qwen `max_new_tokens` 等模型限制写在 `/api/v2/help` 的 `model_limits` 里。

`timestamps=word` 时 ASR 返回顶层 `words` 数组；`response_format` 支持 `json`、`text`、`srt`、`vtt`。

## 显存

每次合成或转写结束都会丢掉当前模型，并调用 `gc.collect()` 与 `torch.cuda.empty_cache()`。同一次请求里不会让 Chatterbox 和识别模型一起留在显存上。Qwen3-ASR 使用 Transformers 后端，不会按 vLLM 的方式预占整张卡。换音/分离同样在请求结束后释放模型。

## Seed-VC 许可证

`third_party/seed_vc/`（同步自 `LiberAstra/services/speech/third_party/seed_vc/`）来自 [Plachtaa/Seed-VC](https://github.com/Plachtaa/Seed-VC)，按 GPL-3.0 引入，许可证和上游 commit 见该目录的 `LICENSE` / `UPSTREAM.md`。分发安装包时需要一并提供许可证和源码说明；模型权重不随仓库分发。

## 参考项目与上游原仓库

- **参考项目原仓库**：https://github.com/liberalchang/Liber_SpeechAPI
  - **版本关系说明**：本仓库当前 `main` 分支已于提交 `a374811` 切换为扁平生产树；早期分层参考版本（`src/liber_speech/{api,cli,config,engines}`）位于本仓库历史提交 `1ce00db` 及之前。
- **本地分层参考树**：LiberAstra 仓库内 `参考项目/Liber_SpeechAPI`（保留历史提交 `1ce00db` 的 `src/liber_speech/` 分层结构）。
- **当前生产实现**：本仓扁平树 / LiberAstra `services/speech`（围绕 LiberAstra 与 OpenClaw 的独立生产实现，接口形态参考原项目，并扩展了 v2 JSON API、Chatterbox 11 包、faster-whisper + Qwen3-ASR、Chatterbox VC / Seed-VC 与 Demucs 分离）。
- **后端分层优化方案**：见 [docs/backend-layout-optimization.md](docs/backend-layout-optimization.md)（规划 `speech_service/` 分层包、VC 独立层级与 `uvicorn server:app` 兼容 shim，将在后续 Phase 2 实施）。

### 上游引擎与核心依赖

| 能力 | 上游项目 | 原仓库链接 | 备注 / 许可证 |
| --- | --- | --- | --- |
| TTS / VC | **Chatterbox**（Resemble AI） | https://github.com/resemble-ai/chatterbox | 11 个 TTS 合成包与 Chatterbox VC（MIT） |
| ASR（主力） | **faster-whisper**（SYSTRAN） | https://github.com/SYSTRAN/faster-whisper | `large-v3` / `large-v3-turbo`（MIT） |
| ASR（中文增强） | **Qwen3-ASR**（QwenLM） | https://github.com/QwenLM/Qwen3-ASR | `Qwen3-ASR-1.7B` + `Qwen3-ForcedAligner-0.6B`（Apache-2.0） |
| VC（高级换音） | **Seed-VC**（Plachtaa） | https://github.com/Plachtaa/Seed-VC | V1 推理模块 vendored 至 `third_party/seed_vc/`（**GPL-3.0**） |
| 音频分离 | **Demucs**（Meta / Facebook Research） | https://github.com/facebookresearch/demucs | `htdemucs` 人声/伴奏分离（MIT） |
| 历史参考 ASR | **insanely-fast-whisper** | https://github.com/Vaibhavs10/insanely-fast-whisper | 原参考项目（`1ce00db`）曾用，当前生产已切换为 faster-whisper / Qwen3-ASR |
