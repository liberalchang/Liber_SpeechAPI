> **Phase 2 落地说明（2026-11-29）**：业务代码已按本方案分层为 speech_service/（api / engine / adapters / schemas / workflows），根目录保留 server.py 等兼容 shim；Docker 挂载收口为 server.py + speech_service/ + 	hird_party/。下文 Phase 1 方案正文保留作背景与参考项目说明。
# Liber_SpeechAPI 后端目录扁平化优化方案

- **状态**：正式优化方案（Phase 1 交付）
- **日期**：2026-11-29
- **交付边界**：**本阶段交付 = 正式优化方案 + 仓库来源与架构文档（不搬迁、不改动任何业务推理代码）；代码分层重构与部署迁移另开 Phase 2 实施。**
- **参考项目原仓库（醒目标注）**：**https://github.com/liberalchang/Liber_SpeechAPI**
  - **版本关系说明（避免混淆）**：该 GitHub 仓库当前 `main` 分支已于提交 `a374811`（`Replace tree with LiberAstra services/speech plugin for maintenance.`）切换为扁平生产树；**早期分层参考树**为该仓库的历史提交 **`1ce00db` 及之前**，并保留于 LiberAstra 仓库内的 `参考项目/Liber_SpeechAPI` 目录（包结构 `src/liber_speech/{api,cli,config,engines}`）。
- **关联代码与运行环境**：
  - 单一真相源（生产实现）：`LiberAstra/services/speech`
  - 独立维护与 OpenClaw 子模块：`liber_openclaw/Liber_SpeechAPI`（对应 https://github.com/liberalchang/Liber_SpeechAPI `main`）
  - 局域网 GPU 容器部署形态：Docker Compose 单容器监听 `:5555`（单文件只读 bind mount 现状见下文）

---

## 一、现状问题与是否分层结论

### 1.1 明确结论

1. **当前目录是否过扁平**：**是，确实过扁平且职责高度耦合。**
   - 7 个核心业务 Python 文件（共 **4,456 行**）全部平铺在仓库根目录，没有任何内部包命名空间；
   - `engine.py` 单文件高达 **1,650 行（57.1 KB）**，其中第 865–1650 行（**786 行**，近一半体量）集中堆叠 Chatterbox VC、Seed-VC 适配器、DAC 模块占位桩（stub）、窗口切分与 crossfade 拼接、以及 Demucs 背景音分离，与 TTS（Chatterbox 11 包）、ASR（faster-whisper + Qwen3-ASR 及其 transformers 兼容补丁）及 GPU 显存生命周期混杂在同一文件；
   - `server.py`（**736 行 / 26.6 KB**）同时承担 FastAPI 装配、Bearer 鉴权、WAV/OGG 编码落盘、SRT/VTT 字幕格式化、`/api/v1/*` multipart 路由、`/api/v2/*` JSON 路由、临时文件上传删除与 Help 路由；
   - 与团队一贯的分层工程偏好（早期参考项目 `src/liber_speech/{api,cli,config,engines}` 的分层结构，以及 **VC 能力按层级独立归置** 的约定）明显背离。

2. **是否需要分层重构**：**需要重构，但严格遵循「本阶段只交付方案与文档、Phase 2 独立窗口实施」的策略。**
   - **暂不在本阶段移动业务代码的 4 个实证理由**：
     1. **生产容器强单文件挂载耦合**：现网 GPU 主机运行目录非 Git 仓库，生产容器将根目录 7 个 `.py` 与 `third_party` **逐文件只读 bind mount** 到 `/app/*.py`；若直接移动文件而不同步重建镜像与收口挂载，会立即触发 `ModuleNotFoundError` 或被旧镜像内残留的 `/app/*.py` 隐式遮蔽（shadowing）。
     2. **双仓同源与桌面端启动约束**：`Liber_SpeechAPI` 子模块镜像自 `LiberAstra/services/speech`，且 LiberAstra 桌面端本机插件会直接执行 `python -m uvicorn server:app`；必须从 `LiberAstra/services/speech` 源头先改、保留 `server:app` 兼容入口再同步至子模块，否则会造成双仓分叉或桌面端失配。
     3. **零阻塞主线交付**：现有 `/api/v1/*` 与 `/api/v2/*` 契约稳定可用，OpenClaw 语音提供商插件（`plugins/liber-speech-provider`）与 `liber-speechapi` Skill 均可基于现有契约独立交付与验收。
     4. **隔离变更风险**：将「架构重构 + 镜像重建 + 部署目录治理」单独拆分为 Phase 2，可在上层插件与 Skill 稳定运行后开展完整回归与 5 分钟快速回滚演练。

### 1.2 现状代码规模与问题诊断

经实测核对，`Liber_SpeechAPI`（`cf94cb2`）与 `LiberAstra/services/speech` 当前 10 个核心业务/部署文件已对齐（零代码漂移），根目录规模如下：

