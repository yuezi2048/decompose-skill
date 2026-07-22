---
name: preflight
description: 开工例行检查：查项目历史经验和约定，输出已知坑点清单
---

# Preflight — 开工例行检查

> **本 Skill 和 postflight 成对使用。** preflight 开工前查坑，postflight 完工后归档。
> decompose-skill 已在 §1 Recon 集成 preflight 检查，大部分场景无需单独调用。

## §0 门槛判断

**以下情况直接跳过，输出「无需检查」：**
- 纯 CSS / 文案 / 注释修改
- 依赖版本号更新
- 构建配置调整（Dockerfile 路径更换、镜像版本号等）
- 用户明确说「不需要查」

**跳到输出清单，§5。**

## 执行流程

### §1 提取关键词

根据任务描述提取三个维度的关键词：

| 维度 | 提取规则 | 示例 |
|------|---------|------|
| 模块 | 文件名、目录名、API 路径 | `wechat`, `invoice`, `UserLoginPage.vue` |
| 技术栈 | 语言、框架、中间件 | `Redis`, `Spring Boot`, `TypeScript` |
| 操作类型 | 修复/新增/重构/优化/排查 | `修复`, `新增`, `迁移` |

如果任务描述无法提取任何关键词（如「首页颜色不对」），**只查一次项目约定**，不查历史经验。

### §2 查历史经验（可选）

**如果项目有历史经验库（BugVault、CLAUDE.md 中的坑点记录）：**
1. 用关键词检索相关 Bug 经验
2. 注入 spec 的「注意事项」章节
3. 同一 session 只查一次，后续复用缓存

**如果没有历史经验库：** 跳过 §2，继续 §3。

### §3 查项目约定

**方式 1 — spec-kit constitution（检测 .specify/）：**
如果项目已初始化 spec-kit，读取 `.specify/memory/constitution.md`，提取与任务相关的原则和约束。

**方式 2 — 项目文件：**
读取项目中的 CLAUDE.md、AGENTS.md、CONTRIBUTING.md 等约定文件。

**方式 3 — 代码惯例：**
读已有代码的命名模式、目录结构、错误处理方式。

### §4 spec-kit 集成检测

检测 `.specify/` 目录是否存在：

| 情况 | 行为 |
|------|------|
| `.specify/` 存在 | 提示可用 `/speckit.specify`、`/speckit.plan` 定义需求和方案 |
| 已有 `specs/` 或 `tasks.md` | 加载作为 decompose Findings 的参考输入 |
| 未初始化 spec-kit | 输出「可选：`specify init` 安装 spec-kit 增强需求定义」 |

### §5 输出检查清单

```markdown
## Preflight 检查结果

### ⚠️ 已知坑点/历史经验
{检索到的历史经验，无关的不列出}

### 📐 项目约定
{constitution / 约定文件 / 代码惯例}

### 🔧 spec-kit 状态
{已就绪 / 未安装（可选推荐）}

### 📋 关联待办
{如果有待办事项}

### 结论
✅ 可以直接开工 / ⚠️ 注意以下问题 / 🛑 建议先确认

---

💡 完成后可调用 postflight 归档本次改动
```
