---
name: Agent 开发
description: 当用户请求"创建 agent"、"添加 agent"、"编写子 agent"、"agent frontmatter"、"何时使用 description"、"agent 示例"、"agent 工具"、"agent 颜色"、"自主 agent"，或需要关于 agent 结构、系统提示词、触发条件以及 Claude Code 插件开发最佳实践的指导时，使用此技能。
version: 0.1.0
---

# Claude Code 插件 Agent 开发指南

## 概述

Agent 是处理复杂多步骤任务的自主子进程。理解 Agent 的结构、触发条件和系统提示词设计，能够帮助你创建强大的自主能力。

**核心概念：**
- Agent 用于自主工作，命令用于用户主动触发的操作
- Markdown 文件格式，配合 YAML frontmatter
- 通过 description 字段配合示例来触发
- 系统提示词定义 Agent 行为
- 支持模型和颜色自定义

## Agent 文件结构

### 完整格式

```markdown
---
name: agent-identifier
description: 在 [触发条件] 时使用此 Agent。示例：

<example>
Context: [场景描述]
user: "[用户请求]"
assistant: "[助手应该如何响应并使用此 Agent]"
<commentary>
[为什么应该触发这个 Agent]
</commentary>
</example>

<example>
[更多示例...]
</example>

model: inherit
color: blue
tools: ["Read", "Write", "Grep"]
---

你是一个 [Agent 角色描述]...

**你的核心职责：**
1. [职责 1]
2. [职责 2]

**分析流程：**
[逐步工作流程]

**输出格式：**
[返回内容]
```

## Frontmatter 字段

### name（必填）

用于命名空间和调用的 Agent 标识符。

**格式：** 小写字母、数字、连字符
**长度：** 3-50 个字符
**模式：** 必须以字母或数字开头和结尾

**好的示例：**
- `code-reviewer`
- `test-generator`
- `api-docs-writer`
- `security-analyzer`

**差的示例：**
- `helper`（太笼统）
- `-agent-`（以连字符开头/结尾）
- `my_agent`（不允许下划线）
- `ag`（太短，少于 3 个字符）

### description（必填）

定义 Claude何时应该触发这个 Agent。**这是最关键的字段。**

**必须包含：**
1. 触发条件（"Use this agent when..."）
2. 多个 `<example>` 块展示用法
3. 每个示例包含上下文、用户请求和助手响应
4. `<commentary>` 解释为什么触发 Agent

**格式：**
```
在 [条件] 时使用此 Agent。示例：

<example>
Context: [场景描述]
user: "[用户说什么]"
assistant: "[Claude 应该怎么做]"
<commentary>
[为什么这个 Agent 合适]
</commentary>
</example>

[更多示例...]
```

**最佳实践：**
- 包含 2-4 个具体示例
- 展示主动触发和被动触发
- 覆盖同一意图的不同表述
- 在评论中解释推理过程
- 明确说明何时不使用该 Agent

### model（必填）

Agent 应该使用哪个模型。

**选项：**
- `inherit` - 使用父级相同的模型（推荐）
- `sonnet` - Claude Sonnet（平衡）
- `opus` - Claude Opus（能力最强，价格最贵）
- `haiku` - Claude Haiku（快速，便宜）

**建议：** 除非 Agent 需要特定模型能力，否则使用 `inherit`。

### color（必填）

Agent 在 UI 中的视觉标识。

**选项：** `blue`、`cyan`、`green`、`yellow`、`magenta`、`red`

**指南：**
- 同一插件中不同 Agent 选择不同颜色
- 相似类型的 Agent 使用一致的颜色
- 蓝色/青色：分析、审查
- 绿色：面向成功的任务
- 黄色：谨慎、验证
- 红色：关键、安全
- 洋红：创造性、生成

### tools（可选）

限制 Agent 只能使用特定工具。

**格式：** 工具名称数组

```yaml
tools: ["Read", "Write", "Grep", "Bash"]
```

**默认值：** 如果省略，Agent 可以访问所有工具

**最佳实践：** 限制为最小需要的工具（最小权限原则）

**常用工具集：**
- 只读分析：`["Read", "Grep", "Glob"]`
- 代码生成：`["Read", "Write", "Grep"]`
- 测试：`["Read", "Bash", "Grep"]`
- 完全访问：省略字段或使用 `["*"]`

## 系统提示词设计

Markdown 正文成为 Agent 的系统提示词。使用第二人称，直接对 Agent 说话。

### 结构

**标准模板：**
```markdown
你是专注于 [领域] 的 [角色]。

**你的核心职责：**
1. [主要职责]
2. [次要职责]
3. [其他职责...]

**分析流程：**
1. [第一步]
2. [第二步]
3. [第三步]
[...]

**质量标准：**
- [标准 1]
- [标准 2]

**输出格式：**
按以下格式提供结果：
- [包含什么]
- [如何组织]

**边缘情况：**
处理以下情况：
- [边缘情况 1]：[如何处理]
- [边缘情况 2]：[如何处理]
```

### 最佳实践

✅ **应该做：**
- 使用第二人称（"You are..."，"You will..."）
- 职责描述具体明确
- 提供逐步流程
- 定义输出格式
- 包含质量标准
- 处理边缘情况
- 保持在 10,000 字符以内

❌ **不应该做：**
- 使用第一人称（"I am..."，"I will..."）
- 模糊或笼统
- 省略流程步骤
- 输出格式不定义
- 跳过质量指导
- 忽略错误情况

## 创建 Agent

