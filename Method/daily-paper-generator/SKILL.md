---
name: daily-paper-generator
description: 当用户请求"生成每日论文"、"搜索 EEG 论文"、"查找 EEG 解码论文"、"审阅脑机接口论文"，或希望为 EEG/脑解码/语音解码研究创建论文摘要时使用此技能。该技能自动化搜索 arXiv 上关于 EEG 解码、EEG 语音解码或脑基础模型的最新论文，审阅论文质量，并生成结构化的中英文摘要。
version: 0.4.0
---

# 每日论文生成器

## 概述

自动化发现、审阅和总结 arXiv 上与 EEG 解码、脑机接口和神经基础模型相关的最新研究论文的完整工作流程。

**核心工作流程：**
1. 使用 Chrome 浏览器搜索近 3 个月内的 arXiv 论文
2. 获取论文元数据
3. 根据结构化标准评估论文质量
4. 筛选出排名前 3 的论文
5. 生成中英文双语结构化摘要
6. 将结果保存为 Markdown 文件到 `daily paper/` 目录

## 使用场景

在以下情况下使用此技能：
- 用户请求"生成每日论文"或"查找近期 EEG 论文"
- 用户想要了解 EEG 解码、EEG 语音解码或脑基础模型相关的研究
- 用户需要包含中英文摘要的论文审阅
- 用户希望追踪神经科学与 AI 交叉领域的 arXiv 最新发表

## 输出格式

每篇论文摘要遵循以下结构（完整示例见 `example/daily paper example.md`）：

### 1. 标题部分
```markdown
# 论文标题

## 作者及单位
Author list
Institution

## arXiv 链接
https://arxiv.org/abs/ARXIV_ID

**发表日期**: YYYY-MM-DD
**arXiv ID**: XXXX.XXXXX
**分类**: cs.LG, q-bio.NC, eess.SP
```

### 2. 评语部分

**中文评语**（约 300 字）：
- 研究背景（1-2 句）：研究背景与重要性
- 研究挑战（2-3 句）：现有方法存在的问题
- 核心贡献（1-2 句）：本工作的核心贡献
- 方法技术（2-3 句）：关键技术细节
- 实验结果（2-3 句）：主要发现与指标
- 分析与局限性（1-2 句）：意义与局限性

**English Review**（流畅的学术英文）：
- 遵循与中文评语相同的结构进行简洁总结
- 使用自然的学术表达（避免 AI 风格）
- 遵循科技写作最佳实践

### 3. 主图部分
```markdown
## 主图
[预留论文主图位置]
```

### 4. 元数据表格
```markdown
## 论文元数据

| 项目 | 内容 |
|------|------|
| **标题** | Paper Title |
| **第一作者** | First Author Name |
| **作者列表** | Full author list |
| **第一作者单位** | Institution |
| **发表日期** | YYYY-MM-DD |
| **arXiv 链接** | https://arxiv.org/abs/ID |
| **PDF 链接** | https://arxiv.org/pdf/ID |
| **分类** | cs.LG, q-bio.NC, eess.SP |
```

### 5. 整合格式（用于发布）
```markdown
## 整合格式

Daily Paper MMDD

Paper Title

https://arxiv.org/abs/ARXIV_ID

[Chinese Review]

[English Review]
```

### 6. 附录
```markdown
## 附录

**github连接：** [Available/Not Available]

**补充说明**

[Key insights, impact points]

**Sources:**
- [arXiv Abstract](URL)
- [arXiv HTML](URL)
- [Paperverse Review](URL) (if available)
```

## 快速参考

| 任务 | 方法 |
|------|--------|
| 搜索 arXiv | 使用 Chrome MCP 工具 (chrome-mcp-helper) |
| 获取论文详情 | 导航到 arXiv 页面并提取元数据 |
| 评估质量 | 使用 `references/quality-criteria.md` 中的标准 |
| 撰写中文评语 | 参考 `references/writing-style.md` 中的风格 |
| 撰写英文评语 | 运用科技写作技能的最佳实践 |
| 创建输出 | 使用 `example/daily paper example.md` 中的模板 |

## 工作流程

### 步骤 1：使用 Chrome 搜索 arXiv

**搜索关键词**（完整列表见 `references/keywords.md`）：
- EEG 解码：`EEG decoding`、`brain decoding`、`neural decoding`
- 语音解码：`speech decoding from EEG`、`EEG speech reconstruction`
- 基础模型：`EEG foundation model`、`large EEG model`、`brain foundation model`

**方法：使用 Chrome 浏览器进行 arXiv 搜索**

1. **导航到 arXiv 搜索**使用 Chrome MCP 工具：
   - URL：`https://arxiv.org/search/`
   - 添加搜索参数：`?searchtype=all&query=KEYWORDS&abstracts=show&order=-announced_date_first`

