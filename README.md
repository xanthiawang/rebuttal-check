# rebuttal-check

返修投稿前核对回复信（rebuttal letter）的 Skill。它对照编辑决定信、审稿意见、修订稿和补充材料，检查三件事：

1. 编辑在决定信里单独提的要求，回复信有没有交代。
2. 每条审稿意见有没有逐字保留、逐个问题答到。
3. 回复信里每一句“我们已经修改”，修订稿里能不能找到原句和位置。

它只核对，不改写，找不到证据就写找不到。

依据 Nature Methods 编辑部社论 [How to write a rebuttal letter](https://www.nature.com/articles/s41592-026-03261-0)，Nat. Methods 23, 1919 (2026)。

## 安装

- Claude Code：把 `rebuttal-check` 文件夹放进项目的 `.claude/skills/` 或 `~/.claude/skills/`，对话里说“请用 rebuttal-check 核查这封回复信”。
- 其他能读本地文件的助手：把 `rebuttal-check/SKILL.md` 和材料放在同一个文件夹，提示词开头写“请按 SKILL.md 的要求”。

## 先拿公开材料试一遍

SemaPlex 论文的评审文件、正文和补充材料都按 CC BY 4.0 公开，可以直接下载来练习：

- 论文：https://doi.org/10.1038/s41592-026-03343-z
- 同行评审文件：https://static-content.springer.com/esm/art%3A10.1038%2Fs41592-026-03343-z/MediaObjects/41592_2026_3343_MOESM3_ESM.pdf
- 补充材料：https://static-content.springer.com/esm/art%3A10.1038%2Fs41592-026-03343-z/MediaObjects/41592_2026_3343_MOESM1_ESM.pdf

这份评审文件没有单独的修订稿，用正式发表版代替。我们的实测结果和人工复核在 [examples/semaplex](examples/semaplex)，自己跑之前先别看。

## 用在自己的稿子之前

- 确认期刊和合作者允许把审稿意见和未发表稿件交给 AI 工具处理，很多期刊要求审稿意见保密。
- 去掉身份信息和敏感数据。
- Skill 的结论要自己复核。它标出的“漏答”，有一部分只是理解上的分歧。

科技面NextAI，2026 年 12 月。
