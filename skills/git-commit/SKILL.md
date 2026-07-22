---
name: git-commit
description: git add + commit — 标准提交流程
---

# git-commit — 提交代码

> 建议由 postflight 编排器调用。直接使用时需确认改动已完成 review。

## §0 准备

```bash
# 确认改动文件列表
git diff --stat

# 如有未追踪文件
git status
```

## §1 提交

```bash
git add <changed files>
git commit -m "<type>(<scope>): <description>"
```

**commit message 格式：**
```
<type>(<scope>): <description>

[optional body]
```

| type | 场景 |
|------|------|
| feat | 新功能 |
| fix | Bug 修复 |
| refactor | 重构 |
| docs | 文档 |
| chore | 构建/工具 |

## §2 验证

```bash
git log --oneline -3
```

**通知用户手动 `git push`（如果未配置自动推送）。**
