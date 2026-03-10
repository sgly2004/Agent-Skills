---
name: Skill Development
description: 当用户想要"创建技能"、"添加技能到插件"、"编写新技能"、"改进技能描述"、"组织技能内容"，或需要关于技能结构、渐进式披露或Claude Code插件技能开发最佳实践的指导时使用此技能。
version: 0.1.0
---

# Claude Code 插件技能开发

此技能为创建有效的 Claude Code 插件技能提供指导。

## 关于技能

技能是模块化、自包含的扩展包，通过提供专门的知识、工作流程和工具来扩展 Claude 的能力。可以把它们看作特定领域或任务的"入门指南"——它们将 Claude 从通用智能体转变为配备程序化知识的专业智能体，这些知识是任何模型都无法完全拥有的。

### 技能提供的内容

1. **专业化工作流程** - 特定领域的多步骤流程
2. **工具集成** - 处理特定文件格式或 API 的说明
3. **领域专业知识** - 公司特定的知识、模式、业务逻辑
4. **打包资源** - 用于复杂重复任务的脚本、参考资料和资产

### 技能的结构

每个技能都由一个必需的 SKILL.md 文件和可选的打包资源组成：

```
skill-name/
├── SKILL.md (必需)
│   ├── YAML frontmatter 元数据 (必需)
│   │   ├── name: (必需)
│   │   └── description: (必需)
│   └── Markdown 指令 (必需)
└── 打包资源 (可选)
    ├── scripts/          - 可执行代码 (Python/Bash 等)
    ├── references/       - 按需加载到上下文中作为参考的文档
    └── assets/           - 用于输出的文件 (模板、图标、字体等)
```

#### SKILL.md (必需)

**元数据质量**：YAML frontmatter 中的 `name` 和 `description` 决定 Claude 何时会使用该技能。要具体说明技能的功能和使用时机。使用第三人称（例如，"当用户……时使用此技能"而不是"当你想……时使用此技能"）。

#### 打包资源 (可选)

##### 脚本 (`scripts/`)

用于需要确定性可靠性或被反复重写的任务的可执行代码（Python/Bash 等）。

- **何时包含**：当相同的代码被反复重写或需要确定性可靠性时
- **示例**：用于 PDF 旋转任务的 `scripts/rotate_pdf.py`
- **优点**：节省 token、确定性、可在不上下文的情况下执行
- **注意**：Claude 可能仍需读取脚本进行修补或环境特定调整

##### 参考资料 (`references/`)

作为参考材料按需加载到上下文中，以指导 Claude 的流程和思考。

- **何时包含**：对于 Claude 在工作时应该参考的文档
- **示例**：金融模式的 `references/finance.md`、公司 NDA 模板的 `references/mnda.md`、公司政策的 `references/policies.md`、API 规范的 `references/api_docs.md`
- **使用场景**：数据库模式、API 文档、领域知识、公司政策、详细工作流程指南
- **优点**：保持 SKILL.md 精简，仅在 Claude 判定需要时加载
- **最佳实践**：如果文件很大（>10k 词），在 SKILL.md 中包含 grep 搜索模式
- **避免重复**：信息应存在于 SKILL.md 或参考资料中，而非两者都有。详细资料最好放在参考资料中，除非它真正是技能的核心——这可以保持 SKILL.md 精简，同时使信息可被发现而不占用上下文窗口。只需在 SKILL.md 中保留基本的程序化指令和工作流程指导；将详细的参考资料、模式和示例移到参考资料文件中。

##### 资源 (`assets/`)

不需要加载到上下文中，而是在 Claude 生成的输出中使用的文件。

- **何时包含**：当技能需要用于最终输出的文件时
- **示例**：品牌资产的 `assets/logo.png`、PowerPoint 模板的 `assets/slides.pptx`、HTML/React 样板模板的 `assets/frontend-template/`、字体的 `assets/font.ttf`
- **使用场景**：模板、图像、图标、样板代码、字体、会被复制或修改的示例文档
- **优点**：将输出资源与文档分离，使 Claude 可以在不上下文的情况下使用文件

### 渐进式披露设计原则

技能使用三级加载系统来高效管理上下文：