| 文件 / 目录 | 行数 | 体积 | 当前职责与耦合问题 |
|---|---:|---:|---|
| `engine.py` | 1,650 | 57.1 KB | 巨石模块：设备/目录解析 + Chatterbox 11 包 TTS + faster-whisper + Qwen3-ASR 兼容补丁 + **Chatterbox VC + Seed-VC 适配 + 分段算法 + Demucs 分离（L865–1650）** |
| `params.py` | 877 | 24.7 KB | TTS / ASR / VC 全部参数元数据与支持矩阵集中于单文件 |
| `server.py` | 736 | 26.6 KB | FastAPI 实例 + 鉴权 + WAV/OGG 编码 + SRT/VTT 格式化 + v1/v2 全部路由 |
| `validation.py` | 468 | 16.2 KB | v2 参数校验、模型限额与告警逻辑 |
| `help_api.py` | 338 | 12.0 KB | `/api/v2/help*` 与 `/api/v2/models` 组装及 Markdown 渲染 |
| `files.py` | 235 | 8.2 KB | `/api/v2/files` 本地分块存储与 TTL 清理 |
| `postprocess.py` | 152 | 4.0 KB | FFmpeg 调速（atempo）、响度归一（loudnorm）、降噪（afftdn）、重采样与切片 |
| **合计（7 个根 `.py`）** | **4,456** | **148.8 KB** | 全部裸露在根目录，无包边界 |
| `tests/` | 13 文件 | — | `conftest.py` + 12 个 `test_*.py`，存在大量直接对根模块 `engine`/`server` 的 monkeypatch |
| `third_party/seed_vc/` | vendored | — | GPL-3.0 上游 Seed-VC V1 推理模块（commit `51383efd`），当前与业务代码边界清晰，应继续保持隔离 |

### 1.3 现网 Docker 部署形态核查摘要

- **部署目录形态**：局域网 GPU 宿主机部署目录为手工同步目录（非 Git 仓库），代码与本仓内容一致（仅个别文件存在 LF/CRLF 换行符差异）。
- **容器与挂载**：`docker-compose.yml` 通过 `uvicorn server:app --host 0.0.0.0 --port 5555` 启动服务，挂载包含：
  - 7 条单文件只读 bind mount（`server.py`、`engine.py`、`params.py`、`validation.py`、`files.py`、`help_api.py`、`postprocess.py` → `/app/*.py`）+ 1 条目录只读挂载（`third_party` → `/app/third_party`）；
  - 宿主机权重目录（`${LIBER_SPEECH_MODELS_DIR}`）→ `/models`（含 13 个大模型权重目录，数十 GB）；
  - 宿主机中文分词缓存（`${PKUSEG_HOST_DIR}`）→ `/root/.pkuseg`；
  - Docker 命名卷 `speech-results` → `/data/results`、`speech-files` → `/data/files`。
- **运维杂物风险**：宿主机部署根目录积累了历史 `backup-*` 目录、`*.bak-*` 文件、离线 `.zip` 包与运行日志，缺乏版本追溯与标准化回滚基线。

### 1.4 问题汇总矩阵

| 维度 | 现状问题 | 工程影响 |
|---|---|---|
| **单文件巨石** | `engine.py` 1,650 行混装 4 类能力（TTS / ASR / VC / Separate） | 修改任一模型或补丁极易误伤其他能力，Review 与单测隔离成本高 |
| **VC 未按层级独立** | VC 窗口切片、fade/crossfade、Chatterbox VC、Seed-VC 适配与 Demucs 散落于 `engine.py` 下半部 | 不符合 VC 独立分层规范，扩展新 VC 引擎或调试显存释放困难 |
| **路由与业务混写** | `server.py` 既管 HTTP 协议，又管音频落盘、转码和字幕拼装 | 新增接口或流式能力时 `server.py` 持续膨胀 |
| **容器挂载脆弱** | 每增加一个 `.py` 模块必须同步修改 `Dockerfile` `COPY` 与 `docker-compose.yml` bind mount | 极易漏挂导致线上 `ModuleNotFoundError` |
| **线上无版本治理** | 非 Git 目录 + 根目录堆满 `.bak` / `backup-*` / `.zip` / `.log` | 变更不可审计，回滚依赖手工拷贝 |

---

## 二、目标分层架构（`speech_service/` + VC 独立层级）

### 2.1 目标目录树

沿用并细化 `speech_service/` 统一源码包方案，坚持四项原则：**对外入口零破坏（`uvicorn server:app`）**、**对内按层单向依赖**、**VC 独立层级**、**容器挂载收口为单包目录**。

