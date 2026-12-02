# 🚀 Google Colab 高算力 AI 工作站合集（H100 / A100 / RTX PRO 6000）

本仓库收录三套开箱即用的 Google Colab 旗舰 Notebook，面向 **H100 (80GB) / A100 (80GB/40GB) / G4 RTX PRO 6000 (96GB)** 优化：

1. **🦙 GGUF 大模型全能工作站（`llama.cpp` — DavidAU Qwen3.8-40B / GLM-5.3-Flash / 任意 HF GGUF）**
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fantasylidong/my-colab/blob/main/LlamaCPP_H100_GGUF_Station.ipynb)
   * 文件：[`LlamaCPP_H100_GGUF_Station.ipynb`](./LlamaCPP_H100_GGUF_Station.ipynb)
   * 原生编译最新 `ggml-org/llama.cpp`（支持 `qwen35` Qwen 3.8 与 `glm5-next` GLM-5.3-Flash，并自动缓存静态二进制到 Google Drive 下次 3 秒复用），支持单文件与多分片 GGUF + `mmproj` 原生看图、Q8/FP8/Q4 KV Cache 超长上下文、MoE 专家 CPU 内存卸载，内置现代多模态网页聊天界面并同端口提供 **OpenAI `/v1` + Anthropic `/v1/messages`** 双协议公网 API。

2. **💻 vLLM 编程与多模态工作站（通吃任意 HF Safetensors — 推荐官方 `Qwen/Qwen3.8-27B-FP8`）**
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fantasylidong/my-colab/blob/main/vLLM_H100_Coding_Station.ipynb)
   * 文件：[`vLLM_H100_Coding_Station.ipynb`](./vLLM_H100_Coding_Station.ipynb)
   * 直接粘贴任意 Hugging Face 链接（如 `Qwen/Qwen3.8-27B-FP8`、`Qwen/Qwen3.6-35B-A3B-FP8`、`Qwen/Qwen3-Coder-30B-A3B-Instruct` 等），自动预检显存与上下文上限，开启 **FP8 + FP8 KV Cache + Prefix Caching**，一键暴露带安全 `API_KEY` 的 **OpenAI 兼容公网 API**（直连 VS Code 的 Cline / Roo Code / Continue）并自带可选多模态 Gradio 网页界面。

3. **🎬 ComfyUI 文生视频全能工作站（Wan 2.2 / LTX-2.5 音画同步 / HunyuanVideo 1.5）**
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fantasylidong/my-colab/blob/main/ComfyUI_PRO6000_Video_Studio.ipynb)
   * 文件：[`ComfyUI_PRO6000_Video_Studio.ipynb`](./ComfyUI_PRO6000_Video_Studio.ipynb) ｜ 提示词手册：[`PROMPTS_GUIDE.md`](./PROMPTS_GUIDE.md)
   * 支持在 ComfyUI 中一键切换三大主流开源视频模型，自动同步并适配高显存权重工作流，所有生成的视频、参考图与工作流实时自动保存到 **Google Drive**。

---

## 🦙 使用指南 A：GGUF 全能工作站（`LlamaCPP_H100_GGUF_Station.ipynb`）

1. 点击上方 **GGUF 工作站** 的 **Open in Colab** 徽章，运行时选择 **H100**（或 **A100 / G4**）。
2. 依次运行 **1️⃣ → 2️⃣ → 3️⃣ → 4️⃣**：
   * 第 **2️⃣** 步会针对当前 GPU 架构静态编译最新 CUDA 版 `llama-server` 并缓存到 Google Drive（`MyDrive/Colab_GGUF_Station/bin/sm_XX/`），**首次约需 2 分钟，之后每次重连 3 秒直启**。
   * 第 **3️⃣** 步直接下拉选择：
     * **DavidAU Qwen3.8-40B Uncensored**（推荐 `MTP-Q6_K` 30.2GB，留足 45GB+ 给 KV Cache 冲击 512K~1M；或 `MTP-Q8_0` 39.1GB 最高精度），自动顺带下载 `mmproj-BF16.gguf` 开启看图；
     * **Unsloth GLM-5.3-Flash**（`UD-IQ2_XXS` 94.9GB / `UD-Q2_K_XL` 101.3GB），自动拉取全部分片并在启动时开启溢出专家 CPU 内存卸载；
     * 或选择**自定义链接**粘贴任意 Hugging Face GGUF 仓库。
   * 第 **4️⃣** 步启动后弹出紫色卡片：
     * 点紫色按钮直接进**内置多模态网页聊天界面**（右上角设置里填入卡片中的 `API Key` 即可拖图聊天）；
     * 复制 **OpenAI Base URL** 接入 VS Code（Cline / Roo Code / Continue / SillyTavern）；
     * 复制 **Anthropic Base URL** 可直接接入 Claude Code。

