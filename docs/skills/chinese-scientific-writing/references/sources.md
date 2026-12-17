# 样本与适用范围

## 设计参考

以下为编写时查阅的开源说明。使用本技能无需安装这些项目。

- [zLanqing 的写作模块](https://github.com/zLanqing/codex-claude-academic-skills/blob/main/research-writing-skill/SKILL.md)与[计算模块](https://github.com/zLanqing/codex-claude-academic-skills/blob/main/scientific-toolkit-skill/SKILL.md)提供了分开处理写稿、计算与绘图的思路。这里改用控制系统和机械工程案例。
- [Findddx 的中文学术写作模块](https://github.com/Findddx/codex-cn-paper-skills/blob/main/chinese-academic-writing-cn/SKILL.md)启发了主张与证据的对应检查。审阅按问题选择视角，无需固定轮数。
- [DawnJson 的中文润色模块](https://github.com/DawnJson/zh-paper-polish/blob/main/SKILL.md)启发了改前改后核对。保留准确表达，检查数值与引用的归属。未移植其脚本、语料或文风阈值。

## 首轮中文期刊观察

选取 2025 年前 3 期，每期按目录取前 10 个带 DOI 的学术条目，剔除序言后不向后补。下表统计中文摘要正文中含指定字面文本的篇数，每篇每项最多计一次，排除标题、关键词及英文摘要。链接指向期刊目录。

| 期刊与期次 | 定位范围 | 摘要数 | 含“仿真” | 含 % 或 ％ |
|---|---|---:|---:|---:|
| [自动化学报 51(1)](https://www.aas.net.cn/cn/article/2025/1) | 1–173 页 | 10 | 4 | 0 |
| [自动化学报 51(2)](https://www.aas.net.cn/cn/article/2025/2) | 233–390 页 | 10 | 2 | 1 |
| [自动化学报 51(3)](https://www.aas.net.cn/cn/article/2025/3) | 489–630 页，排除专刊序言 | 9 | 4 | 0 |
| [中国机械工程 36(1)](https://www.cmemo.org.cn/CN/volumn/volumn_1544.shtml) | DOI 尾号 001–010 | 10 | 2 | 1 |
| [中国机械工程 36(2)](https://www.cmemo.org.cn/CN/volumn/volumn_1545.shtml) | DOI 尾号 001–010 | 10 | 3 | 2 |
| [中国机械工程 36(3)](https://www.cmemo.org.cn/CN/volumn/volumn_1546.shtml) | DOI 尾号 001–010 | 10 | 7 | 4 |

摘要中有无百分号不能反映量化程度。例如《中国机械工程》36(2) 第 3 篇按不同驾驶循环报告续驶里程增量，使用绝对量就能说明工程效果。写作时先选择读者能解释的指标，再决定是否补相对变化。“仿真”一词也不能区分数值例证、对比验证和实物试验。综述、专刊及栏目次序会影响样本构成，不据此对期刊排序或设置合格线。

另查阅下列文章网页中的图题，用于设计证据展示顺序。

- [表征学习，图 1–7](https://www.aas.net.cn/cn/article/doi/10.16383/j.aas.c240230?viewType=HTML) 可从结构差异过渡到性能比较和任务消融。
- [编队控制，图 1–7](https://www.aas.net.cn/cn/article/doi/10.16383/j.aas.c240405?viewType=HTML) 可先交代物理构型和坐标，再给出轨迹、状态和输入。
- [有限时域控制，图 1–7](https://www.aas.net.cn/cn/article/doi/10.16383/j.aas.c240446?viewType=HTML) 可将不同算例的状态与输入成对安排，以便检查性能代价。

本轮依据为摘要和部分图题，未做全文句法、证明结构或图形版式统计。数学审阅和复现建议属于工程核查方法。正式投稿时以目标期刊现行指南为准。

## 后续适配

对新刊先核实指南和栏目。按每期前 5–10 篇、每刊约 30 篇取样，登记卷期、顺序、文类、DOI 和可见范围。全文可用时按理论、实验、综述分开考察引言如何提出缺口、定理怎样引入假设、图表如何支撑主张、结论如何限定范围。优先记录可复核的例外，不照搬句子。保留来源链接和归纳结果，原始 PDF 留在用户本地。

## 全文样本

[《自动化学报》2026 年批次](aas.md)单独统计。与前述 2025 年摘要样本分开使用。

新增批次先按 DOI 去重，识别网络首发与正式版，核对缺页、双栏错序、公式提取和图题。以实际收到的材料为准，区分可统计的全文、仅可见摘要和序言。对有代表性的定理、图表和结论返回原页检查。记录样本范围、定位依据、反例和适用条件。刊物偏好写入对应期刊文档，跨刊通用的做法再并入写作、审阅或仿真文档。样本不能替代最新投稿指南。
