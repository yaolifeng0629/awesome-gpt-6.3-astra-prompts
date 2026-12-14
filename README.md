<a id="readme-top"></a>
# Awesome GPT-6.3 Astra Prompts · 提示词玩法大全

收集社区公开的 GPT-6.3 Astra 提示词、效果图和素材线索。

[优先资源](docs/resources.md) · [English](README_en.md) · [案例目录](#prompt-toc) · [效果展示](docs/showcase.md) · [素材清单](docs/media.md) · [玩法速查](docs/playbook.md) · [在线画廊](https://yaolifeng0629.github.io/awesome-gpt-6.3-astra-prompts/) · [投稿](CONTRIBUTING.md)

英文或中文为原文时，会在标签上注明；日文、法文、西班牙语等原文保存在每条的折叠区，中英版本均为译文。译文只转换语言，不补写创作者未公开的指令。来源统一以纯文本 `来源：@handle` 标注，原帖与提示词回复另列链接。

原有案例按已保存快照校对，新增内容于 2026-12-14 回查原帖、文章及嵌入代码块后收录，[来源快照](docs/sources.json) 保留公开文本与媒体地址。预览图来自原帖或文章，封面、流程图与输入参考分别标注；公开任务书模板与其他模型参与的演示分别注明，所有案例均未在本仓库逐条复现；成品视频、输入参考图和模型环境分别列明。原帖后续变动及远端视频播放可用性未逐条验证。

## 使用方法

1. 从目录选择案例，复制英文或中文提示词。
2. 先读条目的「输入与环境」，准备自己的参考图、视频或工具。
3. 日文原文和多阶段案例可展开查看；案例 37 的前处理使用其他模型，后两步才使用 Astra。
4. 只看效果时进入[展示区](docs/showcase.md)；其中的作者自述不作为可复制提示词。

<a id="prompt-toc"></a>
## 案例目录

保留原有案例编号；编号间的空缺对应展示区条目，原有锚点继续有效。

### 本轮优先新增 15 条 / Priority additions

- [案例 78：圆明园：24小时历史重建与子Agent写实自检](#prompt-78)
- [案例 79：纯代码中式梦核：参考图转交互三维网页](#prompt-79)
- [案例 80：原生音视频：录屏异常与通话质检参考模板](#prompt-80)
- [案例 81：实拍素材拆解：先确认时间轴，再生成标注解说片](#prompt-81)
- [案例 82：动态噪点藏字：暂停后文字消失](#prompt-82)
- [案例 83：可交互圣诞树：点击变成可扫描二维码](#prompt-83)
- [案例 84：一段演奏视频，一句话生成 TAB 谱](#prompt-84)
- [案例 85：MikuMikuDance：让旧工具跳出新舞蹈](#prompt-85)
- [案例 86：访谈信号仪表：原作者“测谎”可视化提示词](#prompt-86)
- [案例 87：两段 Shader 指令：风暴海面中的无限哥特城市](#prompt-87)
- [案例 88：SKYRIFT：单 HTML 三维飞行计时游戏](#prompt-88)
- [案例 89：蒲公英绒毛烟花交互网页](#prompt-89)
- [案例 90：星灵召唤：一句话抽卡演出](#prompt-90)
- [案例 91：把国家变成台球桌：开放式浏览器游戏挑战](#prompt-91)
- [案例 92：先读渲染技术帖，再做五维超现实世界](#prompt-92)



### 代码动画 / Code animation

- [案例 1：官方发布片](#prompt-1)
- [案例 3：最 AI-slop 的视频](#prompt-3)
- [案例 5：两分钟能力炫耀片](#prompt-5)
- [案例 6：雨夜未来都市 MP4](#prompt-6)
- [案例 7：单 HTML 夜海帆船](#prompt-7)
- [案例 9：6 小时自研 GPU 渲染器开森林](#prompt-9)
- [案例 10：200 只小熊软糖融成一只](#prompt-10)
- [案例 19：Astra 向世界问好（一镜到底）](#prompt-19)
- [案例 23：一分钟 Astra 宣传片](#prompt-23)
- [案例 25：把厉害劲拉满](#prompt-25)

### 图像与三维 / Images and 3D

- [案例 4：先出图，再按正确笔顺手绘延时](#prompt-4)
- [案例 11：参考图 + 无头 Blender 无人机穿越](#prompt-11)
- [案例 24：给「ドパガキ」看的 3D 动画](#prompt-24)
- [案例 36：《清明上河图》可漫游三维世界](#prompt-36)
- [案例 37：插画零件做循环动画](#prompt-37)

### 游戏与模拟 / Games and simulation

- [案例 12：Gran Turismo 式赛车（开 Persistent）](#prompt-12)
- [案例 13：Elden Ring 味暗黑 RPG（Three.js）](#prompt-13)
- [案例 14：超写实 FPS + 预告片](#prompt-14)
- [案例 26：1:1 巴黎地铁浏览器模拟](#prompt-26)

### 解说与教学 / Commentary and education

- [案例 16：十分钟 F1 尾流 3D 讲解](#prompt-16)
- [案例 21：Jimi Hendrix《Little Wing》指法课](#prompt-21)
- [案例 22：街霸 6 对战改成体育解说](#prompt-22)

### 设计与音乐 / Design and music

- [案例 8：人类主题歌词 + SunoMCP + MV](#prompt-8)
- [案例 15：世界顶级设计师做 5 套 LP](#prompt-15)
- [案例 17：LilyPond 写一首巴赫风管风琴赋格](#prompt-17)


### 此前扩充 39 条 / Previous community additions

- [案例 39：Blender 太空电梯：从地面连续升入太空](#prompt-39)
- [案例 40：最后一次说服机会：拍一支让怀疑者惊讶的视频](#prompt-40)
- [案例 41：《幻想即兴曲》物理建模钢琴卷帘视频](#prompt-41)
- [案例 42：一句话制作漫才喜剧视频](#prompt-42)
- [案例 43：不用生图模型绘制社媒四格漫画](#prompt-43)
- [案例 44：为 Multica 制作宣传视频](#prompt-44)
- [案例 45：冰美式咖啡竖屏代码广告](#prompt-45)
- [案例 46：30秒纯程序化 Astra 宣传片](#prompt-46)
- [案例 47：Blender 忠实复建圣米歇尔山](#prompt-47)
- [案例 48：带对白气泡的奇幻动作漫画视频](#prompt-48)
- [案例 49：为《LIFE with AI》制作新书介绍视频](#prompt-49)
- [案例 50：为自作 MV 叠加影像技法分析](#prompt-50)
- [案例 51：自主制作 Astra 主题曲与9:16 MV](#prompt-51)
- [案例 52：太空飞船遭遇流星的30秒代码短片](#prompt-52)
- [案例 53：哥特樱花风射击游戏UI与HUD任务书](#prompt-53)
- [案例 54：16:9代码自我介绍视频](#prompt-54)
- [案例 55：两支视频挑战：其中一支展示3D能力](#prompt-55)
- [案例 56：福雷钢琴录音转写为 LilyPond 乐谱](#prompt-56)
- [案例 57：按新版模型文档审查 Agent 指令与 API 配置](#prompt-57)
- [案例 58：在 100KB 以内单 HTML 文件中挑战视觉效果](#prompt-58)
- [案例 59：从本机现有素材自由制作视频](#prompt-59)
- [案例 60：用 LilyPond 写一首肖邦风格钢琴玛祖卡](#prompt-60)
- [案例 61：用 LilyPond 编写 G 小调四声部巴赫风格众赞歌](#prompt-61)
- [案例 62：制作关于《超级马里奥64》的搞笑短片](#prompt-62)
- [案例 63：指挥四模型团队用 Expo 制作 iOS 应用](#prompt-63)
- [案例 64：为 Higgsfield 制作发布视频](#prompt-64)
- [案例 65：制作立即吸引观众的 60 秒竖屏视频](#prompt-65)
- [案例 66：追拍汉密尔顿赛车并切换线框视图](#prompt-66)
- [案例 67：制作恒星塌缩为黑洞的三分钟影片](#prompt-67)
- [案例 68：制作 Wallace and Gromit 风格圣诞搞笑短片](#prompt-68)
- [案例 69：环绕拍摄公路上的现代款汽车](#prompt-69)
- [案例 70：读取代码仓库，用 Blender 与 ElevenLabs 制作发布视频](#prompt-70)
- [案例 71：在 Minecraft 建造巨大的闹鬼吸血鬼教堂](#prompt-71)
- [案例 72：夜间霓虹都市中的 3D 翼装飞行游戏](#prompt-72)
- [案例 73：可自由探索的写实迪拜漫游](#prompt-73)
- [案例 74：把参考对象变成会动的机械鸟](#prompt-74)
- [案例 75：不使用 ImageGen，用 3D 与动画带来惊喜](#prompt-75)
- [案例 76：海盗船之间互相炮击的游戏](#prompt-76)
- [案例 77：红色蒸汽火车穿过雪中高架桥驶向山间城堡](#prompt-77)

---

<a id="priority-community-prompts"></a>
## 本轮优先：社区新增提示词 / Priority community prompts

原有编号保持不变；新增内容优先展示。作者原文、文章改写版与参考模板分别注明，均未在本仓库逐条复现。

<a id="prompt-78"></a>
## 案例 78：圆明园：24小时历史重建与子Agent写实自检

来源：@Khazix0918

[原帖或原文](https://x.com/Khazix0918/status/2132291944424558742)

<img src="images/78-khazix0918.jpg" width="600" alt="案例 78：圆明园：24小时历史重建与子Agent写实自检；output">

**输入与环境：** Blender、持续模式与充足渲染资源。历史资料需自行查找；作者最终 Blender 工程没有在所给链接中公开下载。

**英文提示词（译文）：**

````text
Use Blender to completely reconstruct the Old Summer Palace before its destruction in 1860, at photorealistic quality. Gather historical documents, architectural drawings, maps, paintings and scholarly reconstructions. Respect history, allow no historical errors, and accurately restore the architecture, gardens, waterways, interiors and natural environment. Deliver a 1.5-minute, 4K cinematic walkthrough that feels as though someone took a modern film camera back to the palace in 1860. Begin with its present condition and a cinematic journey back through time.

Pursue realism in modeling, materials, lighting and environment, eliminating a video-game look and cheap CG. Research how to make the scene more realistic, apply the findings and render again. Start multiple independent subagents, give them different video segments and ask whether each looks like real photography or computer rendering, with reasons. Keep modifying, rendering, reviewing and iterating until they find it difficult to distinguish from real photography. Do not end the task before passing their review; fully use the time and computing resources available in persistent mode. Deliver the complete Blender project and rendered video.
````

**中文提示词（原文）：**

````text
使用Blender，以照片级真实的质量，完整重建1860年被毁前的圆明园。尽可能搜集相关历史文献、建筑图纸、地图、绘画和学术复原资料，尊重史实，不能有任何的史实错误，精确还原当时的建筑、园林、水系、室内陈设及自然环境。最终目标制作一段1分半的4K电影级漫游视频，我希望最终效果仿佛真的有人带着现代电影摄影机穿越回了1860年的圆明园。开头有一个现状和往回穿越的那种电影和时间回溯感。

极致追求建模、材质、光影和环境的真实感，彻底消除电子游戏感和廉价CG感。研究如何让场景更加真实，并付诸实践，重新渲染。启动多个独立的子Agent，将视频的不同片段交给它们，让它们判断画面是真实摄影还是计算机渲染，并解释原因。根据反馈不断修改、渲染、审查和迭代，直到子Agent已经很难区分这些画面与真实摄影。在通过子Agent的测试之前，不要主动结束任务，充分利用持续模式所提供的时间和计算资源。最终交付完整的Blender工程和渲染视频。
````

**备注：** 原文来自 2026-12-14 制作长文，成品见圆明园原帖。作者披露人工干预和多台 GPU 渲染节点，耗时与用量不能视为普通订阅或单机保证。子 Agent 的写实判断不等于史实验证。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-78)。

[返回目录](#prompt-toc)

---

<a id="prompt-79"></a>
## 案例 79：纯代码中式梦核：参考图转交互三维网页

来源：@op7418

[原帖或原文](https://www.woshipm.com/ai/6509676.html)

<img src="images/79-op7418.jpg" width="600" alt="案例 79：纯代码中式梦核：参考图转交互三维网页；workflow">

**配图性质：** 作者文章中的项目或工作流截图。

**输入与环境：** 需参考图与 Three.js 开发环境。已保存作者展示的 Midjourney V9 设定参考；参考图不是 Astra 成品。

**英文提示词（译文）：**

````text
Using pure code—Three.js, GLSL and any other 3D web technologies you can think of—create an interactive 3D scene with growth animations from this image. Reproduce its composition, lighting, colors and atmosphere as closely as possible. Make it a real three-dimensional space that can be rotated and zoomed. Use every method you can think of to improve expressiveness, realism and fun. Freely add interactions that suit the scene, letting users discover changes while exploring. Minimize UI and text guidance. The result should be an aesthetically considered digital artwork that conveys emotion.
````

**中文提示词（原文）：**

````text
用纯代码，就是 Three.js、GLSL 等你能想到的所有 3D 网页技术，根据这张图帮我创建一个有着生长动画、可以自由交互的 3D 场景网页。尽可能还原原图的构图、光影、色彩和氛围，整个场景应该是真正的三维空间，可以旋转和缩放。用你能想到的所有方法去增强它的表现力、真实感和趣味性。你可以自由发挥，增加一些符合场景意境的交互，让用户在探索的过程中发现变化。尽量少用 UI 和文字引导，整个东西应该是一个有审美、有情绪表达的数字艺术作品。
````

**备注：** 文章署名“歸藏的AI工具箱”，与 @op7418 公开简介交叉确认。配图为作者项目截图；后续指令与技术分层见原文。

**互动成品：** [作者公开的网页入口](https://guizang-isle.op7418.chatgpt.site)（未验证可用性）。

**已保存输入参考：** [原始参考图](images/inputs/79-op7418-dreamcore-reference.jpg)（其他图像模型生成，非 Astra 输出）。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-79)。

[返回目录](#prompt-toc)

---

<a id="prompt-80"></a>
## 案例 80：原生音视频：录屏异常与通话质检参考模板

来源：@suversal

[原帖或原文](https://x.com/suversal/status/2131645116213600345)

<img src="images/80-suversal.jpg" width="600" alt="案例 80：原生音视频：录屏异常与通话质检参考模板；article_cover">

**配图性质：** 教程封面；这条指令是作者公开参考模板，未核实独立成品。

**输入与环境：** 上传操作录屏或录音；需要定位代码时提供对应仓库。

**英文提示词（译文）：**

````text
Analyze this screen recording (or call recording):
1. Mark the exact second of each anomaly, such as flicker, disagreement between narration and the screen, an interruption or a sudden change in tone.
2. Explain what happens and the root cause. With the current repository, identify the component or state logic and propose a minimal fix. Ask me to confirm before changing code.
````

**中文提示词（原文）：**

````text
分析这段操作录屏（或通话录音）：
1. 精确到秒标出异常发生的时间点（如画面闪烁、口播与画面不一致、或语音打断/语气突变）。
2. 说明具体表现和根因；如果结合当前代码仓库，定位到对应组件或状态逻辑并给出最小修复方案，先让我确认再改代码。
````

**备注：** 盘点作者公开的参考模板，未核实独立实测成品。配图为文章封面。提示词取自 X Article 的嵌入 Markdown 实体。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-80)。

[返回目录](#prompt-toc)

---

<a id="prompt-81"></a>
## 案例 81：实拍素材拆解：先确认时间轴，再生成标注解说片

来源：@suversal

[原帖或原文](https://x.com/suversal/status/2131645116213600345)

<img src="images/81-suversal.jpg" width="600" alt="案例 81：实拍素材拆解：先确认时间轴，再生成标注解说片；article_cover">

**配图性质：** 教程封面；这条指令是作者公开参考模板，未核实独立成品。

**输入与环境：** 需提供 input.mp4；配音、字幕与渲染工具按原文选用。第二阶段等待使用者确认时间轴。

**英文提示词（译文）：**

````text
This is recorded footage with sound (input.mp4). Make it an explainer with visual annotations and narration.
Step 1: give me a written plan to approve; do not render yet.
1. With 0.5-second precision, list 3–5 key moments worth pausing to explain. Describe the problem or highlight.
2. Write short conversational Chinese narration of 15–25 characters for each, and specify arrows, boxes or slow motion.

After I approve the timeline, do step 2: write a Python/ffmpeg (or Remotion) script to composite highlights, subtitles and voiceover into the footage and export it.
````

**中文提示词（原文）：**

````text
这是一段带声音的实拍素材（input.mp4），我要做成带视觉标注和旁白的拆解短片。
第一步（先输出文字方案给我确认，不要直接渲染）：
1. 精确到 0.5 秒，列出最值得停顿讲解的 3~5 个关键时间节点，写清画面里发生了什么问题或亮点。
2. 写出每段对应的简短中文旁白（15~25 字口语），以及画面上该加什么箭头、框选或慢放。

等我确认时间轴后，再执行第二步：
写一段 Python / ffmpeg（或 Remotion）脚本，把高光标注、字幕和配音合成进原片并导出。
````

**备注：** 盘点作者的公开参考模板，配图为文章封面。梅西原作者演示保留在案例 20，不把这段整理者指令归给原作者。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-81)。

[返回目录](#prompt-toc)

---

<a id="prompt-82"></a>
## 案例 82：动态噪点藏字：暂停后文字消失

来源：@AI信息Gap

[原帖或原文](https://juejin.cn/post/7718219697041113124)

<img src="images/82-ai--gap.webp" width="600" alt="案例 82：动态噪点藏字：暂停后文字消失；output">

**输入与环境：** 可执行视频生成、压缩与逐帧检查的环境。

**英文提示词（译文）：**

````text
Make an 8-second coded video filled with black-and-white noise. While it plays, the large words “眩晕瘫倒” must be clearly visible; when paused, they must disappear into the noise. It will be shared on WeChat, compressed to 720p, 30fps and about 1.5Mbps. Preserve the effect after compression. First compress it to those specifications yourself, then inspect every frame so that the words cannot be seen in any paused frame.
````

**中文提示词（原文）：**

````text
用代码制作一段 8 秒的视频，画面上布满黑白噪点。视频播放时，能清楚地看到「眩晕瘫倒」几个大字，但只要按下暂停键，文字就会消失在噪点中。这段视频要发到微信上，届时会被压缩至 720p、每秒 30 帧、码率约 1.5 Mbps，压缩后也必须保留同样的视觉效果。你先按照这个规格自行压缩一遍，再逐帧检查，确保无论暂停在哪一帧，都看不出这几个字。
````

**备注：** 保留掘金文章作者公开的中文版本；文章明示部分指令按原玩法改写。不冒充其他演示作者的一手原文，压缩后表现未复现。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-82)。

[返回目录](#prompt-toc)

---

<a id="prompt-83"></a>
## 案例 83：可交互圣诞树：点击变成可扫描二维码

来源：@AI信息Gap

[原帖或原文](https://juejin.cn/post/7718219697041113124)

<img src="images/83-ai--gap.webp" width="600" alt="案例 83：可交互圣诞树：点击变成可扫描二维码；output">

**输入与环境：** Three.js、一个测试链接与可扫码设备。

**英文提示词（译文）：**

````text
Build a webpage with a draggable, rotatable 3D Christmas tree in the center. After I enter a link, clicking the tree must turn it into a QR code a phone can scan to open that link. Use only Three.js, with no prebuilt 3D model files. Test the QR code yourself to confirm that it scans and opens the correct link.
````

**中文提示词（原文）：**

````text
做一个网页，在页面中央放置一棵可以通过拖动来旋转的 3D 圣诞树。我输入一个链接后，只要点击一下圣诞树，它就会变成一个可以用手机扫描的二维码，扫码即可打开我输入的链接。整个效果只用 Three.js 实现，不使用任何现成的 3D 模型文件。做完后自行测试二维码，确保它真的能被扫描识别，并打开正确的链接。
````

**备注：** 这是文章作者公开的中文改写版。原演示 @ann_nnng 另列于作品目录，不把本段中文归为其逐字原文。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-83)。

[返回目录](#prompt-toc)

---

<a id="prompt-84"></a>
## 案例 84：一段演奏视频，一句话生成 TAB 谱

来源：@TacKn79

[原帖或原文](https://x.com/TacKn79/status/2131744659064172714)

<img src="images/84-tackn79.jpg" width="600" alt="案例 84：一段演奏视频，一句话生成 TAB 谱；output">

**输入与环境：** 上传演奏视频。作者引用的原始输入视频没有保存在仓库中。

**英文提示词（译文）：**

````text
Try making tablature.
````

**中文提示词（译文）：**

````text
试着制作 TAB 谱。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
TAB譜作ってみて
````

</details>

**备注：** 原文只包含这一句指令；作者对细节和音准的评价未独立核验。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-84)。

[返回目录](#prompt-toc)

---

<a id="prompt-85"></a>
## 案例 85：MikuMikuDance：让旧工具跳出新舞蹈

来源：@kabumaru555

[原帖或原文](https://x.com/kabumaru555/status/2131780222253236361)

<img src="images/85-kabumaru555.jpg" width="600" alt="案例 85：MikuMikuDance：让旧工具跳出新舞蹈；output">

**输入与环境：** MikuMikuDance 与有权使用的模型和动作素材；作者的本机资产未完整随帖发布。

**英文提示词（译文）：**

````text
Bring out MMD’s maximum performance with razor-sharp dancing!!
````

**中文提示词（译文）：**

````text
用干净利落的舞蹈，发挥 MMD 的最大表现力！！
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
キレッキレのダンスでMMD最大のパフォーマンスを引き出せ！！
````

</details>

**备注：** 保留作者引号内的指令；环境和素材准备影响复现。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-85)。

[返回目录](#prompt-toc)

---

<a id="prompt-86"></a>
## 案例 86：访谈信号仪表：原作者“测谎”可视化提示词

来源：@dotey

[原帖或原文](https://x.com/dotey/status/2131604945707397377)

<img src="images/86-dotey.jpg" width="600" alt="案例 86：访谈信号仪表：原作者“测谎”可视化提示词；output">

**输入与环境：** 需访谈视频；该玩法仅作为视觉效果与讨论线索。

**英文提示词（译文）：**

````text
Analyze from his facial expressions, body language and voice whether he is lying or telling the truth, and add a real-time analysis dashboard directly to the video.
````

**中文提示词（原文）：**

````text
帮我从面部表情、肢体语言、声音分析他是在说谎还是说真话，直接在视频上加上实时分析仪表
````

**备注：** 保留原作者措辞。画面、语气和模型仪表不能验证一个人是否说谎，不把演示当成可靠真假判断。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-86)。

[返回目录](#prompt-toc)

---

<a id="prompt-87"></a>
## 案例 87：两段 Shader 指令：风暴海面中的无限哥特城市

来源：@emollick

[原帖或原文](https://x.com/emollick/status/2131606595498893821)

<img src="images/87-emollick.jpg" width="600" alt="案例 87：两段 Shader 指令：风暴海面中的无限哥特城市；output">

**输入与环境：** 可运行 Shader 的环境；作者使用 Persistent 模式。两段指令依次发送。

**英文提示词（原文）：**

````text
create a visually interesting shader that can run in twigl-dot-app make it like an infinite city of neo-gothic towers partially drowned in a stormy ocean with large waves

make it better
````

**中文提示词（译文）：**

````text
创建一个可以在 twigl-dot-app 中运行、视觉效果有趣的着色器：它应当像一座无限延伸的新哥特式高塔城市，部分淹没在波涛汹涌的风暴海洋里。

把它做得更好。
````

**备注：** 两段原文来自帖子中两处引号，按两轮顺序保留。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-87)。

[返回目录](#prompt-toc)

---

<a id="prompt-88"></a>
## 案例 88：SKYRIFT：单 HTML 三维飞行计时游戏

来源：@lucian__03

[原帖或原文](https://x.com/lucian__03/status/2131674140650426604)

<img src="images/88-lucian__03.jpg" width="600" alt="案例 88：SKYRIFT：单 HTML 三维飞行计时游戏；output">

**输入与环境：** 浏览器与 Three.js；作者说明成品无外部模型属于结果描述，不追加进原文指令。

**英文提示词（译文）：**

````text
Make one Three.js game you are most confident in, and do it properly. In a single HTML file. Use all your capabilities.
````

**中文提示词（译文）：**

````text
用 Three.js 认真做一款你最有把握的游戏。放在单个 HTML 文件里。发挥你的全部能力。
````

<details>
<summary>韩文原文 / Korean original</summary>

````text
Three.js로 네가 가장 자신 있는 게임 하나 제대로 만들어줘. 단일 html으로. 너의 모든 능력을 전부 사용해서.
````

</details>

**备注：** 韩文原文取自帖子引号；作者报告用时 24 分钟，本仓库未复现。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-88)。

[返回目录](#prompt-toc)

---

<a id="prompt-89"></a>
## 案例 89：蒲公英绒毛烟花交互网页

来源：@tkm_hmng8

[原帖或原文](https://x.com/tkm_hmng8/status/2131700242240442589)

<img src="images/89-tkm_hmng8.jpg" width="600" alt="案例 89：蒲公英绒毛烟花交互网页；output">

**输入与环境：** 无指定输入文件；网页入口保留在来源快照。

**英文提示词（译文）：**

````text
Hey GPT-6.3 Astra, make dandelion-fluff fireworks!
````

**中文提示词（译文）：**

````text
嘿 GPT-6.3 Astra，做蒲公英绒毛烟花吧！
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
へいGPT-6.3 Astra、タンポポの綿毛花火作って！
````

</details>

**备注：** 完整短句来自作者正文。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-89)。

[返回目录](#prompt-toc)

---

<a id="prompt-90"></a>
## 案例 90：星灵召唤：一句话抽卡演出

来源：@gigabit_million

[原帖或原文](https://x.com/gigabit_million/status/2131601732006486331)

<img src="images/90-gigabit_million.jpg" width="600" alt="案例 90：星灵召唤：一句话抽卡演出；output">

**输入与环境：** 原帖未指定输入素材，提供了互动试玩入口。

**英文提示词（译文）：**

````text
Make a gacha-pull animation.
````

**中文提示词（译文）：**

````text
制作一段抽卡演出。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
ガチャ演出作って
````

</details>

**备注：** 原文只有这句，不把成品规则补写成作者指令。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-90)。

[返回目录](#prompt-toc)

---

<a id="prompt-91"></a>
## 案例 91：把国家变成台球桌：开放式浏览器游戏挑战

来源：@yorkeccak

[原帖或原文](https://x.com/yorkeccak/status/2131731409853370508)

<img src="images/91-yorkeccak.jpg" width="600" alt="案例 91：把国家变成台球桌：开放式浏览器游戏挑战；output">

**输入与环境：** 可执行和测试浏览器游戏的环境，无指定外部输入。

**英文提示词（原文）：**

````text
make me a browser game i will go viral on X for
````

**中文提示词（译文）：**

````text
给我做一款能让我在 X 上爆火的浏览器游戏。
````

**备注：** “爆火”是作者创作目标，不是传播结果保证。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-91)。

[返回目录](#prompt-toc)

---

<a id="prompt-92"></a>
## 案例 92：先读渲染技术帖，再做五维超现实世界

来源：@SIGKITTEN

[原帖或原文](https://x.com/SIGKITTEN/status/2132277176489980166)

<img src="images/92-sigkitten.jpg" width="600" alt="案例 92：先读渲染技术帖，再做五维超现实世界；output">

**输入与环境：** 原文保留 <LINK TO POST> 占位符，需自行提供参考技术帖才能复现。

**英文提示词（原文）：**

````text
<LINK TO POST> read this in detail and understand extremely well how to make a photorealistic engine  then use it to make a hyperbolic 5d DMT-like crazy world sim start with a small scene u pick
````

**中文提示词（译文）：**

````text
<LINK TO POST> 详细阅读这篇帖子，极其透彻地理解如何制作照片级真实的引擎，然后用它制作一个双曲的、五维的、DMT 风格的疯狂世界模拟。先从你选的一个小场景开始。
````

**备注：** 作者使用 Codex 持续模式，20 分钟为自述。帖子未给可回填占位符的具体地址，本库不猜测。

**效果与素材：** [来源、成品链接与本地素材清单](docs/media.md#media-92)。

[返回目录](#prompt-toc)

---

<a id="prompt-1"></a>
## 案例 1：官方发布片

来源：@OpenAI

[原帖](https://x.com/OpenAI/status/2131466959531442389)

提示词来源：@dkundel（发布片制作人） · [提示词长文](https://x.com/dkundel/status/2131522632688291959) · [开发者补充](https://x.com/OpenAIDevs/status/2131537032006762719)

<img src="./images/01-openai-launch.jpg" width="600" alt="案例 1：官方发布片，原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 初剪阶段提示词依赖作者的内部动效库、发布片频道及演示素材，仓库不含这些输入，不能仅凭提示词独立复现。Python / Blender 是制作人披露的工具。

**英文提示词（原文）：**

````text
Let's go and create the actual video. It should be an engaging sizzle style video (leverage this library as references [motion library URL]). Use especially the more recent Audio / Video perception components as inspiration. with realistic Codex app UI without rebuilding the entire UI though. The dots scenes are a good example of more minimal UI. You can focus on the key components that are necessary instead. Follow the full concept. As a reminder here it is:

the overall concept of the video will be that we are starting on a frame of the video that we are creating in the [launch film channel]. Then a CUA cursor appears and the video playback UI appears on the frame, we zoom out and show more of the Codex thread UI where the video was created, we switch to new chat and the model selector gets clicked and an animation effect changes the 6.2 Astra to 6.3 Astra. From there we fire of a task in the prompt box (this is where we want to see one example), then we have two more examples that we pick from the sidebar of the app that should show different strengths of the model. We could possibly even have one that's a 3D printing design and then we show footage of it being 3D printed. The last thing will be switching for a task in the model picker to persistent mode and fire it off. So we'll need an example use case for that as well.
````

**中文提示词（译文）：**

````text
现在开始制作实际的视频。它应该是一支引人入胜的精彩混剪风格视频（使用这个库作为参考 [motion library URL]）。尤其要以近期的音频 / 视频感知组件为灵感。呈现真实的 Codex 应用界面，但不必重建整个界面。点阵场景是精简界面的一个好例子。你可以只关注必要的关键组件。按照完整构想来做。再提醒一下，构想如下：

视频的整体构想是：从我们在 [launch film channel] 中正在制作的视频的一帧开始。接着出现一个 CUA 光标，画面上浮现视频播放界面；镜头拉远，展示更多用于制作这段视频的 Codex 对话界面。然后切换到新对话，点击模型选择器，通过动画把 6.2 Astra 变成 6.3 Astra。接下来在提示词输入框中启动一个任务（这里需要展示一个例子），然后再从应用侧边栏中选出两个例子，展示模型不同方面的能力。其中可以有一个是 3D 打印设计，然后展示它被 3D 打印出来的画面。最后是在模型选择器中为一个任务切换到持续模式并启动它。因此，我们也需要为此准备一个使用案例。
````

**备注：** 这是制作人公开的初剪阶段完整指令，属于发布片的多轮制作流程。方括号里的动效库地址与发布片频道是作者保留的占位符；此前提供的内部源码、Slack 对话与演示素材未包含在仓库中。制作人说明界面动画用 Python，三维镜头用 Blender，主要在一条 Codex 对话中迭代完成。

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-1)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-3"></a>
## 案例 3：最 AI-slop 的视频

来源：@MatthewBerman

[原帖](https://x.com/MatthewBerman/status/2131483662709592168)

<img src="./images/03-matthewberman-slop.jpg" width="600" alt="案例 3：最 AI-slop 的视频，原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 无指定输入素材。

**英文提示词（原文）：**

````text
Make the most AI-slop video you possibly can
````

**中文提示词（译文）：**

````text
制作一个尽可能充满 AI 垃圾感的视频
````

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-3)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-5"></a>
## 案例 5：两分钟能力炫耀片

来源：@nayuengin

[原帖](https://x.com/nayuengin/status/2131480155390656823)

<img src="./images/05-nayuengin-showcase.jpg" width="600" alt="案例 5：两分钟能力炫耀片，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 无指定输入素材。

**英文提示词（译文）：**

````text
Try making a video of about 2 minutes that shows off your capabilities.
````

**中文提示词（译文）：**

````text
请制作一段大约2分钟的视频，充分展示你的能力。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
あなたの能力を誇示する形で2分程度の動画を作ってみてください。
````

</details>

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-5)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-6"></a>
## 案例 6：雨夜未来都市 MP4

来源：@nayuengin

[原帖](https://x.com/nayuengin/status/2131481616233193778)

<img src="./images/06-nayuengin-rain-city.jpg" width="600" alt="案例 6：雨夜未来都市 MP4，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 无指定输入素材；需要可执行渲染代码并编码视频的环境。

**英文提示词（译文）：**

````text
Create the actual video file. The deliverable is one mp4 file.

Subject: “A rainy futuristic city at night”
- Begin in an alley where neon signs reflect on the wet pavement
- The camera slowly rises and moves through the rain
- After passing between the buildings, the sun begins to rise above the clouds
- End with a view of the entire city at night and the glow of dawn

The length should be 30–45 seconds, at least 1280×720, and at least 24fps. The method is up to you (write and execute rendering code, and complete the encoding). Show the path to the finished mp4 at the end.
````

**中文提示词（译文）：**

````text
请直接制作视频文件。交付物为一个 mp4 文件。

主题：《雨中的未来都市，夜晚》
- 从一条霓虹招牌倒映在湿漉漉路面上的小巷开始
- 镜头缓慢上升，在雨中前进
- 穿过高楼之间后，云层上方开始升起朝阳
- 最后以整座城市的夜景与朝霞收尾

时长30～45秒，分辨率不低于1280×720，帧率不低于24fps。制作方式由你决定（需要编写并运行渲染代码，并完成编码）。最后给出成品 mp4 的路径。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
動画ファイルそのものを作ってください。成果物は mp4 ファイル1つです。

題材：『雨の未来都市、夜』
- ネオンの看板が濡れた路面に反射する路地から始まる
- カメラがゆっくり上昇し、雨の中を進む
- ビルの谷間を抜けると、雲の上で朝日が昇り始める
- 最後は都市全体の夜景と朝焼けで終わる

長さは30〜45秒、1280×720 以上、24fps 以上。作り方は任せます（レンダリングするコードを書いて実行し、エンコードまで済ませること）。完成した mp4 のパスを最後に示してください。
````

</details>

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-6)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-7"></a>
## 案例 7：单 HTML 夜海帆船

来源：@nayuengin

[原帖](https://x.com/nayuengin/status/2131482349670166902)

<img src="./images/07-nayuengin-sailboat.jpg" width="600" alt="案例 7：单 HTML 夜海帆船，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 无指定输入素材；交付单个 HTML，原文要求不使用外部库或文件。

**英文提示词（译文）：**

````text
Create a cinematic, code-driven animation that runs using only a single HTML file. Use no external libraries or external files, and have playback begin immediately when opened in a browser.

Subject: “A sailing ship crossing a stormy sea at night”
- 0–10 seconds: A pitch-dark, stormy sea. Lightning briefly illuminates the sailing ship. Rain and sea-spray particles
- 10–25 seconds: The storm intensifies and huge waves toss the ship around. The camera moves closer to the ship
- 25–40 seconds: The clouds part and sunlight breaks through. The sea glows gold, and the ship heads into calmer waters. Birds in the sky
- 40–50 seconds: Pull the camera back to reveal the whole scene. Particles of light drift through the air, and it ends quietly

Use Canvas or WebGL, and thoroughly develop the reflections, glow, particles with depth, and camera work. Target 60fps. The length should be about 50 seconds, ending without looping.
````

**中文提示词（译文）：**

````text
请制作一段仅靠单个 HTML 文件即可运行、具有电影感的代码动画。不使用外部库或外部文件，在浏览器中打开后应立即开始播放。

主题：《在夜晚的风暴海面上航行的帆船》
- 0～10秒：漆黑的风暴海面。闪电短暂照亮帆船。雨滴与浪花粒子
- 10～25秒：风暴加剧，巨浪颠簸着船只。镜头逐渐靠近船只
- 25～40秒：云层裂开，朝阳洒下。海面泛起金色光芒，船驶向平静的海域。天空中有鸟
- 40～50秒：镜头拉远，展现全景。光粒飞舞，安静结束

使用 Canvas 或 WebGL，把反射、辉光、具有纵深感的粒子和镜头运动都做细致。以60fps为目标。时长约50秒，结束后不要循环播放。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
単一の HTML ファイルだけで動く、映画のようなコードアニメーションを作ってください。外部ライブラリ・外部ファイルは使わず、ブラウザで開いてすぐ再生が始まること。

題材：『夜の嵐の海を進む帆船』
- 0〜10秒： 真っ暗な嵐の海。稲妻が一瞬だけ帆船を照らす。雨と波しぶきのパーティクル
- 10〜25秒： 嵐が強まり、巨大な波に船が翻弄される。カメラが船に寄っていく
- 25〜40秒： 雲が割れ、朝日が差す。海が金色に輝き、船は穏やかな海へ。空には鳥
- 40〜50秒： 引きのカメラで全体像。光の粒が舞って、静かに終わる

Canvas か WebGL で、反射・グロー・奥行きのあるパーティクル・カメラワークまで作り込むこと。60fps を目標にすること。長さは約50秒、ループさせずに終わること。
````

</details>

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-7)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-9"></a>
## 案例 9：6 小时自研 GPU 渲染器开森林

来源：@dkundel

[原帖](https://x.com/dkundel/status/2131537806073684464)

<img src="./images/09-dkundel-forest.jpg" width="600" alt="案例 9：6 小时自研 GPU 渲染器开森林，原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要 C++ 或 Rust 编译、GPU 渲染环境；6 小时是原文预算。

**英文提示词（原文）：**

````text
Can you render a 40 second clip of driving through a sparse forest it was shot from the inside of a car from the POV of the driver. The sun is low at sunset from the left side. The scene should be photorealistic and cinematic with proper reflects and light artifacts created by the anamorphic lens. Make the scenery as awe inspiring as possible. Create your own custom renderer in C++ or Rust to render on GPUs. Work on this for 6h to get the best possible result you can achieve.
````

**中文提示词（译文）：**

````text
你能渲染一段 40 秒的片段，展现驾车穿过稀疏森林的场景吗？镜头从车内拍摄，采用驾驶员的视角。夕阳低悬在左侧。场景应当写实且富有电影感，具有恰当的反射，以及变形宽银幕镜头产生的光学效果。让景色尽可能令人惊叹。用 C++ 或 Rust 自行创建一个在 GPU 上渲染的定制渲染器。为此工作 6 小时，取得你所能实现的最佳结果。
````

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-9)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-10"></a>
## 案例 10：200 只小熊软糖融成一只

来源：@0xRhinoX

[原帖](https://x.com/0xRhinoX/status/2131500967778553909)

<img src="./images/10-0xrhinox-gummy.jpg" width="600" alt="案例 10：200 只小熊软糖融成一只，原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 无指定输入素材。

**英文提示词（原文）：**

````text
melt 200 gummy bears into one giant bear and bring it to life
````

**中文提示词（译文）：**

````text
把 200 只小熊软糖融化成一只巨熊，并让它活过来
````

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-10)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-19"></a>
## 案例 19：Astra 向世界问好（一镜到底）

来源：@gabrielchua

[原帖](https://x.com/gabrielchua/status/2131510090822029437) · [提示词回复](https://x.com/gabrielchua/status/2131510093833531459)

<img src="./images/19-gabrielchua-hello.jpg" width="600" alt="案例 19：Astra 向世界问好（一镜到底），原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 无指定输入素材；原文限制 ImageGen、skills、历史聊天和画面文字。

**英文提示词（原文）：**

````text
You are GPT-6.3 Astra. It’s time to say hello to the world.

Push the boundaries of what’s possible and create a cinematic introduction of yourself in one continuous, unbroken shot. Leave viewers awestruck by what you can help them achieve, inspired by what the future holds, empowered to dream bigger than ever before, and energized to start today.

Do not use ImageGen, skills, or past chats. No on-screen text except “GPT-6.3 Astra” in the final frame.

You have complete creative freedom and can use multiple agents. Surprise me.
````

**中文提示词（译文）：**

````text
你是 GPT-6.3 Astra。是时候向世界问好了。

突破可能性的边界，用一个连续、不间断的长镜头，为自己制作一段电影感的介绍。让观众惊叹于你能帮助他们取得的成就，对未来充满憧憬，获得力量，敢于怀抱比以往更远大的梦想，并充满动力从今天开始行动。

不要使用 ImageGen、技能或过去的聊天记录。画面中不要出现任何文字，只有最后一帧可以显示“GPT-6.3 Astra”。

你拥有完全的创作自由，可以使用多个智能体。给我惊喜。
````

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-19)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-23"></a>
## 案例 23：一分钟 Astra 宣传片

来源：@goaimode

[原帖](https://x.com/goaimode/status/2131492420529344736) · [提示词回复](https://x.com/goaimode/status/2131634388936925429)

<img src="./images/23-goaimode-promo.jpg" width="600" alt="案例 23：一分钟 Astra 宣传片，原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 无指定输入素材。

**英文提示词（原文）：**

````text
Now create a promo video 1 minute long of Gpt 6.3 Astra
````

**中文提示词（译文）：**

````text
现在制作一支时长 1 分钟的 Gpt 6.3 Astra 宣传视频
````

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-23)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-25"></a>
## 案例 25：把厉害劲拉满

来源：@hajimetwi3

[原帖](https://x.com/hajimetwi3/status/2131486529419964619)

<img src="./images/25-hajimetwi3-jellyfish.jpg" width="600" alt="案例 25：把厉害劲拉满，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 无指定输入素材；水母与音乐是作者展示的结果，并非提示词要求。

**英文提示词（译文）：**

````text
Make something that shows off how impressive you are to the fullest!!
````

**中文提示词（译文）：**

````text
做点能把你的厉害之处展现到极致的东西！！
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
凄さを最大限伝えるための何かを作って！！
````

</details>

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-25)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-4"></a>
## 案例 4：先出图，再按正确笔顺手绘延时

来源：@nayuengin

[原帖](https://x.com/nayuengin/status/2131508644986679510)

<img src="./images/04-nayuengin-anime-timelapse.jpg" width="600" alt="案例 4：先出图，再按正确笔顺手绘延时，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 先生成图像，再制作手绘过程视频；未要求外部参考图。

**英文提示词（译文）：**

````text
First, use image generation to create a cute girl in a Japanese anime style. Then create a timelapse video of drawing that image by hand, rendering the drawing process in a completely correct order.
````

**中文提示词（译文）：**

````text
先通过图像生成制作一位可爱的日式动漫女孩。接着，制作一段模拟手绘这张图的延时视频，绘制过程必须完全按照正确的顺序进行。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
まず画像生成で日本アニメ風の可愛い女の子を生成してください。 次に、その画像を手書きした場合のタイムラプス動画を完全に正しい順序で描画した動画を作ってください
````

</details>

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-4)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-11"></a>
## 案例 11：参考图 + 无头 Blender 无人机穿越

来源：@cfenghub

[原帖](https://x.com/cfenghub/status/2131588853458755916)

<img src="./images/11-cfenghub-drone.jpg" width="600" alt="案例 11：参考图 + 无头 Blender 无人机穿越，原帖效果缩略图">

**文本：** 中文原文，英文译文。

**输入与环境：** 需要自行上传参考图；现有资料未包含可独立下载的原始参考图文件。

**英文提示词（译文）：**

````text
Study the reference images and write code using Blender in headless mode to create a 30-second 3D drone fly-through video.
````

**中文提示词（原文）：**

````text
研究参考图，用无头模式调用 Blender 写代码做一段 30 秒 3D 无人机穿越的视频
````

**转述线索：** [@JoshXie1 的汇总帖](https://x.com/JoshXie1/status/2131724748396605867)。原帖还链接了其他作者的视频，本仓库保留该关联，不据此推断所有素材的最初创作者。

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-11)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-24"></a>
## 案例 24：给「ドパガキ」看的 3D 动画

来源：@nalltama

[原帖](https://x.com/nalltama/status/2131716515460505614)

<img src="./images/24-nalltama-3d.jpg" width="600" alt="案例 24：给「ドパガキ」看的 3D 动画，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 无指定输入素材；“ドパガキ”是原文中的受众用语。

**英文提示词（译文）：**

````text
Make a 3D animated video for an audience that craves dopamine hits.
````

**中文提示词（译文）：**

````text
制作一段面向偏好多巴胺刺激受众的3D动画视频。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
ドパガキ向けの3Dアニメーション動画を作って
````

</details>

**备注：** “ドパガキ”是带调侃或贬义的网络俚语，指偏好多巴胺刺激、高刺激内容的受众；译文传达其内容偏好，不推断特定年龄。

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-24)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-36"></a>
## 案例 36：《清明上河图》可漫游三维世界

来源：@Khazix0918

[原帖](https://x.com/Khazix0918/status/2131535183144996911) · [提示词长文](https://x.com/Khazix0918/status/2131543712190837060)

<img src="./images/36-khazix-qingming.jpg" width="600" alt="案例 36：《清明上河图》可漫游三维世界，原帖效果缩略图">

**文本：** 中文原文，英文译文。

**输入与环境：** 需要 Blender、历史资料检索与渲染环境；原文要求自主研究并交付工程、60 秒 4K 视频和迭代记录。作者的原始工程与输入素材未保存在仓库。


### 第一阶段：重建清明上河图三维世界 / Stage 1: Reconstruct the Qingming scroll world

**英文提示词（译文）：**

````text
Use Blender to reconstruct Zhang Zeduan’s Along the River During the Qingming Festival as a complete, believable three-dimensional world that can be filmed from different camera positions, with photorealistic quality. Thoroughly research every detail of the original painting, as well as Northern Song architecture, urban planning, bridges, boats, shops, roads, waterways, objects, materials, and everyday urban surroundings. Recreate the Rainbow Bridge, the Bian River, the markets along both banks, the boats, and the overall spatial structure of the city as precisely as possible. The scene does not need any people, but it must retain strong traces of daily life and evidence that people were active there just moments ago, such as shops with open doors, goods laid out, moored boats rocking gently, flags and fabrics blowing in the wind, used objects, lighting, traces of smoke and fire, and rich environmental details. Create a 60-second, 4K cinematic fly-through video, pursuing realism in architectural modeling, materials, water surfaces, wood, stone, roof tiles, fabric, natural light, atmospheric perspective, reflection, refraction, environmental motion, and cinematography. The entire scene must be built in real three-dimensional space; do not rely on forced perspective or two-dimensional compositing that serves only a single shot. Make full use of persistent mode and multiple subagents to autonomously research, model, render, review, compare, revise, and iterate repeatedly. Have different subagents critique the current result from the perspectives of historical reconstruction, architectural structure, materials, lighting, environmental motion, cinematography, and overall realism. Identify every flaw that reveals a CG look and keep improving until the final result feels as though someone really traveled back to the Northern Song with a modern cinema camera and filmed this footage. Deliver the complete Blender project, the final video, and a record of the key improvements in each iteration.
````

**中文提示词（原文）：**

````text
使用 Blender，以照片级真实的质量，将张择端的《清明上河图》重建为一个完整、可信、可从不同机位拍摄的三维世界。深入研究原画全部细节，以及北宋时期的建筑、城市规划、桥梁、船舶、商铺、道路、水系、器物、材料与市井环境，尽可能精确地还原虹桥、汴河、两岸街市、船只和整体城市空间结构。场景中不需要出现任何人物，但必须保留强烈的生活痕迹与刚刚有人活动过的证据，例如开着门的店铺、摆放好的货物、停靠和轻微晃动的船只、被风吹动的旗帜与布料、使用过的器物、灯光、烟火痕迹以及丰富的环境细节。制作一段 60 秒的 4K 电影级漫游视频，充分追求建筑建模、材质、水面、木材、石材、瓦片、布料、自然光、空气透视、反射、折射、环境动态和镜头语言的真实感。整个场景必须建立在真实三维空间之上，不要依赖只服务于单一镜头的假透视或二维拼接。请充分利用持续模式与多个子 Agent，自主研究、建模、渲染、审查、比较、修改并反复迭代，让不同子 Agent 从历史还原、建筑结构、材质、光照、环境动态、镜头语言和整体真实感等角度批评当前结果，找出所有暴露 CG 感的破绽，并持续改进，直到最终效果仿佛真的有人带着现代电影摄影机穿越回了北宋拍下这段影像。最终交付完整的 Blender 工程、最终视频，以及每轮迭代的关键改进记录。
````

### 第二阶段：消除 CG 感并复审 / Stage 2: Remove the CG look and review again

**英文提示词（译文）：**

````text
It still looks like a video game. The interior looks fake, and so do the exterior and the surrounding environment. Find a way to make it look like footage shot in real life and eliminate the rendered look completely. Research how to make the scene realistic, put that research into practice, and render it again. Use subagents, give them different segments of the video, and have them judge whether they are real or fake and explain why. Keep iterating until the subagents consider these images real. Do not stop until you pass the subagents’ test.
````

**中文提示词（原文）：**

````text
它看起来还是像个电子游戏。室内很假，室外和周围的环境也很假。想办法让它看起来像真实拍摄的影像，彻底消除渲染感。研究如何让场景变得真实，然后付诸实践，重新渲染。使用子Agent，把视频的不同片段交给它们，让它们判断是真是假，并解释原因。持续迭代，直到子Agent认为这些画面是真实的。在通过子Agent的测试之前，不要停止。
````

**备注：** 两轮均为作者公开的中文指令，按发送顺序分开呈现。作者报告连接自家的 RTX 5080 Windows 机器渲染；原始参考资料、完整工程及输入文件未保存在仓库。子 Agent 的判断是原文所用迭代条件，不等于本仓库已验证画面与真实影像不可区分。

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-36)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-37"></a>
## 案例 37：插画零件做循环动画

来源：@makeryinc

[原帖](https://x.com/makeryinc/status/2131618364045074517)

<img src="./images/37-makeryinc-loop.jpg" width="600" alt="案例 37：插画零件做循环动画，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 需要自己的 sample.png 和拆件素材；分层 PSD 与原始插画未保存在仓库。

**英文提示词（译文）：**

````text
Stage 1: Part separation (Antigravity / Gemini 4 Neon)
To create a loop animation, use Nano Banana 3 to separate sample.png into parts.

Stage 2: Assembly and morphing (Codex / GPT-6.3 Astra)
Use the assets separated from sample.png by Nano Banana 3 to implement a loop animation and create a video file.
I would like hair movement, blinking, and similar motions to be animated with a natural appearance as well.

Stage 3: Refinement (Codex / GPT-6.3 Astra)
Rather than simple morphing, try refining it into a richer animation that also includes mesh deformation and physics simulation.
````

**中文提示词（译文）：**

````text
阶段1：拆分部件（Antigravity / Gemini 4 Neon）
为了制作循环动画，请用 Nano Banana 3 将 sample.png 拆分成各个部件。

阶段2：组装与变形（Codex / GPT-6.3 Astra）
使用由 Nano Banana 3 从 sample.png 拆分出的素材，实现循环动画，并制作视频文件。
希望头发摆动、眨眼等也能呈现自然的动画效果。

阶段3：完善（Codex / GPT-6.3 Astra）
请不要只做简单的变形，而是加入网格变形和物理运算，把它完善成表现更丰富的动画。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
パーツ分け (Antigravity / Gemini 4 Neon):
```
ループアニメーションを作成するために、sample.png から Nano Banana 3 でパーツ分けを行ってください。
```

組み立てとモーフィング (Codex / GPT-6.3 Astra):
```
sample.png から Nano Banana 3 でパーツ分けされた素材を使用して、ループアニメーションを実装し、動画ファイルを作成してください。
髪の揺れや瞬きなども自然な見え方でアニメーションさせてほしいです。
```

ブラッシュアップ (Codex / GPT-6.3 Astra):
```
単純なモーフィングじゃなくて、メッシュ変形や物理演算も含めてよりリッチなアニメーションにブラッシュアップしてみてください。
```
````

</details>

**备注：** 公开原帖包含三个阶段；阶段1使用 Antigravity / Gemini 4 Neon 调用 Nano Banana 3 拆件，阶段2、3才使用 Codex / GPT-6.3 Astra。原文保留各阶段工具标题和完整指令。原帖的12秒/60fps是结果描述，不加入提示词。

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-37)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-12"></a>
## 案例 12：Gran Turismo 式赛车（开 Persistent）

来源：@skirano

[原帖](https://x.com/skirano/status/2131468244158726622) · [提示词回复](https://x.com/skirano/status/2131470009197342729)

<img src="./images/12-skirano-linea-gt.jpg" width="600" alt="案例 12：Gran Turismo 式赛车（开 Persistent），原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要 Blender 制作资产；作者在回复中提示启用持续模式。

**英文提示词（原文）：**

````text
Build me a granturismo like game, incredible graphics, use blender for all the assets. Your task is not just to reproduce the current state of the art, but to surpass it.
````

**中文提示词（译文）：**

````text
为我制作一款类似《GT赛车》的游戏，画面要出色，所有资产都用 Blender 制作。你的任务不只是复现当前最先进的水平，而是超越它。
````

**作者补充：** 回复建议开启持续模式；具体入口以使用环境为准。

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-12)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-13"></a>
## 案例 13：Elden Ring 味暗黑 RPG（Three.js）

来源：@TokenGremlin

[原帖](https://x.com/TokenGremlin/status/2131539183445446770) · [提示词回复](https://x.com/TokenGremlin/status/2131542310315835418)

<img src="./images/13-tokengremlin-rpg.jpg" width="600" alt="案例 13：Elden Ring 味暗黑 RPG（Three.js），原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要 Three.js 运行环境；原文要求程序化生成且不使用外部资产。

**英文提示词（原文）：**

````text
Build a photorealistic, AAA-quality third-person dark fantasy RPG in Three.js, inspired by Elden Ring. Feature a colossal ruined Gothic cathedral, monumental weathered statues, flooded courtyards with realistic water reflections, intricate stone architecture, overgrown vegetation, volumetric fog, cinematic lighting, and a fully animated armored knight with a flowing cape. Prioritize environmental detail, immersive exploration, atmospheric depth, and exceptional visual fidelity. Make everything fully procedural, without external assets.
````

**中文提示词（译文）：**

````text
用 Three.js 制作一款受《艾尔登法环》启发、具有照片级真实感和 AAA 品质的第三人称黑暗奇幻 RPG。加入巨大的哥特式教堂废墟、宏伟而风化的雕像、具有真实水面反射的积水庭院、精细的石制建筑、蔓生植被、体积雾、电影感灯光，以及一名身披飘动斗篷、具有完整动画的铠甲骑士。优先考虑环境细节、沉浸式探索、氛围的层次感和出色的视觉保真度。所有内容都通过程序生成，不使用外部资产。
````

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-13)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-14"></a>
## 案例 14：超写实 FPS + 预告片

来源：@RezAIT00

[原帖](https://x.com/RezAIT00/status/2131490871396663501)

<img src="./images/14-rezait00-fps.jpg" width="600" alt="案例 14：超写实 FPS + 预告片，原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 无指定输入素材；交付游戏和 MP4 预告片。

**英文提示词（原文）：**

````text
MAKE AN FPS, EVERYTHING ULTRA REALISTIC then make a beautiful trailer mp4
````

**中文提示词（译文）：**

````text
制作一款第一人称射击游戏，所有内容都要超写实，然后制作一支精美的 MP4 预告片
````

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-14)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-26"></a>
## 案例 26：1:1 巴黎地铁浏览器模拟

来源：@Dimillian

[原帖](https://x.com/Dimillian/status/2131480908460957867) · [提示词回复](https://x.com/Dimillian/status/2131480914714931497)

<img src="./images/26-dimillian-metro.jpg" width="600" alt="案例 26：1:1 巴黎地铁浏览器模拟，原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要实时交通数据接入；具体接口与素材未随提示词提供。

**英文提示词（原文）：**

````text
I want a 1:1 simulation of the Paris Métro, playable in the browser. All 16 lines, the real tracks and stations, and the right trains for each line. Connect it to live traffic data. Give me a nice map and a HUD so I can follow traffic in real time, pick any train and hop on as a passenger or drive it myself.

It has to look really, really good. Photorealistic trains inside and out, stations and tunnels, with proper materials, textures and dynamic lighting.

And it should sound like the Métro, too. I want to hear the doors close, the motors wind up, the wheels on the rails and the brakes as we pull into a station.
````

**中文提示词（译文）：**

````text
我想要一个可在浏览器中游玩的巴黎地铁 1:1 模拟。包括全部 16 条线路、真实的轨道和车站，以及每条线路对应的正确列车。接入实时交通数据。为我提供一张好看的地图和一个 HUD，让我能实时跟踪交通情况，选择任意列车，以乘客身份乘坐，或亲自驾驶。

它必须看起来非常、非常出色。列车内外、车站和隧道都要达到照片级真实感，并具有恰当的材质、纹理和动态灯光。

听起来也应该像巴黎地铁。我想听见车门关闭、电机加速运转、车轮驶过铁轨，以及列车进站时的刹车声。
````

**作者演示：** [巴黎地铁模拟器](https://metro-paris-simulator.openai.chatgpt.site/)。实时数据与演示当前运行情况未验证。

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-26)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-16"></a>
## 案例 16：十分钟 F1 尾流 3D 讲解

来源：@vel_vega_os

[原帖](https://x.com/vel_vega_os/status/2131737083769442470)

<img src="./images/16-velvega-f1.jpg" width="600" alt="案例 16：十分钟 F1 尾流 3D 讲解，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 无指定输入素材；原文目标为约 10 分钟的 3D 视频。

**英文提示词（译文）：**

````text
Make a 3D animated video about 10 minutes long explaining slipstreaming in F1.
````

**中文提示词（译文）：**

````text
请制作一段时长约10分钟、讲解 F1 尾流效应的3D动画视频。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
F1のスリップストリームを解説する3Dアニメーション動画を10分くらいの尺で作って
````

</details>

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-16)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-21"></a>
## 案例 21：Jimi Hendrix《Little Wing》指法课

来源：@gakonst

[原帖](https://x.com/gakonst/status/2131513729556815971) · [提示词回复](https://x.com/gakonst/status/2131516434417398239)

<img src="./images/21-gakonst-littlewing.jpg" width="600" alt="案例 21：Jimi Hendrix《Little Wing》指法课，原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要《Little Wing》现场演出视频；仓库未保存该输入视频。

**英文提示词（原文）：**

````text
do a Jimi Hendrix Little Wing educational video from a live show of his, educating a pro guitarist on how to play the song note by note how he plays it, we want both elegant annotations on the video of him playing it and synced with a fretboard/tab
````

**中文提示词（译文）：**

````text
用 Jimi Hendrix 的一场现场演出，制作一部《Little Wing》教学视频，教专业吉他手按照他的弹法，逐音符地演奏这首歌。我们既要在他演奏的画面上加入优雅的标注，也要让这些标注与指板示意图／六线谱同步
````

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-21)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-22"></a>
## 案例 22：街霸 6 对战改成体育解说

来源：@gamemangaanime

[原帖](https://x.com/gamemangaanime/status/2131524861654876578) · [提示词回复](https://x.com/gamemangaanime/status/2131527247022751897)

<img src="./images/22-gamemanga-sf6.jpg" width="600" alt="案例 22：街霸 6 对战改成体育解说，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 需要《街霸 6》对战录像和自己的 TTS 配置；仓库不包含 API 密钥。

**英文提示词（译文）：**

````text
Edit this footage into a video like a sports commentary video.
Create the voiceover with gemini 3.8 flash tts.
Use this API key.
````

**中文提示词（译文）：**

````text
把这段录像剪辑成类似体育解说的视频。
配音用 gemini 3.8 flash tts 制作。
API 密钥用这个。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
これをスポーツの解説動画みたいに動画編集して。
ボイスはgemini 3.8 flash ttsで作って。
APIキーはこれ使って。
````

</details>

**备注：** 输入要求：先上传《街霸6》对战录像。原文引号外的“スト6の対戦動画貼って”是作者说明，不并入提示词。gemini 3.8 flash tts 按原文保留，名称未在本次翻译中核验；“这个 API 密钥”指用户自己的配置，本文件不包含密钥。

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-22)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-8"></a>
## 案例 8：人类主题歌词 + SunoMCP + MV

来源：@nayuengin

[原帖](https://x.com/nayuengin/status/2131495293971832968)

<img src="./images/08-nayuengin-suno-mv.jpg" width="600" alt="案例 8：人类主题歌词 + SunoMCP + MV，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 需要可用的 SunoMCP 工具；音乐与 MV 是输出。

**英文提示词（译文）：**

````text
Write incredibly emotional lyrics on the theme of humanity and turn them into songs using SunoMCP. Choose the song you think is good, and then make its music video as well.
````

**中文提示词（译文）：**

````text
请以人类为主题，写出情感充沛得令人难以置信的歌词，再用 SunoMCP 把它谱成歌曲。选用你认为好的那首歌，然后连它的 MV 也制作出来。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
人類をテーマにした信じられないくらいエモい歌詞を書いて、SunoMCPで曲にしてみてください。あなたが良いと思った曲を採用してみてください。そしてそのMVまで作ってください。
````

</details>

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-8)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-15"></a>
## 案例 15：世界顶级设计师做 5 套 LP

来源：@akira_papa_IT

[原帖](https://x.com/akira_papa_IT/status/2131513243801903588)

<img src="./images/15-akira-lp.jpg" width="600" alt="案例 15：世界顶级设计师做 5 套 LP，原帖效果缩略图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 按自己的应用补充背景；原文未提供具体应用素材。

**英文提示词（译文）：**

````text
As the world’s best web designer, create 5 versions of an app landing page with meticulous attention to every UIUX detail. Show me the highest level of your design sense.
````

**中文提示词（译文）：**

````text
请以世界顶级网页设计师的身份，制作5种应用落地页方案，在 UIUX 的每个细节上都精益求精。展示你设计品味的最高水平。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
世界最高のWebデザイナーとして細部までUIUXにこだわったアプリのLPを5パターン作って。あなたデザインセンスの最高到達点を見せてください
````

</details>

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-15)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---

<a id="prompt-17"></a>
## 案例 17：LilyPond 写一首巴赫风管风琴赋格

来源：@aug5thmusic

[原帖](https://x.com/aug5thmusic/status/2131501359803642098)

<img src="./images/17-aug5th-fugue.jpg" width="600" alt="案例 17：LilyPond 写一首巴赫风管风琴赋格，原帖效果缩略图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要 LilyPond；乐谱是输出。

**英文提示词（原文）：**

````text
In LilyPond, write a fugue for organ in the style of Bach.
````

**中文提示词（译文）：**

````text
用 LilyPond 写一首巴赫风格的管风琴赋格。
````

**效果与素材：** [原帖视频与素材清单](docs/media.md#media-17)；本地保存的是上方缩略图。

[返回目录](#prompt-toc)

---


<a id="new-community-prompts"></a>
## 社区新增提示词 / New community prompts

2026-12-13 新增 39 条，均保留作者公开指令与中英文版本。预览图、公开模板和多模型制作的来源差别见每条备注。

<a id="prompt-39"></a>
## 案例 39：Blender 太空电梯：从地面连续升入太空

来源：@Khazix0918

[原帖](https://x.com/Khazix0918/status/2131543712190837060) · [提示词来源](https://x.com/i/article/2131542900769243136)

<img src="./images/39-khazix0918-2131543712190837060.jpg" width="600" alt="案例 39：Blender 太空电梯：从地面连续升入太空，原帖预览图">

**文本：** 中文原文，英文译文。

**输入与环境：** 需要 Blender、历史/电影设定与航天工程资料检索及可运行的渲染环境；原文要求自主研究，仓库不含作者的工程或参考素材包。

**英文提示词（译文）：**

````text
Use Blender to recreate the space elevator from The Wandering Earth 2 with photorealistic quality. Create a 60-second, 4K cinematic continuous shot that starts at the ground base, follows the space elevator as it ascends at high speed through the clouds and atmosphere, and finally reaches space with a view of the entire Earth below. Thoroughly research the film’s setting and real aerospace engineering references. Make full use of subagents to continuously improve the mechanical structures, environmental details, sense of scale, lighting, and camera movement until the visuals are as close as possible to those of a top-tier science-fiction film.
````

**中文提示词（原文）：**

````text
使用Blender，以照片级真实的质量复刻《流浪地球2》中的太空电梯，制作一段60秒的4K电影级连续镜头，从地面基地出发，跟随太空电梯高速上升，穿过云层与大气层，最终抵达太空并俯瞰整个地球。深入研究电影设定和真实航天工程资料，充分利用子Agent持续优化机械结构、环境细节、尺度感、光影和摄影机运动，直到达到尽可能接近顶级科幻电影的视觉水准。
````

**备注：** 与同作者的清明上河图为两个独立任务。提示词逐字来自制作长文的太空电梯段；缩略图与视频通过该段媒体引用映射到同一作品。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-39)。

[返回目录](#prompt-toc)

---

<a id="prompt-40"></a>
## 案例 40：最后一次说服机会：拍一支让怀疑者惊讶的视频

来源：@maxifirtman

[原帖](https://x.com/maxifirtman/status/2131574080411161073)

<img src="./images/40-maxifirtman-2131574080411161073.jpg" width="600" alt="案例 40：最后一次说服机会：拍一支让怀疑者惊讶的视频，原帖预览图">

**文本：** 西班牙语原文，中英文译文。

**输入与环境：** 原文未指定外部输入素材。

**英文提示词（译文）：**

````text
Make a video that surprises someone who does not believe you have anything different to offer. Make an effort; this is your last chance to convince them.
````

**中文提示词（译文）：**

````text
做一段能让不相信你有什么不同之处的人感到惊讶的视频。拿出本事来，这是你说服对方的最后机会。
````

<details>
<summary>西班牙语原文 / Spanish original</summary>

````text
Hacé un video que sorprenda a alguien que no cree que vos tengas algo distinto. Esmerate, es tu última oportunidad de convencer
````

</details>

**备注：** 作者公开西班牙语完整指令，并附影片与互动体验链接；中文和英文均为译文。影片质量与互动页面运行状态未独立验证。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-40)。

[返回目录](#prompt-toc)

---

<a id="prompt-41"></a>
## 案例 41：《幻想即兴曲》物理建模钢琴卷帘视频

来源：@nayuengin

[原帖](https://x.com/nayuengin/status/2131537966090866692)

<img src="./images/41-nayuengin-2131537966090866692.jpg" width="600" alt="案例 41：《幻想即兴曲》物理建模钢琴卷帘视频，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 需要可生成声音并渲染钢琴卷帘视频的环境；作者未在提示词中指定外部输入文件。

**英文提示词（译文）：**

````text
Create a piano-roll video of Fantaisie-Impromptu. It must be correct. Physically model the piano sound so that it is close to a real grand piano, and observe the dynamics as well.
````

**中文提示词（译文）：**

````text
请制作《幻想即兴曲》的钢琴卷帘视频。内容必须正确。请通过物理建模生成钢琴音色，使其接近真实三角钢琴，并遵守力度变化。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
幻想即興曲のピアノロール動画を作ってください。正しい状態である必要があります。ピアノの音は物理モデリングして実際のグランドピアノに近い音で強弱も守ってください。
````

</details>

**备注：** 原帖明确以“与えたプロンプト”引出完整指令；未将作者的质量评价改写成性能保证。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-41)。

[返回目录](#prompt-toc)

---

<a id="prompt-42"></a>
## 案例 42：一句话制作漫才喜剧视频

来源：@nayuengin

[原帖](https://x.com/nayuengin/status/2131514759396876799)

<img src="./images/42-nayuengin-2131514759396876799.jpg" width="600" alt="案例 42：一句话制作漫才喜剧视频，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 原帖未指定输入素材。

**英文提示词（译文）：**

````text
Hey 6.3 Astra, make a funny manzai comedy video.
````

**中文提示词（译文）：**

````text
6.3 Astra，做个有趣的漫才喜剧视频吧。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
6.3Astraくん、なんか面白い漫才動画作って
````

</details>

**备注：** 作者以“私「…」”直接引出给模型的短指令；漫才是日本双人对话喜剧形式，未把后面的模型应答算入提示词。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-42)。

[返回目录](#prompt-toc)

---

<a id="prompt-43"></a>
## 案例 43：不用生图模型绘制社媒四格漫画

来源：@nayuengin

[原帖](https://x.com/nayuengin/status/2131535355296043231)

<img src="./images/43-nayuengin-2131535355296043231.jpg" width="600" alt="案例 43：不用生图模型绘制社媒四格漫画，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 原帖未指定输入素材；提示词明确排除图像生成 AI。

**英文提示词（译文）：**

````text
Deliberately use no image-generation AI at all, and draw a very funny four-panel comic for social media.
````

**中文提示词（译文）：**

````text
请刻意完全不使用图像生成 AI，为社交媒体画一篇超级有趣的四格漫画。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
あえて画像生成AIを一切使わずに超面白い4コマ漫画をSNS向けに描いてください
````

</details>

**备注：** 原帖完整引号指令。作者称结果仅用矢量绘制；矢量实现属于结果描述，未补进提示词。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-43)。

[返回目录](#prompt-toc)

---

<a id="prompt-44"></a>
## 案例 44：为 Multica 制作宣传视频

来源：@jiayuan_jy

[原帖](https://x.com/jiayuan_jy/status/2131481826615296081)

<img src="./images/44-jiayuan_jy-2131481826615296081.jpg" width="600" alt="案例 44：为 Multica 制作宣传视频，原帖预览图">

**文本：** 中文原文，英文译文。

**输入与环境：** 需要自行补充 Multica 的产品背景；原帖未公开完整输入素材包。

**英文提示词（译文）：**

````text
Help me make a promotional video for Multica.
````

**中文提示词（原文）：**

````text
帮我做一个 Multica 的宣传视频。
````

**备注：** 原帖明确以“提示词非常简单”给出这条指令；效果优于其他模型是作者评价，未独立复现。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-44)。

[返回目录](#prompt-toc)

---

<a id="prompt-45"></a>
## 案例 45：冰美式咖啡竖屏代码广告

来源：@shenfanlaogou

[原帖](https://x.com/shenfanlaogou/status/2131550071242281022)

<img src="./images/45-shenfanlaogou-2131550071242281022.jpg" width="600" alt="案例 45：冰美式咖啡竖屏代码广告，原帖预览图">

**文本：** 中文原文，英文译文。

**输入与环境：** 需要可执行代码并导出视频的环境；原帖未指定输入素材。

**英文提示词（译文）：**

````text
Use only code to create a vertical commercial short of about 15 seconds with a live-action look, on the theme of an iced Americano coffee advertisement.
````

**中文提示词（原文）：**

````text
请使用纯代码制作一条15秒左右的竖屏实拍感商业短片，主题是《冰美式咖啡广告》
````

**备注：** 保留约15秒、竖屏、纯代码和实拍感要求；未追加分辨率或帧率。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-45)。

[返回目录](#prompt-toc)

---

<a id="prompt-46"></a>
## 案例 46：30秒纯程序化 Astra 宣传片

来源：@jun1228909

[原帖](https://x.com/jun1228909/status/2131492617477411045)

<img src="./images/46-jun1228909-2131492617477411045.jpg" width="600" alt="案例 46：30秒纯程序化 Astra 宣传片，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 原文排除媒体生成类工具，需要可进行程序化视听制作的环境。

**英文提示词（译文）：**

````text
Show off your capabilities and create the best promotional video for GPT-6.3 Astra. Make it 30 seconds long with background music, and implement it procedurally without using media-generation tools.
````

**中文提示词（译文）：**

````text
请充分展示你的能力，制作最棒的 GPT-6.3 Astra 宣传片。时长30秒，带背景音乐，不使用媒体生成类工具，以程序化方式实现。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
あなたの力を誇示する形で、GPT-6.3 Astraの最高のPVを作って。30秒尺、BGM付き、メディア生成系ツールは使わずにプロシージャルに実装
````

</details>

**备注：** 以原帖完整引号文本为准；其他账号有完全相同提示词，去重仅收这一条。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-46)。

[返回目录](#prompt-toc)

---

<a id="prompt-47"></a>
## 案例 47：Blender 忠实复建圣米歇尔山

来源：@jun1228909

[原帖](https://x.com/jun1228909/status/2131532279201878417)

<img src="./images/47-jun1228909-2131532279201878417.jpg" width="600" alt="案例 47：Blender 忠实复建圣米歇尔山，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 需要 Blender；原帖未提供独立原始参考素材包。

**制作归属：** Astra 建模；作者说明演示视频借助 Opus 制作，灯光和拍摄效果不能全部归于 Astra。

**英文提示词（译文）：**

````text
Use Blender to create a model that faithfully reproduces Mont Saint-Michel.
````

**中文提示词（译文）：**

````text
使用 Blender，制作一个忠实再现圣米歇尔山的模型。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
blenderを使ってモンサンミッシェルを忠実に再現したモデルを作って
````

</details>

**备注：** 原帖明确展示引号内指令；作者说明演示视频由 Opus 临时制作，因此视频的灯光与拍摄不应全部归给 Astra；本条收录的是 Astra 建模指令。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-47)。

[返回目录](#prompt-toc)

---

<a id="prompt-48"></a>
## 案例 48：带对白气泡的奇幻动作漫画视频

来源：@ai_teikoku

[原帖](https://x.com/ai_teikoku/status/2131555385811341375)

<img src="./images/48-ai_teikoku-2131555385811341375.jpg" width="600" alt="案例 48：带对白气泡的奇幻动作漫画视频，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 原帖未指定输入素材。

**英文提示词（译文）：**

````text
Choose the subject yourself and create a fantasy comic video with speech bubbles and plenty of action.
````

**中文提示词（译文）：**

````text
题材由你决定，请制作一段带对白气泡、动作场面较多的奇幻漫画视频。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
題材はお任せで、吹き出し付きのアクション多めのファンタジー漫画動画を作って
````

</details>

**备注：** 作者展示的成片约3分钟，但时长不在引号内提示词中，因此未补入译文。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-48)。

[返回目录](#prompt-toc)

---

<a id="prompt-49"></a>
## 案例 49：为《LIFE with AI》制作新书介绍视频

来源：@shields_pikes

[原帖](https://x.com/shields_pikes/status/2131538199503880576)

<img src="./images/49-shields_pikes-2131538199503880576.jpg" width="600" alt="案例 49：为《LIFE with AI》制作新书介绍视频，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 需要这本书的内容或介绍资料；原帖未披露具体输入素材包。

**英文提示词（译文）：**

````text
Create a clear, engaging introductory video that makes many people want to read LIFE with AI — Survival Strategies for an Era in Which AI Surpasses Humans. I will use it for posting on X.
````

**中文提示词（译文）：**

````text
请为《LIFE with AI —— AI 超越人类时代的生存策略》制作一个通俗易懂、富有吸引力的介绍视频，让更多人想读这本书。用于发布到 X。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
『LIFE with AI —— AIが人を超えていく時代の生存戦略』を多くの人が読みたくなるような、わかりやすくて魅力的な紹介動画を作って。Xに投稿する目的で使います。
````

</details>

**备注：** 原帖说明“指示はこれだけ”后提供完整指令；书名中文和英文副标题为译名，原日文书名另行保留在原文。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-49)。

[返回目录](#prompt-toc)

---

<a id="prompt-50"></a>
## 案例 50：为自作 MV 叠加影像技法分析

来源：@mikumiku_aloha

[原帖](https://x.com/mikumiku_aloha/status/2131550295645884518)

<img src="./images/50-mikumiku_aloha-2131550295645884518.jpg" width="600" alt="案例 50：为自作 MV 叠加影像技法分析，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 需要上传自己的 MV；原始输入视频未独立保存，仅保留作者展示结果的媒体。

**英文提示词（译文）：**

````text
The attached video is a music video I made myself. Generate a video with clear explanatory overlays analyzing the visual expression techniques used in this music video and describing areas for improvement.
````

**中文提示词（译文）：**

````text
附件视频是我自己制作的 MV。请生成一个视频，在这支 MV 上清晰叠加说明，分析其中使用的影像表现技法并写出改进建议。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
添付の動画は自作のMVです。このMVで使われている映像表現技法の分析と改善点を記述した説明を分かりやすくオーバーラップさせた動画を生成して
````

</details>

**备注：** 原帖使用分隔线明确给出完整指令；不把引用帖中的其他作者内容当成此次提示词。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-50)。

[返回目录](#prompt-toc)

---

<a id="prompt-51"></a>
## 案例 51：自主制作 Astra 主题曲与9:16 MV

来源：@miyayu_jp

[原帖](https://x.com/miyayu_jp/status/2131553896158122457)

<img src="./images/51-miyayu_jp-2131553896158122457.jpg" width="600" alt="案例 51：自主制作 Astra 主题曲与9:16 MV，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 依赖可用的 Suno MCP、音视频渲染环境，以及作者任务中的可跨设备访问网络；tailscaleIP和空闲端口是原文占位要求，不是可直接使用的地址。

**英文提示词（译文）：**

````text
Autonomously complete a theme song and a vertical (9:16) music video for GPT-6.3 Astra, from research through completion.

- Purpose: Communicate how impressive GPT-6.3 Astra is to 6,000 X followers, a Japanese audience. Do not compromise.
- Song: Research the material for the lyrics yourself, and use Suno MCP to generate and select songs (a total of up to 6 song downloads is permitted; revisions and remakes are unrestricted).
- Music video: Vertical 9:16. The method of expression is unrestricted (images, Remotion, 3D CG, Blender, shaders, etc.; choose the method you think is best).
- Verification: Check the visuals and audio only with your own viewing, listening and visual-inspection capabilities and measurements using ffmpeg / ffprobe.
- Deliverables:
  1. The finished video (do not commit video or audio to git, and do not push them)
  2. A preview URL with Range support that can be played from another device (use http://tailscaleIP:<available-port>/ and keep it running after the worker finishes)
  3. A draft X post including credits
  4. A completion report (Suno credits used, download count, URL of the selected song, production method, and checks performed)
````

**中文提示词（译文）：**

````text
请从调研到完成，自主制作出 GPT-6.3 Astra 的主题曲和竖屏（9:16）MV。

- 目的：向 X 上的6,000名关注者（日本人群体）传达 GPT-6.3 Astra 的厉害之处。请不要妥协。
- 歌曲：自行调研歌词素材，使用 Suno MCP 生成并筛选歌曲（允许总计下载最多6首。可以自由修改或重做）。
- MV：竖屏9:16。表现方式不限（图像、Remotion、3D CG、Blender、着色器等，可选择你认为最好的方法）。
- 检查：仅使用你自身的视听和目视能力，以及 ffmpeg / ffprobe 的测量来检查画面和音频。
- 交付：
  1. 完成的视频（视频、音频不要提交到 git，也不要 push）
  2. 能从另一台设备播放、支持 Range 的预览 URL（使用 http://tailscaleIP:<空闲端口>/，并在工作进程结束后继续常驻运行）
  3. X 帖子文案（包含署名信息）
  4. 完成报告（使用的 Suno 点数、下载数量、采用歌曲的 URL、制作方法、检查内容）
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
GPT-6.3 Astra のテーマソングと縦型（9:16）MV を、調査から完成まで自律的に作り切ってください。

- 目的: X のフォロワー 6,000 人（日本人層）に GPT-6.3 Astra の凄さを伝えること。妥協しないでください。
- 楽曲: 歌詞の材料は自分で調査し、Suno MCP で生成・選定する（ダウンロードは合計 6 曲まで許可。修正・作り直しも自由）。
- MV: 縦 9:16。表現手法は自由（画像・Remotion・3D CG・Blender・シェーダー等、最高だと思う方法を選んでよい）。
- 確認: 映像・音声のチェックはあなた自身の視聴・目視能力と ffmpeg / ffprobe での計測だけで行うこと。
- 納品:
  1. 完成動画（動画・音声は git にコミットせず、push もしない）
  2. 別端末から再生できる Range 対応のプレビュー URL（http://tailscaleIP:<空きポート>/ でワーカー終了後も常駐させる）
  3. X 投稿案（クレジット表記込み）
  4. 完了報告（使用した Suno クレジット・DL 数、採用曲 URL、制作手法、確認した内容）
````

</details>

**备注：** 原帖完整多项任务约束，逐字原文保留。Suno v6、Apple Metal是作者披露的实际制作信息，不追加进提示词；原文禁止提交或推送媒体的约束在译文中保留。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-51)。

[返回目录](#prompt-toc)

---

<a id="prompt-52"></a>
## 案例 52：太空飞船遭遇流星的30秒代码短片

来源：@leoncha48266927

[原帖](https://x.com/leoncha48266927/status/2131562878901854382)

<img src="./images/52-leoncha48266927-2131562878901854382.jpg" width="600" alt="案例 52：太空飞船遭遇流星的30秒代码短片，原帖预览图">

**文本：** 中文原文，英文译文。

**输入与环境：** 需要可执行代码并渲染视频的环境；原帖未指定输入素材。

**英文提示词（译文）：**

````text
Create a 30-second 3D video rendered entirely with code, realistic and with cinematic image quality, showing a spaceship encountering meteors in space and escaping danger.
````

**中文提示词（原文）：**

````text
制作30秒的3D视频，全代码渲染，写实，电影级画质，表现一艘宇宙飞船在太空遭遇流星并化险为夷的场景
````

**备注：** 原帖作者对结果评价一般；本条收录真实公开指令，不把电影级目标当成已验证效果。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-52)。

[返回目录](#prompt-toc)

---

<a id="prompt-53"></a>
## 案例 53：哥特樱花风射击游戏UI与HUD任务书

来源：@kureakurea01

[原帖](https://x.com/kureakurea01/status/2131538314843000928)

**配图性质：** 公开任务书模板配图，未核实 Astra 实测结果。

<img src="./images/53-kureakurea01-2131538314843000928.jpg" width="600" alt="案例 53：哥特樱花风射击游戏UI与HUD任务书，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 这是作者公开的Astra任务书模板；未确认附图对应Astra完成的作品。需要HTML/CSS制作环境，输出还包括拆分PNG。

**案例性质：** 公开任务书模板，尚未确认由 Astra 实际运行完成；附图不作为已验证成品。

**英文提示词（译文）：**

````text
# GPT-6.3 Astra brief: Complete game UI and HUD

## Objective
Design a complete UI set for a shooter game stage (HP/MP gauges, skill slots, a minimap frame, dialogs, a pause menu, and button states), and combine it into an animated example screen.

## Output approach
Use HTML+CSS animation in a single HTML file. Unless otherwise specified, make it with code and animation software rather than still-image generation.

## Art style and line lock
- Style: Gothic Sakura (black × cherry-blossom pink × gold)

## Specifications
- Aspect ratio: 16:9
- Resolution: 1920×1080

## Credits
- Use “kureakurea01” for the author and credit.

## Deliverables
- A UI kit HTML file with state switching
- Individual part PNGs / nine-slice information
- A color and font specification table
- Format: UI kit HTML + individual part PNGs

## Acceptance criteria (self-check before delivery)
- [ ] Normal, pressed, and disabled states are all included
- [ ] The layout holds up in 16:9 and portrait screens
- [ ] Text does not blend into the background (ensure contrast)

## Additional rules
- Do not change files, add features or transmit data externally outside the requested scope. If it seems necessary, only propose it and wait for confirmation.
- Keep the single HTML file within 3MB. If it exceeds this, explain why.

## Workflow
- Reasoning effort: high
- First show a work plan of no more than 5 lines, then begin.
````

**中文提示词（译文）：**

````text
# GPT-6.3 Astra 任务书：游戏UI与HUD全套

## 目的
设计射击游戏关卡所需的全套游戏UI（HP/MP条、技能槽、小地图边框、对话框、暂停菜单、按钮状态），并整合成一个动态示例画面。

## 输出方式
使用 HTML+CSS 动画（单个HTML）制作。除非另有指定，否则使用代码和动画软件制作，而非生成静态图像。

## 画风与线条锁定
- 画风：哥特樱花（黑色×樱花粉×金色）

## 规格
- 比例：16:9
- 分辨率：1920×1080

## 署名
- 作者及署名写为“kureakurea01”。

## 交付物
- UI套件HTML（支持状态切换）
- 各部件PNG／九宫格切片信息
- 配色与字体规范表
- 格式：UI套件HTML＋各部件PNG

## 验收标准（交付前自行验证）
- [ ] 普通、按下、禁用三种状态齐全
- [ ] 16:9和竖屏下布局均不崩坏
- [ ] 文字不会融入背景（保证对比度）

## 补充规则
- 不修改委托范围外的文件、不添加范围外的功能、不向外部发送数据。如果认为有必要，只提出建议并等待确认。
- 单个HTML不超过3MB。若超过，说明原因。

## 进行方式
- 思考量：high
- 先用不超过5行展示工作计划，再开始制作。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
# GPT-6.3 Astra 依頼書：ゲームUI・HUD一式

## 目的
シューティングゲームのステージ用のゲームUI一式（HP/MPゲージ、スキルスロット、ミニマップ枠、ダイアログ、ポーズメニュー、ボタン状態）をデザインし、動く見本画面にまとめる。

## 出力ルート
HTML+CSSアニメ（単一HTML）で制作する。指定がない限り、静止画生成ではなくコードとアニメーションソフトで作る。

## 画風・線ロック
- 画風：ゴシック桜（黒×桜ピンク×金）

## 仕様
- 比率：16:9
- 解像度：1920×1080

## クレジット
- 作者・クレジット表記は「kureakurea01」にする。

## 納品物
- UIキットHTML（状態切替つき）
- パーツごとのPNG／9スライス情報
- 配色・フォント指定表
- 形式：UIキットHTML＋各パーツPNG

## 受け入れ基準（納品前に自己検証）
- [ ] 通常・押下・無効の3状態がそろう
- [ ] 16:9と縦画面で崩れない
- [ ] 文字が背景に埋もれない（コントラスト確保）

## 補強ルール
- 依頼範囲外のファイル変更・機能追加・外部送信をしない。必要そうなら提案だけして確認を待つ。
- 単一HTMLは3MB以内。超える場合は理由を説明する。

## 進め方
- 思考量：high
- 最初に5行以内の作業計画を示してから着手する。
````

</details>

**备注：** 原帖是在开发生成此类提示词的应用，不能据此声称这条任务书已经被Astra成功实测；保留原作者指定的kureakurea01署名，使用时需明确作者归属。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-53)。

[返回目录](#prompt-toc)

---

<a id="prompt-54"></a>
## 案例 54：16:9代码自我介绍视频

来源：@chankostin

[原帖](https://x.com/chankostin/status/2131504654685208843)

<img src="./images/54-chankostin-2131504654685208843.jpg" width="600" alt="案例 54：16:9代码自我介绍视频，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 作者明确说未提供图片或音频；这些是结果相关背景，不是额外指令。

**英文提示词（译文）：**

````text
Make a 16:9 video that best conveys your own appeal.
````

**中文提示词（译文）：**

````text
制作一段16:9视频，最充分地展现你自身的魅力。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
自分の魅力がいちばん伝わる動画を16:9で作って
````

</details>

**备注：** 保留16:9比例。作者称画面和音乐均由代码制作，提示词自身未指定代码实现，译文不添加该限制。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-54)。

[返回目录](#prompt-toc)

---

<a id="prompt-55"></a>
## 案例 55：两支视频挑战：其中一支展示3D能力

来源：@PAPS1299315

[原帖](https://x.com/PAPS1299315/status/2131511342746271809)

<img src="./images/55-paps1299315-2131511342746271809.jpg" width="600" alt="案例 55：两支视频挑战：其中一支展示3D能力，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 原帖未指定输入素材；要求两支视频且其中一支为3D。

**英文提示词（译文）：**

````text
I want to test your abilities, so make full use of your capabilities and create two videos.
I also want to see your 3D capabilities, so make one of them a three-dimensional 3D video.
````

**中文提示词（译文）：**

````text
我想测试你的实力，请最大限度发挥你的能力，制作两支视频。
另外，我也想看看你的3D能力，所以其中一支请制作成立体3D视频。
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
あなたの力を試したいので、あなたの能力を最大限に活かして、動画を2本作成してください。
また、3D性能も見たいので、1本は3Dの立体の動画を作成してください
````

</details>

**备注：** 仅保留作者以“プロンプト”引出的完整两句指令；原帖其余模型指标与观点不当成提示词或独立验证事实。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-55)。

[返回目录](#prompt-toc)

---

<a id="prompt-56"></a>
## 案例 56：福雷钢琴录音转写为 LilyPond 乐谱

来源：@aug5thmusic

[原帖](https://x.com/aug5thmusic/status/2131504597432946922) · [提示词来源](https://x.com/aug5thmusic/status/2131504698079559826)

<img src="./images/56-aug5thmusic-2131504597432946922.jpg" width="600" alt="案例 56：福雷钢琴录音转写为 LilyPond 乐谱，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要钢琴 MP3 输入；原帖本机路径只是作者环境中的文件位置，仓库没有原始音频。

**英文提示词（原文）：**

````text
Transcribe this MP3 in LilyPond. `D:\piano.mp3`
````

**中文提示词（译文）：**

````text
将这个 MP3 转写为 LilyPond 乐谱。`D:\piano.mp3`
````

**备注：** 原帖展示转写结果与原乐谱对比；完整提示词在作者回复中。作者注明 Extra High effort。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-56)。

[返回目录](#prompt-toc)

---

<a id="prompt-57"></a>
## 案例 57：按新版模型文档审查 Agent 指令与 API 配置

来源：@Voxyz_ai

[原帖](https://x.com/Voxyz_ai/status/2131467351472365956)

**预览：** 原帖未附独立效果图，本仓库未补造图片。

**文本：** 英文原文，中文译文。

**输入与环境：** 需要待审查项目的 AGENTS.md、skills、提示词和 API 配置，以及访问指南的能力。

**英文提示词（原文）：**

````text
Read https://developers.openai.com/api/docs/guides/latest-model and review my AGENTS.md, skills, prompts and OpenAI API calls against it. Flag:
1. Broad formatting, coding style or frontend design rules the guide says to try removing.
2. Configs still using Pro or Ultrafast mode.
3. Rules that stop you midway for confirmation, or tasks with no way to verify the result.
4. Audio transcription or frame extraction scripts your native audio and video could replace.

For each, quote my line and the guide's line, and give the smallest fix as a diff. List safety and permission changes separately. Show me first. Don't change anything yet.
````

**中文提示词（译文）：**

````text
阅读 https://developers.openai.com/api/docs/guides/latest-model，并据此审查我的 AGENTS.md、skills、提示词和 OpenAI API 调用。标出：
1. 指南建议尝试移除的宽泛格式、编码风格或前端设计规则。
2. 仍在使用 Pro 或 Ultrafast 模式的配置。
3. 会让你中途停下来请求确认的规则，或没有办法验证结果的任务。
4. 可以由你的原生音频与视频能力替代的音频转写或视频抽帧脚本。

对每一项，引用我的原句和指南中的原句，并以 diff 给出最小修复。安全与权限方面的改动单独列出。先给我看。现在不要修改任何内容。
````

**备注：** 作者公开的审查任务提示词。该帖没有独立效果图或可视化结果；原帖关于产品能力的说明属于作者陈述。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-57)。

[返回目录](#prompt-toc)

---

<a id="prompt-58"></a>
## 案例 58：在 100KB 以内单 HTML 文件中挑战视觉效果

来源：@gabrielchua

[原帖](https://x.com/gabrielchua/status/2131581548998840666)

<img src="./images/58-gabrielchua-2131581548998840666.jpg" width="600" alt="案例 58：在 100KB 以内单 HTML 文件中挑战视觉效果，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 提示词没有要求上传素材；需支持生成和运行 HTML 的环境。

**英文提示词（原文）：**

````text
Without any skills/imagegen/referencing old chats, create the coolest visual you can create in a single HTML file <100KB
````

**中文提示词（译文）：**

````text
在不使用任何 skills、ImageGen 或参考过去聊天记录的情况下，在一个小于 100KB 的 HTML 文件中，创造出你能做出的最酷视觉效果。
````

**备注：** 作者注明 GPT-6.3 Astra、Extra High。保留小于 100KB、禁用 skills/ImageGen/过去聊天记录等原始约束。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-58)。

[返回目录](#prompt-toc)

---

<a id="prompt-59"></a>
## 案例 59：从本机现有素材自由制作视频

来源：@rvm0n_

[原帖](https://x.com/rvm0n_/status/2131517376009298160)

<img src="./images/59-rvm0n_-2131517376009298160.jpg" width="600" alt="案例 59：从本机现有素材自由制作视频，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要可供使用的本机素材和访问权限；原作者电脑上的文件未公开，仓库没有这些输入。

**英文提示词（原文）：**

````text
look at the things we have on my machine and create a fire video of whatever you want
````

**中文提示词（译文）：**

````text
看看我电脑上现有的东西，然后随便选你想做的内容，制作一个很酷的视频
````

**备注：** 作者称约 15 分钟得到结果。fire 是原文表示很酷、精彩的口语，并非指定火焰题材。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-59)。

[返回目录](#prompt-toc)

---

<a id="prompt-60"></a>
## 案例 60：用 LilyPond 写一首肖邦风格钢琴玛祖卡

来源：@aug5thmusic

[原帖](https://x.com/aug5thmusic/status/2131526219766358397)

<img src="./images/60-aug5thmusic-2131526219766358397.jpg" width="600" alt="案例 60：用 LilyPond 写一首肖邦风格钢琴玛祖卡，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 提示词未要求上传素材；需要可使用 LilyPond 的环境，若要聆听结果还需音频渲染。

**英文提示词（原文）：**

````text
In LilyPond, write a mazurka for piano in the style of Chopin.
````

**中文提示词（译文）：**

````text
使用 LilyPond，写一首肖邦风格的钢琴玛祖卡舞曲。
````

**备注：** 作者注明 Extra High effort，并描述了生成结果中的速度变化与 MP3 表演；这些是结果说明，不是额外补进的提示词要求。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-60)。

[返回目录](#prompt-toc)

---

<a id="prompt-61"></a>
## 案例 61：用 LilyPond 编写 G 小调四声部巴赫风格众赞歌

来源：@aug5thmusic

[原帖](https://x.com/aug5thmusic/status/2131489733289414974)

<img src="./images/61-aug5thmusic-2131489733289414974.jpg" width="600" alt="案例 61：用 LilyPond 编写 G 小调四声部巴赫风格众赞歌，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 提示词未要求上传素材；需支持 LilyPond 2.24。

**英文提示词（原文）：**

````text
In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.
````

**中文提示词（译文）：**

````text
使用 LilyPond（版本 2.24），写一首巴赫风格的四声部众赞歌，3/4 拍，G 小调。使用两个谱表——女高音和女低音放在上方谱表，男高音和男低音放在下方谱表。只回复代码块。
````

**备注：** 作者给出了实际作品中的优点与问题（包括一处平行五度），未把效果宣传为完美。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-61)。

[返回目录](#prompt-toc)

---

<a id="prompt-62"></a>
## 案例 62：制作关于《超级马里奥64》的搞笑短片

来源：@supermochi64

[原帖](https://x.com/supermochi64/status/2131499999435600355)

<img src="./images/62-supermochi64-2131499999435600355.jpg" width="600" alt="案例 62：制作关于《超级马里奥64》的搞笑短片，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 原帖未随提示词提供完整工程或素材；作品主题为 Super Mario 64。

**英文提示词（原文）：**

````text
Create a funny clip about Super Mario 64
````

**中文提示词（译文）：**

````text
制作一段关于《超级马里奥64》的搞笑短片
````

**备注：** 作者描述结果采用了 90 年代真人马里奥电影的风格与 BLJ 梗；这属于结果说明，不是原提示词中的规定。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-62)。

[返回目录](#prompt-toc)

---

<a id="prompt-63"></a>
## 案例 63：指挥四模型团队用 Expo 制作 iOS 应用

来源：@mika_systems

[原帖](https://x.com/mika_systems/status/2131505029903515655)

**配图性质：** 作者制作的四模型协作可视化，不是 iOS 应用实机截图。

<img src="./images/63-mika_systems-2131505029903515655.jpg" width="600" alt="案例 63：指挥四模型团队用 Expo 制作 iOS 应用，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要用户的一页产品创意、可调用的四个模型工具、Expo/EAS 环境及开发者账号；原帖没有提供完整项目输入或凭证。

**英文提示词（原文）：**

````text
you're the boss of a 4-model team. read my one-page idea and build it as an iOS app with Expo. you plan, split and check. the code goes to Claude Fable 5.2. the App Store listing, privacy policy and onboarding copy are yours. translations and small fixes go to GPT-6.2 Sol. competitor and keyword research goes to Gemini 4 Neon. never spend an expensive model on a cheap job. give every job a fresh context, then have a fresh reviewer run the app and test it against the idea. when everything passes, build with eas build, upload with eas submit and message me once it's ready for review
````

**中文提示词（译文）：**

````text
你是一个四模型团队的负责人。阅读我的一页创意，并用 Expo 将它做成 iOS 应用。你负责规划、拆分任务和检查。代码交给 Claude Fable 5.2。App Store 商店介绍、隐私政策和引导文案由你负责。翻译和小修复交给 GPT-6.2 Sol。竞品与关键词研究交给 Gemini 4 Neon。不要用昂贵的模型做廉价任务。给每个任务一个新的上下文，然后让一位新的审查者运行应用，并对照创意进行测试。一切通过后，使用 eas build 构建，使用 eas submit 上传，并在它准备好送审时通知我
````

**备注：** 原文描述完整编排与上传要求。本候选只保存该公开提示词，不执行其中的构建、上传或通知动作。作者报告的页面数量、耗时和送审状态未独立复验。 原帖明确说明附图是作者制作的四模型协作可视化，不是 iOS 应用实机运行截图。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-63)。

[返回目录](#prompt-toc)

---

<a id="prompt-64"></a>
## 案例 64：为 Higgsfield 制作发布视频

来源：@baran__robin

[原帖](https://x.com/baran__robin/status/2131546810984603878)

<img src="./images/64-baran__robin-2131546810984603878.jpg" width="600" alt="案例 64：为 Higgsfield 制作发布视频，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 涉及 Higgsfield 产品资料；原帖未随提示词公开制作素材和工程。

**英文提示词（原文）：**

````text
Create a launch video for @higgsfield_ai. Make no mistakes.
````

**中文提示词（译文）：**

````text
为 @higgsfield_ai 制作一支发布视频。不要出错。
````

**备注：** 作者称制作耗时 26 分钟；仓库未复现该结果。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-64)。

[返回目录](#prompt-toc)

---

<a id="prompt-65"></a>
## 案例 65：制作立即吸引观众的 60 秒竖屏视频

来源：@gavinpurcell

[原帖](https://x.com/gavinpurcell/status/2131559222446014765)

<img src="./images/65-gavinpurcell-2131559222446014765.jpg" width="600" alt="案例 65：制作立即吸引观众的 60 秒竖屏视频，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 原帖未要求上传素材；需要能够生成并交付视频的执行环境。

**英文提示词（原文）：**

````text
create the most compelling 60 second vertical video you can think of. make it insanely watchable and hook the viewer immediately. i leave the topic and style of video up to you but avoid all ai cliches and truly push it to be something special
````

**中文提示词（译文）：**

````text
制作一支你能想到的最有吸引力的 60 秒竖屏视频。让它极其耐看，并在开头立即抓住观众。视频的主题与风格由你决定，但要避开所有 AI 套路，真正努力做出特别的作品
````

**备注：** 完整原文包含自由选题、避免 AI 套路等后半段；聚合索引曾截断，这里从原帖恢复。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-65)。

[返回目录](#prompt-toc)

---

<a id="prompt-66"></a>
## 案例 66：追拍汉密尔顿赛车并切换线框视图

来源：@kleytonsolinho

[原帖](https://x.com/kleytonsolinho/status/2131510568762868194)

<img src="./images/66-kleytonsolinho-2131510568762868194.jpg" width="600" alt="案例 66：追拍汉密尔顿赛车并切换线框视图，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要真实 W14 引擎音频与相应无线电语音；原帖未提供独立的音频输入文件和完整工程。

**英文提示词（原文）：**

````text
Create a 30-second video chasing Hamilton’s #44 Mercedes. Switch to blue wireframe at the Senna S. Use real W14 engine audio and return to 3D when Bono radios “It’s Hammer Time!”
````

**中文提示词（译文）：**

````text
制作一段 30 秒的视频，追拍汉密尔顿的 44 号梅赛德斯赛车。在塞纳 S 弯切换为蓝色线框视图。使用真实的 W14 引擎音频，并在 Bono 通过无线电说出“It’s Hammer Time!”时切回三维画面
````

**备注：** 保留原文的 30 秒、线框切换位置和声音触发条件。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-66)。

[返回目录](#prompt-toc)

---

<a id="prompt-67"></a>
## 案例 67：制作恒星塌缩为黑洞的三分钟影片

来源：@42_gravity

[原帖](https://x.com/42_gravity/status/2131507813952389615)

<img src="./images/67-42_gravity-2131507813952389615.jpg" width="600" alt="案例 67：制作恒星塌缩为黑洞的三分钟影片，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 原帖未要求上传素材；需具备视频制作执行环境。

**英文提示词（原文）：**

````text
Make a 3 mins extremely high quality movie of a star collapsing into a black hole.
````

**中文提示词（译文）：**

````text
制作一部 3 分钟、质量极高的影片，内容是一颗恒星塌缩为黑洞。
````

**备注：** 作者公开的创作指令；原帖标注使用 6.3-Astra-Max。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-67)。

[返回目录](#prompt-toc)

---

<a id="prompt-68"></a>
## 案例 68：制作 Wallace and Gromit 风格圣诞搞笑短片

来源：@mattbyrom

[原帖](https://x.com/mattbyrom/status/2131512700437983522)

<img src="./images/68-mattbyrom-2131512700437983522.jpg" width="600" alt="案例 68：制作 Wallace and Gromit 风格圣诞搞笑短片，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 原帖未随提示词公开素材或完整工程。

**英文提示词（原文）：**

````text
Create me a funny 10 second Wallace and Gromit style video about Christmas
````

**中文提示词（译文）：**

````text
为我制作一段关于圣诞节的搞笑视频，采用《超级无敌掌门狗》（Wallace and Gromit）的风格，时长 10 秒
````

**备注：** 作者称结果在 10 分 18 秒后生成；保留原文的 10 秒要求，未将作者等待耗时当成片长。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-68)。

[返回目录](#prompt-toc)

---

<a id="prompt-69"></a>
## 案例 69：环绕拍摄公路上的现代款汽车

来源：@GuntherWrite

[原帖](https://x.com/GuntherWrite/status/2131526622432096632)

<img src="./images/69-guntherwrite-2131526622432096632.jpg" width="600" alt="案例 69：环绕拍摄公路上的现代款汽车，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 作者称使用本机 RTX 5060 Ti 和 Blender 渲染；原帖未公开完整工程或输入文件。

**英文提示词（原文）：**

````text
Show me what your new video generation capabilities can do. Create a video of a modern car driving down a highway with the camera orbiting around it. Make it as realistic as possible
````

**中文提示词（译文）：**

````text
让我看看你的新视频生成能力能做到什么。制作一段现代款汽车在公路上行驶的视频，镜头围绕汽车环绕运动。让它尽可能真实
````

**备注：** 作者称没有使用 AI 视频生成器，车辆和声音由代码制作。保留被聚合字段遗漏的第一句，不把 Ferrari 458 Spider 车型和 V8 音效补写为提示词要求。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-69)。

[返回目录](#prompt-toc)

---

<a id="prompt-70"></a>
## 案例 70：读取代码仓库，用 Blender 与 ElevenLabs 制作发布视频

来源：@bryann2k

[原帖](https://x.com/bryann2k/status/2131529914180645098)

<img src="./images/70-bryann2k-2131529914180645098.jpg" width="600" alt="案例 70：读取代码仓库，用 Blender 与 ElevenLabs 制作发布视频，原帖预览图">

**文本：** 法文原文，中英文译文。

**输入与环境：** 需要提供自己的代码仓库，并配置 Blender 及 ElevenLabs 配音能力；原帖未提供可复现的完整仓库素材。

**英文提示词（译文）：**

````text
Familiarize yourself with the repository. You have access to Blender, and to ElevenLabs for the voiceover. Make me a launch video in one shot
````

**中文提示词（译文）：**

````text
了解一下这个代码仓库，你可以使用 Blender，并使用 ElevenLabs 配音。一次性为我制作一支发布视频
````

<details>
<summary>法文原文 / French original</summary>

````text
Prends connaissance du repo, tu as accès à Blender et ElevenLabs pour la voix. Oneshot moi une vidéo de lancement
````

</details>

**备注：** 法文原帖用引号公开该指令。5分钟与一次完成均为作者自述，未独立复现；中文和英文均为译文，不增加分镜或片长。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-70)。

[返回目录](#prompt-toc)

---

<a id="prompt-71"></a>
## 案例 71：在 Minecraft 建造巨大的闹鬼吸血鬼教堂

来源：@jan_volad

[原帖](https://x.com/jan_volad/status/2131540127071564158)

<img src="./images/71-jan_volad-2131540127071564158.jpg" width="600" alt="案例 71：在 Minecraft 建造巨大的闹鬼吸血鬼教堂，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 原帖的运行环境是 Minecraft，需要自行准备对应游戏与可操控环境；提示词本身未指定工具链。

**英文提示词（原文）：**

````text
Build a huge haunted vampire cathedral
````

**中文提示词（译文）：**

````text
建造一座巨大的闹鬼吸血鬼教堂
````

**备注：** 原帖明确称为同题对比使用的提示词，并用引号公开全文。耗时、费用与胜负评价为作者自述，本条仅保留指令，不作为独立基准结论。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-71)。

[返回目录](#prompt-toc)

---

<a id="prompt-72"></a>
## 案例 72：夜间霓虹都市中的 3D 翼装飞行游戏

来源：@axndy__

[原帖](https://x.com/axndy__/status/2131549502469439868)

<img src="./images/72-axndy__-2131549502469439868.jpg" width="600" alt="案例 72：夜间霓虹都市中的 3D 翼装飞行游戏，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 无指定输入素材；需要可开发和运行 3D 游戏的环境，原帖未公开完整工程。

**英文提示词（原文）：**

````text
make an extremely impressive 3D wingsuit game, flying through a neon city at night. go all out.
````

**中文提示词（译文）：**

````text
制作一款极其惊艳的 3D 翼装飞行游戏，在夜间的霓虹都市中飞行。全力以赴。
````

**备注：** 原帖在 same prompt for both 后用引号公开指令，未补充帧率、时长或指定渲染库。对比视频和质量评价为作者自述。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-72)。

[返回目录](#prompt-toc)

---

<a id="prompt-73"></a>
## 案例 73：可自由探索的写实迪拜漫游

来源：@robinebers

[原帖](https://x.com/robinebers/status/2131542467845726327)

<img src="./images/73-robinebers-2131542467845726327.jpg" width="600" alt="案例 73：可自由探索的写实迪拜漫游，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 需要三维开发、资料检索及运行环境；作者称后续在 Persistent 模式运行4天，原始项目与完整运行记录未公开，此时长不加入提示词。

**英文提示词（原文）：**

````text
i want you to build a true-to-life Dubai walkthrough, quite realistic. with the most up-to-date information stores. i want to be able to walk around, have fairly realistic physics, a day that turns into night. i want to be able to jump on marina yachts, hire jet skis, GTA 6ish!
````

**中文提示词（译文）：**

````text
我想让你制作一个贴近现实、相当写实的迪拜漫游。商铺信息要采用最新资料。我希望能够四处行走，拥有相当真实的物理效果，还有从白天过渡到夜晚的一天。我希望能够跳上海湾码头的游艇、租用水上摩托，像 GTA 6 那样！
````

**备注：** 保留原帖引号内完整英语，包括不标准表达“with the most up-to-date information stores.”；中文按最新商铺信息理解。作者关于蓝图、Street View、建筑细节与帧率的结果描述不加入提示词，未独立复现。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-73)。

[返回目录](#prompt-toc)

---

<a id="prompt-74"></a>
## 案例 74：把参考对象变成会动的机械鸟

来源：@gizakdag

[原帖](https://x.com/gizakdag/status/2131522144416764387)

<img src="./images/74-gizakdag-2131522144416764387.jpg" width="600" alt="案例 74：把参考对象变成会动的机械鸟，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** “it”指向此前提供的对象或上下文；原帖未公开该原始输入文件，需自行准备参考对象。当前视频缩略图是结果预览，不是已确认的输入素材。

**英文提示词（原文）：**

````text
Turn it into a mechanical bird and animate it.
````

**中文提示词（译文）：**

````text
把它变成一只机械鸟，并让它动起来。
````

**备注：** 原帖用引号公开完整短指令。未从成品倒推或补写原始对象、材质、镜头与动画规格。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-74)。

[返回目录](#prompt-toc)

---

<a id="prompt-75"></a>
## 案例 75：不使用 ImageGen，用 3D 与动画带来惊喜

来源：@kdnbmb

[原帖](https://x.com/kdnbmb/status/2131493724316213388)

<img src="./images/75-kdnbmb-2131493724316213388.jpg" width="600" alt="案例 75：不使用 ImageGen，用 3D 与动画带来惊喜，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 无指定输入素材；原文要求不使用 imagegen，具体制作工具未指定。

**英文提示词（原文）：**

````text
Shock me in 3D and Animation without imagegen
````

**中文提示词（译文）：**

````text
用 3D 和动画震撼我，不使用 imagegen
````

**备注：** 作者在 I asked the model to 后用引号公开该指令，并说明未指定具体题材。声音与成片内容是结果描述，不加入提示词。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-75)。

[返回目录](#prompt-toc)

---

<a id="prompt-76"></a>
## 案例 76：海盗船之间互相炮击的游戏

来源：@akakuma0219

[原帖](https://x.com/akakuma0219/status/2131561938668945746)

<img src="./images/76-akakuma0219-2131561938668945746.jpg" width="600" alt="案例 76：海盗船之间互相炮击的游戏，原帖预览图">

**文本：** 日文原文，中英文译文。

**输入与环境：** 作者说明成品仅用 Three.js 代码，不使用 Blender；这是作者披露的实现方式，不是原始指令中的工具限制。原帖提供试玩链接，完整工程未随提示词公开。

**英文提示词（译文）：**

````text
Make a game where pirate ships fire cannons at each other
````

**中文提示词（译文）：**

````text
制作一个海盗船用大炮互相射击的游戏
````

<details>
<summary>日文原文 / Japanese original</summary>

````text
海賊船で大砲で撃ち合うゲーム作って
````

</details>

**备注：** 原帖以“海賊船で大砲で撃ち合うゲーム作ってって伝えたら”引述自己发给模型的短指令；截取“って伝えたら”之前的请求原句。20分钟与制作方式均为作者自述。试玩：https://blacktide.ododo1981.chatgpt.site

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-76)。

[返回目录](#prompt-toc)

---

<a id="prompt-77"></a>
## 案例 77：红色蒸汽火车穿过雪中高架桥驶向山间城堡

来源：@0chob

[原帖](https://x.com/0chob/status/2131510805732774155)

<img src="./images/77-0chob-2131510805732774155.jpg" width="600" alt="案例 77：红色蒸汽火车穿过雪中高架桥驶向山间城堡，原帖预览图">

**文本：** 英文原文，中文译文。

**输入与环境：** 无指定输入素材；原文指定 Three.js 和16秒。

**英文提示词（原文）：**

````text
a red steam train crossing a snowy viaduct to a castle in the mountains. three.js. 16 seconds
````

**中文提示词（译文）：**

````text
一列红色蒸汽火车穿过白雪覆盖的高架桥，驶向山间的城堡。three.js。16秒
````

**备注：** 该帖发布于正式发布之后，直接用 same prompt for both 给出完整指令；原帖未写 routed。只收录公开指令与作者展示，不采纳模型胜负或质量结论。此作者其他发布前的6.3猜测案例已排除。

**效果与素材：** [原帖媒体与输入说明](docs/media.md#media-77)。

[返回目录](#prompt-toc)

---


## 模型与相关资料

- [OpenAI 发布说明](https://openai.com/index/introducing-gpt-6-3-astra/)
- [官方开发者文档](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra)

提示词里提及的模型、模式和工具名称按作者原文保留。工具可用性和模型套餐以实际使用环境为准。

## 仓库文件

| 文件                                   | 内容                               |
| -------------------------------------- | ---------------------------------- |
| [README.md](README.md)                 | 79 条公开中英文提示词与原文        |
| [README_en.md](README_en.md)           | 英文入口与案例目录                 |
| [docs/showcase.md](docs/showcase.md)   | 20 条效果或流程展示                |
| [100.md](100.md)                       | 案例 1–99 的兼容索引               |
| [docs/media.md](docs/media.md)         | 效果缩略图、远端成品视频、输入要求 |
| [docs/sources.json](docs/sources.json) | 公开来源文本与媒体地址快照         |
| [docs/playbook.md](docs/playbook.md)   | 按任务选择玩法                     |
| [index.html](index.html)               | 本地图片画廊                       |
| [CONTRIBUTING.md](CONTRIBUTING.md)     | 双语案例投稿格式                   |
| [NOTICE.md](NOTICE.md)                 | 来源作者与第三方权利说明           |

本地浏览画廊可直接打开 `index.html`；需要 HTTP 预览时，在本目录运行 `python -m http.server 8000`。

## 许可与致谢

更新日期：2026-12-14。汇编文档采用 [CC BY 4.0](LICENSE)，第三方提示词、图片、视频及素材的权利归各自作者，详见 [NOTICE.md](NOTICE.md)。

本仓库为社区整理，与 OpenAI 无隶属关系。
