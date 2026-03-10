---
name: memory-maintain
description: Heartbeat 任务：检查上次心跳后是否有新对话，如有则生成 Trajectory 并确认是否需要沉淀到 Projects/Areas
tags:
  - Agent
  - Memory
  - Heartbeat
---

# Memory Maintain

Heartbeat 任务：维护记忆，从 Trajectory 提炼到 Projects/Areas

## 触发条件

通过 Heartbeat 触发，检查上次 Heartbeat 后是否有新对话

## 工作流程

### Step 1: 检查是否有新对话

读取会话历史，检查上次 Heartbeat 之后是否有新消息

- 如果没有新对话 → 直接返回 `HEARTBEAT_OK`，不消耗 token
- 如果有新对话 → 继续 Step 2

### Step 2: 生成 Trajectory 草稿

根据对话内容，按照 `PARA-Memory-Rules` 生成 Trajectory 条目：

```
@[TAG-YYYYMMDD-N] capability_name
**Logged**: 2026-03-07T02:00:00Z
**Priority**: medium
**Status**: pending
**Area**: xxx

## Key Topics
- ...

## Decisions Made
- ...

## Problems Solved and How
- ...
```

### Step 3: 展示给用户确认

直接展示 Trajectory 草稿，让用户确认

### Step 4: 列出待沉淀内容

列出需要沉淀到 Projects/Areas 的内容，格式：

```
## 待沉淀内容

| 目标位置 | 内容摘要 |
|----------|---------|
| Projects/xxx.md | 决策：xxx |
| Areas/Rule/xxx.md | 教训：xxx |
```

### Step 5: 用户确认

用户确认要写哪些后，写入对应文件，**再次让用户确认内容**

### Step 6: 正式落库

用户再次确认后，正式写入文件

## 重要规则

1. **落库前必须用户确认**：Trajectory 展示确认 + Projects/Areas 确认后才写入
2. **无新对话不回复**：直接返回 `HEARTBEAT_OK`
3. **从上次结束位置开始**：使用会话时间戳判断

## 相关文件

- `Areas/Rule/PARA-Memory-Rules.md` - 记忆规范
- `Resources/trajectory/_template.md` - Trajectory 模板
