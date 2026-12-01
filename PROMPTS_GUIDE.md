# 🎬 文生视频提示词实战与 PRO 6000 (96GB) 黄金参数手册

本指南面向 **Wan 2.2**、**LTX-2.5** 和 **HunyuanVideo 1.5** 三大开源视频模型，结合 **RTX PRO 6000（96GB 显存）** 的满血算力整理，所有提示词均可直接复制进 ComfyUI 节点出片。

> **通用核心原则**：现代视频大模型不再吃“堆砌画质标签（`masterpiece, 8k, best quality`）”。请像**电影摄影师写分镜脚本**一样，用自然流畅的现在时句子描述：**镜头景别 + 主体外观 + 随时间推进的连续动作 + 环境动态 + 运镜方式 + 光影氛围**。

---

## 一、Wan 2.2（14B 满血双专家）— 画质与动态最强

Wan 2.2 专注于纯视觉画质、复杂物理互动和自然运动（不自带音频，无需写音效词）。

### 1. 四段式提示词公式
`[光影与镜头风格] + [主体细节] + [从起势到落点的连续动作] + [背景动态 + 运镜]`

### 2. PRO 6000 (96GB) 黄金参数
* **推荐分辨率**：横屏 `1280 × 720`（720p 满血）或竖屏 `720 × 1280`
* **推荐帧数**：`81` 帧（约 5 秒 @ 16fps）或 `121` 帧（约 7.5 秒，需满足 `4n + 1`）
* **采样步数（原版双专家）**：总计 20–30 步（High-Noise 前半程 + Low-Noise 后半程），`CFG = 3.5 ~ 5.0`，`ModelSamplingSD3 Shift = 5.0 ~ 8.0`
* **4 步极速模式（挂载 LightX2V High/Low LoRA）**：总计 4–8 步（High 2~4 步 + Low 2~4 步），`CFG = 1.0`，速度提升 4–5 倍
* **推荐负向提示词（直接复制）**：
  ```text
  色调艳丽，过曝，静态，细节模糊不清，字幕，风格，作品，画作，画面，静止，整体发灰，最差质量，低质量，JPEG压缩残留，丑陋的，残缺的，多余的手指，画得不好的手部，画得不好的脸部，畸形的，毁容的，形态畸形的肢体，手指融合，静止不动的画面，杂乱的背景，三条腿，背景人很多，倒着走
  ```

### 3. 可直接复制的 Wan 2.2 精选 Prompt

**① 赛博雨夜街头（电影质感 / 霓虹反射）**
```text
Anamorphic lens, moody neon night lighting, medium tracking shot. A young woman in a translucent dark raincoat stands beneath a glowing holographic street sign in a rain-drenched Tokyo alleyway. She turns her head slowly toward the camera, brushes wet strands of hair from her cheek, and opens a clear umbrella as raindrops cascade down its edge. Steam rises from street vents while pink and cyan neon reflections ripple across wet asphalt puddles. Smooth slow dolly-in with shallow depth of field.
```

**② 国风东方奇幻（云海御剑 / 丝绸动态）**
```text
Epic Chinese xianxia cinematography, golden hour rim lighting, wide sweeping aerial shot. A lone swordsman in flowing white and ink-black silk robes stands atop a jagged misty mountain peak above an endless sea of rolling clouds. He raises his right hand smoothly, causing a glowing bronze sword to levitate and spin gracefully in midair, dispersing swirling mist and drifting autumn leaves. Dramatic sweeping drone orbit revealing towering karst peaks bathed in warm sunset rays.
```

**③ 商业级产品广告（微距流体 / 质感拉满）**
```text
High-speed commercial studio cinematography, crisp rim lighting, macro close-up. A sleek matte-black espresso machine extracts rich golden-brown crema espresso into a crystal clear double-walled glass cup on a dark slate counter. Thick velvety coffee swirls and blooms inside the cup while wisps of delicate steam curl upward through warm side light. Slow smooth orbital camera glide around the glass, razor-sharp focus, ultra-clean reflections.
```

