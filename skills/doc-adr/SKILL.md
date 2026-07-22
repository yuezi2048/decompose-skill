---
name: doc-adr
description: 归档架构决策：ADR-NNN.md 方案对比文档
---

# doc-adr — 归档架构决策

记录重大的技术选型和架构决策。回答「为什么选 A 不选 B」。

## 触发条件

以下情况**必须**写 ADR：
- 引入新的技术栈/中间件
- 架构方案对比
- 安全/合规决策
- 重大重构方向

## 执行

创建 `docs/adr/ADR-NNN-描述.md`：

```markdown
# ADR-NNN: 标题

> 日期: YYYY-MM-DD
> 状态: 已接受 / 提议 / 已废弃
> Commit: `<commit hash>`

## 背景

为什么要做这个决策？有什么问题需要解决？

## 选项

### 方案 A：xxx

优点 / 缺点。

### 方案 B：yyy

优点 / 缺点。

## 决策

选择了方案 A。

## 理由

选 A 不选 B 的关键理由。

## 影响

- 正面：xxx
- 负面：yyy（需持续关注）
- 迁移成本：zzz
```

更新 `docs/README.md` 索引。

## 与 postflight 配合

由 postflight 根据修改类型自动判断是否需要调用本 skill。
