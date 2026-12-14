<a id="readme-top"></a>
# Awesome GPT-6.3 Astra Prompts

A collection of publicly shared GPT-6.3 Astra prompts, result previews and source-material references.

[Resources](docs/resources.md) · [简体中文](README.md) · [Case index](#prompt-toc) · [Showcase](docs/showcase.md) · [Media inventory](docs/media.md) · [Playbook](docs/playbook.md) · [Live gallery](https://yaolifeng0629.github.io/awesome-gpt-6.3-astra-prompts/) · [Contributing](CONTRIBUTING.md)

English and Chinese originals are labeled as such. Originals in Japanese, French, Spanish and other languages are preserved in each case’s expandable section; both the English and Chinese versions are translations. Translations change only the language and do not add instructions the creator did not publish. Credits use plain-text `Source: @handle`, with separate links to the original post and any prompt replies.

Existing cases were checked against saved snapshots. Additions were checked against original posts, articles and embedded code blocks on December 14, 2026. The [source snapshots](docs/sources.json) preserve public text and media URLs. Previews come from the source posts or articles; covers, workflow screenshots and input references are labeled separately. Public task templates and demonstrations involving other models are identified in their entries. Results have not been individually reproduced in this repository. Output videos, input references and required environments are listed separately. Later changes to the original posts and remote-video playback have not been checked individually.

## How to use this collection

1. Choose a case from the index and copy its English or Chinese prompt.
2. Read “Inputs and environment” first, then prepare your own reference images, videos or tools.
3. Expand the original-language and multi-stage sections as needed. Case 37 uses other models for preprocessing; only its final two stages use Astra.
4. To browse results, open the [showcase](docs/showcase.md). Creator descriptions there are not presented as copyable prompts.

<a id="prompt-toc"></a>
## Case index

Existing case IDs are retained. Gaps in the numbering correspond to showcase entries, and existing anchors remain valid.

### Priority additions: 15 cases

- [Case 78: Yuanmingyuan: a 24-hour historical reconstruction with subagent realism review](#prompt-78)
- [Case 79: Chinese dreamcore: reference image to an interactive 3D scene](#prompt-79)
- [Case 80: Native audio/video: screen-recording and call-quality review template](#prompt-80)
- [Case 81: Annotated explainer: approve the timeline before rendering](#prompt-81)
- [Case 82: Hidden text in moving noise disappears when paused](#prompt-82)
- [Case 83: Interactive Christmas tree becomes a scannable QR code](#prompt-83)
- [Case 84: A performance video to guitar tablature in one short prompt](#prompt-84)
- [Case 85: Get a sharp dance performance from MikuMikuDance](#prompt-85)
- [Case 86: Interview signals: the creator’s lie-detector-style prompt](#prompt-86)
- [Case 87: Two shader prompts: a neo-Gothic city in a stormy ocean](#prompt-87)
- [Case 88: SKYRIFT: a single-HTML Three.js flight time trial](#prompt-88)
- [Case 89: Dandelion-fluff fireworks](#prompt-89)
- [Case 90: A gacha-pull animation in one short prompt](#prompt-90)
- [Case 91: An open browser-game challenge: countries as pool tables](#prompt-91)
- [Case 92: Read a rendering post, then build a surreal 5D world](#prompt-92)



### Code animation

- [Case 1: Official launch film](#prompt-1)
- [Case 3: The most AI-slop video](#prompt-3)
- [Case 5: A two-minute capability showcase](#prompt-5)
- [Case 6: A rainy futuristic city at night](#prompt-6)
- [Case 7: Stormy-sea sailboat in a single HTML file](#prompt-7)
- [Case 9: Forest drive with a custom GPU renderer](#prompt-9)
- [Case 10: Melt 200 gummy bears into one](#prompt-10)
- [Case 19: A cinematic hello to the world](#prompt-19)
- [Case 23: One-minute Astra promotional video](#prompt-23)
- [Case 25: Create something that maximizes the wow factor](#prompt-25)

### Images and 3D

- [Case 4: Anime illustration and hand-drawing timelapse](#prompt-4)
- [Case 11: Reference-driven headless Blender drone fly-through](#prompt-11)
- [Case 24: 3D animation for a dopamine-seeking audience](#prompt-24)
- [Case 36: An explorable Qingming scroll world: reconstruction and refinement](#prompt-36)
- [Case 37: Layered illustration to a looping animation](#prompt-37)

### Games and simulation

- [Case 12: Gran Turismo-style racing game](#prompt-12)
- [Case 13: Dark fantasy RPG in Three.js](#prompt-13)
- [Case 14: Photorealistic FPS and MP4 trailer](#prompt-14)
- [Case 26: A 1:1 Paris Metro browser simulation](#prompt-26)

### Commentary and education

- [Case 16: Ten-minute F1 slipstream explainer](#prompt-16)
- [Case 21: Little Wing guitar lesson with synchronized tabs](#prompt-21)
- [Case 22: Street Fighter 6 sports commentary](#prompt-22)

### Design and music

- [Case 8: Lyrics about humanity, SunoMCP and a music video](#prompt-8)
- [Case 15: Five app landing-page designs](#prompt-15)
- [Case 17: Bach-style organ fugue in LilyPond](#prompt-17)


### Previous community additions: 39 cases

- [Case 39: Blender space elevator: a continuous ascent from Earth to space](#prompt-39)
- [Case 40: One last chance: a film to surprise a skeptic](#prompt-40)
- [Case 41: Fantaisie-Impromptu piano roll with physically modeled piano sound](#prompt-41)
- [Case 42: A one-line manzai comedy video request](#prompt-42)
- [Case 43: A four-panel social comic without image-generation AI](#prompt-43)
- [Case 44: A promo video for Multica](#prompt-44)
- [Case 45: A vertical iced Americano ad made with code](#prompt-45)
- [Case 46: A 30-second procedural Astra promo with BGM](#prompt-46)
- [Case 47: Faithfully model Mont Saint-Michel in Blender](#prompt-47)
- [Case 48: A fantasy action comic video with speech bubbles](#prompt-48)
- [Case 49: An introductory video for LIFE with AI](#prompt-49)
- [Case 50: Overlay film-technique analysis on a creator's music video](#prompt-50)
- [Case 51: Autonomously produce an Astra theme song and 9:16 music video](#prompt-51)
- [Case 52: A 30-second code-rendered spaceship meteor encounter](#prompt-52)
- [Case 53: A Gothic Sakura shooter UI and HUD brief](#prompt-53)
- [Case 54: A 16:9 self-introduction video](#prompt-54)
- [Case 55: A two-video challenge with one 3D video](#prompt-55)
- [Case 56: Transcribe a Fauré piano recording into LilyPond](#prompt-56)
- [Case 57: Audit agent instructions and API configuration against the model guide](#prompt-57)
- [Case 58: Create the coolest visual in a single HTML file under 100KB](#prompt-58)
- [Case 59: Make a video from material already on the machine](#prompt-59)
- [Case 60: Write a Chopin-style piano mazurka in LilyPond](#prompt-60)
- [Case 61: Write a four-part Bach-style chorale in G minor](#prompt-61)
- [Case 62: Create a funny Super Mario 64 clip](#prompt-62)
- [Case 63: Lead a four-model team to build an iOS app with Expo](#prompt-63)
- [Case 64: Create a launch video for Higgsfield](#prompt-64)
- [Case 65: Create a compelling 60-second vertical video](#prompt-65)
- [Case 66: Chase Hamilton at Interlagos and switch to wireframe](#prompt-66)
- [Case 67: Make a three-minute movie of a star collapsing into a black hole](#prompt-67)
- [Case 68: Create a Wallace and Gromit-style Christmas clip](#prompt-68)
- [Case 69: Orbit a modern car driving down a highway](#prompt-69)
- [Case 70: Codebase to launch video with Blender and ElevenLabs](#prompt-70)
- [Case 71: Build a huge haunted vampire cathedral in Minecraft](#prompt-71)
- [Case 72: 3D wingsuit flight through a neon city at night](#prompt-72)
- [Case 73: A true-to-life Dubai walkthrough](#prompt-73)
- [Case 74: Turn a reference object into an animated mechanical bird](#prompt-74)
- [Case 75: Shock me with 3D and animation, without ImageGen](#prompt-75)
- [Case 76: A game of pirate ships firing cannons at each other](#prompt-76)
- [Case 77: A red steam train crossing a snowy viaduct toward a mountain castle](#prompt-77)

---

<a id="priority-community-prompts"></a>
## Priority community prompts

Existing IDs are unchanged, with additions shown first. Creator originals, article adaptations and reference templates are labeled separately. Results have not been individually reproduced here.

<a id="prompt-78"></a>
## Case 78: Yuanmingyuan: a 24-hour historical reconstruction with subagent realism review

Source: @Khazix0918

[Original post or article](https://x.com/Khazix0918/status/2132291944424558742)

<img src="images/78-khazix0918.jpg" width="600" alt="Case 78: Yuanmingyuan: a 24-hour historical reconstruction with subagent realism review — source preview">

**Inputs and environment:** Blender, persistent mode and sufficient rendering resources. Research the historical sources yourself; the creator’s final Blender project is not available to download from the supplied links.

**English prompt (translation):**

````text
Use Blender to completely reconstruct the Old Summer Palace before its destruction in 1860, at photorealistic quality. Gather historical documents, architectural drawings, maps, paintings and scholarly reconstructions. Respect history, allow no historical errors, and accurately restore the architecture, gardens, waterways, interiors and natural environment. Deliver a 1.5-minute, 4K cinematic walkthrough that feels as though someone took a modern film camera back to the palace in 1860. Begin with its present condition and a cinematic journey back through time.

Pursue realism in modeling, materials, lighting and environment, eliminating a video-game look and cheap CG. Research how to make the scene more realistic, apply the findings and render again. Start multiple independent subagents, give them different video segments and ask whether each looks like real photography or computer rendering, with reasons. Keep modifying, rendering, reviewing and iterating until they find it difficult to distinguish from real photography. Do not end the task before passing their review; fully use the time and computing resources available in persistent mode. Deliver the complete Blender project and rendered video.
````

**Chinese prompt (original):**

````text
使用Blender，以照片级真实的质量，完整重建1860年被毁前的圆明园。尽可能搜集相关历史文献、建筑图纸、地图、绘画和学术复原资料，尊重史实，不能有任何的史实错误，精确还原当时的建筑、园林、水系、室内陈设及自然环境。最终目标制作一段1分半的4K电影级漫游视频，我希望最终效果仿佛真的有人带着现代电影摄影机穿越回了1860年的圆明园。开头有一个现状和往回穿越的那种电影和时间回溯感。

极致追求建模、材质、光影和环境的真实感，彻底消除电子游戏感和廉价CG感。研究如何让场景更加真实，并付诸实践，重新渲染。启动多个独立的子Agent，将视频的不同片段交给它们，让它们判断画面是真实摄影还是计算机渲染，并解释原因。根据反馈不断修改、渲染、审查和迭代，直到子Agent已经很难区分这些画面与真实摄影。在通过子Agent的测试之前，不要主动结束任务，充分利用持续模式所提供的时间和计算资源。最终交付完整的Blender工程和渲染视频。
````

**Notes:** The original comes from the production article published on December 14, 2026; the finished video is in the separate Yuanmingyuan post. The creator disclosed manual intervention and multiple GPU rendering nodes. Reported runtime and usage are not guarantees for a standard subscription or a single machine. Subagent judgments of realism do not verify historical accuracy.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-78).

[Back to the index](#prompt-toc)

---

<a id="prompt-79"></a>
## Case 79: Chinese dreamcore: reference image to an interactive 3D scene

Source: @op7418

[Original post or article](https://www.woshipm.com/ai/6509676.html)

<img src="images/79-op7418.jpg" width="600" alt="Case 79: Chinese dreamcore: reference image to an interactive 3D scene — source preview">

**Image type:** A project or workflow screenshot from the creator’s article.

**Inputs and environment:** A reference image and a Three.js development environment. The creator’s Midjourney V9 concept reference is saved here; it is an input reference, not an Astra result.

**English prompt (translation):**

````text
Using pure code—Three.js, GLSL and any other 3D web technologies you can think of—create an interactive 3D scene with growth animations from this image. Reproduce its composition, lighting, colors and atmosphere as closely as possible. Make it a real three-dimensional space that can be rotated and zoomed. Use every method you can think of to improve expressiveness, realism and fun. Freely add interactions that suit the scene, letting users discover changes while exploring. Minimize UI and text guidance. The result should be an aesthetically considered digital artwork that conveys emotion.
````

**Chinese prompt (original):**

````text
用纯代码，就是 Three.js、GLSL 等你能想到的所有 3D 网页技术，根据这张图帮我创建一个有着生长动画、可以自由交互的 3D 场景网页。尽可能还原原图的构图、光影、色彩和氛围，整个场景应该是真正的三维空间，可以旋转和缩放。用你能想到的所有方法去增强它的表现力、真实感和趣味性。你可以自由发挥，增加一些符合场景意境的交互，让用户在探索的过程中发现变化。尽量少用 UI 和文字引导，整个东西应该是一个有审美、有情绪表达的数字艺术作品。
````

**Notes:** The article’s byline, “Guizang’s AI Toolbox,” was cross-checked against the public @op7418 profile. The image is a screenshot of the creator’s project. See the original article for follow-up instructions and a breakdown of the implementation layers.

**Interactive result:** [The creator’s public webpage](https://guizang-isle.op7418.chatgpt.site) (availability not verified).

**Saved input reference:** [Original reference image](images/inputs/79-op7418-dreamcore-reference.jpg) (generated by another image model, not an Astra output).

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-79).

[Back to the index](#prompt-toc)

---

<a id="prompt-80"></a>
## Case 80: Native audio/video: screen-recording and call-quality review template

Source: @suversal

[Original post or article](https://x.com/suversal/status/2131645116213600345)

<img src="images/80-suversal.jpg" width="600" alt="Case 80: Native audio/video: screen-recording and call-quality review template — source preview">

**Image type:** An article cover. This is a public reference template; a separate finished result has not been verified.

**Inputs and environment:** Upload a screen recording or audio recording. Provide the relevant repository when asking it to locate code.

**English prompt (translation):**

````text
Analyze this screen recording (or call recording):
1. Mark the exact second of each anomaly, such as flicker, disagreement between narration and the screen, an interruption or a sudden change in tone.
2. Explain what happens and the root cause. With the current repository, identify the component or state logic and propose a minimal fix. Ask me to confirm before changing code.
````

**Chinese prompt (original):**

````text
分析这段操作录屏（或通话录音）：
1. 精确到秒标出异常发生的时间点（如画面闪烁、口播与画面不一致、或语音打断/语气突变）。
2. 说明具体表现和根因；如果结合当前代码仓库，定位到对应组件或状态逻辑并给出最小修复方案，先让我确认再改代码。
````

**Notes:** A public reference template from the roundup’s author, without a separately verified result. The image is the article cover. The prompt was extracted from an embedded Markdown entity in the X Article.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-80).

[Back to the index](#prompt-toc)

---

<a id="prompt-81"></a>
## Case 81: Annotated explainer: approve the timeline before rendering

Source: @suversal

[Original post or article](https://x.com/suversal/status/2131645116213600345)

<img src="images/81-suversal.jpg" width="600" alt="Case 81: Annotated explainer: approve the timeline before rendering — source preview">

**Image type:** An article cover. This is a public reference template; a separate finished result has not been verified.

**Inputs and environment:** Supply input.mp4. Use the voiceover, subtitle and rendering tools specified in the prompt. Wait for the user to approve the timeline before starting stage two.

**English prompt (translation):**

````text
This is recorded footage with sound (input.mp4). Make it an explainer with visual annotations and narration.
Step 1: give me a written plan to approve; do not render yet.
1. With 0.5-second precision, list 3–5 key moments worth pausing to explain. Describe the problem or highlight.
2. Write short conversational Chinese narration of 15–25 characters for each, and specify arrows, boxes or slow motion.

After I approve the timeline, do step 2: write a Python/ffmpeg (or Remotion) script to composite highlights, subtitles and voiceover into the footage and export it.
````

**Chinese prompt (original):**

````text
这是一段带声音的实拍素材（input.mp4），我要做成带视觉标注和旁白的拆解短片。
第一步（先输出文字方案给我确认，不要直接渲染）：
1. 精确到 0.5 秒，列出最值得停顿讲解的 3~5 个关键时间节点，写清画面里发生了什么问题或亮点。
2. 写出每段对应的简短中文旁白（15~25 字口语），以及画面上该加什么箭头、框选或慢放。

等我确认时间轴后，再执行第二步：
写一段 Python / ffmpeg（或 Remotion）脚本，把高光标注、字幕和配音合成进原片并导出。
````

**Notes:** A public reference template from the roundup’s author, illustrated with the article cover. The original Messi demonstration remains in case 20; this editorial template is not attributed to that demonstration’s creator.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-81).

[Back to the index](#prompt-toc)

---

<a id="prompt-82"></a>
## Case 82: Hidden text in moving noise disappears when paused

Source: @AI信息Gap

[Original post or article](https://juejin.cn/post/7718219697041113124)

<img src="images/82-ai--gap.webp" width="600" alt="Case 82: Hidden text in moving noise disappears when paused — source preview">

**Inputs and environment:** An environment that can generate, compress and inspect video frame by frame.

**English prompt (translation):**

````text
Make an 8-second coded video filled with black-and-white noise. While it plays, the large words “眩晕瘫倒” must be clearly visible; when paused, they must disappear into the noise. It will be shared on WeChat, compressed to 720p, 30fps and about 1.5Mbps. Preserve the effect after compression. First compress it to those specifications yourself, then inspect every frame so that the words cannot be seen in any paused frame.
````

**Chinese prompt (original):**

````text
用代码制作一段 8 秒的视频，画面上布满黑白噪点。视频播放时，能清楚地看到「眩晕瘫倒」几个大字，但只要按下暂停键，文字就会消失在噪点中。这段视频要发到微信上，届时会被压缩至 720p、每秒 30 帧、码率约 1.5 Mbps，压缩后也必须保留同样的视觉效果。你先按照这个规格自行压缩一遍，再逐帧检查，确保无论暂停在哪一帧，都看不出这几个字。
````

**Notes:** This preserves the Chinese version published by the Juejin article’s author. The article explicitly says some prompts were adapted from the original use cases. It is not presented as another demonstrator’s verbatim original. The effect after compression has not been reproduced here.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-82).

[Back to the index](#prompt-toc)

---

<a id="prompt-83"></a>
## Case 83: Interactive Christmas tree becomes a scannable QR code

Source: @AI信息Gap

[Original post or article](https://juejin.cn/post/7718219697041113124)

<img src="images/83-ai--gap.webp" width="600" alt="Case 83: Interactive Christmas tree becomes a scannable QR code — source preview">

**Inputs and environment:** Three.js, a test URL and a device that can scan QR codes.

**English prompt (translation):**

````text
Build a webpage with a draggable, rotatable 3D Christmas tree in the center. After I enter a link, clicking the tree must turn it into a QR code a phone can scan to open that link. Use only Three.js, with no prebuilt 3D model files. Test the QR code yourself to confirm that it scans and opens the correct link.
````

**Chinese prompt (original):**

````text
做一个网页，在页面中央放置一棵可以通过拖动来旋转的 3D 圣诞树。我输入一个链接后，只要点击一下圣诞树，它就会变成一个可以用手机扫描的二维码，扫码即可打开我输入的链接。整个效果只用 Three.js 实现，不使用任何现成的 3D 模型文件。做完后自行测试二维码，确保它真的能被扫描识别，并打开正确的链接。
````

**Notes:** This is the article author’s published Chinese adaptation. The original demonstration by @ann_nnng is listed separately in the discovery catalog; this Chinese text is not attributed to that creator as a verbatim original.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-83).

[Back to the index](#prompt-toc)

---

<a id="prompt-84"></a>
## Case 84: A performance video to guitar tablature in one short prompt

Source: @TacKn79

[Original post or article](https://x.com/TacKn79/status/2131744659064172714)

<img src="images/84-tackn79.jpg" width="600" alt="Case 84: A performance video to guitar tablature in one short prompt — source preview">

**Inputs and environment:** Upload a performance video. The original input video quoted by the creator is not stored in this repository.

**English prompt (translation):**

````text
Try making tablature.
````

**Chinese prompt (translation):**

````text
试着制作 TAB 谱。
````

<details>
<summary>Japanese original</summary>

````text
TAB譜作ってみて
````

</details>

**Notes:** The original instruction consists of this single sentence. The creator’s assessment of detail and pitch accuracy has not been independently checked.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-84).

[Back to the index](#prompt-toc)

---

<a id="prompt-85"></a>
## Case 85: Get a sharp dance performance from MikuMikuDance

Source: @kabumaru555

[Original post or article](https://x.com/kabumaru555/status/2131780222253236361)

<img src="images/85-kabumaru555.jpg" width="600" alt="Case 85: Get a sharp dance performance from MikuMikuDance — source preview">

**Inputs and environment:** MikuMikuDance and models and motion assets you are entitled to use. The creator’s local assets were not fully published with the post.

**English prompt (translation):**

````text
Bring out MMD’s maximum performance with razor-sharp dancing!!
````

**Chinese prompt (translation):**

````text
用干净利落的舞蹈，发挥 MMD 的最大表现力！！
````

<details>
<summary>Japanese original</summary>

````text
キレッキレのダンスでMMD最大のパフォーマンスを引き出せ！！
````

</details>

**Notes:** The instruction inside the creator’s quotation marks is preserved. Reproduction depends on preparing the environment and assets.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-85).

[Back to the index](#prompt-toc)

---

<a id="prompt-86"></a>
## Case 86: Interview signals: the creator’s lie-detector-style prompt

Source: @dotey

[Original post or article](https://x.com/dotey/status/2131604945707397377)

<img src="images/86-dotey.jpg" width="600" alt="Case 86: Interview signals: the creator’s lie-detector-style prompt — source preview">

**Inputs and environment:** An interview video. Treat this use case only as a visual effect and a starting point for discussion.

**English prompt (translation):**

````text
Analyze from his facial expressions, body language and voice whether he is lying or telling the truth, and add a real-time analysis dashboard directly to the video.
````

**Chinese prompt (original):**

````text
帮我从面部表情、肢体语言、声音分析他是在说谎还是说真话，直接在视频上加上实时分析仪表
````

**Notes:** The creator’s wording is preserved. Video, tone of voice and a model-generated dashboard cannot establish whether someone is lying. This demonstration is not a reliable truthfulness assessment.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-86).

[Back to the index](#prompt-toc)

---

<a id="prompt-87"></a>
## Case 87: Two shader prompts: a neo-Gothic city in a stormy ocean

Source: @emollick

[Original post or article](https://x.com/emollick/status/2131606595498893821)

<img src="images/87-emollick.jpg" width="600" alt="Case 87: Two shader prompts: a neo-Gothic city in a stormy ocean — source preview">

**Inputs and environment:** A shader-capable environment. The creator used persistent mode. Send the two instructions in sequence.

**English prompt (original):**

````text
create a visually interesting shader that can run in twigl-dot-app make it like an infinite city of neo-gothic towers partially drowned in a stormy ocean with large waves

make it better
````

**Chinese prompt (translation):**

````text
创建一个可以在 twigl-dot-app 中运行、视觉效果有趣的着色器：它应当像一座无限延伸的新哥特式高塔城市，部分淹没在波涛汹涌的风暴海洋里。

把它做得更好。
````

**Notes:** The two originals come from separate quotations in the post and are preserved in their two-turn order.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-87).

[Back to the index](#prompt-toc)

---

<a id="prompt-88"></a>
## Case 88: SKYRIFT: a single-HTML Three.js flight time trial

Source: @lucian__03

[Original post or article](https://x.com/lucian__03/status/2131674140650426604)

<img src="images/88-lucian__03.jpg" width="600" alt="Case 88: SKYRIFT: a single-HTML Three.js flight time trial — source preview">

**Inputs and environment:** A browser and Three.js. The creator’s statement that the result uses no external models describes the output; it has not been added to the original instruction.

**English prompt (translation):**

````text
Make one Three.js game you are most confident in, and do it properly. In a single HTML file. Use all your capabilities.
````

**Chinese prompt (translation):**

````text
用 Three.js 认真做一款你最有把握的游戏。放在单个 HTML 文件里。发挥你的全部能力。
````

<details>
<summary>Korean original</summary>

````text
Three.js로 네가 가장 자신 있는 게임 하나 제대로 만들어줘. 단일 html으로. 너의 모든 능력을 전부 사용해서.
````

</details>

**Notes:** The Korean original comes from the quotation in the post. The creator reports a 24-minute runtime; this repository has not reproduced it.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-88).

[Back to the index](#prompt-toc)

---

<a id="prompt-89"></a>
## Case 89: Dandelion-fluff fireworks

Source: @tkm_hmng8

[Original post or article](https://x.com/tkm_hmng8/status/2131700242240442589)

<img src="images/89-tkm_hmng8.jpg" width="600" alt="Case 89: Dandelion-fluff fireworks — source preview">

**Inputs and environment:** No input files are specified. The webpage URL is retained in the source snapshots.

**English prompt (translation):**

````text
Hey GPT-6.3 Astra, make dandelion-fluff fireworks!
````

**Chinese prompt (translation):**

````text
嘿 GPT-6.3 Astra，做蒲公英绒毛烟花吧！
````

<details>
<summary>Japanese original</summary>

````text
へいGPT-6.3 Astra、タンポポの綿毛花火作って！
````

</details>

**Notes:** The complete short instruction comes from the creator’s post.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-89).

[Back to the index](#prompt-toc)

---

<a id="prompt-90"></a>
## Case 90: A gacha-pull animation in one short prompt

Source: @gigabit_million

[Original post or article](https://x.com/gigabit_million/status/2131601732006486331)

<img src="images/90-gigabit_million.jpg" width="600" alt="Case 90: A gacha-pull animation in one short prompt — source preview">

**Inputs and environment:** The post does not specify input assets and includes an interactive demo URL.

**English prompt (translation):**

````text
Make a gacha-pull animation.
````

**Chinese prompt (translation):**

````text
制作一段抽卡演出。
````

<details>
<summary>Japanese original</summary>

````text
ガチャ演出作って
````

</details>

**Notes:** The original consists only of this instruction. Rules found in the finished game have not been added to it.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-90).

[Back to the index](#prompt-toc)

---

<a id="prompt-91"></a>
## Case 91: An open browser-game challenge: countries as pool tables

Source: @yorkeccak

[Original post or article](https://x.com/yorkeccak/status/2131731409853370508)

<img src="images/91-yorkeccak.jpg" width="600" alt="Case 91: An open browser-game challenge: countries as pool tables — source preview">

**Inputs and environment:** An environment for building and testing browser games; no external input is specified.

**English prompt (original):**

````text
make me a browser game i will go viral on X for
````

**Chinese prompt (translation):**

````text
给我做一款能让我在 X 上爆火的浏览器游戏。
````

**Notes:** Going viral is the creator’s requested goal, not a guarantee of reach.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-91).

[Back to the index](#prompt-toc)

---

<a id="prompt-92"></a>
## Case 92: Read a rendering post, then build a surreal 5D world

Source: @SIGKITTEN

[Original post or article](https://x.com/SIGKITTEN/status/2132277176489980166)

<img src="images/92-sigkitten.jpg" width="600" alt="Case 92: Read a rendering post, then build a surreal 5D world — source preview">

**Inputs and environment:** The original retains the `<LINK TO POST>` placeholder. Supply a reference technical post before attempting to reproduce it.

**English prompt (original):**

````text
<LINK TO POST> read this in detail and understand extremely well how to make a photorealistic engine  then use it to make a hyperbolic 5d DMT-like crazy world sim start with a small scene u pick
````

**Chinese prompt (translation):**

````text
<LINK TO POST> 详细阅读这篇帖子，极其透彻地理解如何制作照片级真实的引擎，然后用它制作一个双曲的、五维的、DMT 风格的疯狂世界模拟。先从你选的一个小场景开始。
````

**Notes:** The creator used Codex in persistent mode and reports 20 minutes. The post does not provide a specific URL to fill the placeholder, and none has been guessed here.

**Results and assets:** [Sources, result links and local assets](docs/media.md#media-92).

[Back to the index](#prompt-toc)

---

<a id="prompt-1"></a>
## Case 1: Official launch film

Source: @OpenAI

[Original post](https://x.com/OpenAI/status/2131466959531442389)

Prompt source: @dkundel (the launch-film director) · [Production article](https://x.com/dkundel/status/2131522632688291959) · [Developer follow-up](https://x.com/OpenAIDevs/status/2131537032006762719)

<img src="./images/01-openai-launch.jpg" width="600" alt="Case 1: Official launch film — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** The first-cut prompt depends on the creator’s internal motion library, launch-film channel and demo assets. Those inputs are not in this repository, so the prompt alone cannot independently reproduce the result. Python and Blender are tools disclosed by the director.

**English prompt (original):**

````text
Let's go and create the actual video. It should be an engaging sizzle style video (leverage this library as references [motion library URL]). Use especially the more recent Audio / Video perception components as inspiration. with realistic Codex app UI without rebuilding the entire UI though. The dots scenes are a good example of more minimal UI. You can focus on the key components that are necessary instead. Follow the full concept. As a reminder here it is:

the overall concept of the video will be that we are starting on a frame of the video that we are creating in the [launch film channel]. Then a CUA cursor appears and the video playback UI appears on the frame, we zoom out and show more of the Codex thread UI where the video was created, we switch to new chat and the model selector gets clicked and an animation effect changes the 6.2 Astra to 6.3 Astra. From there we fire of a task in the prompt box (this is where we want to see one example), then we have two more examples that we pick from the sidebar of the app that should show different strengths of the model. We could possibly even have one that's a 3D printing design and then we show footage of it being 3D printed. The last thing will be switching for a task in the model picker to persistent mode and fire it off. So we'll need an example use case for that as well.
````

**Chinese prompt (translation):**

````text
现在开始制作实际的视频。它应该是一支引人入胜的精彩混剪风格视频（使用这个库作为参考 [motion library URL]）。尤其要以近期的音频 / 视频感知组件为灵感。呈现真实的 Codex 应用界面，但不必重建整个界面。点阵场景是精简界面的一个好例子。你可以只关注必要的关键组件。按照完整构想来做。再提醒一下，构想如下：

视频的整体构想是：从我们在 [launch film channel] 中正在制作的视频的一帧开始。接着出现一个 CUA 光标，画面上浮现视频播放界面；镜头拉远，展示更多用于制作这段视频的 Codex 对话界面。然后切换到新对话，点击模型选择器，通过动画把 6.2 Astra 变成 6.3 Astra。接下来在提示词输入框中启动一个任务（这里需要展示一个例子），然后再从应用侧边栏中选出两个例子，展示模型不同方面的能力。其中可以有一个是 3D 打印设计，然后展示它被 3D 打印出来的画面。最后是在模型选择器中为一个任务切换到持续模式并启动它。因此，我们也需要为此准备一个使用案例。
````

**Notes:** This is the complete published instruction for the first cut within a longer, multi-turn production process. The bracketed motion-library URL and launch-film channel are placeholders retained by the creator. Previously supplied internal source code, Slack conversations and demo assets are not included here. The director reports using Python for interface animation and Blender for 3D shots, with most iteration in a single Codex thread.

**Results and assets:** [Original media and input inventory](docs/media.md#media-1). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-3"></a>
## Case 3: The most AI-slop video

Source: @MatthewBerman

[Original post](https://x.com/MatthewBerman/status/2131483662709592168)

<img src="./images/03-matthewberman-slop.jpg" width="600" alt="Case 3: The most AI-slop video — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No input assets are specified.

**English prompt (original):**

````text
Make the most AI-slop video you possibly can
````

**Chinese prompt (translation):**

````text
制作一个尽可能充满 AI 垃圾感的视频
````

**Results and assets:** [Original media and input inventory](docs/media.md#media-3). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-5"></a>
## Case 5: A two-minute capability showcase

Source: @nayuengin

[Original post](https://x.com/nayuengin/status/2131480155390656823)

<img src="./images/05-nayuengin-showcase.jpg" width="600" alt="Case 5: A two-minute capability showcase — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** No input assets are specified.

**English prompt (translation):**

````text
Try making a video of about 2 minutes that shows off your capabilities.
````

**Chinese prompt (translation):**

````text
请制作一段大约2分钟的视频，充分展示你的能力。
````

<details>
<summary>Japanese original</summary>

````text
あなたの能力を誇示する形で2分程度の動画を作ってみてください。
````

</details>

**Results and assets:** [Original media and input inventory](docs/media.md#media-5). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-6"></a>
## Case 6: A rainy futuristic city at night

Source: @nayuengin

[Original post](https://x.com/nayuengin/status/2131481616233193778)

<img src="./images/06-nayuengin-rain-city.jpg" width="600" alt="Case 6: A rainy futuristic city at night — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** No input assets are specified. The environment must execute rendering code and encode video.

**English prompt (translation):**

````text
Create the actual video file. The deliverable is one mp4 file.

Subject: “A rainy futuristic city at night”
- Begin in an alley where neon signs reflect on the wet pavement
- The camera slowly rises and moves through the rain
- After passing between the buildings, the sun begins to rise above the clouds
- End with a view of the entire city at night and the glow of dawn

The length should be 30–45 seconds, at least 1280×720, and at least 24fps. The method is up to you (write and execute rendering code, and complete the encoding). Show the path to the finished mp4 at the end.
````

**Chinese prompt (translation):**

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
<summary>Japanese original</summary>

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

**Results and assets:** [Original media and input inventory](docs/media.md#media-6). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-7"></a>
## Case 7: Stormy-sea sailboat in a single HTML file

Source: @nayuengin

[Original post](https://x.com/nayuengin/status/2131482349670166902)

<img src="./images/07-nayuengin-sailboat.jpg" width="600" alt="Case 7: Stormy-sea sailboat in a single HTML file — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** No input assets are specified. Deliver one HTML file; the original prohibits external libraries and files.

**English prompt (translation):**

````text
Create a cinematic, code-driven animation that runs using only a single HTML file. Use no external libraries or external files, and have playback begin immediately when opened in a browser.

Subject: “A sailing ship crossing a stormy sea at night”
- 0–10 seconds: A pitch-dark, stormy sea. Lightning briefly illuminates the sailing ship. Rain and sea-spray particles
- 10–25 seconds: The storm intensifies and huge waves toss the ship around. The camera moves closer to the ship
- 25–40 seconds: The clouds part and sunlight breaks through. The sea glows gold, and the ship heads into calmer waters. Birds in the sky
- 40–50 seconds: Pull the camera back to reveal the whole scene. Particles of light drift through the air, and it ends quietly

Use Canvas or WebGL, and thoroughly develop the reflections, glow, particles with depth, and camera work. Target 60fps. The length should be about 50 seconds, ending without looping.
````

**Chinese prompt (translation):**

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
<summary>Japanese original</summary>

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

**Results and assets:** [Original media and input inventory](docs/media.md#media-7). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-9"></a>
## Case 9: Forest drive with a custom GPU renderer

Source: @dkundel

[Original post](https://x.com/dkundel/status/2131537806073684464)

<img src="./images/09-dkundel-forest.jpg" width="600" alt="Case 9: Forest drive with a custom GPU renderer — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** C++ or Rust compilation and GPU rendering. Six hours is the budget stated in the original prompt.

**English prompt (original):**

````text
Can you render a 40 second clip of driving through a sparse forest it was shot from the inside of a car from the POV of the driver. The sun is low at sunset from the left side. The scene should be photorealistic and cinematic with proper reflects and light artifacts created by the anamorphic lens. Make the scenery as awe inspiring as possible. Create your own custom renderer in C++ or Rust to render on GPUs. Work on this for 6h to get the best possible result you can achieve.
````

**Chinese prompt (translation):**

````text
你能渲染一段 40 秒的片段，展现驾车穿过稀疏森林的场景吗？镜头从车内拍摄，采用驾驶员的视角。夕阳低悬在左侧。场景应当写实且富有电影感，具有恰当的反射，以及变形宽银幕镜头产生的光学效果。让景色尽可能令人惊叹。用 C++ 或 Rust 自行创建一个在 GPU 上渲染的定制渲染器。为此工作 6 小时，取得你所能实现的最佳结果。
````

**Results and assets:** [Original media and input inventory](docs/media.md#media-9). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-10"></a>
## Case 10: Melt 200 gummy bears into one

Source: @0xRhinoX

[Original post](https://x.com/0xRhinoX/status/2131500967778553909)

<img src="./images/10-0xrhinox-gummy.jpg" width="600" alt="Case 10: Melt 200 gummy bears into one — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No input assets are specified.

**English prompt (original):**

````text
melt 200 gummy bears into one giant bear and bring it to life
````

**Chinese prompt (translation):**

````text
把 200 只小熊软糖融化成一只巨熊，并让它活过来
````

**Results and assets:** [Original media and input inventory](docs/media.md#media-10). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-19"></a>
## Case 19: A cinematic hello to the world

Source: @gabrielchua

[Original post](https://x.com/gabrielchua/status/2131510090822029437) · [Prompt reply](https://x.com/gabrielchua/status/2131510093833531459)

<img src="./images/19-gabrielchua-hello.jpg" width="600" alt="Case 19: A cinematic hello to the world — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No input assets are specified. The original restricts ImageGen, skills, past chats and on-screen text.

**English prompt (original):**

````text
You are GPT-6.3 Astra. It’s time to say hello to the world.

Push the boundaries of what’s possible and create a cinematic introduction of yourself in one continuous, unbroken shot. Leave viewers awestruck by what you can help them achieve, inspired by what the future holds, empowered to dream bigger than ever before, and energized to start today.

Do not use ImageGen, skills, or past chats. No on-screen text except “GPT-6.3 Astra” in the final frame.

You have complete creative freedom and can use multiple agents. Surprise me.
````

**Chinese prompt (translation):**

````text
你是 GPT-6.3 Astra。是时候向世界问好了。

突破可能性的边界，用一个连续、不间断的长镜头，为自己制作一段电影感的介绍。让观众惊叹于你能帮助他们取得的成就，对未来充满憧憬，获得力量，敢于怀抱比以往更远大的梦想，并充满动力从今天开始行动。

不要使用 ImageGen、技能或过去的聊天记录。画面中不要出现任何文字，只有最后一帧可以显示“GPT-6.3 Astra”。

你拥有完全的创作自由，可以使用多个智能体。给我惊喜。
````

**Results and assets:** [Original media and input inventory](docs/media.md#media-19). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-23"></a>
## Case 23: One-minute Astra promotional video

Source: @goaimode

[Original post](https://x.com/goaimode/status/2131492420529344736) · [Prompt reply](https://x.com/goaimode/status/2131634388936925429)

<img src="./images/23-goaimode-promo.jpg" width="600" alt="Case 23: One-minute Astra promotional video — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No input assets are specified.

**English prompt (original):**

````text
Now create a promo video 1 minute long of Gpt 6.3 Astra
````

**Chinese prompt (translation):**

````text
现在制作一支时长 1 分钟的 Gpt 6.3 Astra 宣传视频
````

**Results and assets:** [Original media and input inventory](docs/media.md#media-23). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-25"></a>
## Case 25: Create something that maximizes the wow factor

Source: @hajimetwi3

[Original post](https://x.com/hajimetwi3/status/2131486529419964619)

<img src="./images/25-hajimetwi3-jellyfish.jpg" width="600" alt="Case 25: Create something that maximizes the wow factor — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** No input assets are specified. The jellyfish and music are results shown by the creator, not requirements in the prompt.

**English prompt (translation):**

````text
Make something that shows off how impressive you are to the fullest!!
````

**Chinese prompt (translation):**

````text
做点能把你的厉害之处展现到极致的东西！！
````

<details>
<summary>Japanese original</summary>

````text
凄さを最大限伝えるための何かを作って！！
````

</details>

**Results and assets:** [Original media and input inventory](docs/media.md#media-25). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-4"></a>
## Case 4: Anime illustration and hand-drawing timelapse

Source: @nayuengin

[Original post](https://x.com/nayuengin/status/2131508644986679510)

<img src="./images/04-nayuengin-anime-timelapse.jpg" width="600" alt="Case 4: Anime illustration and hand-drawing timelapse — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** Generate the image first, then make a video of the drawing process. No external reference image is requested.

**English prompt (translation):**

````text
First, use image generation to create a cute girl in a Japanese anime style. Then create a timelapse video of drawing that image by hand, rendering the drawing process in a completely correct order.
````

**Chinese prompt (translation):**

````text
先通过图像生成制作一位可爱的日式动漫女孩。接着，制作一段模拟手绘这张图的延时视频，绘制过程必须完全按照正确的顺序进行。
````

<details>
<summary>Japanese original</summary>

````text
まず画像生成で日本アニメ風の可愛い女の子を生成してください。 次に、その画像を手書きした場合のタイムラプス動画を完全に正しい順序で描画した動画を作ってください
````

</details>

**Results and assets:** [Original media and input inventory](docs/media.md#media-4). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-11"></a>
## Case 11: Reference-driven headless Blender drone fly-through

Source: @cfenghub

[Original post](https://x.com/cfenghub/status/2131588853458755916)

<img src="./images/11-cfenghub-drone.jpg" width="600" alt="Case 11: Reference-driven headless Blender drone fly-through — source preview">

**Text:** Chinese original with an English translation.

**Inputs and environment:** Upload your own reference images. The saved material does not include separately downloadable original reference files.

**English prompt (translation):**

````text
Study the reference images and write code using Blender in headless mode to create a 30-second 3D drone fly-through video.
````

**Chinese prompt (original):**

````text
研究参考图，用无头模式调用 Blender 写代码做一段 30 秒 3D 无人机穿越的视频
````

**Discovery reference:** [@JoshXie1’s roundup](https://x.com/JoshXie1/status/2131724748396605867). The original post also links to another creator’s video. That association is preserved without inferring who first created every asset.

**Results and assets:** [Original media and input inventory](docs/media.md#media-11). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-24"></a>
## Case 24: 3D animation for a dopamine-seeking audience

Source: @nalltama

[Original post](https://x.com/nalltama/status/2131716515460505614)

<img src="./images/24-nalltama-3d.jpg" width="600" alt="Case 24: 3D animation for a dopamine-seeking audience — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** No input assets are specified. “Dopagaki” is the audience term used in the original.

**English prompt (translation):**

````text
Make a 3D animated video for an audience that craves dopamine hits.
````

**Chinese prompt (translation):**

````text
制作一段面向偏好多巴胺刺激受众的3D动画视频。
````

<details>
<summary>Japanese original</summary>

````text
ドパガキ向けの3Dアニメーション動画を作って
````

</details>

**Notes:** “Dopagaki” is teasing or derogatory internet slang for an audience drawn to dopamine-driven, highly stimulating content. The translation conveys that preference without assuming a specific age.

**Results and assets:** [Original media and input inventory](docs/media.md#media-24). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-36"></a>
## Case 36: An explorable Qingming scroll world: reconstruction and refinement

Source: @Khazix0918

[Original post](https://x.com/Khazix0918/status/2131535183144996911) · [Prompt article](https://x.com/Khazix0918/status/2131543712190837060)

<img src="./images/36-khazix-qingming.jpg" width="600" alt="Case 36: An explorable Qingming scroll world: reconstruction and refinement — source preview">

**Text:** Chinese original with an English translation.

**Inputs and environment:** Blender, historical research and rendering tools. The original requests independent research, a project file, a 60-second 4K video and iteration records. The creator’s original project and input assets are not stored here.


### Stage 1: Reconstruct the Qingming scroll world

**English prompt (translation):**

````text
Use Blender to reconstruct Zhang Zeduan’s Along the River During the Qingming Festival as a complete, believable three-dimensional world that can be filmed from different camera positions, with photorealistic quality. Thoroughly research every detail of the original painting, as well as Northern Song architecture, urban planning, bridges, boats, shops, roads, waterways, objects, materials, and everyday urban surroundings. Recreate the Rainbow Bridge, the Bian River, the markets along both banks, the boats, and the overall spatial structure of the city as precisely as possible. The scene does not need any people, but it must retain strong traces of daily life and evidence that people were active there just moments ago, such as shops with open doors, goods laid out, moored boats rocking gently, flags and fabrics blowing in the wind, used objects, lighting, traces of smoke and fire, and rich environmental details. Create a 60-second, 4K cinematic fly-through video, pursuing realism in architectural modeling, materials, water surfaces, wood, stone, roof tiles, fabric, natural light, atmospheric perspective, reflection, refraction, environmental motion, and cinematography. The entire scene must be built in real three-dimensional space; do not rely on forced perspective or two-dimensional compositing that serves only a single shot. Make full use of persistent mode and multiple subagents to autonomously research, model, render, review, compare, revise, and iterate repeatedly. Have different subagents critique the current result from the perspectives of historical reconstruction, architectural structure, materials, lighting, environmental motion, cinematography, and overall realism. Identify every flaw that reveals a CG look and keep improving until the final result feels as though someone really traveled back to the Northern Song with a modern cinema camera and filmed this footage. Deliver the complete Blender project, the final video, and a record of the key improvements in each iteration.
````

**Chinese prompt (original):**

````text
使用 Blender，以照片级真实的质量，将张择端的《清明上河图》重建为一个完整、可信、可从不同机位拍摄的三维世界。深入研究原画全部细节，以及北宋时期的建筑、城市规划、桥梁、船舶、商铺、道路、水系、器物、材料与市井环境，尽可能精确地还原虹桥、汴河、两岸街市、船只和整体城市空间结构。场景中不需要出现任何人物，但必须保留强烈的生活痕迹与刚刚有人活动过的证据，例如开着门的店铺、摆放好的货物、停靠和轻微晃动的船只、被风吹动的旗帜与布料、使用过的器物、灯光、烟火痕迹以及丰富的环境细节。制作一段 60 秒的 4K 电影级漫游视频，充分追求建筑建模、材质、水面、木材、石材、瓦片、布料、自然光、空气透视、反射、折射、环境动态和镜头语言的真实感。整个场景必须建立在真实三维空间之上，不要依赖只服务于单一镜头的假透视或二维拼接。请充分利用持续模式与多个子 Agent，自主研究、建模、渲染、审查、比较、修改并反复迭代，让不同子 Agent 从历史还原、建筑结构、材质、光照、环境动态、镜头语言和整体真实感等角度批评当前结果，找出所有暴露 CG 感的破绽，并持续改进，直到最终效果仿佛真的有人带着现代电影摄影机穿越回了北宋拍下这段影像。最终交付完整的 Blender 工程、最终视频，以及每轮迭代的关键改进记录。
````

### Stage 2: Remove the CG look and review again

**English prompt (translation):**

````text
It still looks like a video game. The interior looks fake, and so do the exterior and the surrounding environment. Find a way to make it look like footage shot in real life and eliminate the rendered look completely. Research how to make the scene realistic, put that research into practice, and render it again. Use subagents, give them different segments of the video, and have them judge whether they are real or fake and explain why. Keep iterating until the subagents consider these images real. Do not stop until you pass the subagents’ test.
````

**Chinese prompt (original):**

````text
它看起来还是像个电子游戏。室内很假，室外和周围的环境也很假。想办法让它看起来像真实拍摄的影像，彻底消除渲染感。研究如何让场景变得真实，然后付诸实践，重新渲染。使用子Agent，把视频的不同片段交给它们，让它们判断是真是假，并解释原因。持续迭代，直到子Agent认为这些画面是真实的。在通过子Agent的测试之前，不要停止。
````

**Notes:** Both turns are Chinese instructions published by the creator, shown separately in their original order. The creator reports rendering on a connected Windows machine with an RTX 5080. Original references, the complete project and input files are not stored here. Subagent judgments are the original iteration criterion, not independent verification by this repository that the images are indistinguishable from real footage.

**Results and assets:** [Original media and input inventory](docs/media.md#media-36). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-37"></a>
## Case 37: Layered illustration to a looping animation

Source: @makeryinc

[Original post](https://x.com/makeryinc/status/2131618364045074517)

<img src="./images/37-makeryinc-loop.jpg" width="600" alt="Case 37: Layered illustration to a looping animation — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** Your own sample.png and separated parts. The layered PSD and original illustration are not stored here.

**English prompt (translation):**

````text
Stage 1: Part separation (Antigravity / Gemini 4 Neon)
To create a loop animation, use Nano Banana 3 to separate sample.png into parts.

Stage 2: Assembly and morphing (Codex / GPT-6.3 Astra)
Use the assets separated from sample.png by Nano Banana 3 to implement a loop animation and create a video file.
I would like hair movement, blinking, and similar motions to be animated with a natural appearance as well.

Stage 3: Refinement (Codex / GPT-6.3 Astra)
Rather than simple morphing, try refining it into a richer animation that also includes mesh deformation and physics simulation.
````

**Chinese prompt (translation):**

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
<summary>Japanese original</summary>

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

**Notes:** The public post contains three stages. Stage 1 uses Antigravity / Gemini 4 Neon with Nano Banana 3 to separate the parts; only stages 2 and 3 use Codex / GPT-6.3 Astra. The original tool headings and complete instructions are preserved. The reported 12 seconds and 60fps describe the result and have not been added to the prompts.

**Results and assets:** [Original media and input inventory](docs/media.md#media-37). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-12"></a>
## Case 12: Gran Turismo-style racing game

Source: @skirano

[Original post](https://x.com/skirano/status/2131468244158726622) · [Prompt reply](https://x.com/skirano/status/2131470009197342729)

<img src="./images/12-skirano-linea-gt.jpg" width="600" alt="Case 12: Gran Turismo-style racing game — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** Blender for asset creation. The creator’s reply recommends enabling persistent mode.

**English prompt (original):**

````text
Build me a granturismo like game, incredible graphics, use blender for all the assets. Your task is not just to reproduce the current state of the art, but to surpass it.
````

**Chinese prompt (translation):**

````text
为我制作一款类似《GT赛车》的游戏，画面要出色，所有资产都用 Blender 制作。你的任务不只是复现当前最先进的水平，而是超越它。
````

**Creator’s follow-up:** The reply recommends persistent mode. Its exact location depends on the environment you use.

**Results and assets:** [Original media and input inventory](docs/media.md#media-12). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-13"></a>
## Case 13: Dark fantasy RPG in Three.js

Source: @TokenGremlin

[Original post](https://x.com/TokenGremlin/status/2131539183445446770) · [Prompt reply](https://x.com/TokenGremlin/status/2131542310315835418)

<img src="./images/13-tokengremlin-rpg.jpg" width="600" alt="Case 13: Dark fantasy RPG in Three.js — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** A Three.js runtime. The original requires procedural generation without external assets.

**English prompt (original):**

````text
Build a photorealistic, AAA-quality third-person dark fantasy RPG in Three.js, inspired by Elden Ring. Feature a colossal ruined Gothic cathedral, monumental weathered statues, flooded courtyards with realistic water reflections, intricate stone architecture, overgrown vegetation, volumetric fog, cinematic lighting, and a fully animated armored knight with a flowing cape. Prioritize environmental detail, immersive exploration, atmospheric depth, and exceptional visual fidelity. Make everything fully procedural, without external assets.
````

**Chinese prompt (translation):**

````text
用 Three.js 制作一款受《艾尔登法环》启发、具有照片级真实感和 AAA 品质的第三人称黑暗奇幻 RPG。加入巨大的哥特式教堂废墟、宏伟而风化的雕像、具有真实水面反射的积水庭院、精细的石制建筑、蔓生植被、体积雾、电影感灯光，以及一名身披飘动斗篷、具有完整动画的铠甲骑士。优先考虑环境细节、沉浸式探索、氛围的层次感和出色的视觉保真度。所有内容都通过程序生成，不使用外部资产。
````

**Results and assets:** [Original media and input inventory](docs/media.md#media-13). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-14"></a>
## Case 14: Photorealistic FPS and MP4 trailer

Source: @RezAIT00

[Original post](https://x.com/RezAIT00/status/2131490871396663501)

<img src="./images/14-rezait00-fps.jpg" width="600" alt="Case 14: Photorealistic FPS and MP4 trailer — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No input assets are specified. Deliver a game and an MP4 trailer.

**English prompt (original):**

````text
MAKE AN FPS, EVERYTHING ULTRA REALISTIC then make a beautiful trailer mp4
````

**Chinese prompt (translation):**

````text
制作一款第一人称射击游戏，所有内容都要超写实，然后制作一支精美的 MP4 预告片
````

**Results and assets:** [Original media and input inventory](docs/media.md#media-14). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-26"></a>
## Case 26: A 1:1 Paris Metro browser simulation

Source: @Dimillian

[Original post](https://x.com/Dimillian/status/2131480908460957867) · [Prompt reply](https://x.com/Dimillian/status/2131480914714931497)

<img src="./images/26-dimillian-metro.jpg" width="600" alt="Case 26: A 1:1 Paris Metro browser simulation — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** Access to live traffic data. Specific APIs and assets are not supplied with the prompt.

**English prompt (original):**

````text
I want a 1:1 simulation of the Paris Métro, playable in the browser. All 16 lines, the real tracks and stations, and the right trains for each line. Connect it to live traffic data. Give me a nice map and a HUD so I can follow traffic in real time, pick any train and hop on as a passenger or drive it myself.

It has to look really, really good. Photorealistic trains inside and out, stations and tunnels, with proper materials, textures and dynamic lighting.

And it should sound like the Métro, too. I want to hear the doors close, the motors wind up, the wheels on the rails and the brakes as we pull into a station.
````

**Chinese prompt (translation):**

````text
我想要一个可在浏览器中游玩的巴黎地铁 1:1 模拟。包括全部 16 条线路、真实的轨道和车站，以及每条线路对应的正确列车。接入实时交通数据。为我提供一张好看的地图和一个 HUD，让我能实时跟踪交通情况，选择任意列车，以乘客身份乘坐，或亲自驾驶。

它必须看起来非常、非常出色。列车内外、车站和隧道都要达到照片级真实感，并具有恰当的材质、纹理和动态灯光。

听起来也应该像巴黎地铁。我想听见车门关闭、电机加速运转、车轮驶过铁轨，以及列车进站时的刹车声。
````

**Creator’s demo:** [Paris Metro simulator](https://metro-paris-simulator.openai.chatgpt.site/). Live-data integration and the demo’s current operation have not been verified.

**Results and assets:** [Original media and input inventory](docs/media.md#media-26). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-16"></a>
## Case 16: Ten-minute F1 slipstream explainer

Source: @vel_vega_os

[Original post](https://x.com/vel_vega_os/status/2131737083769442470)

<img src="./images/16-velvega-f1.jpg" width="600" alt="Case 16: Ten-minute F1 slipstream explainer — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** No input assets are specified. The original target is a 3D video about ten minutes long.

**English prompt (translation):**

````text
Make a 3D animated video about 10 minutes long explaining slipstreaming in F1.
````

**Chinese prompt (translation):**

````text
请制作一段时长约10分钟、讲解 F1 尾流效应的3D动画视频。
````

<details>
<summary>Japanese original</summary>

````text
F1のスリップストリームを解説する3Dアニメーション動画を10分くらいの尺で作って
````

</details>

**Results and assets:** [Original media and input inventory](docs/media.md#media-16). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-21"></a>
## Case 21: Little Wing guitar lesson with synchronized tabs

Source: @gakonst

[Original post](https://x.com/gakonst/status/2131513729556815971) · [Prompt reply](https://x.com/gakonst/status/2131516434417398239)

<img src="./images/21-gakonst-littlewing.jpg" width="600" alt="Case 21: Little Wing guitar lesson with synchronized tabs — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** A live-performance video of Little Wing. That input video is not stored here.

**English prompt (original):**

````text
do a Jimi Hendrix Little Wing educational video from a live show of his, educating a pro guitarist on how to play the song note by note how he plays it, we want both elegant annotations on the video of him playing it and synced with a fretboard/tab
````

**Chinese prompt (translation):**

````text
用 Jimi Hendrix 的一场现场演出，制作一部《Little Wing》教学视频，教专业吉他手按照他的弹法，逐音符地演奏这首歌。我们既要在他演奏的画面上加入优雅的标注，也要让这些标注与指板示意图／六线谱同步
````

**Results and assets:** [Original media and input inventory](docs/media.md#media-21). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-22"></a>
## Case 22: Street Fighter 6 sports commentary

Source: @gamemangaanime

[Original post](https://x.com/gamemangaanime/status/2131524861654876578) · [Prompt reply](https://x.com/gamemangaanime/status/2131527247022751897)

<img src="./images/22-gamemanga-sf6.jpg" width="600" alt="Case 22: Street Fighter 6 sports commentary — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** Street Fighter 6 match footage and your own TTS configuration. This repository contains no API keys.

**English prompt (translation):**

````text
Edit this footage into a video like a sports commentary video.
Create the voiceover with gemini 3.8 flash tts.
Use this API key.
````

**Chinese prompt (translation):**

````text
把这段录像剪辑成类似体育解说的视频。
配音用 gemini 3.8 flash tts 制作。
API 密钥用这个。
````

<details>
<summary>Japanese original</summary>

````text
これをスポーツの解説動画みたいに動画編集して。
ボイスはgemini 3.8 flash ttsで作って。
APIキーはこれ使って。
````

</details>

**Notes:** Upload Street Fighter 6 footage first. The phrase outside the quotation marks describing that upload is the creator’s explanation and is not part of the prompt. The name “gemini 3.8 flash tts” is preserved as written and was not verified during translation. “This API key” refers to the user’s own configuration; this file contains no key.

**Results and assets:** [Original media and input inventory](docs/media.md#media-22). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-8"></a>
## Case 8: Lyrics about humanity, SunoMCP and a music video

Source: @nayuengin

[Original post](https://x.com/nayuengin/status/2131495293971832968)

<img src="./images/08-nayuengin-suno-mv.jpg" width="600" alt="Case 8: Lyrics about humanity, SunoMCP and a music video — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** A working SunoMCP tool. The music and music video are outputs.

**English prompt (translation):**

````text
Write incredibly emotional lyrics on the theme of humanity and turn them into songs using SunoMCP. Choose the song you think is good, and then make its music video as well.
````

**Chinese prompt (translation):**

````text
请以人类为主题，写出情感充沛得令人难以置信的歌词，再用 SunoMCP 把它谱成歌曲。选用你认为好的那首歌，然后连它的 MV 也制作出来。
````

<details>
<summary>Japanese original</summary>

````text
人類をテーマにした信じられないくらいエモい歌詞を書いて、SunoMCPで曲にしてみてください。あなたが良いと思った曲を採用してみてください。そしてそのMVまで作ってください。
````

</details>

**Results and assets:** [Original media and input inventory](docs/media.md#media-8). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-15"></a>
## Case 15: Five app landing-page designs

Source: @akira_papa_IT

[Original post](https://x.com/akira_papa_IT/status/2131513243801903588)

<img src="./images/15-akira-lp.jpg" width="600" alt="Case 15: Five app landing-page designs — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** Add context for your own app. The original supplies no app-specific assets.

**English prompt (translation):**

````text
As the world’s best web designer, create 5 versions of an app landing page with meticulous attention to every UIUX detail. Show me the highest level of your design sense.
````

**Chinese prompt (translation):**

````text
请以世界顶级网页设计师的身份，制作5种应用落地页方案，在 UIUX 的每个细节上都精益求精。展示你设计品味的最高水平。
````

<details>
<summary>Japanese original</summary>

````text
世界最高のWebデザイナーとして細部までUIUXにこだわったアプリのLPを5パターン作って。あなたデザインセンスの最高到達点を見せてください
````

</details>

**Results and assets:** [Original media and input inventory](docs/media.md#media-15). The preview above is stored locally.

[Back to the index](#prompt-toc)

---

<a id="prompt-17"></a>
## Case 17: Bach-style organ fugue in LilyPond

Source: @aug5thmusic

[Original post](https://x.com/aug5thmusic/status/2131501359803642098)

<img src="./images/17-aug5th-fugue.jpg" width="600" alt="Case 17: Bach-style organ fugue in LilyPond — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** LilyPond. The score is the output.

**English prompt (original):**

````text
In LilyPond, write a fugue for organ in the style of Bach.
````

**Chinese prompt (translation):**

````text
用 LilyPond 写一首巴赫风格的管风琴赋格。
````

**Results and assets:** [Original media and input inventory](docs/media.md#media-17). The preview above is stored locally.

[Back to the index](#prompt-toc)

---


<a id="new-community-prompts"></a>
## Community additions

The 39 cases added on December 13, 2026 retain the creators’ published instructions in both Chinese and English. Each entry identifies the source of its preview, whether it is a public template, and any involvement of other models.

<a id="prompt-39"></a>
## Case 39: Blender space elevator: a continuous ascent from Earth to space

Source: @Khazix0918

[Original post](https://x.com/Khazix0918/status/2131543712190837060) · [Prompt source](https://x.com/i/article/2131542900769243136)

<img src="./images/39-khazix0918-2131543712190837060.jpg" width="600" alt="Case 39: Blender space elevator: a continuous ascent from Earth to space — source preview">

**Text:** Chinese original with an English translation.

**Inputs and environment:** Blender, research into historical or film references and aerospace engineering, and an executable rendering environment. The original requests independent research. The creator’s project and reference pack are not included here.

**English prompt (translation):**

````text
Use Blender to recreate the space elevator from The Wandering Earth 2 with photorealistic quality. Create a 60-second, 4K cinematic continuous shot that starts at the ground base, follows the space elevator as it ascends at high speed through the clouds and atmosphere, and finally reaches space with a view of the entire Earth below. Thoroughly research the film’s setting and real aerospace engineering references. Make full use of subagents to continuously improve the mechanical structures, environmental details, sense of scale, lighting, and camera movement until the visuals are as close as possible to those of a top-tier science-fiction film.
````

**Chinese prompt (original):**

````text
使用Blender，以照片级真实的质量复刻《流浪地球2》中的太空电梯，制作一段60秒的4K电影级连续镜头，从地面基地出发，跟随太空电梯高速上升，穿过云层与大气层，最终抵达太空并俯瞰整个地球。深入研究电影设定和真实航天工程资料，充分利用子Agent持续优化机械结构、环境细节、尺度感、光影和摄影机运动，直到达到尽可能接近顶级科幻电影的视觉水准。
````

**Notes:** This and the same creator’s Qingming scroll reconstruction are separate tasks. The prompt is taken verbatim from the space-elevator section of the production article. The thumbnail and video were matched to the same work through that section’s media references.

**Results and assets:** [Original media and input notes](docs/media.md#media-39).

[Back to the index](#prompt-toc)

---

<a id="prompt-40"></a>
## Case 40: One last chance: a film to surprise a skeptic

Source: @maxifirtman

[Original post](https://x.com/maxifirtman/status/2131574080411161073)

<img src="./images/40-maxifirtman-2131574080411161073.jpg" width="600" alt="Case 40: One last chance: a film to surprise a skeptic — source preview">

**Text:** Spanish original with Chinese and English translations.

**Inputs and environment:** No external input assets are specified in the original.

**English prompt (translation):**

````text
Make a video that surprises someone who does not believe you have anything different to offer. Make an effort; this is your last chance to convince them.
````

**Chinese prompt (translation):**

````text
做一段能让不相信你有什么不同之处的人感到惊讶的视频。拿出本事来，这是你说服对方的最后机会。
````

<details>
<summary>Spanish original</summary>

````text
Hacé un video que sorprenda a alguien que no cree que vos tengas algo distinto. Esmerate, es tu última oportunidad de convencer
````

</details>

**Notes:** The creator published the complete Spanish instruction with links to the film and interactive experience. Both Chinese and English are translations. Film quality and the interactive page’s operation have not been independently verified.

**Results and assets:** [Original media and input notes](docs/media.md#media-40).

[Back to the index](#prompt-toc)

---

<a id="prompt-41"></a>
## Case 41: Fantaisie-Impromptu piano roll with physically modeled piano sound

Source: @nayuengin

[Original post](https://x.com/nayuengin/status/2131537966090866692)

<img src="./images/41-nayuengin-2131537966090866692.jpg" width="600" alt="Case 41: Fantaisie-Impromptu piano roll with physically modeled piano sound — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** An environment that can generate audio and render a piano-roll video. The creator specifies no external input file in the prompt.

**English prompt (translation):**

````text
Create a piano-roll video of Fantaisie-Impromptu. It must be correct. Physically model the piano sound so that it is close to a real grand piano, and observe the dynamics as well.
````

**Chinese prompt (translation):**

````text
请制作《幻想即兴曲》的钢琴卷帘视频。内容必须正确。请通过物理建模生成钢琴音色，使其接近真实三角钢琴，并遵守力度变化。
````

<details>
<summary>Japanese original</summary>

````text
幻想即興曲のピアノロール動画を作ってください。正しい状態である必要があります。ピアノの音は物理モデリングして実際のグランドピアノに近い音で強弱も守ってください。
````

</details>

**Notes:** The post explicitly introduces the complete instruction as the prompt used. The creator’s quality assessment has not been turned into a performance guarantee.

**Results and assets:** [Original media and input notes](docs/media.md#media-41).

[Back to the index](#prompt-toc)

---

<a id="prompt-42"></a>
## Case 42: A one-line manzai comedy video request

Source: @nayuengin

[Original post](https://x.com/nayuengin/status/2131514759396876799)

<img src="./images/42-nayuengin-2131514759396876799.jpg" width="600" alt="Case 42: A one-line manzai comedy video request — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** The post specifies no input assets.

**English prompt (translation):**

````text
Hey 6.3 Astra, make a funny manzai comedy video.
````

**Chinese prompt (translation):**

````text
6.3 Astra，做个有趣的漫才喜剧视频吧。
````

<details>
<summary>Japanese original</summary>

````text
6.3Astraくん、なんか面白い漫才動画作って
````

</details>

**Notes:** The creator directly quotes the short instruction addressed to the model. Manzai is a Japanese two-person dialogue comedy form. The model’s subsequent response is not included in the prompt.

**Results and assets:** [Original media and input notes](docs/media.md#media-42).

[Back to the index](#prompt-toc)

---

<a id="prompt-43"></a>
## Case 43: A four-panel social comic without image-generation AI

Source: @nayuengin

[Original post](https://x.com/nayuengin/status/2131535355296043231)

<img src="./images/43-nayuengin-2131535355296043231.jpg" width="600" alt="Case 43: A four-panel social comic without image-generation AI — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** The post specifies no input assets. The prompt explicitly excludes image-generation AI.

**English prompt (translation):**

````text
Deliberately use no image-generation AI at all, and draw a very funny four-panel comic for social media.
````

**Chinese prompt (translation):**

````text
请刻意完全不使用图像生成 AI，为社交媒体画一篇超级有趣的四格漫画。
````

<details>
<summary>Japanese original</summary>

````text
あえて画像生成AIを一切使わずに超面白い4コマ漫画をSNS向けに描いてください
````

</details>

**Notes:** The complete quoted instruction is preserved. The creator describes the result as entirely vector-drawn; that implementation detail has not been added to the prompt.

**Results and assets:** [Original media and input notes](docs/media.md#media-43).

[Back to the index](#prompt-toc)

---

<a id="prompt-44"></a>
## Case 44: A promo video for Multica

Source: @jiayuan_jy

[Original post](https://x.com/jiayuan_jy/status/2131481826615296081)

<img src="./images/44-jiayuan_jy-2131481826615296081.jpg" width="600" alt="Case 44: A promo video for Multica — source preview">

**Text:** Chinese original with an English translation.

**Inputs and environment:** Supply your own product context for Multica. The original post does not publish a complete input asset pack.

**English prompt (translation):**

````text
Help me make a promotional video for Multica.
````

**Chinese prompt (original):**

````text
帮我做一个 Multica 的宣传视频。
````

**Notes:** The post explicitly presents this as its very simple prompt. Superiority to other models is the creator’s assessment and has not been independently reproduced.

**Results and assets:** [Original media and input notes](docs/media.md#media-44).

[Back to the index](#prompt-toc)

---

<a id="prompt-45"></a>
## Case 45: A vertical iced Americano ad made with code

Source: @shenfanlaogou

[Original post](https://x.com/shenfanlaogou/status/2131550071242281022)

<img src="./images/45-shenfanlaogou-2131550071242281022.jpg" width="600" alt="Case 45: A vertical iced Americano ad made with code — source preview">

**Text:** Chinese original with an English translation.

**Inputs and environment:** An environment that can execute code and export video. The original specifies no input assets.

**English prompt (translation):**

````text
Use only code to create a vertical commercial short of about 15 seconds with a live-action look, on the theme of an iced Americano coffee advertisement.
````

**Chinese prompt (original):**

````text
请使用纯代码制作一条15秒左右的竖屏实拍感商业短片，主题是《冰美式咖啡广告》
````

**Notes:** The requirements for about 15 seconds, a vertical format, pure code and a filmed appearance are preserved. No resolution or frame rate has been added.

**Results and assets:** [Original media and input notes](docs/media.md#media-45).

[Back to the index](#prompt-toc)

---

<a id="prompt-46"></a>
## Case 46: A 30-second procedural Astra promo with BGM

Source: @jun1228909

[Original post](https://x.com/jun1228909/status/2131492617477411045)

<img src="./images/46-jun1228909-2131492617477411045.jpg" width="600" alt="Case 46: A 30-second procedural Astra promo with BGM — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** The original excludes media-generation tools. An environment for procedural audiovisual production is required.

**English prompt (translation):**

````text
Show off your capabilities and create the best promotional video for GPT-6.3 Astra. Make it 30 seconds long with background music, and implement it procedurally without using media-generation tools.
````

**Chinese prompt (translation):**

````text
请充分展示你的能力，制作最棒的 GPT-6.3 Astra 宣传片。时长30秒，带背景音乐，不使用媒体生成类工具，以程序化方式实现。
````

<details>
<summary>Japanese original</summary>

````text
あなたの力を誇示する形で、GPT-6.3 Astraの最高のPVを作って。30秒尺、BGM付き、メディア生成系ツールは使わずにプロシージャルに実装
````

</details>

**Notes:** The complete quoted text in the original post is used. Identical prompts appeared under other accounts; this collection retains only one copy.

**Results and assets:** [Original media and input notes](docs/media.md#media-46).

[Back to the index](#prompt-toc)

---

<a id="prompt-47"></a>
## Case 47: Faithfully model Mont Saint-Michel in Blender

Source: @jun1228909

[Original post](https://x.com/jun1228909/status/2131532279201878417)

<img src="./images/47-jun1228909-2131532279201878417.jpg" width="600" alt="Case 47: Faithfully model Mont Saint-Michel in Blender — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** Blender. The original post does not provide a separate original reference pack.

**Production credit:** Astra created the model. The creator says Opus helped produce the demonstration video, so its lighting and cinematography cannot all be attributed to Astra.

**English prompt (translation):**

````text
Use Blender to create a model that faithfully reproduces Mont Saint-Michel.
````

**Chinese prompt (translation):**

````text
使用 Blender，制作一个忠实再现圣米歇尔山的模型。
````

<details>
<summary>Japanese original</summary>

````text
blenderを使ってモンサンミッシェルを忠実に再現したモデルを作って
````

</details>

**Notes:** The original post explicitly quotes the instruction. The creator says Opus made the demonstration video as a quick follow-up. Its lighting and camera work should not all be credited to Astra; this entry collects the Astra modeling instruction.

**Results and assets:** [Original media and input notes](docs/media.md#media-47).

[Back to the index](#prompt-toc)

---

<a id="prompt-48"></a>
## Case 48: A fantasy action comic video with speech bubbles

Source: @ai_teikoku

[Original post](https://x.com/ai_teikoku/status/2131555385811341375)

<img src="./images/48-ai_teikoku-2131555385811341375.jpg" width="600" alt="Case 48: A fantasy action comic video with speech bubbles — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** The post specifies no input assets.

**English prompt (translation):**

````text
Choose the subject yourself and create a fantasy comic video with speech bubbles and plenty of action.
````

**Chinese prompt (translation):**

````text
题材由你决定，请制作一段带对白气泡、动作场面较多的奇幻漫画视频。
````

<details>
<summary>Japanese original</summary>

````text
題材はお任せで、吹き出し付きのアクション多めのファンタジー漫画動画を作って
````

</details>

**Notes:** The creator shows a result of about three minutes, but the duration is outside the quoted prompt and has not been added to the translations.

**Results and assets:** [Original media and input notes](docs/media.md#media-48).

[Back to the index](#prompt-toc)

---

<a id="prompt-49"></a>
## Case 49: An introductory video for LIFE with AI

Source: @shields_pikes

[Original post](https://x.com/shields_pikes/status/2131538199503880576)

<img src="./images/49-shields_pikes-2131538199503880576.jpg" width="600" alt="Case 49: An introductory video for LIFE with AI — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** The book’s content or introductory material. The original post does not disclose a specific input asset pack.

**English prompt (translation):**

````text
Create a clear, engaging introductory video that makes many people want to read LIFE with AI — Survival Strategies for an Era in Which AI Surpasses Humans. I will use it for posting on X.
````

**Chinese prompt (translation):**

````text
请为《LIFE with AI —— AI 超越人类时代的生存策略》制作一个通俗易懂、富有吸引力的介绍视频，让更多人想读这本书。用于发布到 X。
````

<details>
<summary>Japanese original</summary>

````text
『LIFE with AI —— AIが人を超えていく時代の生存戦略』を多くの人が読みたくなるような、わかりやすくて魅力的な紹介動画を作って。Xに投稿する目的で使います。
````

</details>

**Notes:** The post introduces the complete instruction by saying it was the only direction given. The Chinese and English subtitles of the book title are translations; the original Japanese title is retained in the original-language block.

**Results and assets:** [Original media and input notes](docs/media.md#media-49).

[Back to the index](#prompt-toc)

---

<a id="prompt-50"></a>
## Case 50: Overlay film-technique analysis on a creator's music video

Source: @mikumiku_aloha

[Original post](https://x.com/mikumiku_aloha/status/2131550295645884518)

<img src="./images/50-mikumiku_aloha-2131550295645884518.jpg" width="600" alt="Case 50: Overlay film-technique analysis on a creator&#x27;s music video — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** Upload your own music video. The original input video is not stored separately; only media showing the creator’s result is retained.

**English prompt (translation):**

````text
The attached video is a music video I made myself. Generate a video with clear explanatory overlays analyzing the visual expression techniques used in this music video and describing areas for improvement.
````

**Chinese prompt (translation):**

````text
附件视频是我自己制作的 MV。请生成一个视频，在这支 MV 上清晰叠加说明，分析其中使用的影像表现技法并写出改进建议。
````

<details>
<summary>Japanese original</summary>

````text
添付の動画は自作のMVです。このMVで使われている映像表現技法の分析と改善点を記述した説明を分かりやすくオーバーラップさせた動画を生成して
````

</details>

**Notes:** The post clearly marks the complete instruction with separators. Material by other creators in a quoted post is not treated as part of this prompt.

**Results and assets:** [Original media and input notes](docs/media.md#media-50).

[Back to the index](#prompt-toc)

---

<a id="prompt-51"></a>
## Case 51: Autonomously produce an Astra theme song and 9:16 music video

Source: @miyayu_jp

[Original post](https://x.com/miyayu_jp/status/2131553896158122457)

<img src="./images/51-miyayu_jp-2131553896158122457.jpg" width="600" alt="Case 51: Autonomously produce an Astra theme song and 9:16 music video — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** A working Suno MCP, audiovisual rendering tools and a network accessible across devices as required by the task. The Tailscale IP and unused port are placeholders to supply, not ready-to-use addresses.

**English prompt (translation):**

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

**Chinese prompt (translation):**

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
<summary>Japanese original</summary>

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

**Notes:** All constraints from the original multi-part instruction are preserved verbatim. Suno v6 and Apple Metal are production details disclosed by the creator, not additions to the prompt. The original prohibition on committing or pushing media is retained in the translations.

**Results and assets:** [Original media and input notes](docs/media.md#media-51).

[Back to the index](#prompt-toc)

---

<a id="prompt-52"></a>
## Case 52: A 30-second code-rendered spaceship meteor encounter

Source: @leoncha48266927

[Original post](https://x.com/leoncha48266927/status/2131562878901854382)

<img src="./images/52-leoncha48266927-2131562878901854382.jpg" width="600" alt="Case 52: A 30-second code-rendered spaceship meteor encounter — source preview">

**Text:** Chinese original with an English translation.

**Inputs and environment:** An environment that can execute code and render video. The original specifies no input assets.

**English prompt (translation):**

````text
Create a 30-second 3D video rendered entirely with code, realistic and with cinematic image quality, showing a spaceship encountering meteors in space and escaping danger.
````

**Chinese prompt (original):**

````text
制作30秒的3D视频，全代码渲染，写实，电影级画质，表现一艘宇宙飞船在太空遭遇流星并化险为夷的场景
````

**Notes:** The creator was not especially impressed by the result. This entry preserves the actual published instruction and does not present its cinematic goal as a verified outcome.

**Results and assets:** [Original media and input notes](docs/media.md#media-52).

[Back to the index](#prompt-toc)

---

<a id="prompt-53"></a>
## Case 53: A Gothic Sakura shooter UI and HUD brief

Source: @kureakurea01

[Original post](https://x.com/kureakurea01/status/2131538314843000928)

**Image type:** An illustration for a public task-brief template, without a verified Astra result.

<img src="./images/53-kureakurea01-2131538314843000928.jpg" width="600" alt="Case 53: A Gothic Sakura shooter UI and HUD brief — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** A public Astra task-brief template. The image has not been confirmed as an Astra-produced result. An HTML/CSS environment is needed, and the requested outputs also include separate PNG files.

**Case type:** A public task-brief template, not confirmed to have been executed successfully by Astra. The image is not evidence of a verified finished result.

**English prompt (translation):**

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

**Chinese prompt (translation):**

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
<summary>Japanese original</summary>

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

**Notes:** The post describes an app being developed to generate prompts of this kind. It does not establish that Astra successfully executed this brief. The original kureakurea01 credit is retained and must remain clear when using it.

**Results and assets:** [Original media and input notes](docs/media.md#media-53).

[Back to the index](#prompt-toc)

---

<a id="prompt-54"></a>
## Case 54: A 16:9 self-introduction video

Source: @chankostin

[Original post](https://x.com/chankostin/status/2131504654685208843)

<img src="./images/54-chankostin-2131504654685208843.jpg" width="600" alt="Case 54: A 16:9 self-introduction video — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** The creator explicitly says no images or audio were supplied. That is background about the result, not an additional instruction.

**English prompt (translation):**

````text
Make a 16:9 video that best conveys your own appeal.
````

**Chinese prompt (translation):**

````text
制作一段16:9视频，最充分地展现你自身的魅力。
````

<details>
<summary>Japanese original</summary>

````text
自分の魅力がいちばん伝わる動画を16:9で作って
````

</details>

**Notes:** The 16:9 aspect ratio is preserved. The creator says both visuals and music were made with code, but the prompt does not require code; the translations do not add that restriction.

**Results and assets:** [Original media and input notes](docs/media.md#media-54).

[Back to the index](#prompt-toc)

---

<a id="prompt-55"></a>
## Case 55: A two-video challenge with one 3D video

Source: @PAPS1299315

[Original post](https://x.com/PAPS1299315/status/2131511342746271809)

<img src="./images/55-paps1299315-2131511342746271809.jpg" width="600" alt="Case 55: A two-video challenge with one 3D video — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** The original specifies no input assets and requests two videos, one of them in 3D.

**English prompt (translation):**

````text
I want to test your abilities, so make full use of your capabilities and create two videos.
I also want to see your 3D capabilities, so make one of them a three-dimensional 3D video.
````

**Chinese prompt (translation):**

````text
我想测试你的实力，请最大限度发挥你的能力，制作两支视频。
另外，我也想看看你的3D能力，所以其中一支请制作成立体3D视频。
````

<details>
<summary>Japanese original</summary>

````text
あなたの力を試したいので、あなたの能力を最大限に活かして、動画を2本作成してください。
また、3D性能も見たいので、1本は3Dの立体の動画を作成してください
````

</details>

**Notes:** Only the two complete sentences explicitly introduced as the prompt are included. Other model metrics and opinions in the post are not treated as instructions or independently verified facts.

**Results and assets:** [Original media and input notes](docs/media.md#media-55).

[Back to the index](#prompt-toc)

---

<a id="prompt-56"></a>
## Case 56: Transcribe a Fauré piano recording into LilyPond

Source: @aug5thmusic

[Original post](https://x.com/aug5thmusic/status/2131504597432946922) · [Prompt source](https://x.com/aug5thmusic/status/2131504698079559826)

<img src="./images/56-aug5thmusic-2131504597432946922.jpg" width="600" alt="Case 56: Transcribe a Fauré piano recording into LilyPond — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** A piano MP3 recording. The local path in the post belongs to the creator’s environment; the original audio is not in this repository.

**English prompt (original):**

````text
Transcribe this MP3 in LilyPond. `D:\piano.mp3`
````

**Chinese prompt (translation):**

````text
将这个 MP3 转写为 LilyPond 乐谱。`D:\piano.mp3`
````

**Notes:** The post compares the transcription with the original score. The full prompt is in the creator’s reply. The creator specifies Extra High effort.

**Results and assets:** [Original media and input notes](docs/media.md#media-56).

[Back to the index](#prompt-toc)

---

<a id="prompt-57"></a>
## Case 57: Audit agent instructions and API configuration against the model guide

Source: @Voxyz_ai

[Original post](https://x.com/Voxyz_ai/status/2131467351472365956)

**Preview:** The post has no separate result image, and none has been fabricated here.

**Text:** English original with a Chinese translation.

**Inputs and environment:** The project’s AGENTS.md, skills, prompts and API configuration, plus access to the guide being reviewed.

**English prompt (original):**

````text
Read https://developers.openai.com/api/docs/guides/latest-model and review my AGENTS.md, skills, prompts and OpenAI API calls against it. Flag:
1. Broad formatting, coding style or frontend design rules the guide says to try removing.
2. Configs still using Pro or Ultrafast mode.
3. Rules that stop you midway for confirmation, or tasks with no way to verify the result.
4. Audio transcription or frame extraction scripts your native audio and video could replace.

For each, quote my line and the guide's line, and give the smallest fix as a diff. List safety and permission changes separately. Show me first. Don't change anything yet.
````

**Chinese prompt (translation):**

````text
阅读 https://developers.openai.com/api/docs/guides/latest-model，并据此审查我的 AGENTS.md、skills、提示词和 OpenAI API 调用。标出：
1. 指南建议尝试移除的宽泛格式、编码风格或前端设计规则。
2. 仍在使用 Pro 或 Ultrafast 模式的配置。
3. 会让你中途停下来请求确认的规则，或没有办法验证结果的任务。
4. 可以由你的原生音频与视频能力替代的音频转写或视频抽帧脚本。

对每一项，引用我的原句和指南中的原句，并以 diff 给出最小修复。安全与权限方面的改动单独列出。先给我看。现在不要修改任何内容。
````

**Notes:** A public review-task prompt. The post has no separate result image or visualization. Its product-capability claims remain the creator’s statements.

**Results and assets:** [Original media and input notes](docs/media.md#media-57).

[Back to the index](#prompt-toc)

---

<a id="prompt-58"></a>
## Case 58: Create the coolest visual in a single HTML file under 100KB

Source: @gabrielchua

[Original post](https://x.com/gabrielchua/status/2131581548998840666)

<img src="./images/58-gabrielchua-2131581548998840666.jpg" width="600" alt="Case 58: Create the coolest visual in a single HTML file under 100KB — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No asset upload is requested. The environment must support generating and running HTML.

**English prompt (original):**

````text
Without any skills/imagegen/referencing old chats, create the coolest visual you can create in a single HTML file <100KB
````

**Chinese prompt (translation):**

````text
在不使用任何 skills、ImageGen 或参考过去聊天记录的情况下，在一个小于 100KB 的 HTML 文件中，创造出你能做出的最酷视觉效果。
````

**Notes:** The creator specifies GPT-6.3 Astra and Extra High. Original constraints are retained, including less than 100KB and no skills, ImageGen or past-chat access.

**Results and assets:** [Original media and input notes](docs/media.md#media-58).

[Back to the index](#prompt-toc)

---

<a id="prompt-59"></a>
## Case 59: Make a video from material already on the machine

Source: @rvm0n_

[Original post](https://x.com/rvm0n_/status/2131517376009298160)

<img src="./images/59-rvm0n_-2131517376009298160.jpg" width="600" alt="Case 59: Make a video from material already on the machine — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** Usable local assets and permission to access them. Files on the original creator’s machine are not public and are not included here.

**English prompt (original):**

````text
look at the things we have on my machine and create a fire video of whatever you want
````

**Chinese prompt (translation):**

````text
看看我电脑上现有的东西，然后随便选你想做的内容，制作一个很酷的视频
````

**Notes:** The creator reports a result in about 15 minutes. “Fire” is slang for an impressive result, not a request for a fire-themed video.

**Results and assets:** [Original media and input notes](docs/media.md#media-59).

[Back to the index](#prompt-toc)

---

<a id="prompt-60"></a>
## Case 60: Write a Chopin-style piano mazurka in LilyPond

Source: @aug5thmusic

[Original post](https://x.com/aug5thmusic/status/2131526219766358397)

<img src="./images/60-aug5thmusic-2131526219766358397.jpg" width="600" alt="Case 60: Write a Chopin-style piano mazurka in LilyPond — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No asset upload is requested. LilyPond must be available, with audio rendering needed to hear the result.

**English prompt (original):**

````text
In LilyPond, write a mazurka for piano in the style of Chopin.
````

**Chinese prompt (translation):**

````text
使用 LilyPond，写一首肖邦风格的钢琴玛祖卡舞曲。
````

**Notes:** The creator specifies Extra High effort and describes tempo changes and an MP3 performance in the result. These are output details, not added prompt requirements.

**Results and assets:** [Original media and input notes](docs/media.md#media-60).

[Back to the index](#prompt-toc)

---

<a id="prompt-61"></a>
## Case 61: Write a four-part Bach-style chorale in G minor

Source: @aug5thmusic

[Original post](https://x.com/aug5thmusic/status/2131489733289414974)

<img src="./images/61-aug5thmusic-2131489733289414974.jpg" width="600" alt="Case 61: Write a four-part Bach-style chorale in G minor — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No asset upload is requested. LilyPond 2.24 is required.

**English prompt (original):**

````text
In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.
````

**Chinese prompt (translation):**

````text
使用 LilyPond（版本 2.24），写一首巴赫风格的四声部众赞歌，3/4 拍，G 小调。使用两个谱表——女高音和女低音放在上方谱表，男高音和男低音放在下方谱表。只回复代码块。
````

**Notes:** The creator identifies both strengths and problems in the actual piece, including parallel fifths. The result is not presented as perfect.

**Results and assets:** [Original media and input notes](docs/media.md#media-61).

[Back to the index](#prompt-toc)

---

<a id="prompt-62"></a>
## Case 62: Create a funny Super Mario 64 clip

Source: @supermochi64

[Original post](https://x.com/supermochi64/status/2131499999435600355)

<img src="./images/62-supermochi64-2131499999435600355.jpg" width="600" alt="Case 62: Create a funny Super Mario 64 clip — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No full project or asset pack accompanies the prompt. The subject is Super Mario 64.

**English prompt (original):**

````text
Create a funny clip about Super Mario 64
````

**Chinese prompt (translation):**

````text
制作一段关于《超级马里奥64》的搞笑短片
````

**Notes:** The creator describes a result using the style of the 1990s live-action Mario film and a BLJ joke. These describe the output, not requirements in the original prompt.

**Results and assets:** [Original media and input notes](docs/media.md#media-62).

[Back to the index](#prompt-toc)

---

<a id="prompt-63"></a>
## Case 63: Lead a four-model team to build an iOS app with Expo

Source: @mika_systems

[Original post](https://x.com/mika_systems/status/2131505029903515655)

**Image type:** A four-model collaboration visualization made by the creator, not a screenshot of the iOS app running on a device.

<img src="./images/63-mika_systems-2131505029903515655.jpg" width="600" alt="Case 63: Lead a four-model team to build an iOS app with Expo — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** The user’s one-page product idea, callable tools for the four models, Expo/EAS and a developer account. Complete project inputs and credentials are not provided in the post.

**English prompt (original):**

````text
you're the boss of a 4-model team. read my one-page idea and build it as an iOS app with Expo. you plan, split and check. the code goes to Claude Fable 5.2. the App Store listing, privacy policy and onboarding copy are yours. translations and small fixes go to GPT-6.2 Sol. competitor and keyword research goes to Gemini 4 Neon. never spend an expensive model on a cheap job. give every job a fresh context, then have a fresh reviewer run the app and test it against the idea. when everything passes, build with eas build, upload with eas submit and message me once it's ready for review
````

**Chinese prompt (translation):**

````text
你是一个四模型团队的负责人。阅读我的一页创意，并用 Expo 将它做成 iOS 应用。你负责规划、拆分任务和检查。代码交给 Claude Fable 5.2。App Store 商店介绍、隐私政策和引导文案由你负责。翻译和小修复交给 GPT-6.2 Sol。竞品与关键词研究交给 Gemini 4 Neon。不要用昂贵的模型做廉价任务。给每个任务一个新的上下文，然后让一位新的审查者运行应用，并对照创意进行测试。一切通过后，使用 eas build 构建，使用 eas submit 上传，并在它准备好送审时通知我
````

**Notes:** The original describes the full orchestration and upload requirements. This entry only preserves the public prompt; it does not execute the build, upload or notification actions. Reported screen counts, runtime and submission status have not been independently checked. The post explicitly identifies its image as the creator’s four-model collaboration visualization, not an app running on an iOS device.

**Results and assets:** [Original media and input notes](docs/media.md#media-63).

[Back to the index](#prompt-toc)

---

<a id="prompt-64"></a>
## Case 64: Create a launch video for Higgsfield

Source: @baran__robin

[Original post](https://x.com/baran__robin/status/2131546810984603878)

<img src="./images/64-baran__robin-2131546810984603878.jpg" width="600" alt="Case 64: Create a launch video for Higgsfield — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** Product information about Higgsfield. The post does not publish the production assets or project with the prompt.

**English prompt (original):**

````text
Create a launch video for @higgsfield_ai. Make no mistakes.
````

**Chinese prompt (translation):**

````text
为 @higgsfield_ai 制作一支发布视频。不要出错。
````

**Notes:** The creator reports a 26-minute production time. This result has not been reproduced here.

**Results and assets:** [Original media and input notes](docs/media.md#media-64).

[Back to the index](#prompt-toc)

---

<a id="prompt-65"></a>
## Case 65: Create a compelling 60-second vertical video

Source: @gavinpurcell

[Original post](https://x.com/gavinpurcell/status/2131559222446014765)

<img src="./images/65-gavinpurcell-2131559222446014765.jpg" width="600" alt="Case 65: Create a compelling 60-second vertical video — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No asset upload is requested. An execution environment that can create and deliver video is required.

**English prompt (original):**

````text
create the most compelling 60 second vertical video you can think of. make it insanely watchable and hook the viewer immediately. i leave the topic and style of video up to you but avoid all ai cliches and truly push it to be something special
````

**Chinese prompt (translation):**

````text
制作一支你能想到的最有吸引力的 60 秒竖屏视频。让它极其耐看，并在开头立即抓住观众。视频的主题与风格由你决定，但要避开所有 AI 套路，真正努力做出特别的作品
````

**Notes:** The complete original includes the later requirements to choose a subject freely and avoid AI clichés. An aggregator’s index truncated them; they were restored from the original post here.

**Results and assets:** [Original media and input notes](docs/media.md#media-65).

[Back to the index](#prompt-toc)

---

<a id="prompt-66"></a>
## Case 66: Chase Hamilton at Interlagos and switch to wireframe

Source: @kleytonsolinho

[Original post](https://x.com/kleytonsolinho/status/2131510568762868194)

<img src="./images/66-kleytonsolinho-2131510568762868194.jpg" width="600" alt="Case 66: Chase Hamilton at Interlagos and switch to wireframe — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** Real W14 engine audio and the corresponding radio speech. The post does not provide separate audio inputs or a complete project.

**English prompt (original):**

````text
Create a 30-second video chasing Hamilton’s #44 Mercedes. Switch to blue wireframe at the Senna S. Use real W14 engine audio and return to 3D when Bono radios “It’s Hammer Time!”
````

**Chinese prompt (translation):**

````text
制作一段 30 秒的视频，追拍汉密尔顿的 44 号梅赛德斯赛车。在塞纳 S 弯切换为蓝色线框视图。使用真实的 W14 引擎音频，并在 Bono 通过无线电说出“It’s Hammer Time!”时切回三维画面
````

**Notes:** The original 30-second duration, wireframe-switch timing and audio-trigger conditions are preserved.

**Results and assets:** [Original media and input notes](docs/media.md#media-66).

[Back to the index](#prompt-toc)

---

<a id="prompt-67"></a>
## Case 67: Make a three-minute movie of a star collapsing into a black hole

Source: @42_gravity

[Original post](https://x.com/42_gravity/status/2131507813952389615)

<img src="./images/67-42_gravity-2131507813952389615.jpg" width="600" alt="Case 67: Make a three-minute movie of a star collapsing into a black hole — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No asset upload is requested. An environment that can execute video production is required.

**English prompt (original):**

````text
Make a 3 mins extremely high quality movie of a star collapsing into a black hole.
````

**Chinese prompt (translation):**

````text
制作一部 3 分钟、质量极高的影片，内容是一颗恒星塌缩为黑洞。
````

**Notes:** A public creative instruction. The original post identifies the model as 6.3-Astra-Max.

**Results and assets:** [Original media and input notes](docs/media.md#media-67).

[Back to the index](#prompt-toc)

---

<a id="prompt-68"></a>
## Case 68: Create a Wallace and Gromit-style Christmas clip

Source: @mattbyrom

[Original post](https://x.com/mattbyrom/status/2131512700437983522)

<img src="./images/68-mattbyrom-2131512700437983522.jpg" width="600" alt="Case 68: Create a Wallace and Gromit-style Christmas clip — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No assets or full project are published with the prompt.

**English prompt (original):**

````text
Create me a funny 10 second Wallace and Gromit style video about Christmas
````

**Chinese prompt (translation):**

````text
为我制作一段关于圣诞节的搞笑视频，采用《超级无敌掌门狗》（Wallace and Gromit）的风格，时长 10 秒
````

**Notes:** The creator reports receiving the result after 10 minutes and 18 seconds. The original requirement is a 10-second clip; waiting time has not been mistaken for video duration.

**Results and assets:** [Original media and input notes](docs/media.md#media-68).

[Back to the index](#prompt-toc)

---

<a id="prompt-69"></a>
## Case 69: Orbit a modern car driving down a highway

Source: @GuntherWrite

[Original post](https://x.com/GuntherWrite/status/2131526622432096632)

<img src="./images/69-guntherwrite-2131526622432096632.jpg" width="600" alt="Case 69: Orbit a modern car driving down a highway — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** The creator reports rendering locally with an RTX 5060 Ti and Blender. The full project and input files are not published.

**English prompt (original):**

````text
Show me what your new video generation capabilities can do. Create a video of a modern car driving down a highway with the camera orbiting around it. Make it as realistic as possible
````

**Chinese prompt (translation):**

````text
让我看看你的新视频生成能力能做到什么。制作一段现代款汽车在公路上行驶的视频，镜头围绕汽车环绕运动。让它尽可能真实
````

**Notes:** The creator says no AI video generator was used; the car and sound were made with code. The opening sentence omitted by an aggregator is restored. The Ferrari 458 Spider model and V8 audio are not added as prompt requirements.

**Results and assets:** [Original media and input notes](docs/media.md#media-69).

[Back to the index](#prompt-toc)

---

<a id="prompt-70"></a>
## Case 70: Codebase to launch video with Blender and ElevenLabs

Source: @bryann2k

[Original post](https://x.com/bryann2k/status/2131529914180645098)

<img src="./images/70-bryann2k-2131529914180645098.jpg" width="600" alt="Case 70: Codebase to launch video with Blender and ElevenLabs — source preview">

**Text:** French original with Chinese and English translations.

**Inputs and environment:** Supply your own code repository and configure Blender and ElevenLabs voiceover access. The post does not provide a complete reproducible repository and asset pack.

**English prompt (translation):**

````text
Familiarize yourself with the repository. You have access to Blender, and to ElevenLabs for the voiceover. Make me a launch video in one shot
````

**Chinese prompt (translation):**

````text
了解一下这个代码仓库，你可以使用 Blender，并使用 ElevenLabs 配音。一次性为我制作一支发布视频
````

<details>
<summary>French original</summary>

````text
Prends connaissance du repo, tu as accès à Blender et ElevenLabs pour la voix. Oneshot moi une vidéo de lancement
````

</details>

**Notes:** The French post publishes the instruction in quotation marks. Five minutes and a one-shot result are the creator’s reports, not independently reproduced findings. Both Chinese and English are translations, without added shots or duration requirements.

**Results and assets:** [Original media and input notes](docs/media.md#media-70).

[Back to the index](#prompt-toc)

---

<a id="prompt-71"></a>
## Case 71: Build a huge haunted vampire cathedral in Minecraft

Source: @jan_volad

[Original post](https://x.com/jan_volad/status/2131540127071564158)

<img src="./images/71-jan_volad-2131540127071564158.jpg" width="600" alt="Case 71: Build a huge haunted vampire cathedral in Minecraft — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** The creator ran this in Minecraft. Prepare the game and an environment the agent can control; the prompt itself specifies no toolchain.

**English prompt (original):**

````text
Build a huge haunted vampire cathedral
````

**Chinese prompt (translation):**

````text
建造一座巨大的闹鬼吸血鬼教堂
````

**Notes:** The post explicitly identifies this as the prompt used for a same-task comparison and quotes it in full. Runtime, cost and winner assessments are creator reports. This entry preserves the instruction, not an independent benchmark conclusion.

**Results and assets:** [Original media and input notes](docs/media.md#media-71).

[Back to the index](#prompt-toc)

---

<a id="prompt-72"></a>
## Case 72: 3D wingsuit flight through a neon city at night

Source: @axndy__

[Original post](https://x.com/axndy__/status/2131549502469439868)

<img src="./images/72-axndy__-2131549502469439868.jpg" width="600" alt="Case 72: 3D wingsuit flight through a neon city at night — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No input assets are specified. An environment for building and running 3D games is required; the full project is not published.

**English prompt (original):**

````text
make an extremely impressive 3D wingsuit game, flying through a neon city at night. go all out.
````

**Chinese prompt (translation):**

````text
制作一款极其惊艳的 3D 翼装飞行游戏，在夜间的霓虹都市中飞行。全力以赴。
````

**Notes:** The instruction is quoted after “same prompt for both.” No frame rate, duration or rendering library has been added. The comparison video and quality assessment are creator reports.

**Results and assets:** [Original media and input notes](docs/media.md#media-72).

[Back to the index](#prompt-toc)

---

<a id="prompt-73"></a>
## Case 73: A true-to-life Dubai walkthrough

Source: @robinebers

[Original post](https://x.com/robinebers/status/2131542467845726327)

<img src="./images/73-robinebers-2131542467845726327.jpg" width="600" alt="Case 73: A true-to-life Dubai walkthrough — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** 3D development, research and execution tools. The creator reports later running in persistent mode for four days, but neither the original project nor a complete execution log is public. That duration has not been added to the prompt.

**English prompt (original):**

````text
i want you to build a true-to-life Dubai walkthrough, quite realistic. with the most up-to-date information stores. i want to be able to walk around, have fairly realistic physics, a day that turns into night. i want to be able to jump on marina yachts, hire jet skis, GTA 6ish!
````

**Chinese prompt (translation):**

````text
我想让你制作一个贴近现实、相当写实的迪拜漫游。商铺信息要采用最新资料。我希望能够四处行走，拥有相当真实的物理效果，还有从白天过渡到夜晚的一天。我希望能够跳上海湾码头的游艇、租用水上摩托，像 GTA 6 那样！
````

**Notes:** All English inside the original quotation marks is preserved, including the nonstandard wording “with the most up-to-date information stores.” The Chinese version interprets this as current information about shops. The creator’s descriptions of blueprints, Street View, building details and frame rate are not added to the prompt and have not been independently reproduced.

**Results and assets:** [Original media and input notes](docs/media.md#media-73).

[Back to the index](#prompt-toc)

---

<a id="prompt-74"></a>
## Case 74: Turn a reference object into an animated mechanical bird

Source: @gizakdag

[Original post](https://x.com/gizakdag/status/2131522144416764387)

<img src="./images/74-gizakdag-2131522144416764387.jpg" width="600" alt="Case 74: Turn a reference object into an animated mechanical bird — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** “It” refers to an object or context supplied earlier. The post does not publish that original input file; prepare your own reference object. The current video thumbnail previews the result and is not a confirmed input reference.

**English prompt (original):**

````text
Turn it into a mechanical bird and animate it.
````

**Chinese prompt (translation):**

````text
把它变成一只机械鸟，并让它动起来。
````

**Notes:** The post quotes the complete short instruction. The original object, materials, camera setup and animation specifications have not been inferred from the result or added to the prompt.

**Results and assets:** [Original media and input notes](docs/media.md#media-74).

[Back to the index](#prompt-toc)

---

<a id="prompt-75"></a>
## Case 75: Shock me with 3D and animation, without ImageGen

Source: @kdnbmb

[Original post](https://x.com/kdnbmb/status/2131493724316213388)

<img src="./images/75-kdnbmb-2131493724316213388.jpg" width="600" alt="Case 75: Shock me with 3D and animation, without ImageGen — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No input assets are specified. The original prohibits imagegen but specifies no other production tool.

**English prompt (original):**

````text
Shock me in 3D and Animation without imagegen
````

**Chinese prompt (translation):**

````text
用 3D 和动画震撼我，不使用 imagegen
````

**Notes:** The creator quotes this instruction after “I asked the model to” and says no particular subject was specified. Audio and film content describe the result and are not added to the prompt.

**Results and assets:** [Original media and input notes](docs/media.md#media-75).

[Back to the index](#prompt-toc)

---

<a id="prompt-76"></a>
## Case 76: A game of pirate ships firing cannons at each other

Source: @akakuma0219

[Original post](https://x.com/akakuma0219/status/2131561938668945746)

<img src="./images/76-akakuma0219-2131561938668945746.jpg" width="600" alt="Case 76: A game of pirate ships firing cannons at each other — source preview">

**Text:** Japanese original with Chinese and English translations.

**Inputs and environment:** The creator describes the result as Three.js code without Blender. That is a disclosed implementation detail, not a tool restriction in the original instruction. A playable URL is provided, but no complete project accompanies the prompt.

**English prompt (translation):**

````text
Make a game where pirate ships fire cannons at each other
````

**Chinese prompt (translation):**

````text
制作一个海盗船用大炮互相射击的游戏
````

<details>
<summary>Japanese original</summary>

````text
海賊船で大砲で撃ち合うゲーム作って
````

</details>

**Notes:** The creator’s Japanese post quotes the request immediately before the phrase meaning “when I told it.” Only the request itself is extracted. The reported 20 minutes and production method are creator statements. Demo: https://blacktide.ododo1981.chatgpt.site

**Results and assets:** [Original media and input notes](docs/media.md#media-76).

[Back to the index](#prompt-toc)

---

<a id="prompt-77"></a>
## Case 77: A red steam train crossing a snowy viaduct toward a mountain castle

Source: @0chob

[Original post](https://x.com/0chob/status/2131510805732774155)

<img src="./images/77-0chob-2131510805732774155.jpg" width="600" alt="Case 77: A red steam train crossing a snowy viaduct toward a mountain castle — source preview">

**Text:** English original with a Chinese translation.

**Inputs and environment:** No input assets are specified. The original specifies Three.js and 16 seconds.

**English prompt (original):**

````text
a red steam train crossing a snowy viaduct to a castle in the mountains. three.js. 16 seconds
````

**Chinese prompt (translation):**

````text
一列红色蒸汽火车穿过白雪覆盖的高架桥，驶向山间的城堡。three.js。16秒
````

**Notes:** Published after the official release, this post directly supplies the complete instruction with “same prompt for both” and does not say it was routed. Only the public instruction and creator demonstration are retained, not model rankings or quality conclusions. This creator’s other pre-release model-identification guesses were excluded.

**Results and assets:** [Original media and input notes](docs/media.md#media-77).

[Back to the index](#prompt-toc)

---


## Model and related resources

- [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
- [Official developer documentation](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra)

Model, mode and tool names in the prompts are retained as written by the creators. Tool availability and model plans depend on the environment you use.

## Repository files

| File | Contents |
| -------------------------------------- | ---------------------------------- |
| [README.md](README.md) | Chinese page with 79 public bilingual prompts and originals |
| [README_en.md](README_en.md) | English version and case index |
| [docs/showcase.md](docs/showcase.md) | 20 result or workflow demonstrations |
| [100.md](100.md) | Compatibility index for cases 1–99 |
| [docs/media.md](docs/media.md) | Previews, remote output videos and input requirements |
| [docs/sources.json](docs/sources.json) | Snapshots of public source text and media URLs |
| [docs/playbook.md](docs/playbook.md) | Choose a prompting approach for the task |
| [index.html](index.html) | Local image gallery |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Bilingual case contribution format |
| [NOTICE.md](NOTICE.md) | Creator credits and third-party rights |

Open `index.html` directly to browse the local gallery. For an HTTP preview, run `python -m http.server 8000` in this directory.

## License and credits

Updated December 14, 2026. The compilation documents use [CC BY 4.0](LICENSE). Rights to third-party prompts, images, videos and assets remain with their respective creators; see [NOTICE.md](NOTICE.md).

This is an independent community compilation and is not affiliated with OpenAI.