1. **元数据（名称 + 描述）** - 总是在上下文中（~100 词）
2. **SKILL.md 正文** - 技能触发时（<5k 词）
3. **打包资源** - 按 Claude 需要（无限*）

*无限是因为脚本可以在读取到不上下文的情况下执行。

## 技能创建流程

创建技能时，按顺序遵循"技能创建流程"，只有在有明确理由不适用时才跳过步骤。

### 第一步：用具体示例理解技能

只有当技能的用法模式已经清楚理解时才跳过此步骤。即使在处理现有技能时，这一步仍然很有价值。

要创建一个有效的技能，需要清楚了解技能将被使用的具体示例。这些理解可以来自直接的用户示例或经过用户反馈验证的生成示例。

例如，构建 image-editor 技能时，相关问题包括：

- "image-editor 技能应该支持什么功能？编辑、旋转、还有其他吗？"
- "你能举几个这个技能使用方式的例子吗？"
- "我想象用户会问‘帮我去掉这张图的红眼’或‘旋转这张图'。还有其他你想象的使用方式吗？"
- "用户说什么应该触发这个技能？"

为避免让用户不知所措，避免在单条消息中问太多问题。从最重要的问题开始，根据需要跟进以提高效果。

当对技能应该支持的功能有清晰的认识时，完成这一步。

### 第二步：规划可复用的技能内容

要将具体示例转化为有效技能，通过以下方式分析每个示例：

1. 考虑如何从零开始执行这个示例
2. 识别在重复执行这些工作流程时会有帮助的脚本、参考资料和资产

示例：构建处理"帮我旋转这个 PDF"这类查询的 `pdf-editor` 技能，分析显示：

1. 每次旋转 PDF 都需要重写相同的代码
2. 一个存储在技能中的 `scripts/rotate_pdf.py` 脚本会很有帮助

示例：为处理"帮我做一个待办事项应用"或"帮我做一个计步追踪仪表板"这类查询设计 `frontend-webapp-builder` 技能，分析显示：

1. 编写前端 web 应用每次都需要相同的 HTML/React 样板
2. 一个包含 HTML/React 项目样板文件的 `assets/hello-world/` 模板会很有帮助

示例：为处理"今天有多少用户登录？"这类查询构建 `big-query` 技能，分析显示：

1. 查询 BigQuery 每次都需要重新发现表模式和关系
2. 一个记录表模式的 `references/schema.md` 文件会很有帮助

**对于 Claude Code 插件**：构建 hooks 技能时，分析显示：
1. 开发者反复需要验证 hooks.json 和测试 hook 脚本
2. `scripts/validate-hook-schema.sh` 和 `scripts/test-hook.sh` 工具会很有帮助
3. `references/patterns.md` 用于详细的 hook 模式，以避免 SKILL.md 膨胀

要建立技能的内容，分析每个具体示例，创建要包含的可复用资源列表：脚本、参考资料和资产。

### 第三步：创建技能结构

对于 Claude Code 插件，创建技能目录结构：

```bash
mkdir -p plugin-name/skills/skill-name/{references,examples,scripts}
touch plugin-name/skills/skill-name/SKILL.md
```

**注意**：与使用 `init_skill.py` 的通用技能创建器不同，插件技能直接创建在插件的 `skills/` 目录中，采用更简单的手动结构。

### 第四步：编辑技能

编辑（新创建或现有的）技能时，记住技能是为另一个 Claude 实例使用的。聚焦于包含对 Claude 来说有益且非显而易见的信息。考虑什么程序化知识、领域细节或可复用资产可以帮助另一个 Claude 实例更有效地执行这些任务。

#### 从可复用技能内容开始

要开始实现，从上面识别的可复用资源开始：`scripts/`、`references/` 和 `assets/` 文件。注意这一步可能需要用户输入。例如，实现 `brand-guidelines` 技能时，用户可能需要提供存储在 `assets/` 中的品牌资产或模板，或存储在 `references/` 中的文档。

同时，删除技能不需要的示例文件和目录。只创建你实际需要的目录（references/、examples/、scripts/）。

#### 更新 SKILL.md

**写作风格**：使用**祈使/不定式形式**（以动词开头的指令）编写整个技能，而不是第二人称。使用客观的、教学式的语言（例如，"要完成 X，做 Y"而不是"你应该做 X"或"如果你需要做 X"）。这保持 AI 消费的一致性和清晰度。

