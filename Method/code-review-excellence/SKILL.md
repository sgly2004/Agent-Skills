---
name: code-review-excellence
description: 掌握有效的代码审查实践，提供建设性反馈，及早发现 bug。用于审查 pull request、建立审查标准或指导开发者。
version: 0.1.0
---

# 代码审查最佳实践

将代码审查从 gatekeeping 转变为知识共享，通过建设性反馈、系统分析和协作改进。

## 何时使用此技能

- 审查 pull request 和代码变更
- 为团队建立代码审查标准
- 通过审查指导初级开发者
- 进行架构审查
- 创建审查清单和指南
- 改善团队协作
- 缩短代码审查周期
- 维护代码质量标准

## 核心原则

### 1. 审查心态

**代码审查的目标：**
- 发现 bug 和边界情况
- 确保代码可维护性
- 在团队中分享知识
- 强制执行编码标准
- 改进设计和架构

**不是目标：**
- 炫耀知识
- 挑剔格式（使用 linters）
- 不必要地阻止进度
- 按个人偏好重写

### 2. 有效反馈

**好的反馈是：**
- 具体且可操作
- 有教育意义，而非评判性
- 专注于代码，而非人
- 平衡的（也要表扬好的工作）
- 有优先级的（关键 vs 建议改进）

```markdown
❌ 差劲："这错了。"
✅ 更好："当多个用户同时访问时，这可能导致竞态条件。考虑使用互斥锁。"

❌ 差劲："你为什么不用 X 模式？"
✅ 更好："你考虑过 Repository 模式吗？它会让测试更容易。示例：[链接]"

❌ 差劲："重命名这个变量。"
✅ 更好："[建议] 为清晰起见，考虑用 `userCount` 而不是 `uc`。如果你想保留也可以，不强制要求。"
```

### 3. 审查范围

**需要审查的内容：**
- 逻辑正确性和边界情况
- 安全漏洞
- 性能影响
- 测试覆盖率和质量
- 错误处理
- 文档和注释
- API 设计和命名
- 架构适配

**不需要手动审查的内容：**
- 代码格式（使用 Prettier、Black 等）
- 导入组织
- Linting 违规
- 简单拼写错误

## 审查流程

### 阶段 1：收集上下文（2-3 分钟）

```markdown
在深入代码之前，先了解：

1. 阅读 PR 描述和关联的 issue
2. 检查 PR 大小（超过 400 行？要求拆分）
3. 查看 CI/CD 状态（测试通过了吗？）
4. 了解业务需求
5. 记录相关的架构决策
```

### 阶段 2：高层审查（5-10 分钟）

```markdown
1. **架构与设计**
   - 解决方案是否适配问题？
   - 是否有更简单的方法？
   - 与现有模式一致吗？
   - 能扩展吗？

2. **文件组织**
   - 新文件放在正确的位置了吗？
   - 代码是否逻辑分组？
   - 有重复文件吗？

3. **测试策略**
   - 有测试吗？
   - 测试覆盖边界情况吗？
   - 测试可读吗？
```

### 阶段 3：逐行审查（10-20 分钟）

```markdown
对于每个文件：

1. **逻辑与正确性**
   - 边界情况处理了吗？
   - 差一错误？
   - null/undefined 检查？
   - 竞态条件？

2. **安全**
   - 输入验证？
   - SQL 注入风险？
   - XSS 漏洞？
   - 敏感数据泄露？

3. **性能**
   - N+1 查询？
   - 不必要的循环？
   - 内存泄漏？
   - 阻塞操作？

4. **可维护性**
   - 变量名清晰？
   - 函数只做一件事？
   - 复杂代码有注释？
   - 魔术数字提取了？
```

### 阶段 4：总结与决定（2-3 分钟）

```markdown
1. 总结关键问题
2. 指出你喜欢的方面
3. 做出明确决定：
   - ✅ 批准
   - 💬 评论（轻微建议）
   - 🔄 要求修改（必须解决）
4. 如果复杂，主动提出配对审查
```

## 语言特定模式

### Python 代码审查

```python
# 检查 Python 特定问题

# ❌ 可变默认参数
def add_item(item, items=[]):  # Bug！跨调用共享
    items.append(item)
    return items

# ✅ 使用 None 作为默认值
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

# ❌ 捕获过于宽泛
try:
    result = risky_operation()
except:  # 捕获一切，甚至 KeyboardInterrupt！
    pass

# ✅ 捕获特定异常
try:
    result = risky_operation()
except ValueError as e:
    logger.error(f"Invalid value: {e}")
    raise

# ❌ 使用可变类属性
class User:
    permissions = []  # 所有实例共享！

# ✅ 在 __init__ 中初始化
class User:
    def __init__(self):
        self.permissions = []
```

### TypeScript/JavaScript 代码审查