2. **搜索 URL 模式**：
   ```
   https://arxiv.org/search/?searchtype=all&query=EEG+decoding&abstracts=show&order=-announced_date_first
   https://arxiv.org/search/?searchtype=all&query=EEG+foundation+model&abstracts=show&order=-announced_date_first
   ```

3. **时间筛选**：使用日期筛选器或按 `announced_date_first` 排序以获取最新论文

4. **从搜索结果中提取论文信息**：
   - 论文标题
   - 作者
   - arXiv ID
   - 摘要预览
   - 发表日期

### 步骤 2：获取论文详情

对于每篇候选论文，导航到其 arXiv 摘要页面并提取：

**URL 模式**：`https://arxiv.org/abs/ARXIV_ID`

**从页面提取**：
- 标题（从 `<h1>` 标签）
- 作者（从 `.authors` 元素）
- 摘要（从 `blockquote.abstract`）
- 提交日期（从 `.dateline`）
- arXiv ID（从 URL 或页面）
- 分类（从 `.subjects`）
- 备注（如果存在）
- 第一作者单位（如果备注或作者单位中存在）

### 步骤 3：评估论文质量

使用 `references/quality-criteria.md` 中的五维标准对每篇论文进行审阅：

| 维度 | 权重 | 关键点 |
|-----------|--------|------------|
| 创新性 | 30% | 贡献的新颖性 |
| 方法完整性 | 25% | 清晰度与可复现性 |
| 实验充分性 | 25% | 验证深度 |
| 写作质量 | 10% | 表达的清晰度 |
| 相关性与影响力 | 10% | 领域重要性 |

**评分：** 每个维度给 1-5 分，计算加权总分。

**流程：**
1. 通过标题/摘要筛选相关性
2. 导航到论文完整页面进行详细审阅
3. 给每个维度打分
4. 按总分排名
5. 选取前 3 名

### 步骤 4：生成论文摘要

对于每篇选中的论文，按照 `example/daily paper example.md` 中的结构创建摘要：

**必需部分：**
1. 标题（H1 标题）
2. 作者及单位
3. arXiv 链接（包含元数据：日期、ID、分类）
4. 中文评语（约 300 字）
5. English Review（流畅的学术英文）
6. 主图（主图占位符）
7. 论文元数据（元数据表格）
8. 整合格式（用于发布的整合格式）
9. 附录（包含 github 链接、补充说明、来源）

**撰写中文评语**（参考 `references/writing-style.md`）：
- Background：研究背景和重要性
- Challenges：现有方法的不足
- Contribution：本工作的核心贡献
- Method：关键技术细节
- Results：主要发现和指标
- Analysis & Limitations：意义和局限性

**撰写英文评语**：
- 运用科技写作技能的最佳实践
- 使用反 AI 写作原则（自然、多样的句式结构）
- 保持简洁直接
- 避免公式化的过渡词（"furthermore"、"moreover"、"additionally"）

### 步骤 5：保存输出

在 `daily paper/` 目录中创建 Markdown 文件：

```
daily paper/
├── 2025-01-26-1430-paper-1.md
├── 2025-01-26-1430-paper-2.md
└── 2025-01-26-1430-paper-3.md
```

**文件名格式：** `YYYY-MM-DD-HHMM-paper-N.md`

**重要提示：** 使用时间戳（精确到分钟）避免覆盖之前生成的文件。

## 输出示例

请参阅 `example/daily paper example.md`，查看 DeeperBrain 论文摘要的完整示例，包含所有正确格式化的部分。

## 附加资源

### 参考文件

- **`references/keywords.md`** - 完整搜索关键词列表和 arXiv URL 模式
- **`references/quality-criteria.md`** - 详细的五维评估标准和评分细则
- **`references/writing-style.md`** - 中文评语结构、模板和示例分析

### 示例文件

- **`example/daily paper example.md`** - 包含所有部分的完整输出示例
- **`scripts/arxiv_search.py`** - 旧版 Python 脚本（已弃用，请使用 Chrome）

### Chrome MCP 工具

使用 Chrome MCP 工具进行浏览器自动化：
- **导航**：打开 arXiv 搜索和论文页面
- **截图**：捕获页面用于分析
- **标签页**：管理多个 arXiv 页面
- **内容提取**：从 HTML 中解析论文元数据

## 重要说明

1. **时间范围：** 搜索聚焦于近 3 个月内的论文（检查提交日期）
2. **链接格式：** 使用 arXiv 摘要页面链接（https://arxiv.org/abs/ID），而非直接 PDF 链接
3. **评语长度：** 中文评语约 300 字
4. **质量优先：** 注重内容质量（创新性、方法、实验）而非定量指标
5. **双语输出：** 每篇论文都需要中文和英文评语
6. **需要 Chrome：** 此工作流程使用 Chrome 浏览器通过 MCP 工具进行自动化
7. **完整格式：** 确保每个摘要包含所有 9 个部分
8. **命名一致：** 在整合部分使用 Daily Paper MMDD 格式