```text
Liber_SpeechAPI/
├── server.py                         # [兼容入口 shim] 仅导出 `from speech_service.api.app import app`
├── engine.py                         # [Phase 2 过渡期可选门面] re-export 测试旧引用，待 tests 迁完后移除
├── speech_service/                   # 统一后端源码包（compose 仅需挂载 ./speech_service:/app/speech_service:ro）
│   ├── __init__.py
│   ├── config.py                     # 环境变量、PROJECT_ROOT、models/results/files 路径与离线开关集中管理
│   ├── api/                          # HTTP 协议与路由层（只做鉴权、入参解析、调用 workflows、组装响应）
│   │   ├── __init__.py
│   │   ├── app.py                    # FastAPI app 实例化、异常处理与 Router 注册
│   │   ├── deps.py                   # require_key (HTTPBearer)、FileStore 单例依赖、错误映射
│   │   ├── routes_system.py          # /api/v1/health, /api/v1/models, /api/v2/models, /api/v2/help*
│   │   ├── routes_files.py           # POST/DELETE /api/v2/files*, GET /api/v1/results/{filename}
│   │   ├── routes_tts.py             # /api/v1/tts/synthesize, /api/v2/tts/synthesize
│   │   ├── routes_asr.py             # /api/v1/asr/transcribe, /api/v2/asr/transcribe
│   │   └── routes_vc.py              # 【VC 协议层】/api/v1/vc/convert, /api/v2/vc/convert, /api/v1/audio/separate
│   ├── schemas/                      # 参数元数据、校验与自描述 Help 层
│   │   ├── __init__.py
│   │   ├── params.py                 # 原 params.py（后续可按需细分为 params_tts / params_asr / params_vc）
│   │   ├── validation.py             # 原 validation.py（v2 校验与告警）
│   │   └── help_api.py               # 原 help_api.py（/api/v2/help 与 Markdown 渲染）
│   ├── workflows/                    # 高层业务编排层（组合 file_store + engine + postprocess + audio_io）
│   │   ├── __init__.py
│   │   ├── tts_workflow.py           # 参考音频切片 → TTS 推理 → speed/loudnorm → wav/ogg_opus 落盘
│   │   ├── asr_workflow.py           # 文件解析 → ASR 推理 → json/text/srt/vtt 格式化输出
│   │   └── vc_workflow.py            # 【VC 编排层】denoise → VC convert / Demucs separate → resample/loudnorm
│   ├── engine/                       # 核心推理引擎层（按能力拆包，统一锁与显存释放）
│   │   ├── __init__.py
│   │   ├── runtime.py                # 全局推理锁、设备解析（resolve_device）、CUDA 释放（_release_cuda）
│   │   ├── catalog.py                # tts_catalog / asr_catalog / vc_catalog / configured_models
│   │   ├── tts/                      # TTS 引擎子层
│   │   │   ├── __init__.py
│   │   │   └── chatterbox.py         # Chatterbox 11 包拼装、语言校验与 synthesize
│   │   ├── asr/                      # ASR 引擎子层
│   │   │   ├── __init__.py
│   │   │   ├── router.py             # ASR 模型别名规范化、目录探测与分发
│   │   │   ├── whisper.py            # faster-whisper 加载与转写
│   │   │   └── qwen_asr.py           # Qwen3-ASR 适配、transformers 兼容补丁与句子聚合
│   │   └── vc/                       # 【VC 独立引擎子层（含音频分离）】
│   │       ├── __init__.py
│   │       ├── pipeline.py           # segments 归一化、窗口切分、padding、crossfade 与 convert 编排
│   │       ├── chatterbox_vc.py      # Chatterbox VC 适配器（s3gen 加载与窗口推理）
│   │       ├── seed_vc_adapter.py    # Seed-VC V1 适配、DAC 占位桩注册与 third_party 桥接
│   │       └── demucs_separator.py   # Demucs 权重归一化与人声/伴奏分离
│   └── adapters/                     # 基础设施适配器层（存储、音频编解码、字幕格式化、FFmpeg）
│       ├── __init__.py
│       ├── file_store.py             # 原 files.py（/api/v2/files 分块存储与 TTL）
│       ├── audio_io.py               # _save_wav / _save_audio / _to_ogg / 波形与重采样基础工具
│       ├── subtitles.py              # _timestamp / _to_srt / _to_vtt（从 server.py 剥离）
│       └── postprocess.py            # 原 postprocess.py（ffmpeg atempo/loudnorm/afftdn/resample/slice）
├── third_party/
│   └── seed_vc/                      # 保留 GPL-3.0 上游 Seed-VC 代码原位置（不并入 speech_service）
├── tests/                            # 保留根目录，与分层一一对应并补齐路径/兼容测试
├── docs/
│   └── backend-layout-optimization.md # 本方案文档
├── Dockerfile                        # COPY server.py speech_service third_party ./
├── docker-compose.yml                # 仅挂载 ./server.py + ./speech_service + ./third_party
├── requirements.txt
├── .env.example
└── README.md
```

