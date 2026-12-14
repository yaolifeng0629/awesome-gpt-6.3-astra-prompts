# 玩法速查 / Prompt playbook

[本轮优先资源](resources.md) · [新增完整指令](../README.md#priority-community-prompts)

完整中英文提示词见 [README.md](../README.md)。下表是对公开案例的用法归纳；引用片段标注原文与译文。效果展示中的任务描述未作为作者提示词补写。

Find complete Chinese and English prompts in [README.md](../README.md). The table summarizes approaches from the collected cases. Quoted fragments identify originals and translations; descriptions of demonstrations remain descriptions.

| 玩法 / Approach | 怎么写 / What to specify | 案例 / Cases |
|---|---|---|
| 开放式挑战 / Open challenge | 用一句目标表达想看到的作品，把具体创意交给模型。 / State the creative goal in one sentence and leave the execution open. | [3](../README.md#prompt-3)、[5](../README.md#prompt-5)、[23](../README.md#prompt-23)、[25](../README.md#prompt-25) |
| 指定制作方式 / Specify the production method | 按任务指定代码渲染、C++ / Rust、单 HTML 或 Blender，并保留作者的工具限制。 / Specify code rendering, C++ / Rust, a single HTML file or Blender, preserving the author's tool constraints. | [7](../README.md#prompt-7)、[9](../README.md#prompt-9)、[19](../README.md#prompt-19) |
| 分镜与交付物 / Storyboard and deliverable | 写清题材、镜头顺序、时长、分辨率、帧率及交付文件。 / State the subject, shot sequence, duration, resolution, frame rate and output file. | [6](../README.md#prompt-6)、[7](../README.md#prompt-7) |
| 参考图驱动 / Reference-driven Blender work | 上传参考图，指定无头 Blender、镜头类型和片长。 / Supply reference images and specify headless Blender, camera movement and duration. | [11](../README.md#prompt-11) |
| 长任务目标 / Ambitious project goals | 同时写作品目标与资产制作方式；持续模式是作者报告的运行条件。 / Specify the finished experience and asset workflow; persistent mode is a creator-reported execution condition. | [12](../README.md#prompt-12)、[26](../README.md#prompt-26) |
| 两阶段改进 / Two-stage refinement | 先重建场景，再要求继续改进写实感。 / Reconstruct the scene, then ask for further improvements toward photorealism. | [展示 28](showcase.md#prompt-28)、[双语两轮指令 36](../README.md#prompt-36) |
| 上传原片并说明教学目的 / Source footage and learning goal | 提供演奏或对战录像，指定标注、指板/谱或解说需求。 / Provide performance or match footage and specify annotations, fretboard/tab synchronization or commentary. | [21](../README.md#prompt-21)、[22](../README.md#prompt-22) |
| 明确时间预算 / Explicit time budget | 预算是目标条件，实际完成时间和质量仍需检查。 / State the time budget, then check actual completion and output quality. | [9](../README.md#prompt-9) |

## 可复制片段 / Copyable excerpts

### 开放式挑战 / Open challenge

来源：@MatthewBerman · [完整案例](../README.md#prompt-3)

**英文原文 / English original：**

```text
Make the most AI-slop video you possibly can
```

**中文译文 / Chinese translation：**

```text
尽你所能，制作一段最有 AI 烂活味的视频。
```

### 限定工具 / Tool constraints

来源：@gabrielchua · [完整案例](../README.md#prompt-19)

**英文原文节选 / English original excerpt：**

```text
Do not use ImageGen, skills, or past chats.
```

**中文译文 / Chinese translation：**

```text
不要使用 ImageGen、技能或过去的聊天记录。
```

### 时间预算 / Time budget

来源：@dkundel · [完整案例](../README.md#prompt-9)

**英文原文节选 / English original excerpt：**

```text
Work on this for 6h to get the best possible result you can achieve.
```

**中文译文 / Chinese translation：**

```text
为此投入 6 小时，尽你所能取得最好的结果。
```

## 两阶段改进的来源边界 / Evidence for two-stage refinement

来源：@sharifshameem

[案例 28：作者说明与效果](showcase.md#prompt-28)。已保存的正文说明了先重建、再改进写实感的策略，没有给出完整逐字指令。

[Case 28](showcase.md#prompt-28) describes reconstructing the scene and then improving its photorealism. The saved text does not contain a complete verbatim prompt.

来源：@Khazix0918

[案例 36：两轮中英文提示词](../README.md#prompt-36)。作者长文章公开了第一轮《清明上河图》重建指令和第二轮消除 CG 感、交给子 Agent 审查的指令。两轮分别保留中文原文和英文译文；这些指令归属于 @Khazix0918 的案例。

[Case 36](../README.md#prompt-36) includes two separately published instructions: reconstructing the Qingming scroll world, then reducing the CG look through iteration and subagent review. Each stage retains its Chinese original and English translation. These prompts are attributed to @Khazix0918.

## 素材准备 / Preparing inputs

查看每条的输入要求和 [媒体清单](media.md)。仓库内的缩略图是结果预览；演奏原片、对战录像和分层插画等输入需按条目说明准备。原作者未分享的文件会标为未保存。

Check each case's input requirements and the [media inventory](media.md). Local thumbnails preview results. Prepare source performance footage, match recordings or layered illustrations as required; unavailable original input files remain explicitly marked.

## 本轮新增 / New in this expansion

新增 39 条双语案例见 [README 新增区](../README.md#new-community-prompts)，涵盖音乐转谱、多模型应用开发、漫画、MV、3D 游戏与历史场景。

See [39 new bilingual cases](../README.md#new-community-prompts) for music transcription, multi-model app development, comics, music videos, 3D games and reconstructed scenes.

### 代码动画质量追加句 / Animation-quality addendum

来源：@Voxyz_ai

[原帖](https://x.com/Voxyz_ai/status/2131494233462960390)

这是一条追加约束，未计入新增完整任务数量。作者称该句来自 OpenAI 的 Codex 提示词，本仓库仅核对作者公开文本，不据此确认其官方出处。

This is an addendum, not a standalone task. The creator attributes it to an OpenAI Codex prompt; this collection verifies only the publicly posted text, not that claimed origin.

**英文原文 / English original：**

````text
For code-driven 2D and 3D animations in WebGL, Blender, and similar software, high quality generations combine realistic physics, accurate anatomy, and compositional scenes, avoiding flat 2D warping or morphing of ImageGen-generated images.
````

**中文译文 / Chinese translation：**

````text
对于使用 WebGL、Blender 及类似软件的代码驱动二维和三维动画，高质量生成结果应结合真实的物理效果、准确的解剖结构和经过构图设计的场景，避免对 ImageGen 生成的图像进行扁平的二维扭曲或变形。
````

## 目标、验收与时间预算

以下是整理者归纳的填空模板，**不是任何创作者的逐字原文**。具体数值按任务填写。

```text
目标：[交付什么结果]
验收标准：[能检查的合格条件]
时间与资源：[可用时间、工具与计算资源]
边界：[必须保留的内容和必须遵守的限制]
自检：[运行、观看或独立评审，再修正问题]
```

来源线索：@Khazix0918、@suversal、@op7418、@AI信息Gap。参见[圆明园原文](../README.md#prompt-78)、[录屏审查模板](../README.md#prompt-80)、[先确认时间轴再渲染](../README.md#prompt-81)。

通用“去 CG 感”片段与不同创作者实现相近，不凭风格推断首发作者；引用逐字版本时使用案例 78 的原文和长文链接。历史与工程任务的事实验收仍需独立依据。
