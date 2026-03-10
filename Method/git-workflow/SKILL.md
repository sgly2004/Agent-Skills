---
name: git-workflow
description: 当用户请求"创建 git 提交"、"管理分支"、"遵循 git 工作流"、"使用 Conventional Commits"、"处理合并冲突"，或询问 git 分支策略、版本控制最佳实践、拉取请求工作流时使用此技能。提供团队协作的全面 Git 工作流指导。
version: 1.2.0
---

# Git 工作流标准

本文档定义了项目的 Git 使用标准，包括提交信息格式、分支管理策略、工作流程、合并策略等。遵循这些标准可以提高协作效率、实现可追溯性、支持自动化并减少冲突。

## 提交信息标准

项目遵循 **Conventional Commits** 规范：

```
<类型>(<范围>): <主题>

<正文>

<footer>
```

### 类型参考

| 类型 | 描述 | 示例 |
| :--- | :--- | :--- |
| `feat` | 新功能 | `feat(user): add user export functionality` |
| `fix` | Bug 修复 | `fix(login): fix captcha not refreshing` |
| `docs` | 文档更新 | `docs(api): update API documentation` |
| `refactor` | 重构 | `refactor(utils): refactor utility functions` |
| `perf` | 性能优化 | `perf(list): optimize list performance` |
| `test` | 测试相关 | `test(user): add unit tests` |
| `chore` | 其他更改 | `chore: update dependency versions` |

### 主题规则

- 以动词开头：add、fix、update、remove、optimize
- 不超过 50 个字符
- 句尾不加句号

更多详细约定和示例，请参阅 `references/commit-conventions.md`。

## 分支管理策略

### 分支类型

| 分支类型 | 命名规范 | 描述 | 生命周期 |
| :--- | :--- | :--- | :--- |
| master | `master` | 主分支，可发布状态 | 永久 |
| develop | `develop` | 开发分支，最新集成代码 | 永久 |
| feature | `feature/功能名` | 功能分支 | 完成后删除 |
| bugfix | `bugfix/问题描述` | Bug 修复分支 | 修复后删除 |
| hotfix | `hotfix/问题描述` | 紧急修复分支 | 修复后删除 |
| release | `release/版本号` | 发布分支 | 发布后删除 |

### 分支命名示例

```
feature/user-management          # 用户管理功能
feature/123-add-export          # 关联 issue 的功能
bugfix/login-error              # 登录错误修复
hotfix/security-vulnerability   # 安全漏洞修复
release/v1.0.0                  # 版本发布
```

### 分支保护规则

**master 分支：**
- 不允许直接推送
- 必须通过 Pull Request 合并
- 必须通过 CI 检查
- 至少需要一名代码审查者批准

**develop 分支：**
- 限制直接推送
- 建议通过 Pull Request 合并
- 必须通过 CI 检查

更多详细的分支策略和工作流程，请参阅 `references/branching-strategies.md`。

## 工作流程

### 日常开发工作流程

```bash
# 1. 同步最新代码
git checkout develop
git pull origin develop

# 2. 创建功能分支
git checkout -b feature/user-management

# 3. 开发并提交
git add .
git commit -m "feat(user): add user list page"

# 4. 推送到远程
git push -u origin feature/user-management

# 5. 创建 Pull Request 并请求代码审查

# 6. 合并到 develop（通过 PR）

# 7. 删除功能分支
git branch -d feature/user-management
git push origin -d feature/user-management
```

### 热修复工作流程

```bash
# 1. 从 master 创建修复分支
git checkout master
git pull origin master
git checkout -b hotfix/critical-bug

# 2. 修复并提交
git add .
git commit -m "fix(auth): fix authentication bypass vulnerability"

# 3. 合并到 master
git checkout master
git merge --no-ff hotfix/critical-bug
git tag -a v1.0.1 -m "hotfix: fix authentication bypass vulnerability"
git push origin master --tags

# 4. 同步到 develop
git checkout develop
git merge --no-ff hotfix/critical-bug
git push origin develop
```

