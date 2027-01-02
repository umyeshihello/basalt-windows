<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/basalt-lockup-dark.png"><img src="assets/basalt-lockup-light.png" alt="Basalt" width="480"></picture></p>

<p align="center"><a href="README.md">English</a> | <b>简体中文</b></p>

Basalt 是一个面向大语言模型的本地推理引擎，支持 **Qwen3.8-Flash-Next**、**DeepSeek-V4.1-Flash**、**Qwen3.8-27B**、**Qwen4-35B-A3B**、**Qwen3.6-35B-A3B**（需手动启用）、**Hy4.1-flash**、**Hy4-flash**、**Inkling 2 Mini**、**ERNIE-5.5-Flash**、**Gemma 4**、**GLM-5.3-Flash**、**Mistral 5 Nano** 和 **Muse Glimmer 1.5**。它可运行在 Linux 和 Windows x64 上的 NVIDIA Blackwell GPU（sm_120）上，也可运行在 DGX Spark 和 RTX Spark 集成的 Blackwell 上（Arm64，sm_121）；放不进显存的部分（混合专家模型中的专家）会放在系统内存中，并且可以选择使用更多 GPU。服务器支持 OpenAI 和 Anthropic API。网站：[basaltllm.com](https://basaltllm.com)。

<p align="center"><img src="docs/img/frontend.webp" alt="The Basalt web UI while a reply streams" width="720"></p>

**寻求帮助：** 有空闲的 Blackwell 算力用于测试吗？请参阅[参与贡献](CONTRIBUTING.md#other-ways-to-help)。

问题、求助或只是随便聊聊：加入 [Discord](https://discord.gg/HMakYWw9G6)。

<p align="center">
  <a href="https://github.com/sponsors/jesdga95"><img src="assets/donate/github.svg" height="44" alt="Sponsor on GitHub"></a>
  <a href="https://ko-fi.com/jesdga"><img src="assets/donate/kofi.svg" height="44" alt="Support on Ko-fi"></a>
  <a href="https://paypal.me/jesdga"><img src="assets/donate/paypal.svg" height="44" alt="Donate on PayPal"></a>
</p>

首次安装发布版本？请按照[分步安装指南](docs/install.md)操作。

## 环境要求

- Linux x86-64（支持 AVX2），或 Windows 10 1903+ x64，配备 NVIDIA Blackwell GPU（计算能力 12.0）（[平台](docs/platforms.md)）。
- 或者 DGX Spark 或其他 GB10 机器：Linux Arm64，配备其集成的 Blackwell GPU（12.1）（[Arm64](docs/arm64.md)）。
- 或者 RTX Spark 笔记本：Windows on Arm，配备 N1X 集成的 Blackwell GPU（12.1）和 CUDA 13.4+（[Arm64](docs/arm64.md#windows-on-arm)）。
- x64 和 Linux Arm64 需要 R580 或更新的 NVIDIA 驱动，Windows Arm64 需要 R616 或更新版本。详见[驱动和库要求](docs/platforms.md#release-archives)。
- 本机运行需要 CUDA 13 的 cuBLAS。源码构建需要 CUDA 13 工具包、CMake 3.30+（[手动配置](docs/building.md)可用 3.24+）和 GCC 13+（Linux）或 MSVC 19.44+（Windows）。预设在 Linux 上使用 Ninja，在 Windows 上使用安装了 C++ 工作负载的 Visual Studio 2022 或更高版本。
- 下载权重包前请查看[内存估算](docs/metrics.md)和 [GPU 分配](docs/configuration/gpus.md)。主卡必须是 Blackwell。部分模型可通过 `-DPEER_ADA=ON` 或 `-DPEER_AMPERE=ON` 使用[受支持的老款显卡](docs/configuration/gpus.md#an-older-peer-card)处理专家计算。
- 预编译的 Linux 压缩包需要 glibc 2.38 和带 `GLIBCXX_3.4.32`（GCC 13 的）的 libstdc++，因此无法在 Ubuntu 22.04（glibc 2.35）上运行。请在该平台上从源码构建或使用容器镜像（[平台](docs/platforms.md#release-archives)）。
- 对于 v0.9.0 的 Windows 压缩包，请安装与压缩包架构（x64 或 Arm64）匹配的
  [Visual C++ v14 可再发行组件](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)。
  否则，连 `basalt.exe doctor` 也可能以 `0xC0000135` 静默退出。
  当前的源码构建默认静态链接 MSVC 运行时。

## 快速开始

选择[预编译版本](#预编译版本)、[Docker](#docker) 或[源码构建](#源码构建)，再[加载 Qwen4](#加载-qwen4)。
本文档对应 `main` 分支。例如，Hy4.1-flash 支持是在 [v0.11.0](https://github.com/jesdga95/basalt/releases/tag/v0.11.0) 之后加入的。请以所用版本标签下的 README 为准。

### 预编译版本

下载适合操作系统和处理器的[最新压缩包](https://github.com/jesdga95/basalt/releases/latest)（Linux 或 Windows，x64 或 Arm64），解压并安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)。
将下方目录名换成实际解压目录，在包含 `pyproject.toml`、`uv.lock` 和 `serve/` 的目录中运行 `uv sync`。

```sh
cd basalt-vX.Y.Z-linux-x64
uv sync                                 # .venv with the packages uv.lock pins, and a Python 3.12-3.14 if the machine has none
```

接下来[检查本机安装](#检查本机安装)。

### Docker

在宿主机上安装 Docker 和 NVIDIA 容器运行时。请在添加本地配置或密钥之前，从干净的代码仓库构建镜像。镜像包含 Python 环境、cuBLAS 和 FFmpeg 运行库。

```sh
git clone https://github.com/jesdga95/basalt
cd basalt
docker build -t basalt .
mkdir -p appdata/basalt models
```

如果只需 Qwen4 和 Flash-Next 适配器，请在构建命令末尾的点号前加上 `--build-arg BASALT_MODELS=qwen4exp`。
其他选项见[架构 ID](docs/building.md#building-only-some-models)。接下来直接[加载 Qwen4](#加载-qwen4)。

### 源码构建

发布预设会创建 `.venv` 并按需下载 uv。

```sh
git clone https://github.com/jesdga95/basalt
cd basalt
cmake --workflow --preset release       # default models: bin/basalt, bin/basalt-bench, bin/basalt-vision, and .venv
```

如需选择架构，或通过 `-DBASALT_MODELS=qwen35moe` 启用已弃用的 Qwen3.6-35B-A3B，请参阅[构建指南](docs/building.md#building-only-some-models)。

### 检查本机安装

安装预编译版本或完成源码构建后，运行 `bin/basalt doctor`（PowerShell 下使用 `.\bin\basalt.exe doctor`）。
该命令会检查驱动、GPU、cuBLAS 和 Python 包，并在缺少 FFmpeg 时发出警告。缺少库时请参阅[安装指南](docs/install.md)和 [cuBLAS 配置](docs/platforms.md#release-archives)。

### 加载 Qwen4

在宿主机的 Basalt 目录中使用 [uv](https://docs.astral.sh/uv/getting-started/installation/) 下载 [Qwen4 NVFP4 权重包](docs/models/qwen4-35b-a3b.md)。本例使用一张 Blackwell 显卡。

```sh
uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
```

`uv tool run` 会在单独的 Python 环境中运行 Hugging Face CLI。如果 CMake 在源码构建期间获取了 `uv`，
请将命令中的 `uv` 替换为配置输出中 `made by` 之后打印的可执行文件路径。如果路径包含空格，请给路径加引号。
在 PowerShell 中，使用 `& "<path-to-uv.exe>" tool run ...`。

本机安装时，将以下内容保存为 Basalt 目录下的 `basalt_config.json`。相对路径以配置文件所在目录为起点。
使用 Docker 时，将文件保存为 `appdata/basalt/basalt_config.json`，并将 `model` 改为 `/models/Qwen4-35B-A3B-NVFP4.basalt`。

```json
{
  "version": 2,
  "models": [{ "model": "models/Qwen4-35B-A3B-NVFP4.basalt", "alias": "qwen4", "gpu": 0, "kv": "int8", "max-context": 8192 }],
  "server": { "port": 8080 }
}
```

### 启动服务器

**本机安装**请先[检查配置](docs/configuration/config-check.md)。在 PowerShell 中，两条命令均使用 `.\bin\basalt.exe`。

```sh
bin/basalt config check basalt_config.json
bin/basalt serve --config basalt_config.json
```

**Docker** 用户请确保 UID 1000 可写入 `appdata/basalt`（挂载到 `/data`），并可读取 `models/` 下的权重包。
在仓库目录下运行以下命令。详见[容器权限](docs/platforms.md#container-image)和[部署加固](docs/platforms.md#hardened-deployment)。

```sh
docker run --rm -v "$PWD/appdata/basalt:/data" -v "$PWD/models:/models:ro" \
  --entrypoint basalt basalt config check /data/basalt_config.json

docker run --rm --runtime=nvidia \
  -e NVIDIA_VISIBLE_DEVICES=all \
  -v "$PWD/appdata/basalt:/data" \
  -v "$PWD/models:/models:ro" \
  -p 127.0.0.1:8080:8080 \
  basalt
```

### 尝试对话

加载权重期间，服务器即可响应 <http://127.0.0.1:8080/health> 请求。等到返回 `"loaded": true`，再打开 <http://127.0.0.1:8080> 的[网页控制台](docs/console.md)或另开终端。

使用兼容 OpenAI 的 API 发送第一条消息：

```sh
curl -sS http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"qwen4","messages":[{"role":"user","content":"Reply with the word ready."}],"max_tokens":32,"reasoning_effort":"none"}'
```

在 PowerShell 中：

```powershell
$body = '{"model":"qwen4","messages":[{"role":"user","content":"Reply with the word ready."}],"max_tokens":32,"reasoning_effort":"none"}'
(Invoke-RestMethod -Uri 'http://127.0.0.1:8080/v1/chat/completions' -Method Post -ContentType 'application/json' -Body $body).choices[0].message.content
```

有关其他上下文大小和多 GPU 配置，请参阅[配置](docs/configuration/index.md)和[示例配置](docs/configuration/examples.md)。
服务器自身的 API 参考位于 `/openapi.json`，并在 `/docs` 渲染为 Swagger UI、在 `/redoc` 渲染为 ReDoc（[api](docs/api.md)）。

## 模型

| 模型 | 上下文 | 草稿模型 | 图像 | 权重包 | 精度 |
|---|---|---|---|---|---|
| [Qwen3.8-Flash-Next](docs/models/qwen38-flash-next.md) | 262K，使用 YaRN 可更长 | MTP | 是 | [Hugging Face](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt) | [精度](docs/precision/qwen38-flash-next.md) |
| [DeepSeek-V4.1-Flash](docs/models/deepseek41.md) | 1M | DSpark | 是 | [1214](https://huggingface.co/jesdga/DeepSeek-V4.1-Flash-1214-Basalt), [1017](https://huggingface.co/jesdga/DeepSeek-V4.1-Flash-1017-Basalt) ([STQ](docs/models/deepseek41.md#community-stq-packs)) | [精度](docs/precision/deepseek41.md) |
| [Qwen3.8-27B](docs/models/qwen38-27b.md) | 262K | DFlash 2 | 是 | [Hugging Face](https://huggingface.co/jesdga/Qwen3.8-27B-Basalt) | [精度](docs/precision/qwen38-27b.md) |
| [Qwen4-35B-A3B](docs/models/qwen4-35b-a3b.md) | 1M | DFlash 2, MTP | 是 | [Hugging Face](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) ([STQ](docs/models/qwen4-35b-a3b.md#community-stq-packs)) | [精度](docs/precision/qwen4-35b-a3b.md) |
| [Qwen3.6-35B-A3B (已弃用，需手动启用)](docs/models/qwen36-35b-a3b.md) | 262K | MTP | 是 | [Hugging Face](https://huggingface.co/jesdga/Qwen3.6-35B-A3B-Basalt) | [精度](docs/precision/qwen36-35b-a3b.md) |
| [Hy4.1-flash](docs/models/hy41-flash.md) | 1M | DFly2.1 | 是 | [NVFP4](https://huggingface.co/jesdga/Hy4.1-flash-Basalt), [标准 Q6_K/Q5_K 转换](docs/models/hy41-flash.md#convert-from-bf16), 或 [社区 STQ](docs/models/hy41-flash.md#community-stq-packs) | [精度](docs/precision/hy41-flash.md) |
| [Hy4-flash](docs/models/hy4-flash.md) | 1M | DFly2 | 是 | [Hugging Face](https://huggingface.co/jesdga/Hy4-flash-Basalt) ([混合包](docs/models/hy4-flash.md#community-hybrid-packs), [STQ](docs/models/hy4-flash.md#community-stq-packs)) | [精度](docs/precision/hy4-flash.md) |
| [Inkling 2 Mini](docs/models/inkling2.md) | 1M | DSpark | 是 | [Hugging Face](https://huggingface.co/jesdga/Inkling-2-Mini-Basalt) | [精度](docs/precision/inkling2.md) |
| [ERNIE-5.5-Flash](docs/models/ernie55.md) | 1M | DSpark | 否 | [Hugging Face](https://huggingface.co/florian862-art/ERNIE-5.5-Flash-Preview-Basalt) ([STQ](docs/models/ernie55.md#community-stq-packs)) | [精度](docs/precision/ernie55.md) |
| [Gemma 4](docs/models/gemma4.md) | 262K | 辅助草稿模型 | 26B A4B 和 31B | [Hugging Face](https://huggingface.co/jesdga/Gemma-4-Basalt) | [精度](docs/precision/gemma4.md) |
| [Mistral 5 Nano](docs/models/mistral5.md) | 1M | MTP | 是 | [Hugging Face](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | [精度](docs/precision/mistral5.md) |
| [Muse Glimmer 1.5](docs/models/museglimmer.md) | 1M | DFlash 2 | 是 | [Hugging Face](https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt) ([STQ](docs/models/museglimmer.md#stq-packs)) | [精度](docs/precision/museglimmer.md) |
| [GLM-5.3-Flash](docs/models/glm-5-3-flash.md) | 由权重包决定 | next-n, 默认关闭 | 否 | [从 Unsloth 的 GGUF 转换](docs/models/glm-5-3-flash.md#pack) | [精度](docs/models/glm-5-3-flash.md#against-the-bf16-reference) |

所有模型都能读取文档（PDF、文本）。除非表中另有说明，草稿模型默认启用。

STQ-Trellis 权重包通过降低权重存储位宽来减少内存占用。可查看[权重包大小及与 BF16 的质量对比](docs/precision/index.md)，
包括 [DeepSeek 1214 和 1017](docs/precision/deepseek41.md#1214-stq-packs) 和 [ERNIE 5.5](docs/precision/ernie55.md)。
支持的 GPU 布局和上下文上限见[模型指南](docs/models/index.md)。

## 视频

Qwen4-35B-A3B、Qwen3.8-Flash-Next、Qwen3.8-27B、Muse Glimmer 1.5 和需手动启用的 Qwen3.6-35B-A3B 支持视频。
请启用 `--vision`（Muse Glimmer 使用 `--vision dynamic`）。本机安装还需要 FFmpeg 运行库。
详见[视频请求与限制](docs/running.md#video)。

## 文档

- **关于：** [Basalt 是什么以及由谁制作](docs/about.md)。
- **设置：** [网页控制台](docs/console.md)、[GPU 配置](docs/configuration/gpus.md)、[配置验证](docs/configuration/config-check.md)。
- **运行：** [运行](docs/running.md)、[用于容量规划的指标](docs/metrics.md)、[配置](docs/configuration/index.md)、[模型与路由器](docs/configuration/models.md)、
  [采样](docs/configuration/sampling.md)、[图像来源](docs/configuration/image-sources.md)、
  [文档](docs/configuration/documents.md)、
  [诊断](docs/configuration/diagnostics.md)、[平台](docs/platforms.md)。
- **模型：** [模型](docs/models/index.md)、[Flash-Next](docs/models/qwen38-flash-next.md)、[DeepSeek](docs/models/deepseek41.md)、
  [Qwen3.8-27B](docs/models/qwen38-27b.md)、[Qwen4-35B-A3B](docs/models/qwen4-35b-a3b.md)、[Qwen3.6-35B-A3B](docs/models/qwen36-35b-a3b.md)、[Hy4.1-flash](docs/models/hy41-flash.md)、[Hy4-flash](docs/models/hy4-flash.md)、[Inkling 2 Mini](docs/models/inkling2.md)、
  [ERNIE-5.5-Flash](docs/models/ernie55.md)、[Gemma 4](docs/models/gemma4.md)、[Mistral 5 Nano](docs/models/mistral5.md)、[Muse Glimmer 1.5](docs/models/museglimmer.md)、
  [GLM-5.3-Flash](docs/models/glm-5-3-flash.md)、[`.basalt` 文件](docs/model-file.md)、[文件格式变更](docs/basalt-file-changelog.md)。
- **质量：** [精度](docs/precision/index.md)、[方法](docs/precision/quality-suite.md)。
- **构建与开发：** [构建](docs/building.md)、[添加模型](docs/architecture/adding-a-model.md)、[社区运行结果](docs/community.md)、
  [变更日志](docs/changelog/index.md)、[参与贡献](CONTRIBUTING.md)。
- **编程智能体：** 在 Basalt 检出目录中，请让你的智能体在修改或基准测试 Basalt 之前先阅读 [AGENTS.md](AGENTS.md) 并遵循 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 致谢

- **代码：** [Strata](https://github.com/Niko1221/Strata)（MIT），Basalt 的起点；[Infernix](https://github.com/Wallawalla47/Infernix)
  （Ian Ranson 及贡献者，Apache-2.0），其内核经改编而来；[ggml 和 llama.cpp](https://github.com/ggml-org/llama.cpp)
  （MIT）；以及 [NInfer](https://github.com/Neroued/ninfer)（Neroued 及贡献者，Apache-2.0），其 FP8、int8 和专家
  内核经改编而来。许可证：[THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES)。
- **模型：** [Qwen](https://huggingface.co/Qwen)、[DeepSeek](https://huggingface.co/deepseek-ai)、[Tencent](https://huggingface.co/tencent)（Hy4.1-flash 和 Hy4-flash）、Thinking Machines Lab（Inkling 2 Mini）、[Baidu](https://huggingface.co/baidu)（ERNIE-5.5-Flash）、[Google](https://huggingface.co/google)（Gemma 4）、[Mistral AI](https://huggingface.co/mistralai)（Mistral 5 Nano）和 [Meta](https://huggingface.co/meta-models)（Muse Glimmer 1.5），均遵循其模型卡上的许可证；
  [Unsloth](https://huggingface.co/unsloth) 的 GGUF；[NVIDIA](https://huggingface.co/nvidia) 的 NVFP4 检查点；
  [QUASAR-QAT](https://huggingface.co/QUASAR-QAT/Qwen3.8-27B-QUASAR-NVFP4) 的 NVFP4 27B（Apache-2.0）；[z-lab](https://huggingface.co/z-lab/Qwen3.8-27B-DFlash2) 的 DFlash 2 草稿模型。
- **Salty：** 聊天中的 Salty 动画采用 [DumiFlex](https://github.com/DumiFlex) 绘制的 [Cobble](https://github.com/DumiFlex/pixel-mascots)（MIT）。

感谢所有为本项目[贡献](https://github.com/jesdga95/basalt/graphs/contributors)或
[赞助](https://github.com/sponsors/jesdga95)的人。

## 许可证

MIT，见 [LICENSE](LICENSE)。
