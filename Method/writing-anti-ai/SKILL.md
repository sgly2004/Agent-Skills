---
name: writing-anti-ai
description: 当用户要求去除 AI 写作痕迹、人性化处理文本、让文字更自然、消除 AI 生成的内容，或需要从文章中消除 AI 写作模式时使用此技能。支持英文和中文。基于维基百科的《AI 写作痕迹》指南，检测并修复浮夸的象征主义、宣传性语言、浅薄的 -ing 分析、模糊的归属、AI 词汇、负面排比句和过多的连词短语。
version: 1.0.0
author: claude-scholar
license: MIT
tags: [Writing, AI, Anti-AI, Humanizer]
---

# 反AI写作

从文本中移除 AI 生成的写作模式，使其听起来自然、像人写的。支持英文和中文。

## 概述

此技能能够识别并消除散文中的可预测 AI 写作模式，基于 [维基百科：AI 写作痕迹](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)，由 WikiProject AI Cleanup 维护。

**核心洞察**：LLM 使用统计算法来预测接下来应该出现什么。结果倾向于最可能的、在最广泛情况下适用的答案——这就产生了可被检测到的模式。

## 何时使用此技能

**触发短语**：
- "Humanize this text" / "人性化处理这段文字"
- "Remove AI writing patterns" / "去除 AI 写作痕迹"
- "Make this sound more natural" / "让这段文字更自然"
- "This sounds robotic/AI-generated" / "这听起来像机器写的"
- "Fix the AI patterns" / "修复 AI 模式"

**使用场景**：
- 编辑 AI 生成的内容，使其听起来像人写的
- 发表前审查文本中的 AI 模式
- 润色学术或专业写作
- 从散文中清除"垃圾内容"

## 核心规则（快速检查清单）

### 1. 删除填充短语
移除开场废话和强调套路。

**英文示例**：
- "In order to achieve this goal" → "To achieve this"
- "Due to the fact that" → "Because"
- "It is important to note that" → (删除)

**中文示例**：
- "为了实现这一目标" → "为了实现这一点"
- "值得注意的是" → (删除)
- "基于……的事实" → "因为"

### 2. 打破公式化结构
避免二元对比、戏剧性碎片化、修辞性铺垫。

**需要避免的模式**：
- 负面排比："It's not just X, it's Y"
- 三段式："A, B, and C"（最好用两个或四个）
- 破折号揭示："X—Y"（用逗号就行）

### 3. 变化节奏
混合句子长度。段落结尾要有变化。

**检查**：
- 连续三句话长度相同？打断一个。
- 段落以简洁有力的句子结尾？换个方式。

### 4. 相信读者
直接陈述事实。跳过委婉、解释、过度关怀。

**差**："It could potentially be argued that the policy might have some effect."
**好**："The policy may affect outcomes."

### 5. 删除可引用语
如果听起来像引用语，重写它。

**差**："This represents a major step in the right direction."
**好**："The company plans to open two more locations."

## 常见 AI 模式（常见 AI 模式）

### 内容模式

| 模式 | 描述 | 中文描述 |
|---------|-------------|----------|
| **过度强调** | "stands as a testament", "crucial role" | "作为……的证明"，"关键作用" |
| **宣传性语言** | "vibrant", "rich heritage", "breathtaking" | "充满活力的"，"丰富遗产"，"令人叹为观止" |
| **模糊归属** | "Experts believe", "Observers note" | "专家认为"，"观察者指出" |
| **浅薄的 -ing 分析** | "highlighting the importance", "ensuring that" | "强调……的重要性"，"确保……" |
| **公式化的"挑战"段落** | "Despite X, faces challenges" | "尽管……面临挑战" |

### 语言模式

| 模式 | 描述 | 中文描述 |
|---------|-------------|----------|
| **AI 词汇** | Additionally, crucial, delve, enhance, landscape | 此外，至关重要，深入探讨，增强，格局 |
| **避免系动词** | "serves as", "stands for", "represents" | "作为"，"代表"，"充当" |
| **破折号过度使用** | 使用 — 超过人类正常频率 | 过度使用破折号 |
| **三段式** | 强行将观点分成三个一组 | 强行三段式 |
| **优雅变体** | 过度使用同义词替换 | 过度换词 |

完整模式列表请参阅：
- **`references/patterns-english.md`** - 完整英文模式参考
- **`references/patterns-chinese.md`** - 完整中文模式参考

## 注入灵魂