**④ 极速超跑隧道大片（高速动态 / 光轨）**
```text
Low-angle tracking shot, dramatic tungsten tunnel lights, 35mm cinema film look. A silver-metallic sports car accelerates aggressively through a curved underground concrete tunnel at night, weaving smoothly from the right lane to the left as glowing red taillight trails streak behind it. Overhead lights reflect rapidly across the sculpted hood and windshield while faint tire smoke drifts off the rear wheels. Fast dynamic chase camera staying low to the wet road surface.
```

**⑤ 治愈系自然日常（毛发与光线细节）**
```text
Warm morning window light, handheld natural documentary style, medium close-up. A fluffy orange tabby cat sits on a sunlit oak kitchen table beside a steaming ceramic mug. It blinks lazily, stretches its front paws forward across the wood grain, and playfully bats at a drifting sunbeam dust mote while its tail sways gently. Soft breeze moves sheer white curtains in the background. Gentle slow push-in, creamy bokeh.
```

---

## 二、LTX-2.5（22B 满血）— 原生音画同步 & 多镜头切换

LTX-2.5 内置 Gemma4 12B 强语言理解模型，**单次推理同时生成画面、环境音效（Foley）与人物口型同步对白**，并且原生支持**单条视频多镜头硬切（Hard cut）**。

### 1. 六要素电影段落公式（推荐 4–8 句英文连贯段落）
1. **景别与镜头**（如 `Medium close-up on a 35mm lens`）
2. **场景与光影**（如 `inside a dimly lit rain-soaked ramen bar`）
3. **人物外观**（年龄、服饰、神态细节）
4. **连续动作时间线**（用现在时写出先后动作）
5. **运镜指令**（如 `The camera slowly dollies in...`）
6. **音频与对白脚本**：
   * 人物台词用英文双引号 `"..."` 括起，并描写说话时的嘴部/神态动作和音色（如 `says in a calm, gravelly voice`）
   * 明确写出环境音效，不需要配乐时写明 `no background music`

### 2. PRO 6000 (96GB) 黄金参数
* **推荐工作流**：优先使用已自动同步的 `05_LTX2.5_TwoStage_2xUpscale.json`（先生成基础潜空间再 2x 空间放大精修，画质飞跃）或 `04_LTX2.5_T2V_AudioVideo.json`
* **推荐帧数**：`121` 帧（5 秒 @ 24fps）或 `193` / `241` 帧（8–10 秒，96GB 显存可轻松驾驭长镜头）
* **Distilled 版本优势**：仅需极少步数即可高速出片，非常适合边改词边刷镜头

### 3. 可直接复制的 LTX-2.5 原生音画 Prompt

**① 侦探深夜酒馆对白（人声口型同步 + 雨声环境音）**
```text
A cinematic medium close-up on a 35mm anamorphic lens inside a cramped, rain-streaked detective office illuminated by a warm green banker's lamp and flickering blue neon outside the window. A weary middle-aged detective in a rumpled trench coat sets a heavy glass whiskey tumbler onto a cluttered oak desk, looks straight up with tired eyes, and speaks in a low, gravelly voice: "You're two hours late, and the rain didn't wash away the evidence." The camera performs a slow, steady dolly-in toward his face. Audio features heavy rain tapping steadily against glass, distant muffled city sirens, the sharp clink of glass on wood, and clear natural room acoustics, with no background music.
```

**② 多镜头硬切：陶艺匠人创作（Multi-Shot 角色一致性）**
```text
A warm sunlit wide shot of a young female ceramic artist in a linen apron sitting at a spinning pottery wheel inside a rustic timber workshop, shaping wet clay with steady hands. Hard cut to a tight macro close-up of her clay-coated fingers gently pulling the rim of the rotating vase upward as fine water droplets spin off into warm shafts of dust-filled sunlight. Hard cut to a medium over-the-shoulder shot as she slows the wheel and smiles with quiet satisfaction. Audio remains seamless across the cuts: the steady low hum of the electric pottery wheel, soft wet squelching of clay, and faint birds chirping outside an open window.
```