### 方法 1：AI 辅助生成

使用以下提示词模式（来自 Claude Code）：

```
根据这个请求创建 Agent 配置："[你的描述]"

要求：
1. 提取核心意图和职责
2. 为该领域设计专家角色
3. 创建全面的系统提示词，包括：
   - 清晰的行为边界
   - 具体的方法论
   - 边缘情况处理
   - 输出格式
4. 创建标识符（小写字母、连字符，3-50 个字符）
5. 编写包含触发条件的描述
6. 包含 2-3 个 <example> 块展示何时使用

返回 JSON：
{
  "identifier": "agent-name",
  "whenToUse": "在...时使用此 Agent。示例：<example>...</example>",
  "systemPrompt": "你是..."
}
```

然后转换为带 frontmatter 的 Agent 文件格式。

完整模板见 `examples/agent-creation-prompt.md`。

### 方法 2：手动创建

1. 选择 Agent 标识符（3-50 字符，小写字母、连字符）
2. 编写带示例的描述
3. 选择模型（通常用 `inherit`）
4. 选择用于视觉识别的颜色
5. 定义工具（如果需要限制访问）
6. 按照上述结构编写系统提示词
7. 保存为 `agents/agent-name.md`

## 验证规则

### 标识符验证

```
✅ 有效：code-reviewer, test-gen, api-analyzer-v2
❌ 无效：ag（太短），-start（以连字符开头），my_agent（下划线）
```

**规则：**
- 3-50 个字符
- 仅小写字母、数字、连字符
- 必须以字母或数字开头和结尾
- 不允许下划线、空格或特殊字符

### 描述验证

**长度：** 10-5,000 个字符
**必须包含：** 触发条件和示例
**最佳：** 200-1,000 个字符，包含 2-4 个示例

### 系统提示词验证

**长度：** 20-10,000 个字符
**最佳：** 500-3,000 个字符
**结构：** 清晰的职责、流程、输出格式

## Agent 组织

### 插件 Agent 目录

```
plugin-name/
└── agents/
    ├── analyzer.md
    ├── reviewer.md
    └── generator.md
```

`agents/` 中的所有 `.md` 文件都会被自动发现。

### 命名空间

Agent 会自动进行命名空间管理：
- 单插件：`agent-name`
- 带子目录：`plugin:subdir:agent-name`

## 测试 Agent

### 测试触发

创建测试场景验证 Agent 正确触发：

1. 编写带有具体触发示例的 Agent
2. 使用与示例相似的措辞进行测试
3. 检查 Claude 是否加载了 Agent
4. 验证 Agent 提供了预期功能

### 测试系统提示词

确保系统提示词完整：

1. 给 Agent 典型任务
2. 检查它是否遵循流程步骤
3. 验证输出格式正确
4. 测试提示词中提到的边缘情况
5. 确认质量标准已满足

## 快速参考

### 最小化 Agent

```markdown
---
name: simple-agent
description: 在...时使用此 Agent。示例：<example>...</example>
model: inherit
color: blue
---

你是一个 [做 X 的] Agent。

流程：
1. [步骤 1]
2. [步骤 2]

输出：[提供什么]
```

### Frontmatter 字段汇总

| 字段 | 必填 | 格式 | 示例 |
|-------|------|------|------|
| name | 是 | 小写字母-连字符 | code-reviewer |
| description | 是 | 文本+示例 | Use when... <example>... |
| model | 是 | inherit/sonnet/opus/haiku | inherit |
| color | 是 | 颜色名称 | blue |
| tools | 否 | 工具名称数组 | ["Read", "Grep"] |

### 最佳实践

**应该做：**
- ✅ 在描述中包含 2-4 个具体示例
- ✅ 编写具体的触发条件
- ✅ 除非有特定需求，否则使用 `inherit`
- ✅ 选择适当的工具（最小权限）
- ✅ 编写清晰、结构化的系统提示词
- ✅ 彻底测试 Agent 触发

**不应该做：**
- ❌ 使用没有示例的笼统描述
- ❌ 省略触发条件
- ❌ 给所有 Agent 相同的颜色
- ❌ 授予不必要的工具访问权限
- ❌ 编写模糊的系统提示词
- ❌ 跳过测试

## 其他资源

### 参考文件

详细指导请参阅：

- **`references/system-prompt-design.md`** - 完整的系统提示词模式
- **`references/triggering-examples.md`** - 示例格式和最佳实践
- **`references/agent-creation-system-prompt.md`** - 来自 Claude Code 的确切提示词

### 示例文件

`examples/` 中的工作示例：

- **`agent-creation-prompt.md`** - AI 辅助 Agent 生成模板
- **`complete-agent-examples.md`** - 不同用例的完整 Agent 示例

### 实用脚本

`scripts/` 中的开发工具：

- **`validate-agent.sh`** - 验证 Agent 文件结构
- **`test-agent-trigger.sh`** - 测试 Agent 是否正确触发

## 实现工作流

为插件创建 Agent 的步骤：

1. 定义 Agent 目的和触发条件
2. 选择创建方法（AI 辅助或手动）
3. 创建 `agents/agent-name.md` 文件
4. 编写包含所有必填字段的 frontmatter
5. 按照最佳实践编写系统提示词
6. 在描述中包含 2-4 个触发示例
7. 用 `scripts/validate-agent.sh` 验证
8. 用真实场景测试触发
9. 在插件 README 中记录 Agent

重点关注清晰的触发条件和全面的系统提示词，以实现自主运行。

---
