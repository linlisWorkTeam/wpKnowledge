# RepoProbe 试跑：领域知识什么时候能帮到 Agent？

> 2026-12-15 · 研究摘要 · 10 个仓库、68 道开发题；432 道保留题未使用。

<details lang="en">
<summary>English summary</summary>

A paired pilot on 68 repository questions found that independently selected relevant evidence outperformed the current retrieval pipeline on the technical rubric. The pilot does not establish that structured knowledge cards consistently outperform source excerpts, or that gains carry over to coding tasks. The next study should compare retrieval strategies on fixed historical snapshots and evaluate unseen repositories with hidden acceptance tests.

</details>

## 先说结论

有用的证据能帮上忙，但当前检索经常没把它找出来。在同一轮对照里，DeepSeek V4.1 Flash 的闭卷技术得分率是 **30.73%**，原始检索是 **27.89%**，独立选取相关证据是 **41.15%**。独立选证比原始检索高 **13.26 个百分点**。这是给到更相关证据时的观测差值，还不能算自动检索的收益。下文的技术得分率是按评分规则得到的分值占比，与“整题满分率”分开报告。

## 怎么做的

- 使用 RepoProbe 的第三方原题，覆盖 10 个仓库的 68 道开发题。同一轮按题配对比较，每次作答重新开会话；下列几轮使用的对照组不同，增益不能直接相加。
- 答卷封存后才开始隐藏验收。在裁判校准轮，167 份不同答卷重复匿名评分，有分歧追加第三票。作答与评分用同一型号的模型，但在独立会话中；这个做法仍不能排除同源偏差。
- 历史证据实验发现，沿用的 68 个基准快照里有 67 个晚于原问题提出时间。这是可能泄漏的条件，不代表已经发现 67 次泄漏。该轮重新选择早于提问的源码；用于对照的 Issue、PR 也过时间检查，并排除题面直接引用和高度重合文本。重建边界后的绝对分数不与旧轮直接比较。
- 保留 432 道题，待检索方案和验收规则冻结后再开封。下文不提供题面、标准答案、逐题输出或隐蔽测试细节。

## 哪些改法有证据

| 对照 | 观察到的结果 | 现在可以怎么用 |
| --- | --- | --- |
| 独立选证 vs 原始检索 | 技术得分率 41.15% vs 27.89% | 把检索相关性排在文档格式之前。 |
| 原文＋SKILL vs 规则卡＋SKILL | 仓库等权得分 40.39% vs 41.27%，题目等权结果方向反转；平均输入 3,185 vs 3,525 token | 原文方案约少 9.65% 输入 token，尚不能宣称质量等效，规则卡也未显示稳定优势。 |
| 全文复查＋真实行为反馈 vs 固定初答 | 68 题中修正 1 道原未满分题；在 31 道有真实行为测试的题上，技术均分由 46.95 升至 53.05 | 答案细节有改善信号，整题正确率的增益仍未确立。 |
| 局部纠错＋严格核验 | 37 处实际局部修改全部未获放行；校准时也出现已知正确修改被拒 | 先修核验逻辑，再考虑让它自动决定保留或回退。 |

裁判校准中，两次盲评的技术分完全一致率为 81.93%，满分判定一致率为 97.59%，有 36 份答卷需要第三票。某组只多对一两道题时，评分波动足以改变判断。真实行为测试目前主要是函数级验证，还不能代表完整应用和真实代码交付。

## 下一轮怎么验

在同一批题、同一历史源码、同一模型和工具条件下，比较关键词、语义、混合和多轮主动检索。一起保留「源码可用但无额外知识」和「独立选证」两组，区分知识能不能帮忙与系统能不能找到它。加入过期或冲突证据，观察模型是否会回到当前源码核对。在开发题确定方案后，再一次性使用保留题；另选未见仓库的真实修改任务，由独立隐藏测试验收。

报告至少分列整题通过率、技术得分、输入／输出 token、端到端耗时，并报告按仓库配对的不确定性。当前还没有充分证据说线上运行能稳定提速或省 token。

## 来源与边界

- 数值来自 2026-12-13 的本地 RepoProbe 试验摘要，本文是人工可读的脱敏整理，未重新执行实验，也不包含可独立复算的原始数据。
- [domain-knowledge #56](https://github.com/linlisWorkTeam/domain-knowledge/pull/56) 公开记录了另一支 TinyXML2 静态／行为评测路线。其题型、样本和结论与本文分开，不合并计数。
