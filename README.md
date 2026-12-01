# 🚀 Google Colab 高算力 AI 工作站合集（H100 / A100 / RTX PRO 6000）

本仓库收录两套开箱即用的 Google Colab 旗舰 Notebook，面向 **H100 (80GB) / A100 (80GB/40GB) / G4 RTX PRO 6000 (96GB)** 优化：

1. **💻 H100 / A100 超长上下文编程与多模态工作站（通吃任意 Hugging Face 链接）**
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fantasylidong/my-colab/blob/main/vLLM_H100_Coding_Station.ipynb)
   * 文件：[`vLLM_H100_Coding_Station.ipynb`](./vLLM_H100_Coding_Station.ipynb)
   * 直接粘贴任意 Hugging Face 链接（如最新版 Qwen 3.x / 3.8 / 4.x、Devstral、DeepSeek 或视觉多模态 VLM），自动预检显存与上下文上限，开启 **FP8 + FP8 KV Cache + Prefix Caching**，一键暴露带安全 `API_KEY` 的 **OpenAI 兼容公网 API**（直连本地 VS Code 的 Cline / Roo Code / Continue）并自带可选 **多模态 Gradio 网页聊天室（对话自动存 Google Drive）**。

2. **🎬 ComfyUI 文生视频全能工作站（Wan 2.2 / MiniMax H3 音画同步+2K精修 / LTX-2.5 / HunyuanVideo 1.5）**
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fantasylidong/my-colab/blob/main/ComfyUI_PRO6000_Video_Studio.ipynb)
   * 文件：[`ComfyUI_PRO6000_Video_Studio.ipynb`](./ComfyUI_PRO6000_Video_Studio.ipynb) ｜ 提示词手册：[`PROMPTS_GUIDE.md`](./PROMPTS_GUIDE.md)
   * 支持在 ComfyUI 中一键切换四大主流开源视频模型（含 **MiniMax H3 FL2VA / Ref2VA + NVIDIA Open-H3-Regenerate-2K-IC 2K 精修放大**与长视频续写插件），自动同步并适配高显存权重工作流，所有生成的视频、参考图与工作流实时自动保存到 **Google Drive**。

---

## 💻 使用指南 A：H100 / A100 超长上下文编程与多模态工作站

1. 点击上方 **编程工作站** 的 **Open in Colab** 徽章，在顶部菜单选择 **`代码执行程序 -> 更改运行时类型 -> H100（或 A100）`**。
2. 依次运行 **1️⃣ → 2️⃣ → 3️⃣ → 4️⃣**：
   * 在第 **3️⃣** 步 `MODEL_INPUT` 中直接粘贴你想跑的 **Hugging Face 完整链接** 或 **模型 ID**（如 `https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct`，未来 Qwen 出新版直接替换链接即可）。
   * H100 80GB 默认开启 **FP8 + FP8 KV Cache + Prefix Caching**，可直接跑 **256K** 上下文；如需外推到 **512K / 1M**，勾选 `ENABLE_YARN_EXTEND` 即可。
   * 如遇最新刚发布的模型报架构不认识，回第 **2️⃣** 步把 `VLLM_CHANNEL` 切为 `nightly` 或勾选 `UPGRADE_TRANSFORMERS_MAIN`。
3. 第 **4️⃣** 步就绪后会弹出绿色信息卡，包含 `Base URL`、`API Key` 和 `Model ID`：
   * **接本地 VS Code（Cline / Roo Code / Continue / OpenCode）**：Provider 选 **`OpenAI Compatible`**，粘贴卡片里的三项即可直接代理写项目。
   * **直接在浏览器聊天 / 给多模态模型传图**：继续运行第 **6️⃣** 步打开 Gradio 界面，点击按钮即可把对话一键保存为 Markdown 到 Google Drive。
4. 用完务必运行第 **7️⃣** 步停止服务，并点 Colab 右上角 **「断开连接并删除运行时」** 停止扣算力单元。

---

## 🎬 使用指南 B：ComfyUI 文生视频全能工作站

1. 点击上方 **文生视频工作站** 的 **Open in Colab** 徽章，在运行时里选 **G4 (PRO 6000 96GB)**、**H100 (80GB)** 或 **A100 (80GB/40GB)**。
2. 按顺序运行 **1️⃣ → 2️⃣ → 3️⃣ → 4️⃣ → 6️⃣**：
   * 第 **2️⃣** 步自动在 Google Drive 创建 `MyDrive/ComfyUI_Video/`（`output/`、`input/`、`workflows/` 实时持久化）。
   * 第 **4️⃣** 步勾选想要的视频模型（A100 40GB 选 `fp8_scaled` / `pruned_fp8_scaled` / `int8`，80GB+ 可直选 `fp16` / `bf16` / `pruned_bf16` 满血版；MiniMax H3 还支持勾选 **`Open-H3-Regenerate-2K-IC`** 自动补齐 2K 精修套件），会自动同步官方工作流并替换好权重名到 `workflows/`。
   * 第 **6️⃣** 步弹出 ComfyUI 公网链接，进入后点左侧栏 **`Workflows`** 直接打开已适配好的工作流，参考 [`PROMPTS_GUIDE.md`](./PROMPTS_GUIDE.md) 粘贴提示词点击 **`Run`** 即可出片。
3. 建议一次先勾选 **1–2 套**视频模型避免撑爆约 200GB 的本地 SSD；想换模型时用第 **7️⃣** 步一键清理本地模型缓存（不会影响 Google Drive 中的成品视频）。

---

## ⚠️ 算力与省钱小贴士

* **H100 (80GB)** 约消耗 **18 CU/小时**；**G4 PRO 6000 (96GB)** 约 **8.7 CU/小时**；**A100** 约 **5.4–10.6 CU/小时**。
* 结束使用前先停止服务、等 **5–10 秒**确保 Google Drive 同步完成，再点击 Colab 右上角 **「断开连接并删除运行时」**。
