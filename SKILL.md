---
name: chempartner-en-terminology
description: 睿智医药业绩交流会中译英。先查术语库，再用行业英文，避免逐字直译。正式稿只用「已采用」的译法。
---

# 睿智医药英文术语与表达

用于把睿智医药（ChemPartner）的中文业绩交流会材料译成或核对成英文。重点是医药财报和投资者关系的行业说法，不是逐字对应。

## 查库

打开当前版本 `ChemPartner_英文术语与表达库_v0.3.xlsx`（v0.2 保留作对照）。

1. 先查「术语表」：词、短语、单位、名称。
2. 再查「句式与标题」：整句标题、正文句。
3. 同一中文两表都有时，以「已采用」为准。冲突时不要自行选定，留给维护人裁定。
4. 需要看同行怎么写时，到「同行对照」按中文查找。

## 哪些译法能进正式稿

- 只用状态为「已采用」的译法。
- 「同行通用·待确认」「待确认」「待核对」可以参考，不能直接写进定稿。
- 库里没有的说法：不要编一个定稿译法。新增一行，状态标「待确认」。

## 避免直译

- 先弄清中文要表达的意思，再按英文业绩材料的习惯组句，不要按汉语词序逐字对应。
- 「不建议的直译」列里的说法不要用。
- 不为了显得地道而改动数字、限定、逻辑或语气。
- 可参考的外部技能：[zh-en-translation-polish](https://github.com/horacelubfa/zh-en-translation-polish)。它只做中译英，用来排查中式英语。它没有医药投资者关系术语。用词以本库为准；本库「已采用」的译法优先于该技能的润色建议。

## 不能改的内容

- 官方口号照录，不改写。封面：Become a trusted partner for innovators in the global life sciences field。封底：To empower pharmaceutical innovation comprehensively, allowing life to meet hope sooner.
- 法定名称：ChemPartner PharmaTech Co., Ltd.；品牌 ChemPartner；股票代码 300149。
- 数字、正负号、百分比照原稿。第 5 页标题 197.69% / 176.30% 与图表 +196.60% / +177.36% 不一致，两边都保留。
- 第 11 页章节号「I.」是原稿笔误，照录。
- 页脚「Page X of 13」照录，即使实际有 14 页。
- 单位不换算：亿元 → Unit: RMB 100 million；万元 → Unit: RMB 10,000。不写成 billion。

## 项目设计与自我进化

项目结构、四个角色（抽取 → 对照 → 提议 → 入库）和自我进化一圈的流程，见 [docs/项目设计.md](docs/项目设计.md)。用户给参考案例时：先在工作簿「参考案例」表登记，再按该流程处理。案例不直接覆盖词库。

## 怎么改库

- 自我迭代是追加，不是覆盖。新说法加在表末，新编号，状态「待确认」。
- 要替换旧条目时，不删旧行。旧行改为「不采用」，新行写明替代的旧编号。
- 每次修改都在「修订记录」追加一行。
- 只有维护人，或维护人指定的同事，可以把状态改为「已采用」或「不采用」。

## 依据等级

从高到低：

1. 睿智官方英文
2. 同行 CRO/CDMO 英文业绩材料
3. 一般医药投资者关系英文
4. 仅为建议

## 可一并参考的外部技能

上文「避免直译」已写明可参考 [zh-en-translation-polish](https://github.com/horacelubfa/zh-en-translation-polish)。下面五个也可以作为可用的外部技能，用来组织句子、减少直译。用词由本库决定；本库「已采用」的译法优先于这些外部技能的润色或改写建议。medical-en-zh-glossary 和 accounting-audit-en-zh 方向是英译中，不列入这里。

- [academic-translation](https://github.com/infometa/workbuddyskills/tree/main/skills/academic-translation)：直译、反思、雅化，专门修 Chinglish。
- [baoyu-translate](https://github.com/JimLiu/baoyu-skills)：重写而不是逐词翻译，并合并内置术语表和用户术语表。
- [VerbaShift](https://github.com/huangboryac-web/verbashift)：直译、反思、联网查证、本地化重写、风格化，带翻译记忆。
- [sci-translation-skill](https://github.com/mylc2010/sci-translation-skill)：理工和医学论文的中译英，术语表锁定后再正式翻译，后面有独立审校。
- [medical-literature-translation](https://github.com/qitong/medical-literature-translation)：医学文献中英双向翻译，可累积术语库，新确认的术语会回写。