**描述（Frontmatter）**：使用第三人称格式，包含具体的触发短语：

```yaml
---
name: Skill Name
description: This skill should be used when the user asks to "specific phrase 1", "specific phrase 2", "specific phrase 3". Include exact phrases users would say that should trigger this skill. Be concrete and specific.
version: 0.1.0
---
```

**好的描述示例：**
```yaml
description: This skill should be used when the user asks to "create a hook", "add a PreToolUse hook", "validate tool use", "implement prompt-based hooks", or mentions hook events (PreToolUse, PostToolUse, Stop).
```

**差的描述示例：**
```yaml
description: Use this skill when working with hooks.  # 错误的人称，模糊
description: Load when user needs hook help.  # 不是第三人称
description: Provides hook guidance.  # 没有触发短语
```

要完成 SKILL.md 正文，回答以下问题：

1. 这个技能的目的是什么（几句话）？
2. 什么时候应该使用这个技能？（在 frontmatter 描述中包含具体触发条件）
3. 在实践中，Claude 应该如何使用这个技能？所有上面开发 的可复用技能内容都应该被引用，以便 Claude 知道如何使用它们。

**保持 SKILL.md 精简**：目标 1,500-2,000 词用于正文。将详细内容移到 references/：
- 详细模式 → `references/patterns.md`
- 高级技术 → `references/advanced.md`
- 迁移指南 → `references/migration.md`
- API 参考 → `references/api-reference.md`

**在 SKILL.md 中引用资源：**
```markdown
## 其他资源

### 参考文件

详细模式和技巧请咨询：
- **`references/patterns.md`** - 常见模式
- **`references/advanced.md`** - 高级用例

### 示例文件

`examples/` 中的工作示例：
- **`example-script.sh`** - 工作示例
```

### 第五步：验证和测试

**对于插件技能，验证与通用技能不同：**

1. **检查结构**：技能目录在 `plugin-name/skills/skill-name/`
2. **验证 SKILL.md**：有包含 name 和 description 的 frontmatter
3. **检查触发短语**：描述包含具体的用户查询
4. **验证写作风格**：正文使用祈使/不定式形式，不是第二人称
5. **测试渐进式披露**：SKILL.md 精简（~1,500-2,000 词），详细内容在 references/
6. **检查引用**：所有引用的文件都存在
7. **验证示例**：示例完整且正确
8. **测试脚本**：脚本可执行且正常工作

**使用 skill-reviewer agent：**
```
询问："审查我的技能，检查它是否遵循最佳实践"
```

skill-reviewer agent 将检查描述质量、内容组织和渐进式披露。

### 第六步：迭代

测试技能后，用户可能会要求改进。通常这发生在使用技能之后，带着对技能表现的新鲜上下文。

**迭代工作流程：**
1. 在真实任务上使用技能
2. 注意到困难或低效的地方
3. 识别 SKILL.md 或打包资源应该如何更新
4. 实施更改并再次测试

**常见改进：**
- 加强描述中的触发短语
- 将长段落从 SKILL.md 移到 references/
- 添加缺失的示例或脚本
- 澄清模糊的说明
- 添加边缘情况处理

## 插件特定注意事项

### 插件中技能的位置

插件技能位于插件的 `skills/` 目录中：

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json
├── commands/
├── agents/
└── skills/
    └── my-skill/
        ├── SKILL.md
        ├── references/
        ├── examples/
        └── scripts/
```

### 自动发现

Claude Code 自动发现技能：
- 扫描 `skills/` 目录
- 找到包含 `SKILL.md` 的子目录
- 总是加载技能元数据（名称 + 描述）
- 技能触发时加载 SKILL.md 正文
- 需要时加载 references/examples

### 无需打包

插件技能作为插件的一部分分发，而不是单独的 ZIP 文件。用户安装插件时即获得技能。

### 在插件中测试

通过本地安装插件来测试技能：

```bash
# 使用 --plugin-dir 测试
cc --plugin-dir /path/to/plugin

