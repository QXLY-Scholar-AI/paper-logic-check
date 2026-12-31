# 论文主线自查 · paper-logic-check

从审稿人的阅读顺序出发，把研究问题、方法、证据和结论放在一起核对。适用于中英文论文、提纲和部分章节。输出包括主线核对表、最多三条优先修改建议，以及有原文依据的改写示例。作者需逐项复核，工具不预测录用结果。

## 下载

- [下载跟练包，含 Skill、5 条提示词、虚构稿件、逐题数据和核对说明](https://github.com/QXLY-Scholar-AI/paper-logic-check/releases/download/v1.0.0/paper-logic-check-practice.zip)
- [只下载 Skill](https://github.com/QXLY-Scholar-AI/paper-logic-check/releases/download/v1.0.0/paper-logic-check.zip)
- [查看所有版本](https://github.com/QXLY-Scholar-AI/paper-logic-check/releases)

## 用 Codex 开始

1. 解压跟练包，在 Codex 中打开能看到 01 至 06 和 paper-logic-check 文件夹的那一层目录。无需全局安装。
2. 在新对话中粘贴下面这段话。

> 请先读取 paper-logic-check/SKILL.md，只看 01 至 04 号材料。请列出研究问题、方法、证据和结论，标明原文位置。哪些结论超出了现有证据？先不要读 05 和 06。

3. 拿到初步意见后，再发第二条。

> 现在读 05 号逐题记录。按题号对齐两个版本，分别计算限时成功率、各自成功任务的平均用时，以及共同成功任务的平均用时。不要把空值填成零。说明哪句结论需要修改，给出最小修改稿。

4. 打开 06 号文件核对。练习为虚构数据，不代表真实模型表现。

## 换成自己的论文

新建一个项目目录，只放解压后的 paper-logic-check 文件夹和允许处理的论文副本。用 Codex 打开项目，将下面的论文文件名换成自己的。

> 请按 paper-logic-check/SKILL.md 检查《我的论文.docx》。逐条对照引言提出的问题、方法设计、结果和结论。标明原文位置，最多列出三处最影响判断的问题。分清哪些能靠改写解决，哪些需要补分析。不要直接修改原稿。

若想保留首次阅读的视角，分别在两个独立的新对话里只给引言和只给结果。最后再把两轮意见连同全文放在一起核对。已经读过全文时，只能做全文复核。

请遵守学校、研究机构和期刊对 AI 与数据使用的要求。不要上传保密审稿件、未经许可的未发表稿件或敏感研究数据。请勿将论文提交到此公开仓库或 Issues。
