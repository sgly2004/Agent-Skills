---
name: 引用验证
description: 为学术写作中的引用验证提供参考指导。当用户询问"引用验证最佳实践"、"如何验证参考文献"、"防止虚假引用"，或需要引用准确性指导时使用此技能。该技能通过详细的验证原则和常见错误模式，为 ml-paper-writing 技能提供支持。
tags: [Research, Academic, Citation, Reference]
version: 0.1.0
---

# 引用验证参考指南

学术论文写作中的引用验证参考指南，提供验证原则和最佳实践。

**核心原则**：在写作过程中使用 WebSearch 和 Google Scholar 主动验证每一条引用。

## 核心问题

1. **虚假引用** - 引用不存在的论文（AI 生成引用中的常见问题）
2. **信息错误** - 作者、标题、年份等不匹配
3. **格式不一致** - 混合的引用格式
4. **缺失引用** - 引用了但未列入参考文献

**因此每一条引用都必须通过 WebSearch 验证。**

## 验证原则

此技能提供基于 WebSearch 和 Google Scholar 的验证原则：

### 1. 主动验证（写作时验证）

**核心思路**：添加引用时立即验证，而不是写完后再检查。

- 每次需要引用时，通过 WebSearch 搜索论文
- 在 Google Scholar 上确认论文存在
- 验证通过后才添加到参考文献

### 2. Google Scholar 验证

**为什么用 Google Scholar：**
- 学术文献覆盖最全面
- 提供引用次数（可信度指标）
- 直接提供 BibTeX 格式
- 免费且无需 API

**验证步骤：**
1. WebSearch 查询：`"site:scholar.google.com [论文标题] [第一作者]"`
2. 确认论文出现在结果中
3. 检查引用次数（异常低的引用次数可能表示有问题）
4. 点击"Cite"获取 BibTeX

### 3. 信息匹配验证

**必须匹配的信息：**
- 标题（允许微小差异，如大小写）
- 作者（至少第一作者必须匹配）
- 年份（允许 ±1 年差异，考虑预印本）
- 发表场所（会议/期刊名称）

### 4. 声明验证

**关键原则**：引用特定声明时，必须确认该声明确实出现在论文中。

- 使用 WebSearch 获取论文 PDF
- 搜索相关关键词
- 确认声明的准确性
- 记录声明出现的章节/页码

## 验证工作流

### 融入写作过程

```
写作时需要引用
    ↓
WebSearch 查找论文
    ↓
Google Scholar 验证存在
    ↓
确认论文详情
    ↓
获取 BibTeX
    ↓
（如果引用特定声明）验证声明
    ↓
添加到参考文献
```

**关键点**：验证是写作过程的一部分，而不是单独的后处理步骤。

## 使用指南

### 与 ml-paper-writing 配合使用

此技能的验证原则已集成到 `ml-paper-writing` 技能的引用工作流中。

**自动触发**：使用 ml-paper-writing 技能写论文时，引用验证会自动执行。

**手动参考**：需要详细验证原则时参考此技能。

### 验证步骤示例

**场景**：需要引用 Transformer 论文

```
步骤 1：WebSearch 查找
查询："Attention is All You Need Vaswani 2017"
结果：找到多篇关于该论文的来源

步骤 2：Google Scholar 验证
查询："site:scholar.google.com Attention is All You Need Vaswani"
结果：✅ 论文存在，50,000+ 引用，NeurIPS 2017

步骤 3：确认详情
- 标题："Attention is All You Need"
- 作者：Vaswani, Ashish; Shazeer, Noam; Parmar, Niki; ...
- 年份：2017
- 发表场所：NeurIPS (NIPS)

步骤 4：获取 BibTeX
- 在 Google Scholar 上点击"Cite"
- 选择 BibTeX 格式
- 复制 BibTeX 条目

步骤 5：添加到参考文献
- 粘贴到 .bib 文件
- 在论文中使用 \cite{vaswani2017attention}
```

### 处理验证失败

**如果论文在 Google Scholar 上找不到：**

1. **检查拼写** - 标题或作者名是否正确？
2. **尝试不同查询** - 使用不同的关键词组合
3. **找替代来源** - 尝试 arXiv、DOI
4. **标记为待定** - 使用 `[CITATION NEEDED]` 标记
5. **通知用户** - 如果找不到论文，不要编造信息，明确说明该引用无法验证

**如果信息不匹配：**

1. **确认来源** - 你找到的是正确的论文吗？
2. **检查版本** - 预印本 vs 已发布版本
3. **更新信息** - 使用最准确的版本
4. **记录差异** - 注明差异原因

## 总结

**核心原则**：在写作过程中使用 WebSearch 和 Google Scholar 主动验证每一条引用。

**关键步骤：**
1. WebSearch 查找论文
2. Google Scholar 验证存在
3. 确认详情
4. 获取 BibTeX
5. 验证声明（如需要）
6. 添加到参考文献

**失败处理**：验证失败时，标记为 `[CITATION NEEDED]` 并明确通知用户。

**集成**：此技能的原则已集成到 ml-paper-writing 技能中，实现自动验证。
