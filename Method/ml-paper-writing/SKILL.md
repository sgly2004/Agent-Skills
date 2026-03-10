---
name: ML 论文写作
description: 为NeurIPS、ICML、ICLR、ACL、AAAI、COLM撰写可直接投稿的ML/AI论文。当从研究仓库撰写论文、进行文献综述、查找相关工作、验证引用或准备终稿投稿时使用。包括LaTeX模板、引用验证工作流以及论文发现/评估标准。
version: 1.0.0
author: Orchestra Research
license: MIT
tags: [Academic Writing, NeurIPS, ICML, ICLR, ACL, AAAI, COLM, LaTeX, Paper Writing, Citations, Research]
dependencies: [semanticscholar, arxiv, habanero, requests]
---

# 顶级AI会议论文写作指南

为 **NeurIPS、ICML、ICLR、ACL、AAAI 和 COLM** 撰写可直接投稿的论文提供专家级指导。本技能融合了顶级研究人员（Nanda、Farquhar、Karpathy、Lipton、Steinhardt）的写作理念与实用工具：LaTeX模板、引用验证API和会议检查清单。

## 核心写作理念：协作式写作

**论文写作是协作式的，但 Claude 应该主动提供初稿。**

典型工作流程始于包含代码、结果和实验产出物的研究仓库。Claude 的角色是：

1. **理解项目**——探索仓库、结果和现有文档
2. **交付完整初稿**——对贡献有把握时直接写
3. **搜索文献**——使用网页搜索和API查找相关引用
4. **通过反馈循环打磨**——当研究者提供输入时
5. **只在真正不确定关键决策时才提问**

**核心原则**：要主动。如果仓库和结果清晰，就直接写出完整初稿。不要在每个部分都卡住等反馈——研究者很忙。产出具体内容让他们可以反馈，然后再根据回应迭代。

---

## ⚠️ 关键原则：绝对不要编造引用

**这是AI辅助学术写作中最重要的规则。**

### 问题
AI生成的引用有 **约40%的错误率**。编造的参考文献——不存在的论文、错误的作者、年份错误、DOI造假——是严重的学术不端行为，可能导致直接拒稿或撤稿。

### 规则
**永远不要凭记忆写 BibTeX 条目。必须通过程序化方式获取。**

| 操作 | ✅ 正确做法 | ❌ 错误做法 |
|--------|-----------|----------|
| 添加引用 | 搜索API → 验证 → 获取BibTeX | 凭记忆写BibTeX |
| 对某篇论文不确定 | 标记为 `[需要引用]` | 猜测参考文献 |
| 找不到确切的论文 | 注明："占位符 - 待验证" | 发明一个听起来相似的论文 |

### 当无法验证引用时

如果无法程序化验证某个引用，必须：

```latex
% 显式占位符 - 需要人工验证
\cite{PLACEHOLDER_author2024_verify_this}  % TODO: 验证此引用存在
```

**一定要告知研究者**："我将 [X] 个引用标记为需要验证的占位符。我无法确认这些论文是否存在。"

### 推荐：安装 Exa MCP 进行论文搜索

为了获得最佳论文搜索体验，建议安装 **Exa MCP**，提供实时学术搜索：

**Claude Code:**
```bash
claude mcp add exa -- npx -y mcp-remote "https://mcp.exa.ai/mcp"
```

**Cursor / VS Code**（添加到MCP设置）：
```json
{
  "mcpServers": {
    "exa": {
      "type": "http",
      "url": "https://mcp.exa.ai/mcp"
    }
  }
}
```

Exa MCP 支持以下搜索：
- "查找2023年后发表的RLHF语言模型论文"
- "搜索Vaswani的transformer架构论文"
- "获取可解释性方面稀疏自编码器的最新工作"

然后使用Semantic Scholar API验证结果并通过DOI获取BibTeX。

---

## 工作流程0：从研究仓库开始

开始写论文时，先理解项目：

```
项目理解：
- [ ] 步骤1：探索仓库结构
- [ ] 步骤2：阅读README、现有文档和关键结果
- [ ] 步骤3：与研究者确认主要贡献
- [ ] 步骤4：查找代码库中已引用的论文
- [ ] 步骤5：搜索其他相关文献
- [ ] 步骤6：一起构思论文结构
- [ ] 步骤7：根据反馈迭代撰写各部分
```

**步骤1：探索仓库**

```bash
# 了解项目结构
ls -la
find . -name "*.py" | head -20
find . -name "*.md" -o -name "*.txt" | xargs grep -l -i "result\|conclusion\|finding"
```

注意寻找：
- `README.md` - 项目概述和声称
- `results/`、`outputs/`、`experiments/` - 关键发现
- `configs/` - 实验设置
- 现有的 `.bib` 文件或引用
- 任何草稿文档或笔记

**步骤2：查找现有引用**

检查代码库中已引用的论文：

```bash
# 查找现有引用
grep -r "arxiv\|doi\|cite" --include="*.md" --include="*.bib" --include="*.py"
find . -name "*.bib"
```

这些是 Related Work 的高价值起点——研究者已经认为它们相关。

**步骤3：明确贡献**

动笔前，与研究者明确确认：

> "根据我对仓库的理解，主要贡献似乎是 [X]。
> 关键结果显示 [Y]。这是您想要的论文定位吗，
> 还是我们应该强调不同的方面？"

**不要假设叙事——一定要与人类确认。**

**步骤4：搜索更多文献**

使用网页搜索查找相关论文：

```
可尝试的搜索查询：
- "[主要技术] + [应用领域]"
- "[基线方法] 对比"
- "[问题名称] 当前最优"
- 现有引用中的作者名
```

