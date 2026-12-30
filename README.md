<h1 align="center">
  <img src="assets/cover.svg" width="100%" alt="Research Skill · 从论文精读到实验复盘">
</h1>

<p align="center">
  <a href="#快速开始">快速开始</a> &nbsp;·&nbsp; <a href="#五个技能">技能</a> &nbsp;·&nbsp; <a href="#研究示例">示例</a> &nbsp;·&nbsp; <a href="docs/deep-learning-research-sop.md">深度学习科研 SOP</a> &nbsp;·&nbsp; <a href="skills/5-skill-research-workflow.md">流程规范</a>
</p>

**Research Skill** 是一组供 AI 助手使用的中文研究指令。五个 Skill 帮你核对论文中的证据、提出可检验的假设，并在实验后追踪哪些结论成立、哪些问题仍待验证。

每一步都保留来源和证据位置。回看一个研究想法时，你可以追溯到提出它的那张图、那段原文或那次实验。

准备开展一个深度学习项目？[深度学习科研 SOP｜从确定方向到论文投稿](docs/deep-learning-research-sop.md) 按八个阶段列出参考用时、任务和验收标准，附文献分析表、Idea 筛选表和投稿前检查清单。

## 快速开始

把仓库克隆到本地，用能读取项目文件的 AI 助手打开仓库目录。

```bash
git clone https://github.com/yifeistarwang-coder/research-skill.git
cd research-skill
```

把下面的 `paper.pdf` 换成助手能读取的论文路径，然后发送这段提示词。

```text
请按 skills/analyze-paper/SKILL.md
分析 paper.pdf，提取核心结论。
逐条标注页码、图表和适用条件。
分开列出作者主张、直接证据和你的推断。
无法核验的内容标为未知。
最后输出 ANALYSIS_PACKAGE。
```

> [!TIP]
> 已经做完实验？可以从 [记录实验](skills/record-experiment/SKILL.md) 开始。提供原始日志、配置和已有计划，保留失败的运行。没有预先制定计划时，请注明这一点。

## 五个技能

按研究进度选择入口。点击技能名可以查看完整指令和输出模板。

| 技能 | 任务与产出 |
| :--- | :--- |
| [analyze-paper](skills/analyze-paper/SKILL.md) | 对照原文、图表与实现，整理出附有证据位置的**论文分析包**。 |
| [deep-read](skills/deep-read/SKILL.md) | 用**证据矩阵**比对不同来源，找出哪些现象可能解释研究问题。 |
| [discover-innovation](skills/discover-innovation/SKILL.md) | 把候选解释写成**研究方案卡**，列出预测、对照和判断标准。 |
| [record-experiment](skills/record-experiment/SKILL.md) | 核对计划和实际操作，在**实验记录**中保留所有运行与偏差。 |
| [squeeze-experiment](skills/squeeze-experiment/SKILL.md) | 检查结果是否稳健，在**分析报告**中说明适用条件和其他可能的解释。 |

**方案确定后，由你或其他工具执行研究。** 拿到原始数据后再记录和分析实验。把新发现连同证据交回 `deep-read`，更新矩阵后再决定下一轮验证什么。

## 研究示例

**分段练习能让人记得更久吗？** 下面用一个虚构的学习实验，演示同一个问题怎样贯穿五个技能。

1. **读论文**　论文报告分段练习组在一周后得分更高。核对方法部分后，发现这组的总练习时间也更长。
2. **建矩阵**　把“分段练习是否有效”和“两组练习时长不同”放在一起。多出来的练习时间可能解释分数差异。
3. **定方案**　随机分组，一组连续练习 30 分钟，另一组连续三天每天练 10 分钟。统一材料和测试方式，比较最后一次练习结束一周后的得分。

   *执行研究，保存每次练习的起止时间和测试记录。*

4. **记实验**　逐人核对实际练习时长，记录漏练、超时和缺考情况，同时保留原始分组。
5. **复盘结果**　检查两组缺考率是否不同，评估缺失数据对结论的影响。把尚未排除的解释带回证据矩阵。

<details>
<summary><strong>展开查看后续调用提示词</strong></summary>

在同一对话中逐步发送。换到新对话时，请附上前一步的输出和相关原始材料。

**02　整合证据**

```text
按 skills/deep-read/SKILL.md 的 Mode C 整合上一步的 ANALYSIS_PACKAGE。
构建问题 × 现象矩阵，列出可能机制、替代解释和证据位置。
输出 MODE_C_PACKAGE，推荐一个值得验证的连接点并给出编号。
```

**03　设计验证**

```text
按 skills/discover-innovation/SKILL.md 处理 MODE_C_PACKAGE 中推荐的连接点。
设计一个最小可行研究，写清预测、对照、主要指标和什么结果会推翻假设。
输出 IDEA_PACKAGE，保留连接点编号和证据来源。
```

**04　完成实验后记录事实**

```text
按 skills/record-experiment/SKILL.md 对照 IDEA_PACKAGE 和我提供的原始记录。
列出全部运行、异常、排除项和计划偏差，缺失的材料单独标记。
输出 EXPERIMENT_RECORD。
```

**05　分析结果并更新矩阵**

```text
按 skills/squeeze-experiment/SKILL.md 分析 EXPERIMENT_RECORD 和原始证据。
检查结果的不确定性、适用条件和替代解释，输出 SQUEEZE_REPORT。
再按 skills/deep-read/SKILL.md 将新证据增量合并到原有的 Mode C 矩阵。
```

</details>

## 如何读懂证据矩阵

`deep-read` 只支持 **Mode C**。它把研究问题（P）与观察到的现象（F）交叉比对，列出可能的机制（M）和证据位置（E）。值得进一步检验的关联会获得一个连接点编号（C）。

| 证据状态 | 如何解读 |
| :--- | :--- |
| `verified` | 当前材料有可定位的直接证据，关键条件已记录。 |
| `partial` | 有部分证据，仍有条件、替代解释或数据缺口需要核查。 |
| `unknown` | 材料不足，无法判断。不能据此认定没有效果。 |

查看[研究流程规范 v1.0](skills/5-skill-research-workflow.md)，了解五类输出的必填字段、编号关系和交接检查清单。