### 2.2 分层依赖流向

```mermaid
flowchart TD
  Shim["server.py (兼容入口 shim)"] --> API["speech_service/api/* (路由与鉴权)"]
  API --> Schemas["speech_service/schemas/* (params / validation / help)"]
  API --> WF["speech_service/workflows/* (tts / asr / vc 编排)"]
  WF --> Adapters["speech_service/adapters/* (file_store / audio_io / subtitles / postprocess)"]
  WF --> TTS["speech_service/engine/tts/* (Chatterbox)"]
  WF --> ASR["speech_service/engine/asr/* (faster-whisper / Qwen3-ASR)"]
  WF --> VC["speech_service/engine/vc/* (Chatterbox VC / Seed-VC / Demucs)"]
  TTS --> Runtime["speech_service/engine/runtime.py + catalog.py"]
  ASR --> Runtime
  VC --> Runtime
  VC -. "桥接（GPL-3.0 隔离边界）" .-> ThirdParty["third_party/seed_vc/*"]
  Runtime --> Config["speech_service/config.py (PROJECT_ROOT & 环境变量)"]
  Adapters --> Config
```

### 2.3 关键设计决策

1. **VC 独立层级（垂直清晰、横向解耦）**：
   - 引擎层：`speech_service/engine/vc/` 单独承载 `pipeline.py`、`chatterbox_vc.py`、`seed_vc_adapter.py` 与 `demucs_separator.py`；
   - 编排层：`speech_service/workflows/vc_workflow.py` 独立负责降噪、分段换音、重采样与响度归一；
   - 协议层：`speech_service/api/routes_vc.py` 独立承接 `/api/v1/vc/convert`、`/api/v2/vc/convert`、`/api/v1/audio/separate`；
   - 许可证隔离：`third_party/seed_vc/` 继续保留在仓库根 `third_party/` 下，不混入 `speech_service/` 业务源码，保持 GPL-3.0 源码边界清晰。
2. **保留 `uvicorn server:app` 兼容入口（零破坏 shim）**：
   - 根目录 `server.py` 精简为极薄入口：
     ```python
     """兼容入口 shim：保持 uvicorn server:app 与 LiberAstra 桌面端启动零改动。"""
     from speech_service.api.app import app

     __all__ = ["app"]
     ```
   - Docker `CMD`/`command` 与 LiberAstra 桌面端本机插件的 `python -m uvicorn server:app` **无需任何改动**即可继续运行。
3. **显式 `PROJECT_ROOT` 消除相对路径隐患**：
   - 原 `engine.py` 通过 `Path(__file__).resolve().parent / "third_party" / "seed_vc"` 定位 vendored 源码；迁入 `speech_service/engine/vc/seed_vc_adapter.py` 后目录深度会变化。
   - 在 `speech_service/config.py` 中统一定义 `PROJECT_ROOT = Path(__file__).resolve().parents[1]`，并由单元测试显式断言 `PROJECT_ROOT / "third_party" / "seed_vc"` 存在。
4. **为何选根包 `speech_service/` 而非 `src/liber_speech/`**：
   - 当前后端主要通过 Docker bind mount 与 LiberAstra 桌面端直接 `python -m uvicorn server:app` 启动，不强制 `pip install -e .`；
   - 根包 `speech_service/` 无需额外配置 `PYTHONPATH=src` 或可编辑安装即可直接被 Python 导入，热挂载更新体验与现有运维流程一致。若未来需要发布为独立 PyPI wheel，可在 `pyproject.toml` 中直接打包 `speech_service`。

---

## 三、与参考项目分层（`src/liber_speech/`）对照表

> ### 醒目：参考项目原仓库与版本演进说明
>
> - **参考项目原仓库**：**https://github.com/liberalchang/Liber_SpeechAPI**
> - **本地分层参考树**：`LiberAstra` 仓库内 `参考项目/Liber_SpeechAPI`（Git 远程同指向上述仓库，停留在历史提交 **`1ce00db`**，包结构 `src/liber_speech/{api,cli,config,engines}`，后端源码共 1,989 行）。
> - **当前生产实现**：同仓库 `main` 分支（自提交 **`a374811`** 起由 `LiberAstra/services/speech` 替换维护）及 `LiberAstra/services/speech` 根目录扁平树。它是围绕 LiberAstra / OpenClaw 场景**独立演进的生产实现**，在接口形态（`/api/v1/health`、`/api/v1/asr/transcribe`、`/api/v1/tts/synthesize`、Bearer 鉴权、`ogg_opus` 输出等）上参考了原项目，并新增了 v2 JSON API、`/api/v2/files`、`/api/v2/help`、Chatterbox 11 语言包、faster-whisper + Qwen3-ASR 双 ASR 引擎、Chatterbox VC / Seed-VC 与 Demucs 分离。

