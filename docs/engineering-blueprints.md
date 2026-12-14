# 九套工程蓝图 / Engineering blueprints

来源：@BeatAPI

[原始合集](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts) · [CC BY 4.0 许可](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/LICENSE.md) · [返回优先资源](resources.md)

这九套是上游原创任务模板，**没有实测模型结果或成品预览**，独立于本库 79 条社区文字指令及 99 个案例计数。英文逐字保留；本库增加中文译文和导航，属于有署名的改编。预算是目标条件。源数据快照与原文摘要见 [engineering-blueprints.json](engineering-blueprints.json)。

- [穿过微缩拱廊的长镜头](#blueprint-blender-dolly)
- [给拉丝金属转台布光](#blueprint-blender-turntable)
- [校准 Three.js 轨道镜头](#blueprint-threejs-rail)
- [按时间预算比较数值积分](#blueprint-clock-quadrature)
- [断点续做 CPU 矩阵核实验](#blueprint-clock-matrix)
- [测量击掌声与闪光的时间差](#blueprint-av-clap)
- [核对镜头切换与口播字幕](#blueprint-av-caption)
- [跨三个服务平滑新增字段](#blueprint-agent-schema)
- [用标量基线校验分块图像滤波](#blueprint-agent-image-kernel)

<a id="blueprint-blender-dolly"></a>
## 穿过微缩拱廊的长镜头

来源：@BeatAPI

[原文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/prompts/blender-dolly.md)

**建议预算：** 4h。未实测。

**英文提示词（原文）：**

````text
Start from a factory Blender scene. Use bpy to build seven identical arches on a 2 m grid and a 35 mm camera on a Bezier path. Animate a 96-frame push at 24 fps. Keep the third arch centered within the middle third of the image. Render frames 1, 24, 48, 72 and 96 at 640×360, then make a contact sheet. Check clipping, camera roll and spacing one at a time. Save scene.blend, build.py and a CSV with frame, camera transform and defect. Stop after two passing grids or the deadline.
````

**中文提示词（译文）：**

````text
从 Blender 出厂默认场景开始。使用 bpy 在间距 2 米的网格上建造七个相同拱门，让 35 毫米摄影机沿贝塞尔路径运动。以 24fps 制作 96 帧向前推进的镜头。让第三个拱门保持在画面中间三分之一区域的中央。以 640×360 渲染第 1、24、48、72、96 帧，制作联系表。每次只检查穿模、相机滚转和间距中的一项。保存 scene.blend、build.py，以及包含帧号、相机变换和缺陷的 CSV。在连续两轮检查表通过或到达截止时间时停止。
````

<a id="blueprint-blender-turntable"></a>
## 给拉丝金属转台布光

来源：@BeatAPI

[原文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/prompts/blender-turntable.md)

**建议预算：** 4h。未实测。

**英文提示词（原文）：**

````text
With Blender and bpy, bevel a cylinder, assign a brushed-metal material and arrange three area lights. Keyframe a 360-degree turn in 120 frames with linear interpolation. Fix exposure and render twelve equally spaced views. Inspect highlight continuity and the silhouette against a gray card. Adjust only the light size per pass. Deliver the .blend, twelve frames, render settings and a log of accepted and reverted changes. Stop when the seam matches the opening orientation within one degree.
````

**中文提示词（译文）：**

````text
使用 Blender 和 bpy，为圆柱体倒角，赋予拉丝金属材质，布置三盏区域灯。用线性插值在 120 帧中旋转 360 度。固定曝光，渲染十二个等间隔视角。以灰卡为参照检查高光连续性和轮廓。每轮只调整灯光尺寸。交付 .blend 文件、十二帧图像、渲染设置，以及接受和撤销修改的日志。旋转接缝与起始朝向的差异小于一度时停止。
````

<a id="blueprint-threejs-rail"></a>
## 校准 Three.js 轨道镜头

来源：@BeatAPI

[原文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/prompts/threejs-rail.md)

**建议预算：** 6h。未实测。

**英文提示词（原文）：**

````text
Use a locally installed Three.js project, a fixed camera FOV and a seeded row of pillars. Move the camera along a CatmullRomCurve3 at constant arc-length increments. Capture 180 transforms at 30 fps and screenshots at the start, midpoint and end. Compare successive travel distances against the median, then correct nonuniform sampling. Resume from a saved checkpoint after every pass. Deliver the runnable scene, transform CSV and before/after maximum deviation. Target less than 2% variation and stop at the deadline.
````

**中文提示词（译文）：**

````text
使用本地已安装的 Three.js 项目、固定摄影机视场角和由固定种子生成的一排柱子。让摄影机以等弧长步长沿 CatmullRomCurve3 移动。以 30fps 记录 180 个变换，在起点、中点和终点截图。将相邻行程距离与中位数比较，修正不均匀采样。每轮从已保存检查点继续。交付可运行场景、变换 CSV，以及修正前后的最大偏差。目标是变化小于 2%，到截止时间停止。
````

<a id="blueprint-clock-quadrature"></a>
## 按时间预算比较数值积分

来源：@BeatAPI

[原文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/prompts/clock-quadrature.md)

**建议预算：** 4h。未实测。

**英文提示词（原文）：**

````text
Given an empty Python project, integrate x^4 on [0,1] with midpoint and Simpson rules at four doubled mesh sizes. Use 1/5 as the independent reference. Record error and observed convergence order for each size in results.csv. Write a Clock checkpoint with elapsed minutes, remaining allowance and next experiment after each sweep. Add a failing odd-grid test for Simpson. Stop when convergence and test criteria pass, or after four hours. Include failed trials in the report.
````

**中文提示词（译文）：**

````text
从空 Python 项目开始，在 [0,1] 上分别用中点法和辛普森法积分 x^4，使用四组依次加倍的网格规模。以 1/5 为独立参考值。在 results.csv 中记录每种规模的误差和观测收敛阶。每轮扫描后写入 Clock 检查点，包含已用分钟数、剩余额度和下一个实验。为辛普森法增加一条应当失败的奇数网格测试。收敛和测试标准通过或满四小时时停止，报告中保留失败试验。
````

<a id="blueprint-clock-matrix"></a>
## 断点续做 CPU 矩阵核实验

来源：@BeatAPI

[原文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/prompts/clock-matrix.md)

**建议预算：** 24h。未实测。

**英文提示词（原文）：**

````text
Start with a seeded 128×128 FP32 matrix pair and a scalar CPU reference. Compare blocked multiplication at tile sizes 8, 16 and 32. Save compiler flags, dimensions and CPU model. For each pass measure a warm-up and five repeats, keep the median, and reject candidates whose max absolute error exceeds 1e-3. Persist a JSON checkpoint before changing tiles. Resume from the last completed trial. Limit wall time to 24 hours and return the fastest passing trial with raw timings.
````

**中文提示词（译文）：**

````text
从固定随机种子的两组 128×128 FP32 矩阵和标量 CPU 参考实现开始。比较分块尺寸为 8、16、32 的矩阵乘法。保存编译参数、矩阵维度和 CPU 型号。每轮先预热，再重复测量五次，取中位数；最大绝对误差超过 1e-3 的候选不接受。切换分块尺寸前保存 JSON 检查点。从最后完成的试验继续。实际总耗时限制为 24 小时，返回最快且通过校验的试验及原始计时。
````

<a id="blueprint-av-clap"></a>
## 测量击掌声与闪光的时间差

来源：@BeatAPI

[原文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/prompts/av-clap.md)

**建议预算：** 原模板未指定。未实测。

**英文提示词（原文）：**

````text
Supply a ten-second test clip you own with a flash and a clap near seconds 2, 5 and 8. Ask the model to inspect both native audio and video when the client accepts this input. For each pair return the visual frame timestamp, audio onset timestamp, signed offset and confidence. Use ffprobe to record time bases and compare estimates with manually marked events. Replay the largest disagreement once. Report uncertainty to one frame and retain the original file hash.
````

**中文提示词（译文）：**

````text
提供一段你拥有权利的十秒测试视频，在约第 2、5、8 秒出现闪光和击掌。当客户端接受这类输入时，让模型同时检查原生音频与视频。对每组事件返回视觉帧时间戳、声音起始时间戳、带正负号的时间差和置信度。用 ffprobe 记录时间基准，与人工标注事件比较。对偏差最大的一处回放一次。以一帧为粒度报告不确定性，并保留原始文件的哈希值。
````

<a id="blueprint-av-caption"></a>
## 核对镜头切换与口播字幕

来源：@BeatAPI

[原文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/prompts/av-caption.md)

**建议预算：** 原模板未指定。未实测。

**英文提示词（原文）：**

````text
Provide a rights-cleared narrated clip with three cuts and a timestamped subtitle file. Inspect the native tracks, list shot boundaries and quote only the supplied subtitle cues. Replay two seconds around each boundary. Produce a CSV with shot, start, spoken cue, subtitle interval and overlap in milliseconds. Mark uncertain speech as unknown. Compare the CSV against a human annotation and report mismatches with their time base.
````

**中文提示词（译文）：**

````text
提供一段权利已确认、含三次镜头切换的旁白视频，以及带时间戳的字幕文件。检查原始音视频轨道，列出镜头边界，只引用所提供的字幕条目。回放每个边界前后各两秒。生成 CSV，包含镜头、起点、口播内容、字幕区间和毫秒级重叠量。不确定的语音标为 unknown。将 CSV 与人工标注比较，报告不匹配处及其时间基准。
````

<a id="blueprint-agent-schema"></a>
## 跨三个服务平滑新增字段

来源：@BeatAPI

[原文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/prompts/agent-schema.md)

**建议预算：** 4h。未实测。

**英文提示词（原文）：**

````text
Use a local toy monorepo with an orders producer, a queue consumer and a web view. Add optional delivery_window while preserving reads of old JSON. Build fixtures for absent, null and populated values. Trace the value at every boundary and migrate the consumer before the producer. Run the three fixture cases through the whole flow, record output snapshots and test rollback by restoring the old producer. Deliver the diff, test commands and compatibility matrix.
````

**中文提示词（译文）：**

````text
使用本地演示 monorepo，包含订单生产者、队列消费者和网页视图。新增可选的 delivery_window，保持旧 JSON 可读。为字段缺失、null 和有值三种情况制作测试夹具。追踪该值经过每个边界的过程，先迁移消费者，再迁移生产者。让三种夹具通过整个流程，记录输出快照；恢复旧生产者以验证回滚。交付差异、测试命令和兼容性矩阵。
````

<a id="blueprint-agent-image-kernel"></a>
## 用标量基线校验分块图像滤波

来源：@BeatAPI

[原文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/prompts/agent-image-kernel.md)

**建议预算：** 6h。未实测。

**英文提示词（原文）：**

````text
In a local image-processing project implement a 3×3 box blur with clamped borders. Generate a constant image, a corner impulse and a seeded random 37×53 image. Run the scalar implementation first and preserve the fixtures. Add a tiled CPU implementation and compare every pixel against the oracle. Verify edge handling separately, benchmark five warmed-up runs and log median latency. Stop on the first mismatch and save its coordinates plus a 3×3 neighborhood.
````

**中文提示词（译文）：**

````text
在本地图像处理项目中实现边界钳制的 3×3 方框模糊。生成常量图像、角点脉冲和固定随机种子的 37×53 图像。先运行标量实现，保留测试夹具。再增加分块 CPU 实现，将每个像素与参考实现比较。单独验证边缘处理，预热后基准测量五次，记录延迟中位数。第一次发现不匹配就停止，保存坐标及其 3×3 邻域。
````
