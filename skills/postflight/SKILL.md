---
name: postflight
description: 完工归档编排器：判断修改类型 → 分发归档 + 提交
---

# Postflight — 完工归档编排器

> 完工归档是流水线的最后一步。配合 decompose 使用时，§5 Review 通过后自动进入归档。

## §0 门槛判断

**跳过归档步骤（doc-bug/doc-path/doc-adr），直接提交的情况：**
- 修改 ≤ 10 行且不涉业务逻辑/安全/数据库/API/配置结构
- 纯 CSS/注释/README 文案/依赖版本号更新

**合并规则：** 同一 session 同一模块的连续小修，在 session 结束时合并归档一次。

## 分发逻辑

```
判断修改类型
├─ 修 Bug / 异常修复
│  → 用 doc-bug skill 记录修复
│  → git add + commit
│
├─ 功能新增 / 重构 / 优化
│  ├─ 涉及技术选型/架构对比/引入新中间件
│  │  → 用 doc-adr skill 记录架构决策
│  │  → 用 doc-path skill 记录改动
│  └─ 纯实现，无架构决策
│     → 用 doc-path skill 记录改动
│  → git add + commit
│
├─ 纯配置/样式/文档
│  → 直接 git add + commit
│
└─ 事后补录（已在 git log 中）
   → 补写文档（标记 [backfill]）
```

## 配套 Skill

| Skill | 用途 | 文件 |
|-------|------|------|
| **doc-bug** | 记录 Bug 修复（原因 + 方案） | `skills/doc-bug/SKILL.md` |
| **doc-adr** | 记录架构决策（方案对比） | `skills/doc-adr/SKILL.md` |
| **doc-path** | 记录优化/重构（改动说明） | `skills/doc-path/SKILL.md` |
| **git-commit** | 标准提交流程 | `skills/git-commit/SKILL.md` |