---

## 💻 使用指南 B：vLLM 官方 FP8 编程与多模态工作站（`vLLM_H100_Coding_Station.ipynb`）

1. 点击上方 **vLLM 工作站** 的 **Open in Colab** 徽章，运行时选择 **H100**（或 **A100**）。
2. 依次运行 **1️⃣ → 2️⃣ → 3️⃣ → 4️⃣**：
   * 在第 **3️⃣** 步 `MODEL_INPUT` 中直接贴任意 Hugging Face 链接（例如官方 **`Qwen/Qwen3.8-27B-FP8`** 仅 28.75GB、原生看图、支持扩至 1M 上下文；或 **`Qwen/Qwen3.6-35B-A3B-FP8`** 34.89GB、1M 上下文 KV 仅 ~10GB）。
   * 如遇最新架构提示不识别，回第 **2️⃣** 步把 `VLLM_CHANNEL` 切为 `nightly`。
   * 第 **4️⃣** 步弹出带安全 `API Key` 的 OpenAI 兼容公网地址，第 **6️⃣** 步可按需启动 Gradio 网页界面。

---

## 🎬 使用指南 C：ComfyUI 文生视频工作站（`ComfyUI_PRO6000_Video_Studio.ipynb`）

1. 点击上方 **文生视频工作站** 的 **Open in Colab** 徽章，首次依次运行 **1️⃣ → 2️⃣ → 3️⃣ → 4️⃣ → 6️⃣**；配置好以后，下次直接点 **`代码执行程序 → 全部运行`** 即可约 **30–60 秒** 从网盘快照自动恢复。
2. 默认开启 **Ultra 30TB / 大容量网盘持久化模式**（`CACHE_MODELS_ON_DRIVE = True`、`ENABLE_ENV_SNAPSHOT = True`）：四大模型（Wan 2.2 / MiniMax H3 + Open-H3-Regenerate-2K-IC / LTX-2.5 / HunyuanVideo 1.5）可全部囤在 `Google Drive / ComfyUI_Video/models/` 免重下，支持 `direct_symlink`（直连 30TB 全库）与 `ssd_preheat`（活跃模型预热至本地 SSD）双模式，且第 **7️⃣** 步支持一键保存 ComfyUI Manager 新装插件快照。*(免费 15GB 网盘只需在第 2️⃣ 步取消勾选 `CACHE_MODELS_ON_DRIVE`。)*
3. 第 **6️⃣** 步内置 **Google Drive 视频画廊入口（`/drive-gallery`）** 与 **智能空闲自动断开省算力（`IDLE_SHUTDOWN_MINUTES = 25`）**：启动卡片与 ComfyUI 左下角均可一键打开画廊，直接流式播放/原画下载 Google Drive `output/` 里的全部视频（免等网盘转码），并支持一键把 768p 草稿送进 `input/` 做 2K 精修；有任务生成、排队或下载期间绝不断电，空闲超时自动落盘并释放 GPU 停扣费。
4. 第 **7️⃣** 步支持免开 ComfyUI 直接推送下载 Google Drive 最新视频、保存 ComfyUI Manager 新装插件快照，提示词直接参考 [`PROMPTS_GUIDE.md`](./PROMPTS_GUIDE.md)。

---

## ⚠️ 算力与省钱小贴士

* **H100 (80GB)** 约消耗 **18 CU/小时**；**G4 PRO 6000 (96GB)** 约 **8.7 CU/小时**；**A100** 约 **5.4–10.6 CU/小时**。
* 用完务必先在运维单元格停掉后台服务、等 **5–10 秒**确保 Google Drive 同步完成，再点击 Colab 右上角 **「断开连接并删除运行时」**。