| 职责维度 | 参考项目历史树<br>`src/liber_speech/`（`1ce00db`） | 当前生产扁平树<br>`Liber_SpeechAPI` `main` / `services/speech` | 目标优化树<br>`speech_service/`（Phase 2） | 演进与取舍说明 |
|---|---|---|---|---|
| **应用入口** | `pyproject.toml`（`liber-speech` CLI）+ `src/liber_speech/api/app.py` | 根目录 `server.py`（`uvicorn server:app`） | 根 `server.py` shim + `speech_service/api/app.py` | 保留 `uvicorn server:app` 兼容桌面端与 Docker，避免强依赖 `src/` 安装 |
| **配置与环境** | `settings.py` + `api/config.py` | 散落在 `engine.py` / `server.py` / `files.py` 的 `os.getenv` | `speech_service/config.py` | 借鉴原项目集中配置思想，统一收敛所有 `LIBER_SPEECH_*` 环境变量与 `PROJECT_ROOT` |
| **参数元数据与校验** | `config/default_params.json` + `default_params.py` + `params_manager.py` | 根 `params.py` + `validation.py` + `help_api.py` | `speech_service/schemas/{params,validation,help_api}.py` | 生产树已升级为完整自描述 v2 Schema + Help 系统，整体归入 `schemas/` 层 |
| **HTTP API 路由** | `api/{app,deps,models,routes}.py` | 根 `server.py`（736 行全混写） | `speech_service/api/{app,deps,routes_system,routes_files,routes_tts,routes_asr,routes_vc}.py` | 比原项目单一 `routes.py` 更细粒度，按能力拆路由，避免再次膨胀 |
| **业务编排层** | 无独立层（`routes.py` 直接调 engine） | 混在 `server.py` 路由函数内 | `speech_service/workflows/{tts,asr,vc}_workflow.py` | 新增编排层，把「文件读取 → 预处理 → 推理 → 后处理 → 落盘/字幕」与 HTTP 解耦 |
| **引擎运行时与目录** | `engines/{device,errors,model_cache}.py` | 混在 `engine.py` 前 330 行 | `speech_service/engine/{runtime,catalog}.py` | 保留生产树「按请求懒加载 + 请求结束立即释放 CUDA 显存」策略（不采用常驻 cache） |
| **TTS 引擎** | `engines/tts_engine.py`（Chatterbox 基础封装） | 混在 `engine.py`（L334–489，11 包拼装） | `speech_service/engine/tts/chatterbox.py` | 独立子包，便于未来接入其他 TTS 引擎而不污染 Chatterbox 逻辑 |
| **ASR 引擎** | `engines/asr_engine.py`（基于 `insanely-fast-whisper`） | 混在 `engine.py`（L490–864，faster-whisper + Qwen3-ASR） | `speech_service/engine/asr/{router,whisper,qwen_asr}.py` | 生产树已淘汰 `insanely-fast-whisper`，拆为路由 + 双引擎适配器 |
| **VC 与背景音分离** | **无**（原项目仅含 ASR + TTS） | 混在 `engine.py`（L865–1650，共 786 行） | `speech_service/engine/vc/{pipeline,chatterbox_vc,seed_vc_adapter,demucs_separator}.py` | **重点新增独立层级**，彻底将近 800 行 VC/分离逻辑从 `engine.py` 剥离 |
| **音频 IO / 后处理 / 字幕** | `engines/{io_types,io_utils}.py` | `postprocess.py` + `server.py` 内联 WAV/OGG/SRT/VTT | `speech_service/adapters/{audio_io,postprocess,subtitles,file_store}.py` | 把基础设施 I/O 与转码能力统一归入 `adapters/` 层 |
| **CLI 与 Web UI** | `src/liber_speech/cli/*`（Typer）+ `web/`（React/MUI）+ `scripts/` | 无（由 LiberAstra 客户端与 OpenClaw 插件/Skill 承载交互） | **不恢复**（保持纯 HTTP 服务定位） | 避免在容器化推理服务内维护重复前端与 CLI，交互统一由上层客户端与 Skill 负责 |
| **第三方隔离与测试** | 无 `third_party/`、无 `tests/` | `third_party/seed_vc/` + `tests/`（13 文件） | 保留根 `third_party/seed_vc/` 与 `tests/` | 坚持 GPL-3.0 源码物理隔离，延续 12 组自动化单测防回归 |

---

## 四、上游引擎与核心组件原仓库链接表

以下列出当前生产后端及历史参考项目涉及的全部上游引擎、模型权重与核心依赖来源，便于溯源、升级与许可证合规核查：

