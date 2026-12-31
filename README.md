# AdaXceed

<!-- XCEED-HUB-BANNER-V1 -->
> 🚀 **Unified Hub `v1.2.1` is Live:** Built from **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** (all 6 NVIDIA architectures `sm_70..sm_121a` + `sm_61`, MoE + Dense + Mixed-GPU). Star & Watch **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** · [Interactive Setup Hub](https://wjsghk7664.github.io/CUDAXceed/) · [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions) · [Sponsor](https://github.com/sponsors/wjsghk7664)


<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.1.0-10B981.svg" alt="Version: v1.1.0" />
  <img src="https://img.shields.io/badge/Arch-Ada%20(sm_89)-76B900.svg" alt="Ada sm_89" />
  <img src="https://img.shields.io/badge/Scope-MoE%20%2B%20Dense-0D9488.svg" alt="Scope" />
  <img src="https://img.shields.io/badge/Upstream-CUDAXceed%20v1.1.0-2563EB.svg" alt="Upstream CUDAXceed v1.1.0" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B.svg" alt="License: MIT" /></a>
</p>

Specialized derivative repository deterministically exported from upstream **[CUDAXceed v1.1.0](https://github.com/wjsghk7664/CUDAXceed)** (`CX_ARCH_PACKS=ada;ampere;portable`, `CX_MODEL_SCOPE=all`).

> [!NOTE]
> **`v1.1.0` + `XQ v2.2` Now Shipped**: Native **`FITQ 2.0`** (`Container v2`, 15 trellis codes, Plain8, Block-128 A8, 8-way AVX2 CPU offload) and **`XQ v2.2`** (`VXQ v2.1`/`ATXQ v2`/`TXQ v1`), **40-GPU Silicon Atlas Waves 1–4**, **Hopper `sm_90a`** 12-fork ecosystem, and community PRs (`#16`, `#17`, `#18`, `#19`, `VoltaXceed#76`) are now live across `CUDAXceed` and all 12 architecture forks.

---

## Key Architecture Highlights

- **Ada Lovelace `sm_89` `Ada-Dual-8` + Adaptive L2 Persistence**: Telemetry-driven policy (zero card-name hardcoding) combining `AdaPair-S8` IMMA, full-rate `FP8 E4M3/128` QMMA, 1-cycle hardware `NVFP4 -> E4M3` dequant, and 72 MiB L2 pinning.
- **All 6 Model Families Natively Specialized**: RTX 4090 24GB hits `17,272.2 tok/s` 32K prefill & `490.15 / 772.35 tok/s` `DFlash2` (`C=16` `2,894.87 / 3,178.73 tok/s`) on `Qwen4-35B`, plus `603.87 / 916.40 tok/s` on `Gemma-4-12B`; 2× RTX 4090 48GB runs `DeepSeek-V4.1-Flash` & `NemoChonk-Flash-422B` zero-swap.
- **Low-VRAM 16GB to Multi-GPU Workstation Coverage**: Verified across RTX 4060 Ti 16GB (165W), RTX 4090 24GB (450W), and Dual RTX 4090 48GB.

---

## Repository Profile

| Property | Value |
| :--- | :--- |
| **Release Version** | **`v1.1.0`** (synced from `CUDAXceed` main incl. `FITQ 2.0`, `XQ v2.2` & PR #18/#19) |
| **Target Architecture** | **Ada (`sm_89`)** — RTX 4090 / 4080 / 4070 / 4060 Ti (16GB/24GB), L40S, RTX 6000 Ada |
| **Model Scope** | **Full MoE/Hybrid + Universal Dense/VLM** (`Hy4.1-flash`, `Qwen4`, `Mistral 5`, `Gemma 4`, `DeepSeek-V4.1`, `Muse-Glimmer`, `Llama 3.3`, `Qwen 3`) |
| **CMake Axes** | `CX_ARCH_PACKS=ada;ampere;portable` · `CX_MODEL_SCOPE=all` |
| **Emitted Binaries** | `vx`, `vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier` |
| **CUDA Toolkit** | CUDA 12.8 / 12.9 / 13.x |
| **Companion Sibling Fork** | **AdaXceed-Dense** |
| **Quantization Codecs (`v1.1.0`)** | Ada-Dual-8 (`AdaPair-S8` IMMA + Full-Rate `FP8 E4M3/128` QMMA), NVFP4, FITQ 1.0 / FITQ-128, VTQ 1.0 + **`FITQ 2.0`**, **`XQ v2.2`** |

---

## Quick Start

### 1. Build & Test

```bash
# CUDA build (sm_89 profile pre-activated via fork/profile.cmake, -Werror)
cmake -S . -B build-cuda -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_WERROR=ON
cmake --build build-cuda -j

# Host-only unit tests (30/30 CTests, no GPU required)
cmake -S . -B build-host -G Ninja -DCMAKE_BUILD_TYPE=Release -DVX_CUDA=OFF -DVX_WERROR=ON
cmake --build build-host -j && ctest --test-dir build-host --output-on-failure
```

### 2. Run & Serve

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

## Verified Physical Benchmarks (`v1.0.0`)

All figures below are verified verbatim on full-TDP physical **Ada (`sm_89`)** hardware from the frozen `CUDAXceed v1.0.0` campaign using TensorFold `sparkDash` (EN) + `sparkDash-KO` (KO), TTFT-separated `vx-prefill`, Best-of-3 excluding warmup (`--reps 4`), and strict lossless verification (`--no-relax`).

### Ada (`sm_89`) — 1x RTX 4060 Ti 16GB (165W, 256.1 GB/s GDDR6)

| Model | Quantization & Placement | Pure Prefill (`tok/s`) | Lossless RAW Decode (`T=0.0`, `tok/s`) | Lossless Spec Decode (`T=0.0`, `tok/s` & `E[τ]`) | Multi-User Serve (`tok/s`) | C1 → Final / Convergence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Gemma-4-12B-IT`** | NVFP4 (100% Full-VRAM) | 4K: `2,615.7` / 16K: `2,192.8` / 32K: `1,802.8` | mean `37.26` / max `37.43` (10p) | DFlash2 (Lossless): mean `218.97` / max `312.34`, E[τ] mean 7.65 / max 10.62 | C=16 agg `987.41` / pure `1,054.13` (E[τ]=9.29) | 4K PF `2,369.0→2,615.7` (1.10×) |
| **`Muse-Glimmer-1.5-30B`** | Win16G NVFP4/VTQ (100% Full-VRAM) | 4K: `1,316.2` / 16K: `1,252.3` / 32K: `1,183.8` | mean `19.53` / max `19.54` (5p) | DFlash2 (Lossless): mean `150.38` / max `238.36`, E[τ] mean 10.26 / max 15.94 | C=8 agg `513.83` / pure `760.89` (E[τ]=15.94) | 4K PF `1,248.2→1,316.2` (1.05×); Spec `145.38→150.38` (1.03×) |
| **`Gemma-4-31B-IT`** | Win16G VTQ 3.34 bpw (100% Full-VRAM C=1) | 4K: `927.8` / 16K: `783.9` / 32K: `655.5` | mean `18.29` / max `18.36` (5p) | DFlash2 (Lossless): mean `124.34` / max `221.18`, E[τ] mean 8.33 / max 14.17 | — | — |
| **`Qwen4-35B-A3B-KO`** | FITQ 2.2 bpw (100% Full-VRAM) | 4K: `4,786.2` / 16K: `5,263.2` / 32K: `5,294.9` | mean `96.92` / max `134.98` (10p) | DFlash2 (Lossless): mean `221.31` / max `322.25`, E[τ] mean 5.50 / max 8.79 | C=8 agg `691.55` | — |

### Ada (`sm_89`) — 1x RTX 4090 24GB (450W, 919.8 GB/s GDDR6X, 72 MiB L2)

| Model | Quantization & Placement | Pure Prefill (`tok/s`) | Lossless RAW Decode (`T=0.0`, `tok/s`) | Lossless Spec Decode (`T=0.0`, `tok/s` & `E[τ]`) | Multi-User Serve (`tok/s`) | C1 → Final / Convergence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Qwen4-35B-A3B-KO`** | FITQ 4.2 bpw (100% Full-VRAM) | 4K: `14,407.3` / 16K: `16,522.1` / 32K: `17,272.2` | mean `222.97` / max `296.30` (10p) | DFlash2 / DMTP (Lossless): mean `490.15` / max `772.35`, E[τ] mean 5.76 / max 9.22; DMTP mean `498.68` / max `704.09` (E[τ] 6.21/9.44) | C=16 agg `2,894.87` / overlap `3,178.73` | — |
| **`Gemma-4-12B-IT`** | NVFP4 (100% Full-VRAM) | 4K: `9,258.1` / 16K: `7,825.8` / 32K: `6,544.4` | mean `111.58` / max `112.39` (10p) | DFlash2 (Lossless): mean `603.87` / max `916.40`, E[τ] mean 7.41 / max 10.62 | C=16 agg `2,916.33` / pure `3,087.22` (E[τ]=9.13) | — |
| **`Muse-Glimmer-1.5-30B`** | Ada-NVFP4 (100% Full-VRAM) | 4K: `4,837.3` / 16K: `4,549.2` / 32K: `4,329.1` | mean `55.67` / max `55.76` (10p) | DFlash2 (Lossless): mean `404.29` / max `687.88`, E[τ] mean 9.54 / max 15.94 | C=16 agg `1,888.63` / pure `2,591.13` (E[τ]=15.94) | 4K PF `4,323.2→4,837.3` (1.12×); Spec `429.17→404.29` (0.94×) |
| **`Gemma-4-31B-IT`** | NVFP4 (100% Full-VRAM) | 4K: `3,675.6` / 16K: `3,100.9` / 32K: `2,592.7` | — | DFlash2 (Lossless): mean `317.32` / max `563.67`, E[τ] mean 8.29 / max 14.17 | C=8 agg `908.50` / pure `1,106.28` (E[τ]=12.44) | 4K PF `3,277.9→3,675.6` (1.12×); Spec `297.76→317.32` (1.07×) |

### Ada (`sm_89`) — 2x RTX 4090 48GB (450W/GPU, Dual EPYC 7702, 961 GiB RAM, Zero-Swap)

| Model | Quantization & Placement | Pure Prefill (`tok/s`) | Lossless RAW Decode (`T=0.0`, `tok/s`) | Lossless Spec Decode (`T=0.0`, `tok/s` & `E[τ]`) | Multi-User Serve (`tok/s`) | C1 → Final / Convergence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`DeepSeek-V4.1-Flash-1214`** | VTQ-T3 + Engram-FP8 (~402 GiB 100% In-Memory, swap=0) | 4K: `903.9` / 16K: `1,152.6` / 32K: `1,207.2` | mean `50.33` / max `59.52` (10p) | DSpark (Lossless): mean `70.59` / max `96.99`, E[τ] mean 5.36 / max 6.74 | — | 4K PF `477.2→903.9` (1.89×); RAW `20.80→50.33` (2.42×); Spec `19.96→70.59` (3.54×) |
| **`NemoChonk-Flash-422B-Pruned`** | VTQ-mixed 140.69 GiB (~21% VRAM / ~79% RAM, swap=0) | 4K: `980.2` / 16K: `1,006.1` / 32K: `1,086.2` | mean `22.41` / max `26.36` (10p) | Native MTP (Lossless): mean `25.61` / max `42.73`, E[τ] mean 2.92 / max 3.85 | C=16 MTP steady `180.49` / overlap `204.47`; C=16 RAW steady `230.58` / overlap `244.02` | 4K PF `364.3→980.2` (2.69×); RAW `21.04→22.41` (1.07×); Spec `21.74→25.61` (1.18×) |

---

## Verification & Release Gate Summary

| Verification Gate | Verified Result |
| :--- | :--- |
| **Upstream 6-Arch Linux CUDA 12.9 (`-DVX_WERROR=ON`)** | **247/247 targets**, 0 errors, 0 warnings, **30/30 CTest**, `119,938` kernels (`0` >64 KiB static SMEM) |
| **Windows MSVC 19.44 `/W4 /WX` + CUDA 12.9** | **236/236 targets**, 0 errors, 0 warnings, **30/30 CTest** |
| **3-Lane Real-World E2E QA (`0 failed`)** | **178/178 passed**: Lane A Mock (`39/39`), Lane B Live V100 (`48/48` + `44/44`), Lane C Live Win11 RTX 3060 WDDM (`47/47`) |
| **Codex PR Review Gate v2.1 (`gpt-6.3-astra`)** | 3 bounded rounds + final 5 P1 closures & Self-Audit → **`P0=0 / P1=0`** |
| **License & Attribution** | **MIT License** ([LICENSE](LICENSE)) + [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) + banned-license scan **0 hits** |

---

<!-- XCEED_HF_MODELS_START -->
## Pre-Quantized Hugging Face Models (`karwin7664`)

**AdaXceed** supports **160** compatible Hugging Face checkpoints under [**`karwin7664`**](https://huggingface.co/karwin7664) (**160** live + **0** uploading; **27** primary targets for this architecture, derived from `src/arch/execution_tier.h`). In-progress uploads are listed in backticks without links until publication completes.

| Model Family | Checkpoints | Execution Tier | Primary / Recommended & Compatible Checkpoints (`karwin7664`) |
| :--- | :--- | :--- | :--- |
| [**NemoChonk-Flash-422B**](docs/MODELS.md#1-nemochonk-flash-422b) | **6** (`6` live) | ⭐ Native Specialized | **Standard**: [AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Pruned-FITQ) · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-VTQ-mixed-160g)<br>**Uncensored**: [AX-FITQ](https://huggingface.co/karwin7664/AX-NemoChonk-Flash-422B-Uncensored-Pruned-FITQ) · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Flash-422B-Uncensored-Pruned-MXFP4) · [VX-VTQ mixed-160g](https://huggingface.co/karwin7664/VX-NemoChonk-Flash-422B-Uncensored-VTQ-mixed-160g) |
| [**Hy4.1-flash (220B)**](docs/MODELS.md#2-hy41-flash-220b) | **8** (`8` live) | ⭐ Native Specialized | **Shared / Engram**: [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-Shared) · [Shared](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Shared)<br>**Standard**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-VTQ-5.1bpw)<br>**Uncensored**: [VTQ 3.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-3.1bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-4.2bpw) · [VTQ 5.1bpw](https://huggingface.co/karwin7664/VX-Hy4.1-flash-Abliterated-VTQ-5.1bpw) |
| [**DeepSeek-V4.1-Flash-1214**](docs/MODELS.md#3-deepseek-v41-flash-1214) | **8** (`8` live) | ⭐ Native Specialized | **Shared / Engram**: [Engram-FITQ 4.0bpw](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-Engram-FITQ-4.0bpw) · [VX-Shared](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Shared)<br>**Standard**: [FITQ 2.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.0bpw-tp4) · [FITQ 2.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-2.5bpw-tp4) · [FITQ 3.0bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.0bpw-tp4) · [FITQ 3.25bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.25bpw-tp4) · [FITQ 3.5bpw-tp4](https://huggingface.co/karwin7664/DeepSeek-V4.1-Flash-1214-FITQ-3.5bpw-tp4)<br>**Uncensored**: [VX-VTQ-T3](https://huggingface.co/karwin7664/VX-DeepSeek-V4.1-Flash-1214-Uncensored-VTQ-T3) |
| [**NemoChonk-Nano-95B**](docs/MODELS.md#4-nemochonk-nano-95b) | **18** (`18` live) | ⭐ Native Specialized | **Standard**: [FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-2.0bpw) · [FITQ 3.25bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-3.25bpw) · [FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Preview-FITQ-4.0bpw) · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-2.2bpw) · [VTQ 4.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-VTQ-4.2bpw) · *(+5 more in full catalog)*<br>**Uncensored**: [FITQ 2.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-2.0bpw) · [FITQ 3.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-3.0bpw) · [FITQ 4.0bpw](https://huggingface.co/karwin7664/NemoChonk-Nano-95B-A7B-Uncensored-FITQ-4.0bpw) · [BX-MXFP4](https://huggingface.co/karwin7664/BX-NemoChonk-Nano-95B-Uncensored-MXFP4) · [VTQ 2.2bpw](https://huggingface.co/karwin7664/VX-NemoChonk-Nano-95B-Uncensored-VTQ-2.2bpw) · *(+3 more in full catalog)* |
| [**Qwen3.8-Flash-Next (125.7B / VX-P6)**](docs/MODELS.md#5-qwen38-flash-next-1257b--vx-p6) | **29** (`29` live) | ⭐ Native Specialized | **Standard**: ⭐ **[NL3-CNY256](https://huggingface.co/karwin7664/VX-P6-NL3-CNY256)** · ⭐ **[NL3-XXS](https://huggingface.co/karwin7664/VX-P6-NL3-XXS)** · [FITQ 3.25bpw-tp2](https://huggingface.co/karwin7664/Qwen3.8-Flash-Next-FITQ-3.25bpw-tp2)<br>**Uncensored**: ⭐ **[T4-IQ4XS-IQ4NL](https://huggingface.co/karwin7664/VX-P6-Uncensored-T4-IQ4XS-IQ4NL)** · ⭐ **[T5-Q5K-Q51](https://huggingface.co/karwin7664/VX-P6-Uncensored-T5-Q5K-Q51)** · ⭐ **[T6-Q6K-Q80](https://huggingface.co/karwin7664/VX-P6-Uncensored-T6-Q6K-Q80)** · ⭐ **[NL3-CNY256](https://huggingface.co/karwin7664/VX-P6-Uncensored-NL3-CNY256)** · ⭐ **[NL3-XXS](https://huggingface.co/karwin7664/VX-P6-Uncensored-NL3-XXS)** · *(+18 more in full catalog)*<br>**Drafters**: ⭐ **[DFlash2-gen3](https://huggingface.co/karwin7664/vx-p6-ko-dflash2-gen3)** · ⭐ **[DMTP-B8](https://huggingface.co/karwin7664/vx-p6-ko-dmtp)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/vx-p6-ko-dmtp-b16)** |
| [**Qwen4-35B-A3B**](docs/MODELS.md#6-qwen4-35b-a3b) | **30** (`30` live) | ⭐ Native Specialized | **Standard**: ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-4.5bpw)** · ⭐ **[FITQ2 5.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-FITQ2-5.0bpw)** · ⭐ **[Q8_0](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-Q8_0)** · [FITQ-128 2.2bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-2.2bpw) · [FITQ-128 3.7bpw](https://huggingface.co/karwin7664/VX-Qwen4-35B-A3B-KO-FITQ-3.7bpw) · *(+12 more in full catalog)*<br>**Uncensored**: ⭐ **[FITQ2 2.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-2.75bpw)** · ⭐ **[FITQ2 3.75bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-3.75bpw)** · ⭐ **[FITQ2 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ2-4.5bpw)** · [FITQ 3.0bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-3.0bpw) · [FITQ 4.5bpw](https://huggingface.co/karwin7664/Qwen4-35B-A3B-Uncensored-FITQ-4.5bpw) · *(+4 more in full catalog)*<br>**Drafters**: ⭐ **[DFlash2-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DFlash2-B16)** · ⭐ **[DMTP-B16](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-B16)** · ⭐ **[DMTP-v3](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v3)** · ⭐ **[DMTP-v4](https://huggingface.co/karwin7664/Qwen4-35B-A3B-KO-DMTP-v4)** |
| [**Gemma-4-26B-A4B (MoE)**](docs/MODELS.md#7-gemma-4-26b-a4b-moe) | **5** (`5` live) | ⭐ Native Specialized | **Standard**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-FITQ-3.25bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-FITQ-4.5bpw)**<br>**Uncensored**: ⭐ **[FITQ 3.25bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-3.25bpw)** · ⭐ **[Heretic FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26b-a4b-it-heretic-FITQ-4.5bpw)** · ⭐ **[FITQ 4.5bpw](https://huggingface.co/karwin7664/gemma-4-26B-A4B-it-uncensored-FITQ-4.5bpw)** |
| [**Universal Dense & VLM**](docs/MODELS.md#8-universal-dense--vlm) | **56** (`56` live) | ⭐ Native Specialized | **Standard**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-FITQ2-16G-32k) · [Gemma-4-31B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-NVFP4-VTQ) · [MeroMero-31B (v2 FITQ 4.5bpw-tp2)](https://huggingface.co/karwin7664/G4-MeroMero-v2-31B-FITQ-4.5bpw-tp2) · [Gemma-4-12B (BX-NVFP4)](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-NVFP4) · [Llama-3.3-70B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-NVFP4-VTQ) · [Qwen3-32B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Qwen3-32B-NVFP4-VTQ)<br>**Uncensored**: [Muse-30B (FITQ2 16G-32k)](https://huggingface.co/karwin7664/Muse-Glimmer-1.5-30B-Uncensored-FITQ2-16G-32k) · [Gemma-4-31B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Gemma-4-31B-it-Uncensored-NVFP4-VTQ) · [Gemma-4-12B (BX-NVFP4)](https://huggingface.co/karwin7664/BX-Gemma-4-12B-it-Uncensored-NVFP4) · [Llama-3.3-70B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Llama-3.3-70B-Instruct-Uncensored-NVFP4-VTQ) · [Qwen3-32B (BX-NVFP4+VTQ)](https://huggingface.co/karwin7664/BX-Qwen3-32B-Uncensored-NVFP4-VTQ) |

- **Full 160-Checkpoint 4-Language Catalog (Local)**: **[docs/MODELS.md](docs/MODELS.md)** · **[한국어](docs/MODELS.ko.md)** · **[简体中文](docs/MODELS.zh-CN.md)** · **[日本語](docs/MODELS.ja.md)**
- **Upstream Catalog & Quantizers**: [**CUDAXceed `docs/MODELS.md`**](https://github.com/wjsghk7664/CUDAXceed/blob/main/docs/MODELS.md) · [**fitq (FITQ 2.0)**](https://github.com/Morrowmake/fitq) · [**VTQ**](https://github.com/wjsghk7664/VTQ) · [**fitq-Volta**](https://github.com/wjsghk7664/fitq-Volta) · [**fitq-engram-assembler**](https://github.com/wjsghk7664/fitq-engram-assembler) · `vx pull --list`
<!-- XCEED_HF_MODELS_END -->

---

## License

**MIT License** — see [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