# 提问应该触发技能的问题
# 验证技能正确加载
```

## 来自 Plugin-Dev 的示例

学习这个插件中的技能作为最佳实践的示例：

**hook-development 技能：**
- 优秀的触发短语："create a hook"、"add a PreToolUse hook"等
- 精简的 SKILL.md（1,651 词）
- 3 个 references/ 文件用于详细内容的
- 3 个 examples/ 工作 hook
- 3 个 scripts/ 工具

**agent-development 技能：**
- 强触发短语："create an agent"、"agent frontmatter"等
- 聚焦的 SKILL.md（1,438 词）
- References 包含来自 Claude Code 的 AI 生成提示
- 完整的 agent 示例

**plugin-settings 技能：**
- 具体触发短语："plugin settings"、".local.md files"、"YAML frontmatter"
- References 显示真实实现（multi-agent-swarm、ralph-wiggum）
- 工作的解析脚本

每个都展示了渐进式披露和强触发。

## 渐进式披露实践

### SKILL.md 中放什么

**包含（技能触发时总是加载）：**
- 核心概念和概述
- 基本流程和工作流程
- 快速参考表
- 指向 references/examples/scripts 的指针
- 最常见的用例

**保持在 3,000 词以下，最好 1,500-2,000 词**

### references/ 中放什么

**移到 references/（按需加载）：**
- 详细模式和高级技术
- 全面的 API 文档
- 迁移指南
- 边缘情况和故障排除
- 广泛的示例和演练

**每个参考文件可以很大（2,000-5,000+ 词）**

### examples/ 中放什么

**工作代码示例：**
- 完整、可运行的脚本
- 配置文件
- 模板文件
- 真实使用示例

**用户可以直接复制和改编**

### scripts/ 中放什么

**实用脚本：**
- 验证工具
- 测试助手
- 解析工具
- 自动化脚本

**应该可执行且有文档**

## 写作风格要求

### 祈使/不定式形式

使用以动词开头的指令，而不是第二人称：

**正确（祈使）：**
```
要创建 hook，定义事件类型。
使用身份验证配置 MCP 服务器。
使用前验证设置。
```

**错误（第二人称）：**
```
你应该通过定义事件类型来创建 hook。
你需要配置 MCP 服务器。
你必须在使用前验证设置。
```

### 描述中使用第三人称

frontmatter 描述必须使用第三人称：

**正确：**
```yaml
description: This skill should be used when the user asks to "create X", "configure Y"...
```

**错误：**
```yaml
description: Use this skill when you want to create X...
description: Load this skill when user asks...
```

### 客观、教学式语言

聚焦于做什么，而不是谁应该做：

**正确：**
```
使用 sed 解析 frontmatter。
用 grep 提取字段。
使用前验证值。
```

**错误：**
```
你可以用 sed 解析 frontmatter...
Claude 应该用 grep 提取字段...
用户可能验证值...
```

## 验证检查表

完成技能前的检查：

**结构：**
- [ ] SKILL.md 文件存在，包含有效的 YAML frontmatter
- [ ] Frontmatter 有 `name` 和 `description` 字段
- [ ] Markdown 正文存在且有实质内容
- [ ] 引用的文件实际存在

**描述质量：**
- [ ] 使用第三人称（"This skill should be used when..."）
- [ ] 包含用户会说的具体触发短语
- [ ] 列出具体场景（"create X"、"configure Y"）
- [ ] 不模糊或通用

**内容质量：**
- [ ] SKILL.md 正文使用祈使/不定式形式
- [ ] 正文聚焦且精简（最好 1,500-2,000 词，最多 <5k）
- [ ] 详细内容移到 references/
- [ ] 示例完整且可用
- [ ] 脚本可执行且有文档

**渐进式披露：**
- [ ] 核心概念在 SKILL.md
- [ ] 详细文档在 references/
- [ ] 工作代码在 examples/
- [ ] 实用工具在 scripts/
- [ ] SKILL.md 引用这些资源

**测试：**
- [ ] 技能在预期的用户查询上触发
- [ ] 内容对预期任务有帮助
- [ ] 文件间没有重复信息
- [ ] 需要时引用加载

## 要避免的常见错误

### 错误 1：弱的触发描述

❌ **差：**
```yaml
description: Provides guidance for working with hooks.
```

**为什么差：** 模糊，没有具体触发短语，不是第三人称

✅ **好：**
```yaml
description: This skill should be used when the user asks to "create a hook", "add a PreToolUse hook", "validate tool use", or mentions hook events. Provides comprehensive hooks API guidance.
```

**为什么好：** 第三人称，具体短语，具体场景

### 错误 2：SKILL.md 中放太多内容

❌ **差：**
```
skill-name/
└── SKILL.md  (8,000 词 - 所有内容在一个文件)
```

**为什么差：** 技能加载时膨胀上下文，详细内容总是加载

✅ **好：**
```
skill-name/
├── SKILL.md  (1,800 词 - 核心要点)
└── references/
    ├── patterns.md (2,500 词)
    └── advanced.md (3,700 词)