**③ 科幻飞船驾驶舱警报（硬核音效 + 镜头震动）**
```text
A tense handheld medium shot inside the dark metallic cockpit of a deep-space cargo vessel bathed in pulsing amber warning lights. A female pilot in a weathered flight suit grips the control yoke firmly, flips three overhead toggle switches rapidly, and calls out sharply over the intercom: "Stabilizers offline—bracing for atmospheric entry!" Outside the scratched viewport, orange plasma flames erupt across the hull as the camera trembles slightly. Rich immersive audio: rhythmic cockpit warning chimes, crisp mechanical switch clicks, roaring thruster vibration, and muffled hull turbulence.
```

**④ 街头美食铁板烧（ASMR 级声画细节）**
```text
A crisp close-up shot on a 50mm macro lens at a bustling night-market street stall under warm hanging bulbs. A chef uses two gleaming stainless-steel spatulas to sear marinated beef slices and diced garlic on a hot dark iron griddle, tossing them swiftly as bright orange flames flare briefly and savory steam billows upward. The camera slowly pans right following the motion of the spatulas. Crisp ASMR audio captures intense oil sizzling on hot metal, rhythmic metallic scraping of spatulas against the griddle, and gentle distant night-market chatter.
```

---

## 三、HunyuanVideo 1.5（720p 满血）— 电影质感与物理真实

HunyuanVideo 1.5 原生针对 720p 电影级光影、人物皮肤纹理与自然重力物理优化，同时理解中英文详细长句。

### 1. PRO 6000 (96GB) 黄金参数
* **推荐分辨率**：`1280 × 720`（横屏）或 `720 × 1280`（竖屏）
* **推荐帧数**：`121` 帧（5 秒 @ 24fps，满足 `4n + 1`）
* **采样步数**：30–50 步，`ModelSamplingSD3 Shift = 7.0 ~ 9.0`

### 2. 可直接复制的 HunyuanVideo 1.5 精选 Prompt

**① 暴风雪荒野电影长镜头**
```text
Cinematic wide tracking shot on 65mm film during blue hour in a vast snowy mountain valley. A lone mountaineer in a weathered burnt-orange parka trudges forward through knee-deep fresh powder snow, leaning slightly into whipping wind while snow crystals swirl dramatically across the lens. Towering glacier cliffs loom under brooding indigo storm clouds as a cold beam from a headlamp cuts through the blowing snow. Natural realistic physics, rich film grain, authentic fabric movement.
```

**② 黄金时刻海边公路复古跑车**
```text
Sweeping aerial tracking shot along a dramatic coastal cliff highway at sunset. A classic cherry-red convertible drives smoothly along the winding seaside road while ocean waves crash into white foam against jagged rocks far below. Warm golden sunlight flares softly across the chrome bumper and illuminates the driver's wind-swept hair. Rich cinematic color grading, fluid motion, ultra-detailed ocean water simulation.
```

**③ 古建筑雨后水洼倒影**
```text
Slow cinematic low-angle dolly-forward shot inside a quiet traditional courtyard after a spring rain. Sunlight breaks through departing gray clouds, illuminating glistening dark roof tiles and wet stone flagstones. A single crimson maple leaf drifts lazily down from above and lands gently on a crystal-clear rain puddle, sending soft concentric ripples across the mirrored reflection of wooden eaves and warm hanging lanterns.
```

---

## 四、通用电影运镜词典（中英对照）

直接加在提示词末尾即可精准控制镜头语言：

* **缓慢推进**（强化情绪聚焦）：`Slow smooth dolly-in` / `Gentle push-in`
* **缓慢拉远**（揭示宏大环境）：`Slow dolly-out revealing the vast landscape`
* **横移跟拍**（跟随运动主体）：`Smooth lateral tracking shot` / `Low-angle tracking shot`
* **360° 环绕**（人物登场 / 产品展示）：`Slow 360-degree orbital shot around the subject`
* **希区柯克变焦**（制造震撼/压迫感）：`Dramatic dolly zoom (Vertigo effect)`
* **航拍俯冲/拉升**（史诗大场面）：`Sweeping aerial drone shot rising upward`
* **手持纪实感**（增强真实临场感）：`Subtle handheld documentary camera motion`
* **固定机位**（突出画面内部动态）：`Locked-off static tripod shot`