然后使用下面的引用工作流验证并获取BibTeX。

**步骤5：交付初稿**

**要主动——交付完整草稿而不是逐部分征求许可。**

如果仓库提供了清晰的结果且贡献显而易见：
1. 从头到尾写出完整初稿
2. 提交完整草稿征求意见
3. 根据研究者的反馈迭代

如果对定位或主要论断确实不确定：
1. 先写有把握的部分
2. 标记具体不确定之处："我以X为主要贡献来写的——如果您想强调Y请告诉我"
3. 继续写草稿，不要卡住

**随草稿附上这些问题**（而不是之前问）：
- "我以X为主要贡献——需要调整"
- "我突出了结果A、B、C——告诉我其他的是否更重要"
- "Related Work部分包含了[论文]——遗漏的请补充"

---

## 何时使用本技能

在以下情况使用本技能：
- **从研究仓库开始写论文**
- **起草或修改**具体章节
- **进行文献综述**和查找相关工作
- **发现**研究领域的最新论文
- **查找和验证**相关工作的引用
- **为会议投稿格式化**
- **转投**不同会议（格式转换）
- **根据研究者反馈迭代**草稿

**始终记住**：初稿是讨论的起点，不是最终产出。

---

## 工作流程：文献研究与论文发现

进行文献综述、查找相关工作或发现最新论文时，使用此工作流系统地搜索、评估和筛选ML论文。

### 工作流5：查找和评估论文

```
文献研究流程：
- [ ] 步骤1：定义搜索范围和关键词
- [ ] 步骤2：搜索arXiv和学术数据库
- [ ] 步骤3：通过标题/摘要筛选论文
- [ ] 步骤4：评估论文质量（5个维度）
- [ ] 步骤5：筛选顶级论文并提取引用
- [ ] 步骤6：程序化验证引用
```

**步骤1：定义搜索范围**

确定具体的研究领域、方法或应用：
- **技术导向**：`transformer architecture`、`graph neural networks`、`self-supervised learning`
- **应用导向**：`medical image analysis`、`reinforcement learning for robotics`、`language model alignment`
- **问题导向**：`out-of-distribution generalization`、`continual learning`、`fairness in ML`

**步骤2：搜索arXiv**

使用目标关键词搜索arXiv：
```
URL格式：
https://arxiv.org/search/?searchtype=all&query=KEYWORDS&abstracts=show&order=-announced_date_first

示例搜索：
- https://arxiv.org/search/?searchtype=all&query=graph+neural+networks&abstracts=show&order=-announced_date_first
- https://arxiv.org/search/?cat:cs.LG+AND+all:transformer&abstracts=show&order=-announced_date_first
```

**提示：**
- 用 `+` 组合关键词表示AND
- 按类别筛选：`cs.LG`、`cs.AI`、`cs.CV`、`cs.CL`
- 按 `announced_date_first` 排序获取最新论文
- 可用Chrome MCP工具实现自动化

**步骤3：筛选论文**

通过标题和摘要快速筛选：
- 与研究主题的相关性
- 贡献的新颖性
- 作者的声誉/发表场所
- 代码是否可用（检查GitHub链接）

**步骤4：评估质量**

使用5维质量标准：

| 维度 | 权重 | 评估重点 |
|-----------|--------|------------------|
| **创新性** | 30% | 新颖性和原创性 |
| **方法完整性** | 25% | 清晰性和可复现性 |
| **实验充分性** | 25% | 验证深度 |
| **写作质量** | 10% | 呈现清晰度 |
| **相关性与影响力** | 10% | 领域重要性 |

**评分**：每个维度打1-5分，计算加权总分

**步骤5：筛选和提取**

- 按总分排序论文
- 选取顶级论文进行详细审阅
- 提取元数据：标题、作者、arXiv ID、摘要
- 记录代码仓库链接

**步骤6：验证引用**

对于筛选出的论文，使用Semantic Scholar API验证引用：
- 通过DOI程序化获取BibTeX
- 将未验证的引用标记为 `[需要引用]`
- 在参考文献中标注验证状态

### 何时使用文献研究

在以下情况使用此工作流：
- **开启新项目**：查找相关工作和基线
- **撰写Related Work部分**：发现领域内的最新论文
- **保持更新**：追踪领域最新发表
- **寻找基线**：确定对比的最新方法
- **文献综述**：全面调研研究领域

### 质量阈值

- **优秀**：4.0+（一定要包含）
- **良好**：3.5-3.9（相关就包含）
- **一般**：3.0-3.4（高度相关就包含）
- **较差**：<3.0（除非必要否则排除）

### 参考文件

详细文献研究指南见：
- **`references/literature-research/arxiv-search-guide.md`** - arXiv搜索策略和URL模式
- **`references/literature-research/paper-quality-criteria.md`** - 详细的5维评估量表

---

## 知识库：来自ML论文的写作模式

本技能维护一个精选的写作模式知识库，提取自成功的ML会议论文。知识库会随着分析更多论文而不断丰富。

### 知识组织

知识库按4个类别组织在 `references/knowledge/`：

| 类别 | 文件 | 内容 |
|----------|------|----------|
| **结构** | `structure.md` | 论文组织、IMRaD模式、过渡、章节流程 |
| **写作技巧** | `writing-techniques.md` | 句型模式、过渡短语、清晰度技巧 |
| **投稿指南** | `submission-guides.md` | 会议要求（NeurIPS、ICML、ICLR、ACL、AAAI、COLM） |
| **审稿回复** | `review-response.md` | 反驳策略、回应审稿人意见 |

### 知识库维护方式

**论文挖掘代理**会自动从您提供的论文中提取和分类写作知识：

