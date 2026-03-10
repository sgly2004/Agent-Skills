---
name: product-manager-toolkit
description: >
  产品经理的综合工具包，包括 RICE 优先级排序、客户访谈分析、PRD 模板、发现框架和上市策略。
  用于：功能优先级排序、用户研究综合、需求文档编写和产品战略开发。
---

# 产品经理工具包

现代产品管理的必备工具和框架，从发现到交付。

---

## 目录

- [快速开始](#快速开始)
- [核心工作流](#核心工作流)
  - [功能优先级排序](#功能优先级排序流程)
  - [客户发现](#客户发现流程)
  - [PRD 开发](#prd-开发流程)
- [工具参考](#工具参考)
  - [RICE 优先级排序器](#rice-优先级排序器)
  - [客户访谈分析器](#客户访谈分析器)
- [输入/输出示例](#输入输出示例)
- [集成点](#集成点)
- [常见陷阱](#要避免的常见陷阱)

---

## 快速开始

### 功能优先级排序
```bash
# 创建示例数据文件
python scripts/rice_prioritizer.py sample

# 使用团队容量运行优先级排序
python scripts/rice_prioritizer.py sample_features.csv --capacity 15
```

### 访谈分析
```bash
python scripts/customer_interview_analyzer.py interview_transcript.txt
```

### PRD 创建
1. 从 `references/prd_templates.md` 选择模板
2. 根据发现工作填写部分
3. 与工程团队审查可行性
4. 在项目管理工具中进行版本控制

---

## 核心工作流

### 功能优先级排序流程

```
收集 → 评分 → 分析 → 计划 → 验证 → 执行
```

#### 第一步：收集功能请求
- 客户反馈（支持工单、访谈）
- 销售请求（CRM 管道障碍）
- 技术债务（工程输入）
- 战略举措（领导层目标）

#### 第二步：使用 RICE 评分
```bash
# 输入：CSV 格式的功能
python scripts/rice_prioritizer.py features.csv --capacity 20
```

参阅 `references/frameworks.md` 了解 RICE 公式和评分指南。

#### 第三步：分析组合
审查工具输出：
- 快速成功 vs 大赌注的分布
- 工作量集中度（避免所有 XL 项目）
- 战略一致性差距

#### 第四步：生成路线图
- 季度容量分配
- 依赖项识别
- 利益相关者沟通计划

#### 第五步：验证结果
**在确定路线图之前：**
- [ ] 将最高优先级与战略目标进行比较
- [ ] 运行敏感性分析（如果估计错误 2 倍会怎样？）
- [ ] 与关键利益相关者审查以发现盲点
- [ ] 检查功能之间的依赖项是否遗漏
- [ ] 验证工程团队的工作量估计

#### 第六步：执行和迭代
- 与团队分享路线图
- 跟踪实际 vs 估计工作量
- 每季度重新审视优先级
- 根据学习更新 RICE 输入

---

### 客户发现流程

```
计划 → 招募 → 访谈 → 分析 → 综合 → 验证
```

#### 第一步：计划研究
- 定义研究问题
- 识别目标细分市场
- 创建访谈脚本（见 `references/frameworks.md`）

#### 第二步：招募参与者
- 每个细分市场 5-8 次访谈
- 混合强力用户和流失用户
- 适当激励

#### 第三步：进行访谈
- 使用半结构化格式
- 关注问题，而非解决方案
- 经允许录音
- 访谈期间尽量少做笔记

#### 第四步：分析洞察
```bash
python scripts/customer_interview_analyzer.py transcript.txt
```

提取：
- 带严重程度的痛点
- 带优先级的功能请求
- 待完成工作模式
- 情感和关键主题
- 值得注意的引语

#### 第五步：综合发现
- 对跨访谈的类似痛点进行分组
- 识别模式（3+ 次提及 = 模式）
- 使用机会解决方案树映射到机会领域
- 按频率和严重程度对机会进行优先级排序

#### 第六步：验证解决方案
**在构建之前：**
- [ ] 创建解决方案假设（见 `references/frameworks.md`）
- [ ] 用低保真原型测试
- [ ] 测量实际行为 vs 陈述偏好
- [ ] 根据反馈迭代
- [ ] 记录学习内容供未来研究参考

---

### PRD 开发流程

```
范围 → 起草 → 审查 → 完善 → 批准 → 跟踪
```

#### 第一步：选择模板
从 `references/prd_templates.md` 选择：

| 模板 | 用例 | 时间线 |
|----------|----------|----------|
| 标准 PRD | 复杂功能、跨团队 | 6-8 周 |
| 一页 PRD | 简单功能、单一团队 | 2-4 周 |
| 功能简报 | 探索阶段 | 1 周 |
| 敏捷史诗 | 冲刺式交付 | 持续进行 |

#### 第二步：起草内容
- 以问题陈述领先
- 预先明确成功指标
- 明确说明不在范围内的项目
- 包含线框图或模型

#### 第三步：审查周期
- 工程：可行性和工作量
- 设计：用户体验差距
- 销售：市场验证
- 支持：运营影响

#### 第四步：根据反馈完善
- 解决技术约束
- 调整范围以适应时间线
- 记录权衡决策

#### 第五步：批准和启动
- 利益相关者签署
- 冲刺计划整合
- 向更广泛团队沟通

#### 第六步：跟踪执行
**发布后：**
- [ ] 比较实际指标 vs 目标
- [ ] 进行用户反馈会议
- [ ] 记录什么有效什么无效
- [ ] 更新估计准确性数据
- [ ] 与团队分享学习内容

---

## 工具参考

### RICE 优先级排序器

高级 RICE 框架实现，带组合分析。

**功能：**
- 可配置权重的 RICE 分数计算
- 组合平衡分析（快速成功 vs 大赌注）
- 基于容量的季度路线图生成
- 多种输出格式（文本、JSON、CSV）

**CSV 输入格式：**
```csv
name,reach,impact,confidence,effort,description
User Dashboard Redesign,5000,high,high,l,Complete redesign
Mobile Push Notifications,10000,massive,medium,m,Add push support
Dark Mode,8000,medium,high,s,Dark theme option
```

**命令：**
```bash
# 创建示例数据
python scripts/rice_prioritizer.py sample

# 使用默认容量（10 人月）运行
python scripts/rice_prioritizer.py features.csv

# 自定义容量
python scripts/rice_prioritizer.py features.csv --capacity 20

# JSON 输出用于集成
python scripts/rice_prioritizer.py features.csv --output json

# CSV 输出用于电子表格
python scripts/rice_prioritizer.py features.csv --output csv
```

---

### 客户访谈分析器

基于 NLP 的访谈分析，用于提取可操作的洞察。

**能力：**
- 带严重程度评估的痛点提取
- 功能请求识别和分类
- 待完成工作模式识别
- 各部分情感分析
- 主题和引语提取
- 竞争对手提及检测

**命令：**
```bash
# 分析访谈记录
python scripts/customer_interview_analyzer.py interview.txt

# JSON 输出用于聚合
python scripts/customer_interview_analyzer.py interview.txt json
```

---

## 输入/输出示例

### RICE 优先级排序器示例

**输入 (features.csv)：**
```csv
name,reach,impact,confidence,effort
Onboarding Flow,20000,massive,high,s
Search Improvements,15000,high,high,m
Social Login,12000,high,medium,m
Push Notifications,10000,massive,medium,m
Dark Mode,8000,medium,high,s
```

**命令：**
```bash
python scripts/rice_prioritizer.py features.csv --capacity 15
```

**输出：**
```
============================================================
RICE 优先级排序结果
============================================================

📊 最高优先级功能

1. Onboarding Flow
   RICE 分数: 16000.0
   触达: 20000 | 影响: massive | 信心: high | 工作量: s

2. Search Improvements
   RICE 分数: 4800.0
   触达: 15000 | 影响: high | 信心: high | 工作量: m

3. Social Login
   RICE 分数: 3072.0
   触达: 12000 | 影响: high | 信心: medium | 工作量: m

4. Push Notifications
   RICE 分数: 3840.0
   触达: 10000 | 影响: massive | 信心: medium | 工作量: m

5. Dark Mode
   RICE 分数: 2133.33
   触达: 8000 | 影响: medium | 信心: high | 工作量: s

📈 组合分析

总功能数: 5
总工作量: 19 人月
总触达: 65,000 用户
平均 RICE 分数: 5969.07

🎯 快速成功: 2 个功能
   • Onboarding Flow (RICE: 16000.0)
   • Dark Mode (RICE: 2133.33)

🚀 大赌注: 0 个功能

📅 建议路线图

Q1 - 容量: 11/15 人月
   • Onboarding Flow (RICE: 16000.0)
   • Search Improvements (RICE: 4800.0)
   • Dark Mode (RICE: 2133.33)

Q2 - 容量: 10/15 人月
   • Push Notifications (RICE: 3840.0)
   • Social Login (RICE: 3072.0)
```

---

### 客户访谈分析器示例

**输入 (interview.txt)：**
```
客户: Jane, TechCorp 企业产品经理
日期: 2024-01-15

访谈者: 你当前工作流程中最困难的部分是什么？

Jane: 最大的挫败感是缺乏实时协作。当我在写 PRD 时，
必须不断地在 Slack 上 ping 团队获取更新。
等待回复真的很令人沮丧，尤其是当我们处于紧迫的截止日期时。

我尝试过用 Google Docs 进行协作，但它不能
与我们的路线图工具集成。我愿意额外付费买一个能无缝工作的东西。

访谈者: 这多久发生一次？

Jane: 简直每天。我大概浪费 30 分钟在
来回消息上。这是我目前最大的痛点。
```

**命令：**
```bash
python scripts/customer_interview_analyzer.py interview.txt
```

**输出：**
```
============================================================
客户访谈分析
============================================================

📋 访谈元数据
发现细分市场: 1
分析行数: 15

😟 痛点 (发现 3 个)

1. [高] 缺乏实时协作
   "我必须不断地在 Slack 上 ping 团队获取更新"

2. [中] 工具集成差距
   "Google Docs...不能与我们的路线图工具集成"

3. [高] 沟通浪费的时间
   "浪费 30 分钟在来回消息上"

💡 功能请求 (发现 2 个)

1. 实时协作 - 优先级: 高
2. 无缝工具集成 - 优先级: 中

🎯 待完成工作

当在紧迫截止日期下编写 PRD 时
我希望实时了解团队更新情况
这样我就可以避免在状态检查上浪费时间

📊 情感分析

整体: 负面（痛点导向访谈）
关键情绪: 沮丧、时间压力

💬 关键引语

• "等待回复真的很令人沮丧"
• "我愿意额外付费买一个能无缝工作的东西"
• "这是我目前最大的痛点"

🏷️ 主题

- 协作摩擦
- 工具碎片化
- 时间效率
```

---

## 集成点

兼容的工具和平台：

| 类别 | 平台 |
|----------|-----------|
| **分析** | Amplitude、Mixpanel、Google Analytics |
| **路线图** | ProductBoard、Aha!、Roadmunk、Productplan |
| **设计** | Figma、Sketch、Miro |
| **开发** | Jira、Linear、GitHub、Asana |
| **研究** | Dovetail、UserVoice、Pendo、Maze |
| **沟通** | Slack、Notion、Confluence |

**JSON 导出支持与大多数工具集成：**
```bash
# 导出用于 Jira 导入
python scripts/rice_prioritizer.py features.csv --output json > priorities.json

# 导出用于仪表板
python scripts/customer_interview_analyzer.py interview.txt json > insights.json
```

---

## 要避免的常见陷阱

| 陷阱 | 描述 | 预防 |
|---------|-------------|------------|
| **解决方案优先** | 在理解问题之前就跳到功能 | 每个 PRD 从问题陈述开始 |
| **分析瘫痪** | 研究过多却不发货 | 为研究阶段设定时间限制 |
| **功能工厂** | 发货功能而不衡量影响 | 构建前定义成功指标 |
| **忽略技术债务** | 不为平台健康分配时间 | 预留 20% 容量用于维护 |
| **利益相关者惊喜** | 不及早频繁沟通 | 每周异步更新，每月演示 |
| **指标剧场** | 优化虚荣指标而非真实价值 | 将指标与用户价值联系起来 |

---

## 最佳实践

**写好 PRD：**
- 从问题开始，而非解决方案
- 预先包含明确的成功指标
- 明确说明不在范围内的内容
- 使用视觉效果（线框图、流程图、图表）
- 技术细节放在附录中
- 对所有更改进行版本控制

**有效优先级排序：**
- 混合快速成功与战略赌注
- 考虑延迟的机会成本
- 考虑功能之间的依赖项
- 预留 20% 缓冲应对意外工作
- 每季度重新审视优先级
- 带上下文沟通决策

**客户发现：**
- 问"为什么"五次以找到根本原因
- 关注过去行为，而非未来意图
- 避免引导性问题（"你难道不喜欢..."）
- 在用户自然环境中访谈
- 观察情绪反应（痛点 = 机会）
- 用定量数据验证定性数据

---

## 快速参考

```bash
# 优先级排序
python scripts/rice_prioritizer.py features.csv --capacity 15

# 访谈分析
python scripts/customer_interview_analyzer.py interview.txt

# 生成示例数据
python scripts/rice_prioritizer.py sample

# JSON 输出
python scripts/rice_prioritizer.py features.csv --output json
python scripts/customer_interview_analyzer.py interview.txt json
```

---

## 参考文档

- `references/prd_templates.md` - 适用于不同情境的 PRD 模板
- `references/frameworks.md` - 详细框架文档（RICE、MoSCoW、Kano、JTBD 等）
