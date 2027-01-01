# AdaXceed

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **统一主仓库 `CUDAXceed v1.2.4` 发布：** 本架构专用分支构建自 6 大原生架构（`sm_70..sm_121a` + `sm_61`）统一引擎 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**。**[主仓库 Star & Watch](https://github.com/wjsghk7664/CUDAXceed)** · [交互式配置中心](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions) · [赞助支持](https://github.com/sponsors/wjsghk7664)


<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <strong>简体中文</strong> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.2.4-10B981.svg" alt="Version: v1.2.4" />
  <img src="https://img.shields.io/badge/Arch-Ada%20(sm_89)-76B900.svg" alt="Ada sm_89" />
  <img src="https://img.shields.io/badge/Scope-MoE%20%2B%20Dense-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.2.4-2563EB.svg" alt="Upstream CUDAXceed v1.2.4" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

从上游 **[CUDAXceed v1.2.4](https://github.com/wjsghk7664/CUDAXceed)** 确定性导出的架构特化派生仓库（`CX_ARCH_PACKS=ada;ampere;portable`，`CX_MODEL_SCOPE=all`）。

> [!NOTE]
> **`v1.1.0` + `XQ v2.2` 已正式发布**：原生 **`FITQ 2.0`**（`Container v2`、15 码网格、Plain8、Block-128 A8、8 路 AVX2 CPU 卸载）与 **`XQ v2.2`**（`VXQ v2.1`/`ATXQ v2`/`TXQ v1`）、**40-GPU Silicon Atlas Waves 1–4**、**Hopper `sm_90a`** 12 分支生态及社区 PR（`#16`、`#17`、`#18`、`#19`、`VoltaXceed#76`）现已全量合入 `CUDAXceed` 与全部 12 个架构分支。

---

## 核心架构亮点

- **Ada Lovelace `sm_89` `Ada-Dual-8` + 自适应 L2 驻留**：零显卡名硬编码的遥测驱动策略，融合 `AdaPair-S8` IMMA、全速 `FP8 E4M3/128` QMMA、单周期硬件 `NVFP4 -> E4M3` 反量化与 72 MiB L2 常驻。
- **全部 6 大模型家族原生特化**：RTX 4090 24GB 上 `Qwen4-35B` 32K 预填充达 `17,272.2 tok/s`、`DFlash2` 达 `490.15 / 772.35 tok/s`（`C=16` `2,894.87 / 3,178.73 tok/s`），`Gemma-4-12B` 达 `603.87 / 916.40 tok/s`；2× RTX 4090 48GB 零 Swap 运行 `DeepSeek-V4.1-Flash` 与 `NemoChonk-Flash-422B`。
- **覆盖 16GB 入门卡到多卡工作站**：在 RTX 4060 Ti 16GB（165W）、RTX 4090 24GB（450W）及双 RTX 4090 48GB 上全部实测验证。

---

## 仓库规格配置

| 属性 | 规格 |
| :--- | :--- |
| **发布版本** | **`v1.2.4`**（同步自 `CUDAXceed` main，含 `FITQ 2.0`、`XQ v2.2` 与 PR #18/#19） |
| **目标架构** | **Ada（`sm_89`）** — RTX 4090 / 4080 / 4070 / 4060 Ti (16GB/24GB), L40S, RTX 6000 Ada |
| **模型范围** | **完整 MoE/混合架构 + 通用 Dense/VLM**（`Hy4.1-flash`、`Qwen4`、`Mistral 5`、`Gemma 4`、`DeepSeek-V4.1`、`Muse-Glimmer`、`Llama 3.3`、`Qwen 3`） |
| **CMake 轴参数** | `CX_ARCH_PACKS=ada;ampere;portable` · `CX_MODEL_SCOPE=all` |
| **输出二进制** | `vx`, `vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier` |
| **CUDA 工具链** | CUDA 12.8 / 12.9 / 13.x |
| **同架构姊妹分支** | **AdaXceed-Dense** |
| **量化编解码器（`v1.2.4`）** | Ada-Dual-8 (`AdaPair-S8` IMMA + Full-Rate `FP8 E4M3/128` QMMA), NVFP4, FITQ 1.0 / FITQ-128, VTQ 1.0 + **`FITQ 2.0`**、**`XQ v2.2`** |

---

## 快速开始

### 1. 构建与测试

```bash
# CUDA build (sm_89 profile pre-activated via fork/profile.cmake, -Werror)
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_WERROR=ON
cmake --build build-cuda -j

# Host-only unit tests (30/30 CTests, no GPU required)
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_CUDA=OFF -DVX_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. 运行与服务

```bash
# Verify compiled Architecture x Model matrix & GPU kernel self-checks (0 failures expected)
./build-cuda/vx arch-matrix --live
./build-cuda/vx gpu-kcheck --synthetic
./build-cuda/vx dense kcheck

# Probe GPUs & inspect VRAM/offload plan
./build-cuda/vx probe
./build-cuda/vx plan /path/to/model-00001.gguf --notice

# OpenAI / Anthropic / Responses / Ollama HTTP server (lossless default + DFlash2)
VX_DFLASH2_MODEL=./models/drafter_dflash2 \
  ./build-cuda/vx serve /path/to/model-00001.gguf --stages auto --lang-guard auto --host 127.0.0.1 --port 8080

# TTFT-separated pure prefill benchmark (opt-in hi-throughput prefill kernels)
./build-cuda/vx-prefill prefill /path/to/model-00001.gguf \
  --prompts benchmarks/prompts/qwen38_flash_next/en_16k.tok \
  --kv f16 --context 16384 --opt-in pf_hi,pf_far --bench 4

# Optional: explicit kernel opt-in/disable examples
./build-cuda/vx serve /path/to/model-00001.gguf --opt-in hobbit --disable */dense2 --port 8080
```

---

## 已验证物理基准测试（`v1.0.0`）

下表全部数值原样采自冻结的 `CUDAXceed v1.0.0` 满 TDP **Ada（`sm_89`）**实机测试，采用 TensorFold `sparkDash`（EN）+ `sparkDash-KO`（KO）、TTFT 分离 `vx-prefill`、剔除预热的 Best-of-3（`--reps 4`）以及严格无损校验（`--no-relax`）。

### Ada (`sm_89`) — 1x RTX 4060 Ti 16GB (165W, 256.1 GB/s GDDR6)

| 模型 | 量化与内存放置 | 纯预填充（`tok/s`） | 无损 RAW 解码（`T=0.0`，`tok/s`） | 无损推测解码（`T=0.0`，`tok/s` & `E[τ]`） | 多并发服务（`tok/s`） | C1 → 最终 / 收敛验证 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Gemma-4-12B-IT`** | NVFP4 (100% Full-VRAM) | 4K: `2,615.7` / 16K: `2,192.8` / 32K: `1,802.8` | mean `37.26` / max `37.43` (10p) | DFlash2 (Lossless): mean `218.97` / max `312.34`, E[τ] mean 7.65 / max 10.62 | C=16 agg `987.41` / pure `1,054.13` (E[τ]=9.29) | 4K PF `2,369.0→2,615.7` (1.10×) |
| **`Muse-Glimmer-1.5-30B`** | Win16G NVFP4/VTQ (100% Full-VRAM) | 4K: `1,316.2` / 16K: `1,252.3` / 32K: `1,183.8` | mean `19.53` / max `19.54` (5p) | DFlash2 (Lossless): mean `150.38` / max `238.36`, E[τ] mean 10.26 / max 15.94 | C=8 agg `513.83` / pure `760.89` (E[τ]=15.94) | 4K PF `1,248.2→1,316.2` (1.05×); Spec `145.38→150.38` (1.03×) |
| **`Gemma-4-31B-IT`** | Win16G VTQ 3.34 bpw (100% Full-VRAM C=1) | 4K: `927.8` / 16K: `783.9` / 32K: `655.5` | mean `18.29` / max `18.36` (5p) | DFlash2 (Lossless): mean `124.34` / max `221.18`, E[τ] mean 8.33 / max 14.17 | — | — |
| **`Qwen4-35B-A3B-KO`** | FITQ 2.2 bpw (100% Full-VRAM) | 4K: `4,786.2` / 16K: `5,263.2` / 32K: `5,294.9` | mean `96.92` / max `134.98` (10p) | DFlash2 (Lossless): mean `221.31` / max `322.25`, E[τ] mean 5.50 / max 8.79 | C=8 agg `691.55` | — |

### Ada (`sm_89`) — 1x RTX 4090 24GB (450W, 919.8 GB/s GDDR6X, 72 MiB L2)

| 模型 | 量化与内存放置 | 纯预填充（`tok/s`） | 无损 RAW 解码（`T=0.0`，`tok/s`） | 无损推测解码（`T=0.0`，`tok/s` & `E[τ]`） | 多并发服务（`tok/s`） | C1 → 最终 / 收敛验证 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Qwen4-35B-A3B-KO`** | FITQ 4.2 bpw (100% Full-VRAM) | 4K: `14,407.3` / 16K: `16,522.1` / 32K: `17,272.2` | mean `222.97` / max `296.30` (10p) | DFlash2 / DMTP (Lossless): mean `490.15` / max `772.35`, E[τ] mean 5.76 / max 9.22; DMTP mean `498.68` / max `704.09` (E[τ] 6.21/9.44) | C=16 agg `2,894.87` / overlap `3,178.73` | — |
| **`Gemma-4-12B-IT`** | NVFP4 (100% Full-VRAM) | 4K: `9,258.1` / 16K: `7,825.8` / 32K: `6,544.4` | mean `111.58` / max `112.39` (10p) | DFlash2 (Lossless): mean `603.87` / max `916.40`, E[τ] mean 7.41 / max 10.62 | C=16 agg `2,916.33` / pure `3,087.22` (E[τ]=9.13) | — |
| **`Muse-Glimmer-1.5-30B`** | Ada-NVFP4 (100% Full-VRAM) | 4K: `4,837.3` / 16K: `4,549.2` / 32K: `4,329.1` | mean `55.67` / max `55.76` (10p) | DFlash2 (Lossless): mean `404.29` / max `687.88`, E[τ] mean 9.54 / max 15.94 | C=16 agg `1,888.63` / pure `2,591.13` (E[τ]=15.94) | 4K PF `4,323.2→4,837.3` (1.12×); Spec `429.17→404.29` (0.94×) |
| **`Gemma-4-31B-IT`** | NVFP4 (100% Full-VRAM) | 4K: `3,675.6` / 16K: `3,100.9` / 32K: `2,592.7` | — | DFlash2 (Lossless): mean `317.32` / max `563.67`, E[τ] mean 8.29 / max 14.17 | C=8 agg `908.50` / pure `1,106.28` (E[τ]=12.44) | 4K PF `3,277.9→3,675.6` (1.12×); Spec `297.76→317.32` (1.07×) |

### Ada (`sm_89`) — 2x RTX 4090 48GB (450W/GPU, Dual EPYC 7702, 961 GiB RAM, Zero-Swap)

| 模型 | 量化与内存放置 | 纯预填充（`tok/s`） | 无损 RAW 解码（`T=0.0`，`tok/s`） | 无损推测解码（`T=0.0`，`tok/s` & `E[τ]`） | 多并发服务（`tok/s`） | C1 → 最终 / 收敛验证 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`DeepSeek-V4.1-Flash-1214`** | VTQ-T3 + Engram-FP8 (~402 GiB 100% In-Memory, swap=0) | 4K: `903.9` / 16K: `1,152.6` / 32K: `1,207.2` | mean `50.33` / max `59.52` (10p) | DSpark (Lossless): mean `70.59` / max `96.99`, E[τ] mean 5.36 / max 6.74 | — | 4K PF `477.2→903.9` (1.89×); RAW `20.80→50.33` (2.42×); Spec `19.96→70.59` (3.54×) |
| **`NemoChonk-Flash-422B-Pruned`** | VTQ-mixed 140.69 GiB (~21% VRAM / ~79% RAM, swap=0) | 4K: `980.2` / 16K: `1,006.1` / 32K: `1,086.2` | mean `22.41` / max `26.36` (10p) | Native MTP (Lossless): mean `25.61` / max `42.73`, E[τ] mean 2.92 / max 3.85 | C=16 MTP steady `180.49` / overlap `204.47`; C=16 RAW steady `230.58` / overlap `244.02` | 4K PF `364.3→980.2` (2.69×); RAW `21.04→22.41` (1.07×); Spec `21.74→25.61` (1.18×) |

---

## 验证与发布门禁汇总

| 验证门禁 | 已验证结果 |
| :--- | :--- |
| **上游 Linux 6 架构 CUDA 12.9（`-DVX_WERROR=ON`）** | **247/247 目标**，0 错误，0 警告，**30/30 CTest**，`119,938` 个内核（超过 64 KiB 静态 SMEM `0` 个） |
| **Windows MSVC 19.44 `/W4 /WX` + CUDA 12.9** | **236/236 目标**，0 错误，0 警告，**30/30 CTest** |
| **3-Lane 真实场景端到端 QA（`0 failed`）** | **178/178 通过**：Lane A Mock（`39/39`）、Lane B 真机 V100（`48/48` + `44/44`）、Lane C 真机 Win11 RTX 3060 WDDM（`47/47`） |
| **Codex PR 审查门禁 v2.1（`gpt-6.3-astra`）** | 3 轮有界审查 + 最终 5 项 P1 闭环与自审 → **`P0=0 / P1=0`** |
| **许可证与归属合规** | **MIT 许可证**（[LICENSE](LICENSE)）+ [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) + 禁用许可证扫描 **0 命中** |

---

<!-- XCEED_HF_MODELS_START -->
## 预量化 Hugging Face 模型（`karwin7664`）

**AdaXceed** 兼容 Hugging Face [**`karwin7664`**](https://huggingface.co/karwin7664) 下的 **160** 个预量化检查点（**160** 个已上线 + **0** 个上传中；其中 **27** 个为本架构主力目标，依据 `src/arch/execution_tier.h`）。上传中的仓库在发布前以反引号显示，不提供 404 链接。

| 模型家族 | 检查点数 | 执行层级 | 主力 / 推荐与兼容检查点（`karwin7664`） |
| :--- | :--- | :--- | :--- |
| [**NemoChonk-Flash-422B**](docs/MODELS.zh-CN.md#1-nemochonk-flash-422b) | **6** (`6` 已上线) | ⭐ 原生特化 | **标准版**: [AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Pruned-FITQ) · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-VTQ-mixed-160g)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Uncensored-Pruned-FITQ) · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Uncensored-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-Uncensored-VTQ-mixed-160g) |
| [**Hy4.1-flash (220B)**](docs/MODELS.zh-CN.md#2-hy41-flash-220b) | **8** (`8` 已上线) | ⭐ 原生特化 | **共享 / Engram**: [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-Shared) · [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Shared)<br>**标准版**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-5.1bpw)<br>**Uncensored**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-5.1bpw) |
| [**DeepSeek-V4.1-Flash-1214**](docs/MODELS.zh-CN.md#3-deepseek-v41-flash-1214) | **8** (`8` 已上线) | ⭐ 原生特化 | **共享 / Engram**: [Engram-FITQ 4.0bpw](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-Engram-FITQ-4.0bpw) · [VX-Shared](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Shared)<br>**标准版**: [FITQ 2.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.0bpw-tp4) · [FITQ 2.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.5bpw-tp4) · [FITQ 3.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.0bpw-tp4) · [FITQ 3.25bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.25bpw-tp4) · [FITQ 3.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.5bpw-tp4)<br>**Uncensored**: [VX-VTQ-T3](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Uncensored-VTQ-T3) |
| [**NemoChonk-Nano-95B**](docs/MODELS.zh-CN.md#4-nemochonk-nano-95b) | **18** (`18` 已上线) | ⭐ 原生特化 | **标准版**: [FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-2.0bpw) · [FITQ 3.25bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-3.25bpw) · [FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-4.0bpw) · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-2.2bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-4.2bpw) · *(另见完整目录 +5 个)*<br>**Uncensored**: [FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-2.0bpw) · [FITQ 3.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-3.0bpw) · [FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-4.0bpw) · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Nano-95B-Uncensored-MXFP4) · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-Uncensored-VTQ-2.2bpw) · *(另见完整目录 +3 个)* |
| [**Qwen3.8-Flash-Next (125.7B / VX-P6)**](docs/MODELS.zh-CN.md#5-qwen38-flash-next-1257b--vx-p6) | **29** (`29` 已上线) | ⭐ 原生特化 | **标准版**: ⭐ **[NL3-CNY256](https://huggingface.co/karwin7664/VX-P6-NL3-CNY256)** · ⭐ **[NL3-XXS](https://huggingface.co/karwin7664/VX-P6-NL3-XXS)** · [FITQ 3.25bpw-tp2](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-FITQ-3.25bpw-tp2)<br>**Uncensored**: ⭐ **[T4-IQ4XS-IQ4NL](https://huggingface.co/karwin7664/VX-P6-Uncensored-T4-IQ4XS-IQ4NL)** · ⭐ **[T5-Q5K-Q51](https://huggingface.co/karwin7664/VX-P6-Uncensored-T5-Q5K-Q51)** · ⭐ **[T6-Q6K-Q80](https://huggingface.co/karwin7664/VX-P6-Uncensored-T6-Q6K-Q80)** · ⭐ **[NL3-CNY256](https://huggingface.co/karwin7664/VX-P6-Uncensored-NL3-CNY256)** · ⭐ **[NL3-XXS](https://huggingface.co/karwin7664/VX-P6-Uncensored-NL3-XXS)** · *(另见完整目录 +18 个)*<br>**草稿模型**: ⭐ **[DFlash2-gen3](https://huggingface.co/karwin7664/vx-p6-ko-dflash2-gen3)** · ⭐ **[DMTP-B8](https://huggingface.co/karwin7664/vx-p6-ko-dmtp)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/vx-p6-ko-dmtp-b16)** |
| [**Qwen4-35B-A3B**](docs/MODELS.zh-CN.md#6-qwen4-35b-a3b) | **30** (`30` 已上线) | ⭐ 原生特化 | **标准版**: ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-5.0bpw)** · ⭐ **[Q8_0](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-Q8_0)** · [FITQ-128 2.2bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-2.2bpw) · [FITQ-128 3.7bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-3.7bpw) · *(另见完整目录 +12 个)*<br>**Uncensored**: ⭐ **[FITQ2 2.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-2.75bpw)** · ⭐ **[FITQ2 3.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-3.75bpw)** · ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-4.5bpw)** · [FITQ 3.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-3.0bpw) · [FITQ 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-4.5bpw) · *(另见完整目录 +4 个)*<br>**草稿模型**: ⭐ **[DFlash2-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DFlash2-B16)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-B16)** · ⭐ **[DMTP-v3](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v3)** · ⭐ **[DMTP-v4](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v4)** |
| [**Gemma-4-26B-A4B (MoE)**](docs/MODELS.zh-CN.md#7-gemma-4-26b-a4b-moe) | **5** (`5` 已上线) | ⭐ 原生特化 | **标准版**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-FITQ-3.25bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-FITQ-4.5bpw)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-3.25bpw)** · ⭐ **[Heretic FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26b-a4b-it-heretic-FITQ-4.5bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-4.5bpw)** |
| [**通用 Dense 与 VLM**](docs/MODELS.zh-CN.md#8-universal-dense--vlm) | **56** (`56` 已上线) | ⭐ 原生特化 | **标准版**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-16G-32k) · [Gemma-4-31B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-NVFP4-VTQ) · [MeroMero-31B (v2 FITQ 4.5bpw-tp2)](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-4.5bpw-tp2) · [Gemma-4-12B (BX-NVFP4)](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-NVFP4) · [Llama-3.3-70B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-NVFP4-VTQ) · [Qwen3-32B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Qwen3-32B-NVFP4-VTQ)<br>**Uncensored**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-16G-32k) · [Gemma-4-31B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-Uncensored-NVFP4-VTQ) · [Gemma-4-12B (BX-NVFP4)](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-Uncensored-NVFP4) · [Llama-3.3-70B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-Uncensored-NVFP4-VTQ) · [Qwen3-32B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Qwen3-32B-Uncensored-NVFP4-VTQ) |

- **完整 160 模型四语目录（本地）**：**[docs/MODELS.zh-CN.md](docs/MODELS.zh-CN.md)** · **[English](docs/MODELS.md)** · **[한국어](docs/MODELS.ko.md)** · **[日本語](docs/MODELS.ja.md)**
- **上游目录与量化工具**：[**CUDAXceed `docs/MODELS.zh-CN.md`**](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.zh-CN.md) · [**fitq (FITQ 2.0)**](https://github.com/Morrowmake/fitq) · [**VTQ**](https://github.com/wjsghk7664/VTQ) · [**fitq-Volta**](https://github.com/wjsghk7664/fitq-Volta) · [**fitq-engram-assembler**](https://github.com/wjsghk7664/fitq-engram-assembler) · `vx pull --list`
<!-- XCEED_HF_MODELS_END -->

---

## 许可证

**MIT License** — 详见 [LICENSE](LICENSE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