| 类别 | 项目 / 引擎名称 | 上游原仓库链接 | 关联权重 / 备注 | 许可证 / 合规提示 |
|---|---|---|---|---|
| **参考项目原仓** | **Liber_SpeechAPI（原项目）** | https://github.com/liberalchang/Liber_SpeechAPI | 分层参考树见历史提交 `1ce00db`（本地 `LiberAstra/参考项目/Liber_SpeechAPI`）；当前 `main` 为扁平生产树 | MIT（原项目声明） |
| **TTS & VC 引擎** | **Chatterbox**（Resemble AI） | https://github.com/resemble-ai/chatterbox | 主权重 `ResembleAI/chatterbox`（含 `s3gen.safetensors` 供 VC 使用），及 6 个语言包 `ResembleAI/Chatterbox-Multilingual-{zh-cmn,es-mx-latam,pt-br,es-es,pt-pt,hi}` | MIT（见上游仓库；模型权重按 HF 仓库条款） |
| **ASR 引擎（主力）** | **faster-whisper**（SYSTRAN） | https://github.com/SYSTRAN/faster-whisper | 基于 CTranslate2；权重：`Systran/faster-whisper-large-v3`、`mobiuslabsgmbh/faster-whisper-large-v3-turbo` | MIT |
| **ASR 引擎（中文增强）** | **Qwen3-ASR**（QwenLM） | https://github.com/QwenLM/Qwen3-ASR | 权重：`Qwen/Qwen3-ASR-1.7B`、`Qwen/Qwen3-ForcedAligner-0.6B`（支持字词时间戳，不含 `task=translate`） | Apache-2.0（见上游仓库） |
| **VC 引擎（高级换音）** | **Seed-VC**（Plachtaa） | https://github.com/Plachtaa/Seed-VC | 本仓 `third_party/seed_vc/` 按 commit `51383efd921027683c89e5348211d93ff12ac2a8` 引入 V1 推理子集；配套权重含 Seed-VC、`openai/whisper-small`、CAMPPlus（`campplus_cn_common.bin`）、BigVGAN v2（`22khz_80band_256x`） | **GPL-3.0**（分发安装包须附许可证与源码说明；模型权重不随仓分发） |
| **音频分离** | **Demucs**（Meta / Facebook Research） | https://github.com/facebookresearch/demucs | `htdemucs` 人声与伴奏分离，权重落盘于 `/models/demucs` 并归一至 `$TORCH_HOME/hub/checkpoints/` | MIT |
| **历史参考 ASR（已替换）** | **insanely-fast-whisper** | https://github.com/Vaibhavs10/insanely-fast-whisper | 仅用于参考项目历史树 `1ce00db`；当前生产已全面切换至 faster-whisper + Qwen3-ASR | Apache-2.0 |
| **Web 框架与媒体工具** | **FastAPI / Uvicorn / FFmpeg** | https://github.com/fastapi/fastapi<br>https://github.com/encode/uvicorn<br>https://ffmpeg.org/ | FastAPI + Uvicorn 承载 HTTP 服务；FFmpeg 负责 `ogg_opus` 编码及 `postprocess.py` 滤镜处理 | MIT / BSD-3-Clause / LGPL-GPL |

---

## 五、Phase 2 迁移实施步骤、双仓顺序与回滚方案

> **启动前置条件**：本阶段（Phase 1）仅交付方案与文档。Phase 2 应在 OpenClaw 语音提供商插件（`liber-speech-provider`）与 `liber-speechapi` Skill 完成验收、且单独安排变更窗口后启动。

### 5.1 双仓同步与发布顺序

```mermaid
flowchart LR
  S1["1. LiberAstra/services/speech<br/>基线对齐 + pytest + openapi 快照"] --> S2["2. 包内分层拆迁<br/>config/adapters/schemas → engine(含vc) → workflows → api"]
  S2 --> S3["3. 全量回归验证<br/>pytest 全绿 + /openapi.json 零 diff + 桌面端冒烟"]
  S3 --> S4["4. 同步到 Liber_SpeechAPI<br/>提交 PR 并合并至 main"]
  S4 --> S5["5. 更新 liber_openclaw<br/>推进 submodule gitlink 并合并 PR"]
  S5 --> S6["6. 部署 GPU 主机<br/>杂物归档 + 预打回滚 tag + 重建镜像上线"]
```

严格遵循 **「单一真相源优先（`LiberAstra/services/speech`）→ 独立镜像仓（`Liber_SpeechAPI`）→ 父仓子模块（`liber_openclaw`）→ GPU 部署主机」** 顺序，禁止反方向手工改线上或只改子模块导致双仓分叉。

### 5.2 分层拆迁步骤（在 `LiberAstra/services/speech` 执行）

1. **基线锁定**：
   - 运行 `pytest tests/` 确认现有 12 个测试文件全部通过；
   - 导出当前 `app.openapi()` JSON 作为契约基线快照，用于拆迁后逐字段比对（零契约回归）。
