# 优先资源与收录说明

2026-12-14 核对。先翻海量目录，再复制本库逐条回查过的指令；上游作品数与本库提示词数分别计数。

| 资源 | 本次核对与使用 |
|---|---|
| [BeatAPI 中文 Awesome](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/README.zh-CN.md) · [英文](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts) | 128 个案例；顶层 19 条标为原文。另收录 [9 套双语工程蓝图](engineering-blueprints.md)。来源：@BeatAPI |
| [fengyi 海量作品合集](https://github.com/fengyiqicoder/awesome-gpt-6.3-astra) | 231 个作品条目＋142 个仅视频演示；目录已合并到本库。来源：@fengyiqicoder |
| [藏师傅玩法与提示词](https://www.woshipm.com/ai/6509676.html) | 中式梦核、SVG、像素场景、播客与修音；保存参考图和工作流截图。来源：@op7418 |
| [16 个中文玩法](https://juejin.cn/post/7718219697041113124) | 作者明示部分指令有改写；新增噪点藏字与二维码树。来源：@AI信息Gap |
| [12 种官方与社区玩法](https://x.com/suversal/status/2131645116213600345) | 嵌入代码块中的录屏质检、两阶段解说模板已完整收录。来源：@suversal |
| [圆明园 24 小时制作长文](https://x.com/Khazix0918/status/2132291944424558742) | 完整重建指令、子 Agent 写实审查；新成品单列。来源：@Khazix0918 |
| [卡兹克 Skills](https://github.com/KKKKhazix/khazix-skills) | 7 个通用工作流技能，保留独立入口。来源：@Khazix0918 |
| [Charlie Hills：4 个 build 指南](https://charliehills.ai/guides/gpt-6-3-astra) | 公开首页可读，后续要求免费注册；仅列入口，未获取 4 段完整指令。来源：Charlie Hills |
| [Tenten 提示词课程](https://tenten.co/learning/gpt-6-3-astra-prompting-course/) | 直接读取 HTTP 403；仅列入口，未验证其 10 组指令。来源：Tenten |

[资源细目、官方能力和许可](resources.md) · [完整去重作品目录](community-catalog.md) · [目录 JSON](community-catalog.json) · [来源快照](sources.json)

## 官方能力边界

来源：@OpenAI

[官方发布](https://openai.com/index/introducing-gpt-6-3-astra/) · [官方 RSS](https://openai.com/news/rss.xml) · [开发者指南](https://developers.openai.com/api/docs/guides/latest-model.md)

- 官方发布日期为 2026-12-11；RSS 时间折算北京时间为 2026-12-12 03:00。
- 原生理解音频和视频；本库三维、动画与成片主要通过代码和工具生成，未据此宣称模型原生输出视频文件。
- API 单任务持续模式上限为 24 小时；长时间工作不承诺每个任务都能成功。
- 三倍用量比较针对 Plus、Pro、Business 的同档 GPT-6.2 Astra。定价与实际可用范围以当前官方文档为准。

## 合集如何进入本库

- fengyi：清单本身 [CC0](https://github.com/fengyiqicoder/awesome-gpt-6.3-astra/blob/main/LICENSE)。保留标题、作者、原帖、预览、成品入口及上游热度快照，再排序、合并去重。
- BeatAPI：代码 MIT，目录编排与原创蓝图 [CC BY 4.0](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts/blob/main/LICENSE.md)。本库仅导入目录元数据并说明改动；作品描述没有转换成逐字指令。
- 第三方图片、视频和作品权利仍属于创作者。目录许可不自动覆盖媒体。
- 同一原帖合并为一条发现记录；一个帖子也可能包含多个作品，目录条目数不等于独立作品或提示词数。

## 中文文章与指南

- 藏师傅：文章署名与 @op7418 简介交叉核对，收录参考图驱动指令、输入参考与工作流截图；Midjourney 参考图单独标注。
- 掘金：页面署名 @AI信息Gap，明示部分中文指令有改写。新增条目署给文章作者，未当成原演示作者逐字原文。
- @suversal：参考模板保留整理者署名；从 X Article 的 Markdown 实体补全普通正文提取遗漏的代码块。
- @Khazix0918：本次长文发布于 2026-12-14。圆明园原文与成品直链保留；清明上河图和太空电梯的新成品单列展示，未公开新一轮完整指令。
- Charlie Hills：仅核实公开目录和免费注册提示，未获取后续正文。
- Tenten：HTTP 403，未获取课程全文，也未将用户提供的“10 组提示词”升级为已验证数量。

## Khazix Skills

来源：@Khazix0918

[主仓与说明](https://github.com/KKKKhazix/khazix-skills) · [MIT 许可](https://github.com/KKKKhazix/khazix-skills/blob/main/LICENSE)

| Skill | 独立入口 |
|---|---|
| agent-cast | [SKILL.md](https://github.com/KKKKhazix/khazix-skills/blob/main/agent-cast/SKILL.md) |
| leader | [SKILL.md](https://github.com/KKKKhazix/khazix-skills/blob/main/leader/SKILL.md) |
| storage-analyzer | [SKILL.md](https://github.com/KKKKhazix/khazix-skills/blob/main/storage-analyzer/SKILL.md) |
| aihot | [SKILL.md](https://github.com/KKKKhazix/khazix-skills/blob/main/aihot/SKILL.md) |
| neat-freak | [SKILL.md](https://github.com/KKKKhazix/khazix-skills/blob/main/neat-freak/SKILL.md) |
| hv-analysis | [SKILL.md](https://github.com/KKKKhazix/khazix-skills/blob/main/hv-analysis/SKILL.md) |
| khazix-writer | [SKILL.md](https://github.com/KKKKhazix/khazix-skills/blob/main/khazix-writer/SKILL.md) |

它们是通用工作流，不计作 Astra 独立实测提示词；本库没有安装或执行这些技能。

## 相关原作者工程

来源：@_kzr

[Cryptbound](https://github.com/keijiro/astra-cryptbound) · [作者两轮指令与概念图说明](https://github.com/keijiro/astra-cryptbound/blob/main/Docs/Prompts.md)

长任务书保留原始入口，未节录成不完整任务；其中的计费账户和预算授权不是本项目执行权限。