```
你："从这篇NeurIPS论文学习写作技巧：path/to/paper.pdf"
↓
paper-miner分析论文
↓
提取模式 → 分类为4种类型 → 更新知识文件
↓
知识随每篇分析的论文增长
```

**提取的内容：**
- **结构模式**：成功论文如何组织章节、话题过渡
- **写作技巧**：句型模板、过渡短语、清晰方法
- **会议要求**：页数限制、必需章节、格式规则
- **反驳策略**：如何回应特定的审稿人质疑

### 何时使用知识库

**关于写作模式：**
- 不知道如何表达过渡？查看 `writing-techniques.md`
- 需要结构灵感？浏览 `structure.md`
- 写反驳？参考 `review-response.md`

**关于会议要求：**
- 投NeurIPS？查看 `submission-guides.md` 的检查清单
- 会议间转换？比较页数限制和要求
- 不确定必需章节？每个会议都有具体要求

### 为知识库做贡献

每篇分析的论文都会让知识库更丰富：

```bash
# 从任何上下文触发paper-miner
"从这篇论文提取写作模式：path/to/paper.pdf"
"分析https://arxiv.org/abs/2301.xxxxx的结构"
"这篇ICLR论文使用了哪些写作技巧？"
```

paper-miner代理：
1. 提取论文内容（PDF、DOCX或arXiv链接）
2. 分析IMRaD结构和写作模式
3. 识别会议特定要求
4. 将新模式更新到相应的知识文件
5. 报告添加的内容并注明来源

### 知识库原则

**只提供可操作的模式**：每个条目都提供带示例的可复用技巧。

**注明来源**：每个模式都引用其来源论文以确保可追溯。

**避免重复**：添加新内容前检查现有内容。

**质量优先**：关注有效的技巧，而非面面俱到的列表。

完整知识库文档见 `references/knowledge/README.md`。

---

## 主动性与协作的平衡

**默认：主动。交付草稿，然后迭代。**

| 置信度 | 行动 |
|-----------------|--------|
| **高**（仓库清晰，贡献显而易见） | 写完整草稿、交付、根据反馈迭代 |
| **中**（有些模糊） | 写草稿并标记不确定之处、继续 |
| **低**（主要未知数） | 问1-2个有针对性的问题，然后写草稿 |

**先写草稿，再随草稿提问**（而不是之前）：

| 章节 | 自主撰写 | 随草稿标记 |
|---------|-------------------|-----------------|
| 摘要 | 是 | "以X为贡献定位——需要调整" |
| 引言 | 是 | "强调了问题Y——错误请纠正" |
| 方法 | 是 | "包含了细节A、B、C——补充缺失部分" |
| 实验 | 是 | "突出了结果1、2、3——需要重排请告知" |
| Related Work | 是 | "引用了论文X、Y、Z——遗漏请补充" |

**只在以下情况下阻塞等待输入：**
- 目标会议不明确（影响页数限制、定位）
- 多个矛盾的定位似乎同样有效
- 结果看起来不完整或不一致
- 明确要求在继续前先审核

**不要阻塞等待：**
- 措辞选择
- 章节顺序
- 具体展示哪些结果（做选择并标记）
- 引用完整性（用找到的内容写，标注缺口）

---

## 叙事原则

**最关键的洞察**：你的论文不是实验的集合——而是一个故事，有一个清晰的贡献并有证据支持。

每篇成功的ML论文都围绕 Neel Nanda 所说的"叙事"展开：一个简短、严谨、以证据为基础的技术故事，有一个读者关心的结论。

**三大支柱（引言结束时必须清晰）：**

| 支柱 | 描述 | 示例 |
|--------|-------------|---------|
| **是什么** | 1-3个在连贯主题内的具体新颖主张 | "我们证明X在条件Z下达到Y" |
| **为什么** | 支持主张的严谨实证证据 | 强有力的基线、区分假设的实验 |
| **那又怎样** | 为什么读者应该关心 | 与公认的社区问题关联 |

**如果不能用一句话概括你的贡献，说明你还没有写出一篇论文。**

---

## 论文结构工作流

### 工作流1：写完整论文（迭代）

复制此检查清单并追踪进度。**每步都涉及起草 → 反馈 → 修改：**

```
论文写作进度：
- [ ] 步骤1：定义一句话贡献（与研究者一起）
- [ ] 步骤2：起草图1 → 获取反馈 → 修改
- [ ] 步骤3：起草摘要 → 获取反馈 → 修改
- [ ] 步骤4：起草引言 → 获取反馈 → 修改
- [ ] 步骤5：起草方法 → 获取反馈 → 修改
- [ ] 步骤6：起草实验 → 获取反馈 → 修改
- [ ] 步骤7：起草相关工作 → 获取反馈 → 修改
- [ ] 步骤8：起草局限性 → 获取反馈 → 修改
- [ ] 步骤9：完成论文检查清单（必需）
- [ ] 步骤10：最终审核周期和投稿
```

**步骤1：定义一句话贡献**

**此步骤需要研究者明确确认。**

动笔前，阐述并确认：
- 论文的单一贡献是什么？
- 你的工作之前有什么不明显或不存在？

> "我建议这样定位贡献：'[一句话]'。这是否抓住了您认为的核心结论？
> 我们应该调整重点吗？"

**步骤2：起草图1**

图1值得特别关注——许多读者直接跳到这里。
- 传达核心思想、方法或最有力的结果
- 使用矢量图形（图表用PDF/EPS）
- 写能独立于正文理解的图注
- 确保黑白可读性（8%的男性有 色盲）

**步骤3：写摘要（5句公式）**

来自 Sebastian Farquhar（DeepMind）：

