---
name: openspec
description: 使用 OpenSpec CLI 进行规范驱动的开发。用于构建功能、迁移、重构或任何结构化开发工作。管理 proposal → specs → design → tasks → implementation 工作流程。支持自定义模式（TDD、快速等）。当请求涉及功能规划、规范编写、变更管理，或提及 /opsx 命令时触发。
---

# OpenSpec — 规范驱动的开发

OpenSpec 将 AI 辅助开发组织为可跟踪的变更，并生成指导实现的产物（proposal、specs、design、tasks）。

## 安装

```bash
# 全局安装
npm install -g @fission-ai/openspec@latest

# 在项目中初始化
cd /path/to/project
openspec init --tools claude

# CLI 升级后更新
openspec update
```

## 核心工作流

每个变更遵循：**new → plan → apply → verify → archive**

### 1. 启动变更

```bash
# 使用默认模式创建变更文件夹
openspec new change <name>

# 使用特定模式
openspec new change <name> --schema tdd-driven
```

### 2. 规划（创建产物）

使用 CLI 的 `instructions` 命令获取每个产物的增强提示：

```bash
# 获取下一个产物的说明
openspec instructions --change <name> --json

# 检查进度
openspec status --change <name> --json
```

**产物顺序（规范驱动模式）：**
1. `proposal.md` — 为什么和是什么（意图、范围、方法）
2. `specs/` — 需求 + 场景（Given/When/Then）
3. `design.md` — 技术方案和架构决策
4. `tasks.md` — 带复选框的实施检查清单

### 3. 实施

阅读 `tasks.md` 并逐项处理，完成后标记 `[x]`。

### 4. 验证

```bash
openspec validate --change <name> --json
```

检查完整性、正确性和一致性。

### 5. 归档

```bash
openspec archive <name> --yes
```

将增量规范合并到主 `openspec/specs/` 并将变更移到归档。

## Agent 工作流（如何作为 AI Agent 使用）

当用户要求使用 OpenSpec 构建/迁移/重构某物时：

1. **检查项目状态：**
   ```bash
   openspec list --json           # 活动变更
   openspec list --specs --json   # 当前规范
   openspec schemas --json        # 可用模式
   ```

2. **创建变更：**
   ```bash
   openspec new change <name> [--schema <schema>]
   ```

3. **对于每个产物**，获取说明并创建文件：
   ```bash
   openspec instructions <artifact> --change <name> --json
   openspec status --change <name> --json
   ```
   然后将产物文件写入 `openspec/changes/<name>/`。

4. **实施** `tasks.md` 中的任务。

5. **验证并归档：**
   ```bash
   openspec validate <name> --json
   openspec archive <name> --yes
   ```

## CLI 快速参考

| 命令 | 用途 |
|---------|---------|
| `openspec list [--specs] [--json]` | 列出变更或规范 |
| `openspec show <name> [--json]` | 显示变更/规范详情 |
| `openspec status --change <name> [--json]` | 产物完成状态 |
| `openspec instructions [artifact] --change <name> [--json]` | 获取增强的创建说明 |
| `openspec validate [name] [--all] [--json]` | 验证变更/规范 |
| `openspec archive <name> [--yes]` | 归档已完成的变更 |
| `openspec schemas [--json]` | 列出可用模式 |
| `openspec templates [--json]` | 显示模板路径 |
| `openspec config` | 查看/修改设置 |

始终使用 `--json` 用于程序化/agent 使用。

## 自定义模式

模式定义产物序列。为不同工作流创建自定义模式：

```bash
# 复制内置模式
openspec schema fork spec-driven my-workflow

# 从头创建
openspec schema init my-workflow

# 验证
openspec schema validate my-workflow
```

模式文件位于 `openspec/schemas/<name>/schema.yaml`，模板位于 `templates/`。

模式结构详情请参阅 [references/schemas.md](references/schemas.md)。

## 项目结构

```
project/
├── openspec/
│   ├── config.yaml          # 项目配置（默认模式、上下文、规则）
│   ├── specs/               # 真实来源 — 当前系统行为
│   ├── changes/             # 活动变更（每个一个文件夹）
│   │   └── <change-name>/
│   │       ├── .openspec.yaml
│   │       ├── proposal.md
│   │       ├── specs/       # 增量规范（正在更改的内容）
│   │       ├── design.md
│   │       └── tasks.md
│   └── schemas/             # 自定义模式
└── .claude/skills/          # 自动生成的 Claude 集成
```

## 规范格式

规范使用 RFC 2119 关键字（SHALL/MUST/SHOULD/MAY）和 Given/When/Then 场景：

```markdown
### 需求：用户身份验证
系统应在成功登录时颁发 JWT 令牌。

#### 场景：有效凭据
- GIVEN 拥有有效凭据的用户
- WHEN 用户提交登录表单
- THEN 返回 JWT 令牌
```

## 增量规范

变更不重写规范 — 它们描述在归档时合并到主规范的增量（ADDED/MODIFIED/REMOVED）。

## 配置

`openspec/config.yaml` 设置默认值：

```yaml
schema: spec-driven      # 或 tdd-driven、rapid、custom
context: |
  技术栈：TypeScript、React、Node.js
  测试：Jest
rules:
  proposal:
    - 包含回滚计划
  specs:
    - 使用 Given/When/Then 格式
```
