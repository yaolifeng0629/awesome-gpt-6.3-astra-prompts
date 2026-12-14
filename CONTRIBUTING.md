# 如何投稿 / Contributing

收录公开社区发布的 GPT-6.3 Astra 提示词与效果。请核对原帖和回复，保留作者指令，再补齐中英文版本。

Collect public community prompts and demonstrations. Check the original post and replies, preserve the author's instructions, and provide both Chinese and English versions.

## 投稿内容 / Required information

1. **来源 / Credit**：使用纯文本 `来源：@handle`；另起一行提供原帖及提示词回复的链接。
2. **原文 / Original**：保留原始语言、数值、约束、文件名和多轮顺序。标明哪一版是原文、哪一版是译文；日文等第三种语言原文放在可展开区域；原文为日文时，中文和英文两个版本都标为译文。
3. **双语 / Bilingual prompts**：中文和英文均提供完整可复制代码块。翻译保持原意，额外建议写在代码块外。
4. **效果 / Output**：效果图或视频缩略图放在 `images/`，附清晰 alt 文本；视频链接写在条目和 [媒体清单](docs/media.md) 中。
5. **输入 / Inputs**：说明需要上传的参考图、原视频、分层素材和工具。区分模型输入与结果预览；没有原始输入文件时明确标注。
6. **验证 / Verification**：说明是否实际复现。作者报告的耗时、额度和质量评价，标为作者自述。

Preserve the original wording and provide faithful translations. Put author credit in plain text, with source links on separate lines. For a Japanese original, label both the Chinese and English versions as translations and retain the Japanese original separately. Identify required inputs separately from output previews, and distinguish creator reports from independently reproduced results.

## 放在哪 / Where to add a case

- 已公开完整提示词：加入 [README.md](README.md)，同步 [英文目录](README_en.md) 和 [画廊](index.html)。
- 只有效果或任务描述：加入 [docs/showcase.md](docs/showcase.md)，注明未公开完整提示词。
- 保持已有案例编号；更新 [100.md](100.md) 兼容索引及 [媒体清单](docs/media.md)。

Add complete public prompts to `README.md`. Add demonstrations without a complete public prompt to `docs/showcase.md`; keep the missing prompt explicit. Keep existing IDs and update the English index, gallery, compatibility index and media inventory.

## Markdown 模板 / Template

下面模板以英文原文为例；中文原文时交换原文、译文标注。展示页中的图片路径使用 `../images/`。

The template assumes an English original. Reverse the original/translation labels for a Chinese original; for a Japanese original, label both Chinese and English blocks as translations. Use `../images/` for images in `docs/showcase.md`.

````markdown
<a id="prompt-N"></a>
## 案例 N：标题

来源：@handle

[原帖](https://x.com/handle/status/ID) · [提示词回复](https://x.com/handle/status/REPLY_ID)

<img src="./images/N-example.jpg" width="300" alt="效果说明">

**玩法：** 分类与一句话说明。

**输入素材：** 需要上传的文件；未保存的原始输入要明确说明。

**英文提示词（原文） / English prompt (original)：**

```text
The complete original prompt.
```

**中文提示词（译文） / Chinese prompt (translation)：**

```text
完整中文译文。
```

<details>
<summary>日文原文 / Japanese original（仅原文为日文时保留此区域）</summary>

```text
日本語の原文。
```

</details>

**效果与备注：** 作者自述、复现状态及结果视频链接。

[返回目录](#prompt-toc)
````

## 来源和授权 / Sources and rights

仅使用公开材料，遵守原作者的授权条件。原文、译文和整理者补充应能明确区分。未公开的完整提示词保持缺失状态；任务描述与效果展示不计入双语提示词数量。

Use public material under the creator's terms. Label originals, translations and editorial notes clearly. A task description or demonstration does not count as a complete public prompt.

## 新增资料优先顺序 / New-source priority

新增完整案例放到 README 和画廊现有条目之前，旧 ID 与锚点保持不变。同步来源快照、素材分类、英文入口、兼容索引与计数。仅视频展示不计为完整提示词，文章封面不作为实测成品。

Put new public prompts first while retaining IDs. Keep snapshots, media roles, English index, compatibility links and counts in sync. Catalog-only demonstrations do not increase the prompt count.

## 提交方式 / Submit a contribution

- [新增提示词 / Submit a prompt](https://github.com/yaolifeng0629/awesome-gpt-6.3-astra-prompts/issues/new?template=new-prompt.yml)
- [资料更正与链接问题 / Report a correction](https://github.com/yaolifeng0629/awesome-gpt-6.3-astra-prompts/issues/new?template=correction.yml)
- 直接修改内容时提交 Pull Request，按模板保留原始来源、原文与译文标记、配图用途和复现状态。

For direct changes, open a pull request and retain source attribution, original/translation labels, media roles and reproduction status.