### 发布工作流程

```bash
# 1. 创建发布分支
git checkout develop
git checkout -b release/v1.0.0

# 2. 更新版本号和文档

# 3. 提交版本更新
git add .
git commit -m "chore(release): prepare release v1.0.0"

# 4. 合并到 master
git checkout master
git merge --no-ff release/v1.0.0
git tag -a v1.0.0 -m "release: v1.0.0 official release"
git push origin master --tags

# 5. 同步到 develop
git checkout develop
git merge --no-ff release/v1.0.0
git push origin develop
```

## 合并策略

### Merge vs Rebase

| 特性 | Merge | Rebase |
| :--- | :--- | :--- |
| 历史 | 保留完整历史 | 线性历史 |
| 适用场景 | 公共分支 | 私有分支 |
| 推荐用于 | 合并到主分支 | 同步上游代码 |

### 建议

- **功能分支同步 develop**：使用 `rebase`
- **功能分支合并到 develop**：使用 `merge --no-ff`
- **develop 合并到 master**：使用 `merge --no-ff`

```bash
# ✅ 推荐：功能分支同步 develop
git checkout feature/user-management
git rebase develop

# ✅ 推荐：合并功能分支到 develop
git checkout develop
git merge --no-ff feature/user-management

# ❌ 不推荐：在公共分支上 rebase
git checkout develop
git rebase feature/xxx  # 危险操作
```

**项目约定**：合并功能分支时使用 `--no-ff` 以保留分支历史。

更多详细的合并策略和技术，请参阅 `references/merge-strategies.md`。

## 冲突解决

### 识别冲突

```
<<<<<<< HEAD
// 当前分支代码
const name = 'Alice'
=======
// 被合并的分支
const name = 'Bob'
>>>>>>> feature/user-management
```

### 解决冲突

```bash
# 1. 查看冲突文件
git status

# 2. 手动编辑文件解决冲突

# 3. 标记为已解决
git add <file>

# 4. 完成合并
git commit  # 合并冲突
# 或
git rebase --continue  # rebase 冲突
```

### 冲突解决策略

```bash
# 保留当前分支版本
git checkout --ours <file>

# 保留传入分支版本
git checkout --theirs <file>

# 中止合并
git merge --abort
git rebase --abort
```

### 预防冲突

1. **定期同步代码** - 每天开始工作前拉取最新代码
2. **小而频繁的提交** - 频繁提交小的更改
3. **模块化功能** - 在不同文件中实现不同的功能
4. **沟通** - 避免同时修改同一文件

更多详细的冲突处理和高级技术，请参阅 `references/conflict-resolution.md`。

## .gitignore 标准

### 基本规则

```
# 忽略所有 .log 文件
*.log

# 忽略目录
node_modules/

# 忽略根目录下的目录
/temp/

# 忽略所有目录中的文件
**/.env

# 不忽略特定文件
!.gitkeep
```

### 常用 .gitignore

```
node_modules/
dist/
build/
.idea/
.vscode/
.env
.env.local
logs/
*.log
.DS_Store
Thumbs.db
```

更多详细的 .gitignore 模式和项目特定配置，请参阅 `references/gitignore-guide.md`。

## 标签管理

使用 **语义化版本控制**：

```
MAJOR.MINOR.PATCH[-PRERELEASE]
```

### 版本变更规则

- **MAJOR**：不兼容的 API 变更（v1.0.0 → v2.0.0）
- **MINOR**：向后兼容的新功能（v1.0.0 → v1.1.0）
- **PATCH**：向后兼容的 Bug 修复（v1.0.0 → v1.0.1）

### 标签操作

```bash
# 创建带注释的标签（推荐）
git tag -a v1.0.0 -m "release: v1.0.0 official release"

# 推送标签
git push origin v1.0.0
git push origin --tags

# 查看标签
git tag
git show v1.0.0

# 删除标签
git tag -d v1.0.0
git push origin :refs/tags/v1.0.0
```

## 团队协作标准

### Pull Request 标准

