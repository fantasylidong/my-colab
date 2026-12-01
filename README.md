# 🎬 ComfyUI PRO 6000 (96GB) 文生视频全能工作站 — Google Colab 版

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fantasylidong/my-colab/blob/main/ComfyUI_PRO6000_Video_Studio.ipynb)

本项目提供一个开箱即用的 Google Colab Notebook（[`ComfyUI_PRO6000_Video_Studio.ipynb`](./ComfyUI_PRO6000_Video_Studio.ipynb)）与提示词参数手册（[`PROMPTS_GUIDE.md`](./PROMPTS_GUIDE.md)），专为 **Google Colab Pro+ 的 G4（NVIDIA RTX PRO 6000 Blackwell 96GB）** 打造，同时兼容 H100 / A100 / L4 等 GPU。

支持在 **ComfyUI 可视化界面** 中一键切换 **Wan 2.2 / LTX-2.5（原生音画同步）/ HunyuanVideo 1.5** 三大主流开源视频模型，并自动拉取适配好 PRO 6000 满血版权重名的官方工作流，将所有生成的视频、参考图与工作流**实时自动保存到 Google Drive**。

---

## 一、如何开通并选择 RTX PRO 6000（96GB）

1. 打开 [Google Colab](https://colab.research.google.com/) 并订阅 **Colab Pro+ ($49.99/月，含 600 算力单元 CU)**。
2. 直接点击页面顶部的 **Open in Colab** 蓝色徽章即可从 GitHub 一键打开 `ComfyUI_PRO6000_Video_Studio.ipynb`。
3. 在 Colab 顶部菜单选择 **`代码执行程序 (Runtime) -> 更改运行时类型`**，硬件加速器选择 **G4 GPU（RTX PRO 6000 96GB）** 并保存。

---

## 二、Notebook 运行步骤（全程表单点选，无需改代码）

按顺序运行 Notebook 中的表单单元格：

* **1️⃣ 检查 GPU 与 Blackwell 兼容环境**
  自动检测显卡型号、显存、本地 SSD 剩余空间，并执行 CUDA 算子自检；如遇 Colab 镜像 PyTorch 尚未适配 Blackwell (`sm_120`)，会自动升级 `cu128` 轮子。
* **2️⃣ 挂载 Google Drive（自动保存目录）**
  在你的 Google Drive 自动创建 `MyDrive/ComfyUI_Video/`：
  * `output/` — 所有生成的视频（`.mp4` / `.webp` 等）实时直写此处，断连不丢失
  * `input/` — 图生视频（I2V）参考图目录
  * `workflows/` — 自动同步的 PRO 6000 适配版工作流与你自建的工作流 `.json`
  * *(大型模型权重默认放在 Colab 本地高速 SSD，下载快且不消耗免费 15GB 网盘；如果你有 200GB/2TB Google One 且想跨会话复用权重，可勾选 `CACHE_MODELS_ON_DRIVE`。)*
* **3️⃣ 安装 ComfyUI 与核心视频插件**
  自动安装 ComfyUI 官方本体 + `ComfyUI-Manager` + `ComfyUI-VideoHelperSuite`（导出 MP4 与音频合并必备）+ `ComfyUI-LTXVideo`（LTX-2.5 官方节点）+ `ComfyUI-KJNodes`，安装依赖时会自动保护 `torch` 不被旧版插件降级覆盖。
* **4️⃣ 勾选下载三大开源视频模型 & 自动同步工作流**
  * **Wan 2.2（阿里通义万相）**：默认勾选 **14B T2V 双专家（fp16 满血 / fp8_scaled 可选）** + 可选 4 步加速 LoRA + 可选 14B I2V / 5B TI2V。
  * **LTX-2.5（Lightricks）**：**22B 原生音画同步生成**（同时输出匹配画面的音效与人声）+ Gemma4 12B 文本编码器 + 视频/音频双 VAE + 2x 空间放大器。
  * **HunyuanVideo 1.5（腾讯混元）**：**720p 电影质感** T2V / I2V + Qwen2.5-VL 7B + ByT5 + 专属 VAE。
  * **自动工作流同步**：开启 `SYNC_OFFICIAL_WORKFLOWS`（默认开启）后，会自动拉取对应模型的官方 ComfyUI 工作流并把里面的默认 `fp8` 权重名替换为你刚下载的 `fp16/bf16` 满血文件名，直接写入 Google Drive `workflows/` 目录！
* **5️⃣（可选）自定义下载任意 LoRA / 额外权重**
  支持填 Hugging Face 仓库文件路径或任意直链，直接放入对应 `models/` 子目录。
* **6️⃣ 启动 ComfyUI 可视化界面**
  默认通过 `cloudflared` 生成稳定公网链接（也可切换 `colab_proxy` Colab 内置代理），弹出卡片后点击蓝色按钮即可进入 ComfyUI。
* **7️⃣ 实用工具**
  一键查看 Google Drive 最近生成的视频清单与剩余空间，或一键清理 Colab 本地模型缓存腾出 SSD 空间（不会动 Google Drive 里的任何作品）。

---

## 三、进入 ComfyUI 后怎么最快出片（零连线）

1. 进入 ComfyUI 后，点击左侧边栏 **`Workflows（工作流）`** 图标，直接双击已自动同步并匹配好 PRO 6000 权重的工作流：
   * `01_Wan2.2_14B_T2V_PRO6000.json`（Wan 2.2 14B 满血文生视频）
   * `04_LTX2.5_T2V_AudioVideo.json` / `05_LTX2.5_TwoStage_2xUpscale.json`（LTX-2.5 音画同步 + 2x 空间放大）
   * `06_Hunyuan1.5_720p_T2V_PRO6000.json`（HunyuanVideo 1.5 720p 电影质感）
   *(也可以在左上角 `Workflow -> Browse Templates` 浏览更多官方内置模板。)*
2. 打开本仓库的 [**`PROMPTS_GUIDE.md`（提示词与黄金参数手册）**](./PROMPTS_GUIDE.md)，复制任意一套精选提示词粘贴进正向提示词节点。
3. 点击 **`Run / Queue Prompt`**，成品会自动同步落盘到你的 **`Google Drive / ComfyUI_Video / output/`**。

---

## 四、RTX PRO 6000 使用与省钱建议

* **模型别一次性全选**：Colab 本地磁盘一般约 200 GB 左右，Wan 2.2 14B fp16（~56 GB）+ LTX-2.5 22B bf16（~68 GB）+ HunyuanVideo 1.5 fp16（~40 GB）全勾会很吃紧。建议**一次先勾 1–2 套**，想换另一套时用第 7️⃣ 步清理本地模型缓存再下（Colab 机房拉 Hugging Face 通常几十秒到两分钟就能下完）。
* **算力消耗提醒**：G4（RTX PRO 6000 96GB）消耗速率约 **8.7 CU/小时**（Pro+ 每月 600 CU 约可跑 ~68 小时）。
* **用完务必停机**：点击第 6️⃣ 步单元格左侧 `■` 停止服务，等 5–10 秒确保 Google Drive 完成文件落盘，然后点击 Colab 右上角 **`断开连接并删除运行时`**，避免空闲扣算力单元。
