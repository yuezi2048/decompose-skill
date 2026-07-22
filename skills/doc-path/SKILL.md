---
name: doc-path
description: 归档优化/重构/功能新增：PATH-NNN.md
---

# doc-path — 归档优化/重构/功能新增

在 `docs/changes/` 创建 PATH 文档，记录改动路径。

## 执行

用执行路径模板创建 `docs/changes/PATH-NNN-描述.md`：

```markdown
# PATH-NNN: 简短描述

> 日期: YYYY-MM-DD
> 对应: [关联文档]
> Commit: `<commit hash>`

## S — Situation（背景）

## T — Task（任务）

## A — Action（执行过程）

按步骤列出关键改动、文件、技术决策。

## R — Result（结果）

验证矩阵（lint/test 等质量门结果）。
```

更新 `docs/README.md` 和 `docs/changes/README.md` 索引。

## 与 postflight 配合

由 postflight 根据修改类型自动判断是否需要调用本 skill。
