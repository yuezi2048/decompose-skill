---
name: doc-bug
description: 归档 Bug 修复：BUG-NNN.md STAR 文档
---

# doc-bug — 归档 Bug 修复

在 `docs/bug/` 创建 BUG 文档，记录修复过程和根因。

## 执行

用 STAR 模板创建 `docs/bug/BUG-NNN-描述.md`：

```markdown
# BUG-NNN: 简短描述

> 日期: YYYY-MM-DD
> 严重程度: 高/中/低
> Commit: `<commit hash>`

## S — Situation（背景）

问题发生的环境和场景。

## T — Task（任务）

需要解决什么问题。

## A — Action（执行过程）

列出修改的文件和关键决策。

## R — Result（结果）

验证结果、质量门状态。
```

更新 `docs/README.md` 和 `docs/bug/README.md` 索引。

## 可选：BugVault 集成

如果项目配置了 BugVault 知识库，可同时写入 BugVault 以便后续 preflight 检索。