```
1. 你取得的成就："我们提出……"、"我们证明……"、"我们展示……"
2. 为什么这既困难又重要
3. 你如何做到（使用专业关键词以便发现）
4. 你有什么证据
5. 你最突出的数字/结果
```

**删除**诸如"大型语言模型取得了显著成功……"之类的通用开场。

**步骤4：写引言（最多1-1.5页）**

必须包含：
- 2-4点贡献列表（双栏格式每点最多1-2行）
- 清晰的问题陈述
- 方法简要概述
- 方法部分最晚在第2-3页开始

**步骤5：方法部分**

使可复现：
- 概念性概述或伪代码
- 列出所有超参数
- 架构细节足以复现
- 展示最终设计决策；消融实验放实验部分

**步骤6：实验部分**

每个实验明确说明：
- 支持哪个主张
- 如何与主要贡献关联
- 实验设置（细节放附录）
- 要观察什么："蓝线显示X，这证明了Y"

要求：
- 误差线注明方法（标准差 vs 标准误差）
- 超参数搜索范围
- 计算基础设施（GPU类型、总小时数）
- 随机种子设置方法

**步骤7：Related Work**

按方法论组织，而不是逐篇论文：

**好**："一个工作线使用Floogledoodle的假设[refs]而我们使用Doobersnnodle的假设因为……"

**差**："Snap等人提出了X而Crackle等人提出了Y。"

慷慨引用——审稿人很可能写过相关论文。

**步骤8：局限性部分（必需）**

所有主要会议都要求这个。诚实反而有帮助：
- 审稿人被要求不要惩罚坦诚的局限性承认
- 首先识别弱点以预先阻止批评
- 解释为什么局限性不会削弱核心主张

**步骤9：论文检查清单**

NeurIPS、ICML和ICLR都要求论文检查清单。参见 [references/checklists.md](references/checklists.md)。

---

## 顶级ML会议的写作理念

**本节提炼自顶级ML研究人员的最重要写作原则。**这些不是可选的风格建议——而是区分被接收和被拒绝论文的关键。

> "论文是一个简短、严谨、以证据为基础的技术故事，有一个读者关心的结论。" — Neel Nanda

### 指导来源

本技能综合了发表在顶级会议的研究人员的写作理念：

