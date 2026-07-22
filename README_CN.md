# decompose

[![skills.sh](https://skills.sh/b/decompose/decompose)](https://skills.sh/)
> [English](README.md) | [中文版](README_CN.md)

一个 Agent Skill — 分解复杂任务，写自包含 spec，编排执行，标准化 review。

```
你（贵模型） → 理解需求，拆子任务，写 spec
plans/       → 001-add-auth-middleware.md（自包含，零上下文可执行）
其他 agent   → 按 spec 执行，测试，交付
```

## 解决的问题

Agent 接复杂需求时容易犯的几个问题：
- **想不全** — 改了一半发现还有模块要改
- **没纪律** — 改着改着开始「顺便修一下旁边」
- **没法查** — 做完了不记得为什么选了 A 没选 B
- **不能接力** — 做一半换 session，要从头再来

decompose 把这套流程标准化了。

## 安装

```bash
# Agent Skills（推荐，支持 Cursor / Claude Code / Codex）
npx skills add yuezi2048/decompose-skill

# 或手动复制
# Cursor:    复制到 .cursor/skills/decompose/SKILL.md
# Claude:    复制到 .claude/skills/decompose/SKILL.md
# 通用:      把 SKILL.md 内容追加到 AGENTS.md 或 CLAUDE.md
```

## 快速开始

通过 `/decompose` 命令告诉 agent 你的需求：

**Step 1 — 调用 decompose：**
```
/decompose 给 Express 加 JWT 认证
```

**Step 2 — Agent 输出 Findings 表：**
```
| # | 子任务 | 依赖 | 策略 | 代价 |
|---|--------|------|------|------|
| 1 | 调研现有认证机制 | — | explore | S |
| 2 | 添加 JWT 依赖和配置 | 1 | direct | S |
| 3 | 实现 auth 中间件 | 1 | direct | M |
| 4 | 添加 login/register 路由 | 2,3 | parallel | M |
| 5 | 保护现有路由 | 3 | direct | S |
| 6 | 补充测试 | 4,5 | parallel | S |

拒绝记录：
  - OAuth2 集成：当前不需要，额外依赖 > 收益
```

**Step 3 — 你确认拆法。** agent 开始写 spec → 执行 → review。

### Effort 控制

使用 `quick` 或 `deep` 修饰：

```
/decompose quick 给 Express 加 JWT    # 轻量：核心步骤 + 验证门
/decompose deep  重构支付模块           # 详尽：边缘情况 + 回滚步骤
```

不指定时默认 `standard`。

## 工作流

```
用户说需求
  ↓
§0 门槛判断 ── 小任务 → 跳过，直接写代码
  │                  ↘ 复杂任务 → 进入 decompose
  ↓
§1 Recon（读取项目结构、命令、约定、git 热点）
  ↓
§2 Decompose（拆任务 → Findings 表 → 用户确认）
  ↓
§3 Spec（写 spec 到 plans/，自包含检查）
  ↓
§4 Execute（按依赖序编排，串行/并行/调研）
  ↓
§5 Review（Before/After 表，APPROVE/REVISE/BLOCK）
  ↓
§6 Reconcile（跨 session：验证 DONE、刷新 drifted、标记 REJECTED）
```

## 核心特性

| 特性 | 说明 |
|------|------|
| **自包含 spec** | 所有上下文内联，没有「as discussed above」。另一个 agent 拿到就能做 |
| **验证门** | 每步有命令 + 期望输出。完成条件是机器可检查的 |
| **scope 约束** | in-scope / out-of-scope 写死，不会改到不该改的文件 |
| **STOP 条件** | 遇到预期外的情况 STOP 回报，不自己糊 |
| **三种执行策略** | direct（串行）/ parallel（并行）/ explore（只读调研）|
| **标准化 review** | Before/After 对比表 + APPROVE/REVISE/BLOCK 三态 verdict |
| **跨 session** | reconcile 检测 drift，刷新 stale plans，退休 dead findings |
| **跨客户端** | Cursor / Claude Code / Codex 均可使用 |
| **spec-kit 集成** | §1 Recon 自动检测 `.specify/`，读取 constitution 和 spec 产物 |

## 配套 Skill 流水线

| Skill | 作用 | 安装位置 |
|-------|------|---------|
| **decompose**（核心） | 拆任务 → 编排执行 → review | `skills/decompose/` |
| **preflight**（可选） | 开工查历史坑 + 项目约定 | `skills/preflight/` |
| **postflight**（可选） | 完工归档分发 | `skills/postflight/` |
| **doc-adr**（可选） | 记录架构决策 | `skills/doc-adr/` |
| **doc-bug**（可选） | 记录 Bug 修复 | `skills/doc-bug/` |
| **doc-path**（可选） | 记录优化/重构 | `skills/doc-path/` |
| **git-commit**（可选） | 标准提交流程 | `skills/git-commit/` |

完整流水线：`preflight → decompose → postflight → doc-* → git-commit`

## spec-kit 集成

本项目与 [GitHub Spec Kit](https://github.com/github/spec-kit) 互补而非竞争：

| 环节 | spec-kit | decompose |
|------|----------|-----------|
| 需求定义（specify） | ✅ `/speckit.specify` | ❌ 无 |
| 技术方案（plan） | ✅ `/speckit.plan` | ❌ 无 |
| 任务分解 | ⚠️ `/speckit.tasks`（checklist） | ✅ Findings 表 + 依赖序 |
| 执行编排 | ❌ 仅串行 implement | ✅ parallel/serial 自适应 |
| 标准化 review | ❌ 无 | ✅ 三态 Verdict |
| 跨 session | ❌ 无 | ✅ Reconcile |

decompose 在 §1 Recon 自动检测 `.specify/`，读取 constitution 作为参考输入。
两者可同项目共存——spec-kit 定义需求，decompose 编排执行。

## 与 shifu / improve 的关系

| | decompose | shifu | improve |
|---|-----------|-------|---------|
| **定位** | 任务分解 + 编排执行 | 任务分解 | 代码库审计 |
| **执行** | ✅ 自适应编排 | ✅ execute all | ✅ execute |
| **review** | ✅ 标准化 Before/After | ✅ 三态 verdict | ✅ 三态 verdict |
| **reconcile** | ✅ 跨 session | ✅ reconcile | ✅ reconcile |
| **知识库集成** | ✅ 可选（查历史经验） | ❌ | ❌ |

decompose = shifu 的任务分解 + improve 的审计/审查机制 + 可插拔知识库。

## 输出示例

详见 [examples/001-jwt-auth-example.md](examples/001-jwt-auth-example.md)。

## License

MIT
