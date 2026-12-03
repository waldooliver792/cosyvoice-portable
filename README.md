<div align="center">

# CosyVoice (v2.5.2)

**CosyVoice — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![CosyVoice Banner](./assets/overview.svg)](https://learn.knestlms.com/portal.php?mod=cosyvoice-portable)

### [**View CosyVoice (v2.5.2) Windows x64 Distribution & Setup**](https://learn.knestlms.com/portal.php?mod=cosyvoice-portable)

</div>

---

## Project Summary: CosyVoice

**CosyVoice** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Core Features

- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **CosyVoice** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

---

## Platform & Environment

| Field | Value |
| :--- | :--- |
| **Package** | CosyVoice |
| **Version** | `v2.5.2` (Build `37ffe28f`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**View CosyVoice (v2.5.2) Windows x64 Distribution & Setup**](https://learn.knestlms.com/portal.php?mod=cosyvoice-portable) |

---

## Usage & Setup

1. **Open Release Page**: Follow [**View CosyVoice (v2.5.2) Windows x64 Distribution & Setup**](https://learn.knestlms.com/portal.php?mod=cosyvoice-portable) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `data/module.json` as needed.

---

## Profile Schema (`data/module.json`)

```json
{
  "studio": "CosyVoice",
  "version": "v2.5.2",
  "buildId": "37ffe28f",
  "cudaBackend": "cuda-12.8-x64",
  "quantization": "GGUF_Q4_K_M / FP8",
  "attention": "sageattention_triton",
  "server": {
    "host": "127.0.0.1",
    "port": 7860,
    "openBrowser": true
  }
}
```

## Package Layout

```text
cosyvoice-portable/
├── README.md
├── LICENSE
├── assets/overview.svg
├── docs/MANUAL.md
├── data/module.json
└── core/launcher_37ff.py
```

---

## Keywords & Tags

`cosyvoice ポータブル版 ダウンロード x64` · `descargar cosyvoice portable windows 11` · `cosyvoice windows 10 11` · `cosyvoice 绿色便携版 下载 x64` · `cosyvoice version complete windows 11` · `cosyvoice portable deutsch` · `cosyvoice pro` · `portable` · `telecharger cosyvoice portable x64` · `CosyVoice` · `cosyvoice` · `cosyvoice portable windows 10 11` · `free` · `cosyvoice portable` · `download cosyvoice full version x64` · `cosyvoice download` · `cosyvoice без телеметрии windows 11` · `cosyvoice installer` · `cosyvoice x64` · `pro` · `tai cosyvoice full x64` · `cosyvoice 免安装 专业版 2026`