2. **按依赖自底向上拆迁（每层拆完即跑 `pytest`）**：
   - **Step A（基础层）**：建立 `speech_service/config.py`（含 `PROJECT_ROOT`）、`speech_service/schemas/`（迁入 `params.py`/`validation.py`/`help_api.py`）、`speech_service/adapters/`（迁入 `files.py` → `file_store.py`、`postprocess.py`，并从 `server.py` 抽离 `audio_io.py` 与 `subtitles.py`）。
   - **Step B（引擎层，含 VC 独立子层）**：建立 `speech_service/engine/{runtime.py,catalog.py}`，拆分 `engine/tts/chatterbox.py`、`engine/asr/{router,whisper,qwen_asr}.py`，重点独立拆分 `engine/vc/{pipeline,chatterbox_vc,seed_vc_adapter,demucs_separator}.py`；过渡期可在根 `engine.py` 保留受控 re-export 以平滑迁移单测。
   - **Step C（编排层与路由层）**：建立 `speech_service/workflows/{tts,asr,vc}_workflow.py` 与 `speech_service/api/{app,deps,routes_*}.py`，将根 `server.py` 收敛为 3 行兼容入口 shim。
   - **Step D（测试与清理）**：逐一将 `tests/test_*.py` 中的 monkeypatch 路径迁至新包路径，补充 `PROJECT_ROOT / "third_party" / "seed_vc"` 路径解析单测与 `server:app` 入口导入测试；确认不再依赖过渡期 `engine.py` 门面后移除旧扁平根文件。
3. **双仓与子模块同步**：
   - 将 `LiberAstra/services/speech` 的新树同步到 `Liber_SpeechAPI` 仓库，开 PR 合并到 `main`；
   - 在 `liber_openclaw` 更新 `Liber_SpeechAPI` submodule gitlink 并开 PR 合并。

### 5.3 Dockerfile 与 `docker-compose.yml` 挂载收口

#### `Dockerfile` 收口前后对比

```dockerfile
# 变更前（7 个根文件逐个 COPY，新增模块极易遗漏）
COPY engine.py server.py params.py validation.py files.py help_api.py postprocess.py ./
COPY third_party ./third_party

# 变更后（统一入口 + 源码包 + 第三方隔离目录）
COPY server.py ./
COPY speech_service ./speech_service
COPY third_party ./third_party
```

#### `docker-compose.yml` 挂载收口前后对比

```yaml
# 变更前（8 条散文件只读挂载）
volumes:
  - ./server.py:/app/server.py:ro
  - ./engine.py:/app/engine.py:ro
  - ./params.py:/app/params.py:ro
  - ./validation.py:/app/validation.py:ro
  - ./files.py:/app/files.py:ro
  - ./help_api.py:/app/help_api.py:ro
  - ./postprocess.py:/app/postprocess.py:ro
  - ./third_party:/app/third_party:ro

# 变更后（收口为 3 条挂载，后续新增内部模块无需再改 compose）
volumes:
  - ./server.py:/app/server.py:ro
  - ./speech_service:/app/speech_service:ro
  - ./third_party:/app/third_party:ro
```

> **关键运维红线**：上线时**必须执行 `docker compose build`** 重建镜像！如果仅修改 `docker-compose.yml` 挂载而不重建镜像，旧镜像 `/app/` 目录中仍残留旧扁平 `engine.py`、`params.py`、`files.py` 等文件，会导致严重的模块遮蔽（shadowing）故障。

### 5.4 部署目录治理与上线步骤

1. **红线保护**：**严禁移动、删除或纳入 Git** 宿主机上的 `models/` 权重目录（数十 GB）与 `.env`（含密钥与本地设备配置）。
2. **归档历史杂物**：将部署目录根下的历史杂物（`backup-*`、`*.bak-*`、`third_party.bak-*`、离线 `.zip` 包与历史 `*.log`）按白名单移至同级归档目录（如 `../liberastra-speech-archive/`）。
3. **预打回滚快照与镜像 Tag**：
   - 将当前运行代码（排除 `models/`）备份至 `../liberastra-speech-backup-<timestamp>/`；
   - 执行 `docker tag liberastra-speech:latest liberastra-speech:pre-refactor`。
4. **代码拉取与重建上线**：
   - 建议采用干净 Git clone 目录部署代码，通过 `.env` 中 `LIBER_SPEECH_MODELS_DIR=<宿主机权重目录>` 复用既有权重（保持命名卷与 `PKUSEG_HOST_DIR` 挂载一致）；
   - 执行 `docker compose build && docker compose up -d`；
   - 逐项跑通健康检查、模型列表、v2 Help、TTS（`wav` + `ogg_opus`）、ASR、VC 与 OpenClaw 插件端到端冒烟。

