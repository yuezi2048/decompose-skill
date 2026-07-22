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
npx skills add <owner>/decompose

# 或手动复制
# Cursor:    复制到 .cursor/skills/decompose/SKILL.md
# Claude:    复制到 .claude/skills/decompose/SKILL.md
# 通用:      把 SKILL.md 内容追加到 AGENTS.md 或 CLAUDE.md
```

## 快速开始

用户只需要说需求：

```
你：帮我的 Express 应用加 JWT 认证

agent → 自动判断复杂度 → 进入 decompose
     → 输出 Findings 表（6 个子任务）
你确认拆法
     → agent 写 spec → 执行 → review → 完成
```

### effort 控制

```
/decompose quick <需求>    # 轻量：核心步骤 + 验证门
/decompose deep <需求>     # 详尽：含边缘情况 + 回滚步骤
```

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