PR 应包含：

```markdown
## 变更描述
<!-- 描述此变更的内容和目的 -->

## 变更类型
- [ ] 新功能 (feat)
- [ ] Bug 修复 (fix)
- [ ] 代码重构 (refactor)

## 测试方法
<!-- 描述如何测试 -->

## 相关 Issue
Closes #xxx

## 检查清单
- [ ] 代码已自测
- [ ] 文档已更新
```

### 代码审查标准

审查重点：
- **代码质量**：清晰可读，命名规范，无重复代码
- **逻辑正确性**：业务逻辑正确，边缘情况已处理
- **安全性**：无安全漏洞，敏感信息已保护
- **性能**：无明显性能问题，资源正确释放

更多详细的协作标准和最佳实践，请参阅 `references/collaboration.md`。

## 常见问题

### 修改最后一次提交

```bash
# 修改提交内容（尚未推送）
git add forgotten-file.ts
git commit --amend --no-edit

# 修改提交信息
git commit --amend -m "new commit message"
```

### 推送被拒绝

```bash
# 拉取后推送
git pull origin master
git push origin master

# 使用 rebase 获取更干净的历史
git pull --rebase origin master
git push origin master
```

### 回滚到之前版本

```bash
# 重置到特定提交（丢弃后续提交）
git reset --hard abc123

# 创建反向提交（推荐，保留历史）
git revert abc123
```

### 暂存当前工作

```bash
git stash save "work in progress"
git stash list
git stash pop
```

### 查看文件修改历史

```bash
git log -- <file>             # 提交历史
git log -p -- <file>          # 详细内容
git blame <file>              # 每行作者
```

## 最佳实践总结

### 提交标准

✅ **推荐**：
- 遵循 Conventional Commits 规范
- 编写清晰描述变更的提交信息
- 一个提交对应一个逻辑变更
- 提交前运行代码检查

❌ **禁止**：
- 模糊的提交信息
- 在一个提交中包含多个不相关的变更
- 提交敏感信息（密码、密钥）
- 直接在主分支上开发

### 分支管理

✅ **推荐**：
- 使用功能分支进行开发
- 定期同步主分支代码
- 功能完成后及时删除分支
- 使用 `--no-ff` 合并以保留历史

❌ **禁止**：
- 直接在主分支上开发
- 长期存在未合并的功能分支
- 非标准分支命名
- 在公共分支上 rebase

### 代码审查

✅ **推荐**：
- 所有代码通过 Pull Request
- 合并前至少一名审查者批准
- 提供建设性反馈

❌ **禁止**：
- 未经审查合并
- 审查自己的代码

## 附加资源

### 参考文件

有关特定主题的详细指南：

- **`references/commit-conventions.md`** - 提交信息详细约定和示例
- **`references/branching-strategies.md`** - 全面的分支管理策略
- **`references/merge-strategies.md`** - 合并、rebase 和冲突解决策略
- **`references/conflict-resolution.md`** - 详细的冲突处理和预防
- **`references/advanced-usage.md`** - Git 性能优化、安全、子模块和高级技术
- **`references/collaboration.md`** - Pull Request 和代码审查指南
- **`references/gitignore-guide.md`** - .gitignore 模式和项目特定配置

### 示例文件

`examples/` 中的工作示例：
- **`examples/commit-messages.txt`** - 良好的提交信息示例
- **`examples/workflow-commands.sh`** - 常用工作流程命令片段

## 总结

本文档定义了项目的 Git 标准：

1. **提交信息** - 遵循 Conventional Commits 规范
2. **分支管理** - master/develop/feature/bugfix/hotfix/release 分支策略
3. **工作流程** - 日常开发、热修复和发布的标准流程
4. **合并策略** - 使用 rebase 同步功能分支，使用 merge --no-ff 合并
5. **标签管理** - 语义化版本控制，带注释的标签
6. **冲突解决** - 定期同步，小提交，团队沟通

遵循这些标准可以提高协作效率、确保代码质量并简化版本管理。