```typescript
# 检查 TypeScript 特定问题

# ❌ 使用 any 破坏类型安全
function processData(data: any) {  # 避免 any
    return data.value;
}

# ✅ 使用正确的类型
interface DataPayload {
    value: string;
}
function processData(data: DataPayload) {
    return data.value;
}

# ❌ 未处理异步错误
async function fetchUser(id: string) {
    const response = await fetch(`/api/users/${id}`);
    return response.json();  # 网络失败怎么办？
}

# ✅ 正确处理错误
async function fetchUser(id: string): Promise<User> {
    try {
        const response = await fetch(`/api/users/${id}`);
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        return await response.json();
    } catch (error) {
        console.error('Failed to fetch user:', error);
        throw error;
    }
}

# ❌ 修改 props
function UserProfile({ user }: Props) {
    user.lastViewed = new Date();  # 修改 prop！
    return <div>{user.name}</div>;
}

# ✅ 不要修改 props
function UserProfile({ user, onView }: Props) {
    useEffect(() => {
        onView(user.id);  # 通知父组件更新
    }, [user.id]);
    return <div>{user.name}</div>;
}
```

## 高级审查模式

### 模式 1：架构审查

```markdown
审查重大变更时：

1. **先看设计文档**
   - 大功能需要先要设计文档
   - 实现前与团队一起审查设计
   - 就方案达成一致以避免返工

2. **分阶段审查**
   - 第一个 PR：核心抽象和接口
   - 第二个 PR：实现
   - 第三个 PR：集成和测试
   - 更易审查，迭代更快

3. **考虑替代方案**
   - "我们考虑过使用 [模式/库] 吗？"
   - "与更简单的方法相比，权衡是什么？"
   - "随着需求变化，这将如何发展？"
```

### 模式 2：测试质量审查

```typescript
// ❌ 差测试：测试实现细节
test('increments counter variable', () => {
    const component = render(<Counter />);
    const button = component.getByRole('button');
    fireEvent.click(button);
    expect(component.state.counter).toBe(1);  # 测试内部状态
});

// ✅ 好测试：测试行为
test('displays incremented count when clicked', () => {
    render(<Counter />);
    const button = screen.getByRole('button', { name: /increment/i });
    fireEvent.click(button);
    expect(screen.getByText('Count: 1')).toBeInTheDocument();
});

// 审查测试的问题：
// - 测试描述的是行为，不是实现？
// - 测试名称清晰且有描述性？
// - 测试覆盖边界情况？
// - 测试独立（无共享状态）？
// - 测试可以任意顺序运行？
```

### 模式 3：安全审查

```markdown
## 安全审查清单

### 认证与授权
- [ ] 需要认证的地方都认证了吗？
- [ ] 每个操作前都检查授权了吗？
- [ ] JWT 验证正确（签名、过期）？
- [ ] API 密钥/密钥妥善保护？

### 输入验证
- [ ] 所有用户输入都验证了？
- [ ] 文件上传受限（大小、类型）？
- [ ] SQL 查询参数化？
- [ ] XSS 防护（转义输出）？

### 数据保护
- [ ] 密码哈希（bcrypt/argon2）？
- [ ] 敏感数据静态加密？
- [ ] 敏感数据强制 HTTPS？
- [ ] PII 按法规处理？

### 常见漏洞
- [ ] 无 eval() 或类似动态执行？
- [ ] 无硬编码密钥？
- [ ] 状态变更操作有 CSRF 保护？
- [ ] 公共端点有速率限制？
```

## 常见陷阱

- **完美主义**：因小的风格偏好阻止 PR
- **范围蔓延**："既然你在做，能不能再..."
- **不一致**：对不同人不同标准
- **延迟审查**：让 PR 躺好几天
- **消失**：要求修改然后消失
- **橡皮图章**：不实际审查就批准
- **自行车棚**：过度争论细节

## 模板

### PR 审查评论模板

```markdown
## 总结
[简要概述审查内容]

## 优点
- [做得好之处]
- [好的模式或方法]

## 必须修改
🔴 [阻塞问题 1]
🔴 [阻塞问题 2]

## 建议
💡 [改进 1]
💡 [改进 2]

## 问题
❓ [需要澄清 X]
❓ [替代方案考虑]

## 判定
✅ 解决必须修改的问题后批准
```

**反馈格式：上下文 + 具体问题 + 有帮助的解决方案**
```markdown
示例：
"我注意到支付处理逻辑写在 controller 里。这使得它更难测试和重用。

[具体问题]
calculateTotal() 函数混合了税务计算、折扣逻辑和数据库查询，使得单元测试和理解都很困难。

[有帮助的解决方案]
我们能把它提取成 PaymentService 类吗？
```


```markdown
使用标签表示优先级：

🔴 [blocking] - 合并前必须修复
🟡 [important] - 应该修复，如不同意可讨论
🟢 [nit] - 锦上添花，不阻塞
💡 [suggestion] - 可考虑的替代方案
📚 [learning] - 教育性评论，无需操作
🎉 [praise] - 做得好，继续保持！

示例：
"🔴 [blocking] 此 SQL 查询易受注入攻击。
 请使用参数化查询。"

"🟢 [nit] 考虑将 `data` 重命名为 `userData` 以更清晰。"

"🎉 [praise] 优秀的测试覆盖！这将捕获边界情况。"
```

## 资源

- **references/code-review-best-practices.md**：综合审查指南
- **references/common-bugs-checklist.md**：语言特定 bug 观察清单
- **references/security-review-guide.md**：安全重点审查清单
- **assets/pr-review-template.md**：标准审查评论模板
- **assets/review-checklist.md**：快速参考清单
- **scripts/pr-analyzer.py**：分析 PR 复杂度并建议审查者
