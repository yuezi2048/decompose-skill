# Spec 模板

每个 spec 文件遵循以下结构。执行者可能是一个没有上下文、没有领域知识的 weaker model——spec 必须包含一切。

```markdown
# NNN: 子任务标题

**状态:** pending
**策略:** direct | parallel | explore | high-risk
**依赖:** #001（或「无」）
**代价:** S | M | L
**计划提交:** `<commit SHA>`，YYYY-MM-DD

## 为什么做

2-5 句：问题是什么，改了以后好在哪里。

## 当前状态

- 关键文件路径和行号
- 当前代码摘录（精确，含 file:line）
- 要匹配的库约定 + exemplar 文件
- 关联的历史经验（如果有）

## 命令集

| 用途 | 命令 | 期望 |
|------|------|------|
| 类型检查 | `tsc --noEmit` | exit 0 |
| 测试 | `pnpm test -- --filter=xxx` | all pass |

## Scope

**In scope（只能改这些）:**
- 文件路径列表

**Out of scope（不能碰）:**
- 文件路径 / 理由

## 执行步骤

### Step 1: 标题

做什么，怎么改，精确到符号名。

**验证:** `<command>` → `<期望输出>`

### Step N: ...

## 测试计划

- 新测试写在哪，测什么（happy path / edge case / regression）
- 参照哪个已有测试的写法
- **验证:** all pass

## 完成条件（Machine-checkable）

- [ ] 具体命令的期望输出
- [ ] 新测试存在且通过
- [ ] `grep -rn "旧模式" src/` 无匹配
- [ ] scope 外文件未被改动
- [ ] `plans/README.md` 状态行已更新

## STOP 条件

具体到本 spec 的风险，不是空泛模板。例如：
- 代码摘录与当前文件不一致（代码已 drift）
- 某步验证失败两次
- 需要改 scope 外的文件
- 关键假设不成立

## 维护说明

- 将来改动时要注意什么
- review 重点
- 本次推迟了什么
```

## Quality bar

- 所有上下文内联，没有「as discussed above」
- 每个验证是**命令 + 期望输出**，不是「确保它工作」
- 每步引用确切的文件名和符号，不是「相关模块」
- STOP 条件具体到本 spec 的实际风险
- 没有秘密值出现在文件中
- "Planned at" SHA 已填写
