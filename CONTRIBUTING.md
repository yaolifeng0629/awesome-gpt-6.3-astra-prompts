# 如何投稿 / Contributing

收录公开社区的 GPT-6.3 Astra 提示词与效果，保留作者原文和来源。

Collect public GPT-6.3 Astra prompts and results with original wording and creator credit.

## 案例格式 / Case format

正文统一保留：标题、来源、配图、中英文提示词。其他语言的原文放在折叠区，多轮指令按原顺序保留。

Keep each case to a title, plain-text credit, preview and bilingual prompts. Preserve other original languages in expandable sections, and retain multi-turn order.

````markdown
<a id="prompt-N"></a>
### 案例 N：标题

来源：@handle

<img src="images/N-example.jpg" width="600" alt="效果预览">

**英文提示词（原文）：**

```text
The complete original prompt.
```

**中文提示词（译文）：**

```text
完整中文译文。
```
````

原文为中文时交换原文与译文标记；原文为日文等其他语言时，中英文均标作译文，并单独保留原文。

For a Chinese original, reverse the labels. For other original languages, label both English and Chinese as translations and preserve the original separately.

## 分类与来源记录 / Categories and source records

- 按视频与代码动画、图像与三维、游戏与模拟、音视频分析与教学、音乐创作、设计与开发分类，不另设新增批次。
- 同步 [README.md](README.md)、[英文版](README_en.md)、[兼容索引](100.md) 和 [来源快照](docs/sources.json)，保留旧编号。
- 原帖与提示词回复、输入要求、配图用途和复现说明写入[素材清单](docs/media.md)及来源快照，不放进每条示例。
- 只有效果或任务描述时放入[展示区](docs/showcase.md)，不改写成作者的完整提示词。

Group cases by subject rather than submission batch. Update both READMEs, the compatibility index and source records while preserving IDs. Store source links, input requirements, media roles and reproduction notes in the media inventory and source data. Keep demonstrations without complete prompts in the showcase.

## 提交方式 / Submit a contribution

使用仓库的 Issues 提交新增提示词或资料更正；直接修改内容时提交 Pull Request。

Use the repository’s Issues for a new prompt or correction, or open a pull request for direct changes.

## 来源和授权 / Sources and rights

仅使用公开材料并遵守原作者授权。原文与译文明确区分，未公开的指令不作补造。

Use public material under the creator’s terms. Distinguish originals from translations and do not reconstruct unpublished instructions.