```

**为什么好：** 渐进式披露，详细内容只在需要时加载

### 错误 3：第二人称写作

❌ **差：**
```markdown
You should start by reading the configuration file.
You need to validate the input.
You can use the grep tool to search.
```

**为什么差：** 第二人称，不是祈使形式

✅ **好：**
```markdown
Start by reading the configuration file.
Validate the input before processing.
Use the grep tool to search for patterns.
```

**为什么好：** 祈使形式，直接指令

### 错误 4：缺少资源引用

❌ **差：**
```markdown
# SKILL.md

[核心内容]

[没有提到 references/ 或 examples/]
```

**为什么差：** Claude 不知道引用存在

✅ **好：**
```markdown
# SKILL.md

[核心内容]

## 其他资源

### 参考文件
- **`references/patterns.md`** - 详细模式
- **`references/advanced.md`** - 高级技术

### 示例
- **`examples/script.sh`** - 工作示例
```

**为什么好：** Claude 知道在哪里找额外信息

## 快速参考

### 最小技能

```
skill-name/
└── SKILL.md
```

适用于：简单知识，不需要复杂资源

### 标准技能（推荐）

```
skill-name/
├── SKILL.md
├── references/
│   └── detailed-guide.md
└── examples/
    └── working-example.sh
```

适用于：大多数有详细文档的插件技能

### 完整技能

```
skill-name/
├── SKILL.md
├── references/
│   ├── patterns.md
│   └── advanced.md
├── examples/
│   ├── example1.sh
│   └── example2.json
└── scripts/
    └── validate.sh
```

适用于：带有验证工具的复杂领域

## 最佳实践总结

✅ **应该：**
- 在描述中使用第三人称（"This skill should be used when..."）
- 包含具体触发短语（"create X"、"configure Y"）
- 保持 SKILL.md 精简（1,500-2,000 词）
- 使用渐进式披露（将细节移到 references/）
- 使用祈使/不定式形式写作
- 清楚地引用支持文件
- 提供可用的示例
- 为常见操作创建实用脚本
- 以 plugin-dev 的技能为模板学习

❌ **不应该：**
- 任何地方使用第二人称
- 有模糊的触发条件
- 把所有内容放在 SKILL.md（>3,000 词没有 references/）
- 用第二人称写作（"You should..."）
- 让资源不被引用
- 包含损坏或不完整的示例
- 跳过验证

## 其他资源

### 学习这些技能

Plugin-dev 的技能展示了最佳实践：
- `../hook-development/` - 渐进式披露、工具
- `../agent-development/` - AI 辅助创建、参考资料
- `../mcp-integration/` - 全面的参考资料
- `../plugin-settings/` - 真实示例
- `../command-development/` - 清晰的关键概念
- `../plugin-structure/` - 良好的组织

### 参考文件

完整的 skill-creator 方法论：
- **`references/skill-creator-original.md`** - 完整的原始 skill-creator 内容

## 实现工作流程

为你的插件创建技能：

1. **理解用例**：识别技能使用的具体示例
2. **规划资源**：确定需要什么脚本/参考资料/示例
3. **创建结构**：`mkdir -p skills/skill-name/{references,examples,scripts}`
4. **编写 SKILL.md**：
   - 带有第三人称描述和触发短语的 frontmatter
   - 祈使形式的精简正文（1,500-2,000 词）
   - 引用支持文件
5. **添加资源**：根据需要创建 references/、examples/、scripts/
6. **验证**：检查描述、写作风格、组织
7. **测试**：验证技能在预期触发时加载
8. **迭代**：根据使用情况改进

专注于强的触发描述、渐进式披露和祈使写作风格，以创建有效的技能——在需要时加载并提供有针对性的指导。