避免 AI 模式只是工作的一半。冰冷、没有声音的文字同样显眼。

### 无灵魂写作的标志：
- 每个句子长度和结构都相同
- 没有观点，只是中立的陈述
- 不承认不确定性或复杂感受
- 适当时候不使用第一人称
- 没有幽默、没有棱角、没有个性

### 如何添加声音：

**有观点。** 不要只是陈述事实——要做出反应。

> "I genuinely don't know how to feel about this" 比中立地列出利弊更有人情味。

**节奏要有变化。** 短句有力。然后用较长的句子从容展开。

**承认复杂性。** 真实的人有复杂的感受。

> "This is impressive but also kind of unsettling" 比 "This is impressive." 更好。

**适合时用"我"。** 第一人称不是不专业——它是诚实的。

> "I keep coming back to..." 表示一个真实的人在思考。

**中文示例**：
> "我真的不知道该怎么看待这件事"比中立地列出利弊更有人味。
>
> "这令人印象深刻但也有点不安"胜过"这令人印象深刻"。

## 工作流程

### 英文文本：

1. **识别模式** - 扫描上述列出的 AI 模式
2. **重写段落** - 用自然的替代方案替换 AI 用语
3. **保留含义** - 保持核心信息完整
4. **维持语调** - 匹配预期语气（正式、随意、技术）
5. **注入灵魂** - 添加个性和观点

### 中文文本：

1. **识别 AI 模式** - 扫描上述列出的模式
2. **重写问题片段** - 用自然替代方案替换
3. **保留含义** - 保持核心信息完整
4. **维持语调** - 匹配预期的语气（正式、随意、技术）
5. **注入灵魂** - 添加个性和观点

## 快速评分

在每个维度上为文本打分 1-10（总分 50）：

| 维度 | 问题 | 问题 | 分数 |
|-----------|----------|------|-------|
| **直接性** | Direct statements or announcements? | 直接陈述还是绕圈宣告？ | /10 |
| **节奏** | Varied or metronomic? | 节奏变化还是机械重复？ | /10 |
| **信任** | Respects reader intelligence? | 尊重读者智慧吗？ | /10 |
| **真实性** | Sounds human? | 听起来像真人吗？ | /10 |
| **密度** | Anything cuttable? | 有可删减的内容吗？ | /10 |

**标准**：
- 45-50：优秀，AI 模式已清除
- 35-44：良好，有改进空间
- 35 以下：需要修改

## 示例

请参阅 **`examples/`** 查看改写前后的对照：
- **`examples/english.md`** - 英文文本示例
- **`examples/chinese.md`** - 中文文本示例

## 快速参考

### 英文 - 常见修复：
| 改写前 | 改写后 |
|--------|-------|
| "serves as a testament to" | "shows" |
| "Moreover, it provides" | "It adds" |
| "It's not just X, it's Y" | "X does Y" |
| "Industry experts believe" | "According to [specific source]" |

### 中文 - 常见修复：
| 改写前 | 改写后 |
|--------|--------|
| "作为……的证明" | "表明" |
| "此外，……提供了" | "……增加了" |
| "这不仅仅是……而是……" | "……是……" |
| "专家认为" | "根据[具体来源]" |

## 附加资源

### 参考文件
- **`references/patterns-english.md`** - 完整英文模式参考
- **`references/patterns-chinese.md`** - 完整中文模式参考
- **`references/phrases-to-cut.md`** - 需要删除的填充短语
- **`references/wikipedia-source.md`** - 原始维基百科素材

### 示例文件
- **`examples/english.md`** - 英文改写前后示例
- **`examples/chinese.md`** - 中文改写示例

## 最佳实践

✅ **应该做**：
- 将模式检测与灵魂注入结合
- 支持英文和中文
- 使用渐进式披露（核心规则在此，详情见 references/）
- 变化句子结构和节奏
- 添加具体细节而不是模糊的说法
- 适当使用简单结构（is/are/have）

❌ **不应该做**：
- 只删除模式而不添加声音
- 保留典型结构
- 过度修正而丢失原意
- 忽视特定语言的模式
- 让所有句子长度相同

## 许可证

MIT

## 致谢

基于 [维基百科：AI 写作痕迹](https://en.wikipedia.org/wiki/Wikipedia/Signs_of_AI_writing)，由 WikiProject AI Cleanup 维护。合并了 `humanizer`、`humanizer-zh` 和 `stop-slop` 技能的内容。