### 5.5 回滚方案（5 分钟内恢复）

若 Phase 2 上线验收任一项失败，立即执行回滚：

```bash
cd <部署目录>
docker compose down
# 从备份恢复旧版 docker-compose.yml 与 7 个根 .py 文件（不动 models/ 与 .env）
cp -a ../liberastra-speech-backup-<timestamp>/*.py ../liberastra-speech-backup-<timestamp>/docker-compose.yml ./
docker tag liberastra-speech:pre-refactor liberastra-speech:latest
docker compose up -d
curl -fsS http://127.0.0.1:5555/api/v1/health
```

---

## 六、风险矩阵与分阶段验收

### 6.1 风险矩阵

| 风险项 | 等级 | 触发场景 | 缓解与预防措施 |
|---|---|---|---|
| **旧镜像扁平文件 shadowing** | 高 | 仅改 compose 挂载未 `docker compose build`，旧镜像 `/app/engine.py` 仍在 `sys.path` | 强制 `docker compose build`，新 `Dockerfile` 不再复制旧扁平 `.py` |
| **误删线上 `models/` 或 `.env`** | 高 | 清理部署目录或切换 Git 目录时误操作 | 仅按白名单归档杂物；权重目录与 `.env` 严格排除在清理和 Git 之外 |
| **LiberAstra 桌面端启动破坏** | 中 | 桌面端写死 `python -m uvicorn server:app` | 保留根 `server.py` shim，且在 `LiberAstra/services/speech` 源头实测启动 |
| **Seed-VC 相对路径失效** | 中 | `seed_vc_adapter.py` 迁入深层子包后 `Path(__file__).parent` 层级改变 | 在 `speech_service/config.py` 统一定义 `PROJECT_ROOT`，单测显式校验 |
| **单测 monkeypatch 大面积失效** | 中 | 现有 12 个测试文件直接 patch `engine.*` / `server.*` | 分步拆迁 + 过渡期门面，最终完成全部单测路径更新并保证 100% 通过 |
| **双仓再次分叉漂移** | 中 | 只改 `Liber_SpeechAPI` 未同步回 `LiberAstra/services/speech` | 明确 `LiberAstra/services/speech` 为唯一真相源，PR 模板强制核对同步 |
| **GPL-3.0 许可证边界模糊** | 低 | 将 `third_party/seed_vc` 混入 `speech_service/` | 保持 `third_party/seed_vc/` 独立于根目录，继续附带 `LICENSE` 与 `UPSTREAM.md` |

### 6.2 验收标准（清晰区分 Phase 1 与 Phase 2）

#### 本阶段（Phase 1：方案与文档交付）— 当前范围

- [x] **零业务推理代码改动**：不搬迁 `engine.py` / `server.py` 等业务源码，不影响线上与桌面端运行。
- [x] **正式方案双处落盘**：同步写入内部规划目录 `BACKEND-LAYOUT-OPTIMIZATION.md` 与本仓 `docs/backend-layout-optimization.md`，并更新初版草案指向避免口径矛盾。
- [x] **明确标注参考项目原仓与演进关系**：醒目列出 https://github.com/liberalchang/Liber_SpeechAPI ，讲清当前 `main`（扁平生产树）与历史提交 `1ce00db` / 本地 `LiberAstra/参考项目/Liber_SpeechAPI`（分层 `src/liber_speech/`）的对应关系。
- [x] **上游引擎原仓与 README 同步补齐**：整理 Chatterbox / faster-whisper / Qwen3-ASR / Seed-VC / Demucs 上游表，并同步更新 `Liber_SpeechAPI/README.md` 及父仓文档链接。
- [x] **安全合规**：不提交任何密钥、内网 IP 或 `.env` 文件。

#### 后续阶段（Phase 2：代码重构与部署迁移）— 另开独立 Phase 执行

- [ ] `LiberAstra/services/speech` 完成 `speech_service/` 分层拆迁（含 `engine/vc/` 独立层级）与 `server.py` shim，全量 `pytest tests/` 全部通过。
- [ ] 新旧版本 `/openapi.json` 路径、方法与响应结构比对零破坏变更。
- [ ] `Dockerfile` 与 `docker-compose.yml` 完成 3 条挂载收口，并通过全新 `docker compose build` 验证无旧文件 shadowing。
- [ ] LiberAstra 桌面端 `python -m uvicorn server:app` 零改动启动冒烟通过。
- [ ] `Liber_SpeechAPI` PR 合并且 `liber_openclaw` submodule gitlink 同步更新。
- [ ] GPU 主机完成杂物归档、`pre-refactor` 镜像备份与新镜像上线，实测 TTS（`wav` + `ogg_opus`）、ASR（中文）、VC（Chatterbox / Seed-VC）、Separate 及 OpenClaw 插件端到端全绿。