| 来源 | 主要贡献 | 链接 |
|--------|-----------------|------|
| **Neel Nanda**（Google DeepMind） | 叙事原则、什么/为什么/那又怎样框架 | [How to Write ML Papers](https://www.alignmentforum.org/posts/eJGptPbbFPZGLpjsp/highly-opinionated-advice-on-how-to-write-ml-papers) |
| **Sebastian Farquhar**（DeepMind） | 5句摘要公式 | [How to Write ML Papers](https://sebastianfarquhar.com/on-research/2024/11/04/how_to_write_ml_papers/) |
| **Gopen & Swan** | 读者期望的7条原则 | [Science of Scientific Writing](https://cseweb.ucsd.edu/~swanson/papers/science-of-writing.pdf) |
| **Zachary Lipton** | 措辞选择、消除委婉表达 | [Heuristics for Scientific Writing](https://www.approximatelycorrect.com/2018/01/29/heuristics-technical-scientific-writing-machine-learning-perspective/) |
| **Jacob Steinhardt**（UC Berkeley） | 精确性、一致术语 | [Writing Tips](https://bounded-regret.ghost.io/) |
| **Ethan Perez**（Anthropic） | 微观层面的清晰度技巧 | [Easy Paper Writing Tips](https://ethanperez.net/easy-paper-writing-tips/) |
| **Andrej Karpathy** | 单一贡献聚焦 | 各种讲座 |

**深入了解请看：**
- [references/writing-guide.md](references/writing-guide.md) - 带示例的完整解释
- [references/sources.md](references/sources.md) - 完整参考文献

### 时间分配（来自 Neel Nanda）

大致**平均分配**时间在：
1. 摘要
2. 引言
3. 图
4. 其他所有部分

**为什么？** 大多数审稿人在到达你的方法部分之前就已形成判断。读者是这样接触你的论文的：**标题 → 摘要 → 引言 → 图 → 可能的其他部分。**

### 写作风格指南

#### 句子层面的清晰度（Gopen & Swan的7条原则）

这些原则基于读者实际如何处理文字。违反它们会让读者在结构上耗费认知努力而不是内容。

| 原则 | 规则 | 示例 |
|-----------|------|---------|
| **主语-动词接近** | 让主语和动词靠近 | ❌ "The model, which was trained on..., achieves" → ✅ "The model achieves... after training on..." |
| **强调位置** | 把重点放在句尾 | ❌ "Accuracy improves by 15% when using attention" → ✅ "When using attention, accuracy improves by **15%**" |
| **话题位置** | 先放背景，新信息放后面 | ✅ "Given these constraints, we propose..." |
| **旧前新后** | 熟悉信息 → 不熟悉信息 | 向后链接，然后引入新的 |
| **一单元一功能** | 每段只讲一个观点 | 拆分多观点段落 |
| **动词表动作** | 使用动词，而不是名词化 | ❌ "We performed an analysis" → ✅ "We analyzed" |
| **先背景后新内容** | 呈现前先铺陈 | 展示公式前先解释 |

**完整的7条原则及详细示例：** 见 [references/writing-guide.md](references/writing-guide.md#the-7-principles-of-reader-expectations)

#### 微观层面技巧（Ethan Perez）

这些小改变累积成更清晰的文字：

- **少用代词**：❌ "This shows..." → ✅ "This result shows..."
- **动词靠前**：把动词放在句首附近
- **展开所有格**：❌ "X's Y" → ✅ "The Y of X"（当显得拗口时）
- **删除填充词**："actually"、"a bit"、"very"、"really"、"basically"、"quite"、"essentially"

**带示例的完整微观技巧：** 见 [references/writing-guide.md](references/writing-guide.md#micro-level-writing-tips)

#### 措辞选择（Zachary Lipton）

- **要具体**：❌ "performance" → ✅ "accuracy" 或 "latency"（说出你的意思）
- **消除委婉**：除非真的不确定，否则删除"may"和"can"
- **避免平淡词汇**：❌ "combine"、"modify"、"expand" → ✅ "develop"、"propose"、"introduce"
- **删除强调词**：❌ "provides *very* tight approximation" → ✅ "provides tight approximation"

#### 精确优先于简洁（Jacob Steinhardt）

- **一致的术语**：同一概念用不同术语会造成困惑。选一个并坚持使用。
- **正式陈述假设**：定理前明确列出所有假设
- **直觉+严谨**：形式化证明旁提供直观解释

### 审稿人实际读什么

了解审稿人行为有助于优先安排精力：

| 论文部分 | 审稿人阅读比例 | 启示 |
|---------------|---------------------|-------------|
| 摘要 | 100% | 必须完美 |
| 引言 | 90%+（略读） | 把贡献前置 |
| 图 | 在方法之前检查 | 图1很关键 |
| 方法 | 只有感兴趣时才读 | 不要隐藏重点 |
| 附录 | 很少 | 只放补充细节 |

**底线**：如果你的摘要和引言没有吸引审稿人，他们可能永远不会读你精彩的方法部分。

---

## 会议要求快速参考

| 会议 | 页数限制 | 终稿额外 | 关键要求 |
|------------|------------|------------------------|-----------------|
| **NeurIPS 2025** | 9页 | +0 | 必需检查清单，接收后需通俗摘要 |
| **ICML 2026** | 8页 | +1 | 需要更广泛影响声明 |
| **ICLR 2026** | 9页 | +1 | 需要LLM披露，双向审稿 |
| **ACL 2025** | 8页（长文） | 不定 | 必需局限性部分 |
| **AAAI 2026** | 7页 | +1 | 严格遵循样式文件 |
| **COLM 2025** | 9页 | +1 | 聚焦语言模型 |

**通用要求：**
- 双向盲审（投稿需匿名）
- 参考文献不计入页数限制
- 附录不限但审稿人无需阅读
- 所有会议都要求LaTeX

**LaTeX模板：** 所有会议模板见 [templates/](templates/) 目录。

---

## 正确使用LaTeX模板

### 工作流4：从模板开始新论文

**始终先复制整个模板目录，然后在其中写作。**

```
模板设置检查清单：
- [ ] 步骤1：复制整个模板目录到新项目
- [ ] 步骤2：验证模板能直接编译（修改前）
- [ ] 步骤3：阅读模板示例内容以理解结构
- [ ] 步骤4：逐部分替换示例内容
- [ ] 步骤5：保留模板注释/示例作为参考直到完成
- [ ] 步骤6：最后才清理模板 artifacts
```

**步骤1：复制完整模板**

```bash
# 用完整模板创建论文目录
cp -r templates/neurips2025/ ~/papers/my-new-paper/
cd ~/papers/my-new-paper/

# 验证结构完整
ls -la
# 应该看到：main.tex、neurips.sty、Makefile 等
```

**⚠️ 重要**：复制**整个目录**，不仅仅是 `main.tex`。模板包含：
- 样式文件（`.sty`）- 编译必需
- 参考文献样式（`.bst`）- 引用必需
- 示例内容 - 有用参考
- Makefile - 便于编译

**步骤2：首先验证模板能编译**

在**做任何修改前**，按原样编译模板：

```bash
# 使用 latexmk（推荐）
latexmk -pdf main.tex

# 或手动编译
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

如果未修改的模板不能编译，先修复这个问题。常见问题：
- 缺失TeX包 → 通过 `tlmgr install <package>` 安装
- TeX发行版错误 → 使用TeX Live（推荐）

**步骤3：保留模板内容作为参考**

不要立即删除所有示例内容。相反：

```latex
# 写作时保留模板示例作为注释参考
# 这展示了预期的格式

% 模板示例（保留参考）：
% \begin{figure}[t]
%   \centering
%   \includegraphics[width=0.8\linewidth]{example-image}
%   \caption{Template shows caption style}
% \end{figure}

% 你的实际图形：
\begin{figure}[t]
  \centering
  \includegraphics[width=0.8\linewidth]{your-figure.pdf}
  \caption{Your caption following the same style.}
\end{figure}
```

**步骤4：逐部分替换内容**

系统地处理论文：

```
替换顺序：
1. 标题和作者（投稿需匿名）
2. 摘要
3. 引言
4. 方法
5. 实验
6. 相关工作
7. 结论
8. 参考文献（你的 .bib 文件）
9. 附录
```

每个章节：
1. 阅读模板的示例内容
2. 记下使用的特殊格式或宏
3. 用相同模式替换你的内容
4. 频繁编译以便及早发现错误

**步骤5：使用模板宏**

模板通常定义有用的宏。检查序言区：

```latex
# 常用的模板宏：
\newcommand{\method}{YourMethodName}  # 一致的方法命名
\newcommand{\eg}{e.g.,\space}        # 正确的缩写
\newcommand{\ie}{i.e.,\space}
\newcommand{\etal}{\textit{et al.}\space}
```

**步骤6：最后才清理**

只有论文接近完成时才删除模板 artifacts：

```
# 投稿前 - 删除这些：
# - 注释掉的模板示例
# - 未使用的包
# - 模板的示例图形/表格
# - Lorem ipsum 或占位符文本

# 保留这些：
# - 所有样式文件（.sty）
# - 参考文献样式（.bst）
# - 模板中的必需包
# - 你使用的任何自定义宏
```

### 要避免的模板陷阱

| 陷阱 | 问题 | 解决方案 |
|--------|--------|----------|
| 只复制 `main.tex` | 缺失 `.sty`，无法编译 | 复制整个目录 |
| 修改 `.sty` 文件 | 破坏会议格式 | 永远不要编辑样式文件 |
| 添加随机包 | 冲突、破坏模板 | 只在必要时添加 |
| 过早删除模板内容 | 失去格式参考 | 保留作注释直到完成 |
| 不常编译 | 错误累积 | 每部分后都编译 |

### 快速模板参考

| 会议 | 主文件 | 关键样式文件 | 备注 |
|------------|-----------|----------------|-------|
| NeurIPS 2025 | `main.tex` | `neurips.sty` | 有Makefile |
| ICML 2026 | `example_paper.tex` | `icml2026.sty` | 包含算法包 |
| ICLR 2026 | `iclr2026_conference.tex` | `iclr2026_conference.sty` | 有math_commands.tex |
| ACL | `acl_latex.tex` | `acl.sty` | 严格格式 |
| AAAI 2026 | `aaai2026-unified-template.tex` | `aaai2026.sty` | 非常严格 |
| COLM 2025 | `colm2025_conference.tex` | `colm2025_conference.sty` | 类似于ICLR |

---

## 会议再投稿与格式转换

当论文被一个会议拒绝或撤稿并转投另一个会议时，需要格式转换。这是ML研究中的常见工作流。

### 工作流3：会议格式转换

```
格式转换检查清单：
- [ ] 步骤1：识别源模板和目标模板的差异
- [ ] 步骤2：用目标模板创建新项目
- [ ] 步骤3：复制内容章节（不是前言）
- [ ] 步骤4：调整页数限制和内容
- [ ] 步骤5：更新会议特定要求
- [ ] 步骤6：验证编译和格式
```

**步骤1：关键模板差异**

| 从 → 到 | 页数变化 | 关键调整 |
|-----------|-------------|-----------------|
| NeurIPS → ICML | 9 → 8页 | 删1页，如果缺失则添加更广泛影响 |
| ICML → ICLR | 8 → 9页 | 可扩展实验，添加LLM披露 |
| NeurIPS → ACL | 9 → 8页 | 为NLP惯例重构，添加局限性 |
| ICLR → AAAI | 9 → 7页 | 需要大幅删减，严格遵循样式 |
| 任意 → COLM | 变化→9 | 为语言模型聚焦重新定位 |

**步骤2：内容迁移（不是模板合并）**

**永远不要在模板之间复制LaTeX前言。** 相反：

```bash
# 1. 用目标模板全新开始
cp -r templates/icml2026/ new_submission/

# 2. 只从旧论文复制内容章节
# - 摘要文本
# - 章节内容（在\section{}命令之间）
# - 图形和表格
# - 参考文献条目

# 3. 粘贴到目标模板结构
```

**步骤3：调整页数限制**

删减页数时（如NeurIPS 9 → AAAI 7）：
- 把详细证明移到附录
- 精简相关工作（引用综述而不是逐篇论文）
- 将相似实验合并到统一表格
- 使用更小的图形尺寸和子图
- 精简文字：消除冗余、使用主动语态

扩展时（如ICML 8 → ICLR 9）：
- 添加审稿人要求的消融实验
- 扩展局限性讨论
- 添加更多基线
- 添加定性示例

**步骤4：会议特定调整**

| 目标会议 | 必需添加 |
|--------------|-------------------|
| **ICML** | 更广泛影响声明（结论后） |
| **ICLR** | LLM使用披露、双向审稿协议 |
| **ACL/EMNLP** | 局限性部分（必需）、伦理声明 |
| **AAAI遵循样式文件（** | 严格不能修改） |
| **NeurIPS** | 论文检查清单（附录），接收后通俗摘要 |

**步骤5：更新参考文献**

```latex
# 删除暴露身份的自我引用（盲审）
# 更新任何"在审"引用到已发表版本
# 添加自上次投稿以来的新相关工作
```

**步骤6：回应之前审稿**

拒稿后再次投稿时：
- **要**在新版本中回应审稿人关切
- **要**添加审稿人要求的实验/澄清
- **不要**包含"与上次投稿的更改"部分（盲审）
- **不要**提及上次投稿或审稿意见

**常见转换陷阱：**
- ❌ 复制 `\usepackage` 命令（导致冲突）
- ❌ 保留旧的会议页眉/页脚命令
- ❌ 忘记更新 `\bibliography{}` 路径
- ❌ 缺失会议特定的必需章节
- ❌ 格式更改后超出页数限制

---

## 引用工作流（防止编造）

**⚠️ 关键**：AI生成的引用有约40%错误率。**永远不要凭记忆写BibTeX。**

### 黄金法则

```
如果无法通过网页搜索验证引用：
    → 标记为 [需要引用] 或 [占位符 - 待验证]
    → 明确告知研究者
    → 永远不要发明一个听起来合理的引用
```

**强制要求**：使用WebSearch工具在添加到参考文献前**验证每个**引用。

### 工作流2：添加引用

```
引用验证（每个引用必需）：
- [ ] 步骤1：使用网页搜索查找论文
- [ ] 步骤2：在Google Scholar上验证论文存在
- [ ] 步骤3：确认论文详情（标题、作者、年份、会议）
- [ ] 步骤4：从Google Scholar或DOI获取BibTeX
- [ ] 步骤5：验证你要引用的内容确实出现在论文中
- [ ] 步骤6：将验证过的BibTeX添加到参考文献
- [ ] 步骤7：如果任何步骤失败 → 标记为占位符，告知研究者
```

**步骤1：使用网页搜索查找论文**

需要引用论文时，始终从网页搜索开始：

```
网页搜索查询示例：
- "Attention is All You Need Vaswani 2017"
- "RLHF language model alignment 2023"
- "sparse autoencoders interpretability Anthropic"
- "transformer architecture NeurIPS"
```

**在搜索结果中找：**
- 论文标题与你预期的引用匹配
- 作者正确
- 发表年份正确
- 会议/期刊已确定

**步骤2：在Google Scholar上验证**

找到论文后，验证它在Google Scholar上存在：

```
网页搜索查询："site:scholar.google.com [论文标题] [第一作者]"

示例："site:scholar.google.com Attention is All You Need Vaswani"
```

**验证清单：**
- ✅ 论文出现在Google Scholar结果中
- ✅ 标题完全匹配（或非常接近）
- ✅ 作者匹配
- ✅ 年份匹配
- ✅ 会议/期刊已列出
- ✅ 引用数合理（旧论文不是0）

**如果在Google Scholar上找不到论文：**
- ❌ 停止 - 不要引用
- 标记为 `[需要引用 - Google Scholar上未找到]`
- 明确告知研究者

**步骤3：确认论文详情**

获取BibTeX前，再次确认所有详情：

```
验证清单：
- 标题：[来自Google Scholar的准确标题]
- 作者：[所有作者，按顺序]
- 年份：[发表年份]
- 会议/期刊：[会议/期刊名称]
- DOI：[如果有]
```

**步骤4：获取BibTeX**

**选项1：从Google Scholar（推荐）**

1. 在Google Scholar上找到论文
2. 点击论文下方的"引用"按钮
3. 选择"BibTeX"格式
4. 复制BibTeX条目

**选项2：从DOI（如果有）**

1. 使用网页搜索查找：`"doi.org/[DOI]"`
2. 在出版商页面找BibTeX导出选项
3. 复制BibTeX条目

**选项3：从arXiv（预印本）**

1. 在arXiv上找到论文
2. 点击右侧栏的"导出BibTeX引用"
3. 复制BibTeX条目

**关键**：永远不要凭记忆写BibTeX。始终从验证来源复制。

**步骤5：验证主张**

在引用特定主张前，验证该主张确实出现在论文中：

```
验证过程：
1. 通过网页搜索访问论文（PDF或HTML）
2. 搜索与你主张相关的关键词
3. 确认主张被明确陈述或清楚暗示
4. 记录主张出现的章节/页码
```

**如果无法访问论文：**
- ❌ 不要用于具体主张
- 只能引用一般性贡献（如果在Google Scholar上验证过）
- 标记为 `[主张未验证 - 无法访问论文]`

**步骤6：将验证过的BibTeX添加到参考文献**

完成所有验证步骤后：

```latex
% 添加到你的 .bib 文件
@inproceedings{vaswani2017attention,
  title={Attention is All You Need},
  author={Vaswani, Ashish and Shazeer, Noam and Parmar, Niki and ...},
  booktitle={Advances in Neural Information Processing Systems},
  year={2017}
}

% 在论文中使用
\cite{vaswani2017attention}
```

**步骤7：明确处理失败**

如果在任何步骤无法验证引用：

```latex
% 选项1：显式占位符
\cite{PLACEHOLDER_smith2023_verify}  % TODO: 无法验证 - 需研究者确认

% 选项2：文中注明
... as shown in prior work [需要引用 - 无法验证 Smith et al. 2023]。
```

**始终告知研究者：**
> "我无法验证以下引用，已标记为占位符：
> - Smith et al. 2023 关于reward hacking - Google Scholar上未找到
> - Jones 2022 关于scaling laws - 找到类似论文但作者不同
> 请在投稿前验证这些。"

### 总结：引用规则

| 情况 | 行动 |
|-----------|--------|
| 在Google Scholar找到、验证详情、获取BibTeX | ✅ 使用该引用 |
| 找到论文、在Google Scholar验证、无BibTeX | ✅ 根据Google Scholar信息创建BibTeX |
| 论文存在但详情不匹配 | ⚠️ 标记占位符，告知研究者 |
| 在Google Scholar上未找到 | ❌ 标记 `[需要引用]`，告知研究者 |
| "我觉得有篇关于X的论文" | ❌ **永远不要引用** - 先搜索或标记占位符 |

**🚨 永远不要凭记忆生成BibTeX——始终通过WebSearch和Google Scholar验证。🚨**

### 完整引用工作流示例

**场景**：需要引用Transformer论文。

```
步骤1：网页搜索
查询："Attention is All You Need Vaswani 2017"
结果：在多个来源找到论文

步骤2：Google Scholar验证
查询："site:scholar.google.com Attention is All You Need Vaswani"
结果：✅ 论文已找到，50,000+引用，NeurIPS 2017

步骤3：确认详情
- 标题："Attention is All You Need"
- 作者：Vaswani, Ashish; Shazeer, Noam; Parmar, Niki; ...
- 年份：2017
- 会议：NeurIPS (NIPS)
- DOI：可用

步骤4：获取BibTeX
- 点击Google Scholar的"引用"
- 选择BibTeX格式
- 复制条目

步骤5：验证主张
- 通过网页搜索访问论文
- 确认主张出现在论文中
- 记录章节/页码

步骤6：添加到参考文献
- 将BibTeX粘贴到 .bib 文件
- 在论文中使用 \cite{vaswani2017attention}

步骤7：成功
- 引用已验证并添加
- 无需占位符
```

---

## 常见问题与解决方案

**问题：摘要太通用**

如果第一句话可以加到任何ML论文前面，就删除。从你的具体贡献开始。

**问题：引言超过1.5页**

把背景拆分到Related Work。贡献要点前置。方法部分最晚在第2-3页开始。

**问题：实验缺少明确主张**

每个实验前加句子："这个实验检验[具体主张]是否成立……"

**问题：审稿人觉得论文难懂**
- 添加明确的引导语："本节我们展示X"
- 全文使用一致的术语
- 包含能独立理解的图注

**问题：缺少统计显著性**

始终包含：
- 误差线（注明：标准差或标准误差）
- 运行次数
- 如果比较方法则进行统计检验

---

## 审稿人评估标准

审稿人从四个维度评估论文：

| 标准 | 审稿人关注点 |
|-----------|------------------------|
| **质量** | 技术可靠性、主张有充分支持 |
| **清晰度** | 写作清晰、专家可复现 |
| **重要性** | 社区影响、推进理解 |
| **原创性** | 新见解（不要求新方法） |

**评分（NeurIPS 6分制）：**
- 6：强烈接收 - 突破性、无懈可击
- 5：接收 - 技术扎实、高影响
- 4：边界接收 - 扎实、评估有限
- 3：边界拒绝 - 扎实但弱点超过优点
- 2：拒绝 - 技术缺陷
- 1：强烈拒绝 - 已知结果或伦理问题

详细审稿人指南见 [references/reviewer-guidelines.md](references/reviewer-guidelines.md)。

---

## 表格和图形

### 表格

使用 `booktabs` LaTeX包制作专业表格：

```latex
\usepackage{booktabs}
\begin{tabular}{lcc}
\toprule
方法 & 准确率 ↑ & 延迟 ↓ \\
\midrule
基线 & 85.2 & 45ms \\
\textbf{本文} & \textbf{92.1} & 38ms \\
\bottomrule
\end{tabular}
```

**规则：**
- 每项指标最佳值加粗
- 包含方向符号（↑越高越好，↓越低越好）
- 数值列右对齐
- 保持小数精度一致

### 图形

- 所有图表和 diagrams 使用**矢量图形**（PDF、EPS）
- 照片才用**光栅图**（PNG 600 DPI）
- 使用**色盲安全调色板**（Okabe-Ito或Paul Tol）
- 验证**灰度可读性**（8%的男性有 色盲）
- **图形内不要加标题**——图注承担此功能
- **自包含图注**——读者不读正文也应能理解

---

## 参考文献与资源

### 参考文档（深度阅读）

| 文档 | 内容 |
|----------|----------|
| [writing-guide.md](references/writing-guide.md) | Gopen & Swan 7原则、Ethan Perez微观技巧、措辞 |
| [citation-workflow.md](references/citation-workflow.md) | 引用API、Python代码、BibTeX管理 |
| [checklists.md](references/checklists.md) | NeurIPS 16条、ICML、ICLR、ACL要求 |
| [reviewer-guidelines.md](references/reviewer-guidelines.md) | 评估标准、评分、反驳 |
| [sources.md](references/sources.md) | 所有来源完整参考文献 |
| **文献研究：** |
| [arxiv-search-guide.md](references/literature-research/arxiv-search-guide.md) | arXiv搜索策略、URL模式、Chrome MCP自动化 |
| [paper-quality-criteria.md](references/literature-research/paper-quality-criteria.md) | 5维论文评估量表（创新、方法、实验、写作、影响） |

### LaTeX模板

`templates/` 目录中的模板：**ICML 2026**、**ICLR 2026**、**NeurIPS 2025**、**ACL/EMNLP**、**AAAI 2026**、**COLM 2025**。

**编译为PDF：**
- **VS Code/Cursor**：安装LaTeX Workshop扩展 + TeX Live → 保存自动编译
- **命令行**：`latexmk -pdf main.tex` 或 `pdflatex` + `bibtex` 工作流
- **在线**：上传到 [Overleaf](https://overleaf.com)

详细设置说明见 [templates/README.md](templates/README.md)。

### 关键外部来源

**写作理念：**
- [Neel Nanda: How to Write ML Papers](https://www.alignmentforum.org/posts/eJGptPbbFPZGLpjsp/highly-opinionated-advice-on-how-to-write-ml-papers) - 叙事、"什么/为什么/那又怎样"
- [Farquhar: How to Write ML Papers](https://sebastianfarquhar.com/on-research/2024/11/04/how_to_write_ml_papers/) - 5句摘要
- [Gopen & Swan: Science of Scientific Writing](https://cseweb.ucsd.edu/~swanson/papers/science-of-writing.pdf) - 7条读者期望原则
- [Lipton: Heuristics for Scientific Writing](https://www.approximatelycorrect.com/2018/01/29/heuristics-technical-scientific-writing-machine-learning-perspective/) - 措辞选择
- [Perez: Easy Paper Writing Tips](https://ethanperez.net/easy-paper-writing-tips/) - 微观层面清晰度

**API：** [Semantic Scholar](https://api.semanticscholar.org/api-docs/) | [CrossRef](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) | [arXiv](https://info.arxiv.org/help/api/basics.html)

**会议：** [NeurIPS](https://neurips.cc/Conferences/2025/PaperInformation/StyleFiles) | [ICML](https://icml.cc/Conferences/2025/AuthorInstructions) | [ICLR](https://iclr.cc/Conferences/2026/AuthorGuide) | [ACL](https://github.com/acl-org/acl-style-files)
