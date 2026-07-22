---
name: decompose
description: "分解复杂任务 → 写自包含 spec → 编排执行 → review 验收 → reconcile 跨 session 管理。适用于 feature 开发、重构、迁移、debug 等任何复杂工作。agent 内部自动调用，用户只说需求不感知 skill 名。"
---

# Decompose — 任务分解与执行编排

分解任何复杂任务：理解全貌 → 拆成子任务 → 写自包含 spec → 按依赖序编排执行 → 标准化 review → 跨 session 管理。

> 和 preflight（开工查坑）+ postflight（完工归档）配合可构成完整流水线，但 decompose 本身是独立的——可单独使用。
> 如果项目已初始化 spec-kit（检测 `.specify/`），decompose 会自动利用其 constitution 和 spec 产物作为输入。

---

## 安装

### Cursor / Claude Code / Codex

```bash
# 通过 Agent Skills（推荐）
npx skills add <owner>/decompose

# 或手动安装
# 将 skills/decompose/ 复制到项目的 .claude/skills/ 或 .cursor/skills/
```

### 手动（任何 agent）

将 `skills/decompose/SKILL.md` 的内容复制到项目的 `CLAUDE.md` / `AGENTS.md`，或通过 agent 的 skill 注册机制加载。

---

## 基础用法

通过 `/decompose` 命令触发：

```
/decompose 给 Express 加 JWT 认证
/decompose quick 修复登录页样式      # quick 模式
/decompose deep 重构支付模块          # deep 模式
```

Agent 自动判断复杂度，输出 Findings 表，你确认拆法后写 spec 执行。

---

## 跨客户端兼容

| 客户端 | 安装方式 | 子 agent 支持 |
|--------|---------|-------------|
| **Cursor** | `npx skills add ...` 或 `.cursor/skills/` | ✅ generalPurpose / explore |
| **Claude Code** | `npx skills add ...` 或 `.claude/skills/` | ✅ subagent / read-only subagent |
| **Codex** | `npx skills add ...` | ✅ worker / explorer |
| **任何 agent** | 手工复制 SKILL.md 到 AGENTS.md | ⚠️ 无子 agent（串行执行） |

---

## §0 门槛判断

Agent 自动判断任务复杂度，决定是否走 decompose 流程：

| 信号 | 复杂度 | 行为 |
|------|--------|------|
| 修改 ≤ 3 文件，单一模块，无 schema/API 变更 | **简单** | 跳过 decompose，直接执行 |
| 涉及多模块、多文件、schema 变更、API 变更、安全敏感逻辑 | **复杂** | 自动进入 decompose |
| 不确定 | — | 默认走 decompose（安全侧） |

**首次进入时**，检查 `plans/` 目录：

| 情况 | 行为 |
|------|------|
| `plans/` 不存在 或 全部 DONE/RETIRED | 全新分解（§1→§6） |
| 存在非 DONE 的 plans | 先 reconcile（§6）再决策 |
| plans 的 commit SHA 与 HEAD 不一致 | 先 reconcile 再决策 |

---

## §1 Recon — 调研

### 必做项

| 项目 | 方法 |
|------|------|
| 项目结构与入口 | README、目录结构 |
| 构建/测试/检查命令 | pyproject.toml / package.json / Makefile / Cargo.toml |
| 库约定（命名/目录/错误处理） | 读已有代码 |
| git 热点 | `git log --oneline -20` |
| 设计文档/ADR | 检查 `docs/`、`docs/adr/`、`docs/decisions/` |

### 知识库查坑（可选）

如果项目有历史经验库（如 BugVault、CLAUDE.md 中的坑点记录），在拆任务前检索相关经验和约定，注入 spec 的注意事项。

### spec-kit 集成检测（可选）

如果项目已初始化 [spec-kit](https://github.com/github/spec-kit)（检测 `.specify/` 目录是否存在）：

| 条件 | 行为 |
|------|------|
| `.specify/memory/constitution.md` 存在 | 读取项目原则 → 纳入 Findings 参考，确保拆解符合项目规范 |
| `specs/` 目录有现有 spec | 加载作为上下文，避免重复调研 |
| `tasks.md` 存在 | 直接映射到 decompose 的 Findings 表依赖分析 |
| 未初始化 spec-kit | 输出提示「可选：`specify init` 可安装 spec-kit 增强需求定义环节」 |

**如果同时有 spec-kit 和 plans/**：以 `plans/` 为准（decompose 的执行计划），spec-kit 产物作为参考输入。

### 配套 Skill 流水线

如果项目也安装了以下配套 skill，可组合使用：

```
preflight → decompose → postflight → doc-* → git-commit
  ↑查坑       ↑拆+做      ↑归档         ↑记录    ↑提交
```

| Skill | 阶段 | 说明 |
|-------|------|------|
| preflight | 开工前 | 查历史坑 + 项目约定 |
| postflight | 完工后 | 判断修改类型 → 分发归档 |
| doc-adr/bug/path | 归档时 | 记录架构决策 / Bug 修复 / 改动 |
| git-commit | 最后 | 标准提交 |

### effort 级别

| 级别 | Recon 深度 | 子任务数 | spec 详细度 |
|------|-----------|---------|------------|
| `quick` | README + 关键配置 + 知识库 | 2-4 | 核心步骤 + 验证门 |
| `standard`（默认） | 完整 Recon | 3-8 | 完整模板 |
| `deep` | 每层结构 + 所有 ADR + 全部热点 | 5-15 | 完整 + 边缘情况 + 回滚步骤 |

---

## §2 Decompose — 拆任务

### Findings 表

输出子任务表，每项含：编号、标题、依赖、策略、代价、简要说明。

### 策略标记

| 策略 | 含义 | 执行方式 |
|------|------|---------|
| **direct（S）** | 顺序执行，低风险 | 当前 session 串行 |
| **parallel（M）** | 可并行，独立子任务 | subagent / task() 并行 |
| **explore（S）** | 只读调研，不写代码 | read-only subagent |
| **high-risk（L）** | 高风险重构 | subagent 执行 + 严格 review |

### 拒绝记录

被拒绝的方案显式记录，格式：

```markdown
### 已拒绝的方案
- 方案 X：原因（如「引入成本 > 当前收益」）
```

### 用户确认

展示 Findings 表 + 推荐执行序 + 拒绝记录。用户选哪些任务执行、哪些延期。

---

## §3 Spec — 写 spec

每个子任务一份 spec，写入 `plans/NNN-slug.md`。

### 文件结构

```
plans/
  README.md          ← 索引：依赖图 + 策略 + 状态总表
  001-<slug>.md
  002-<slug>.md
```

### 写前准备

1. `git rev-parse --short HEAD` — 记录当前 commit（供 drift check）
2. 如 `plans/` 已存在，读 `README.md`，编号递增，不覆盖

### Spec 模板

完整模板见 `references/plan-template.md`。核心字段：

```markdown
# NNN: 子任务标题

**状态:** pending
**策略:** direct | parallel | explore | high-risk
**依赖:** #001（或「无」）
**代价:** S | M | L
**计划提交:** `<commit SHA>`，YYYY-MM-DD

## 为什么做
## 当前状态（精确文件:行 + 代码摘录）
## 命令集
## Scope（in / out）
## 执行步骤（每步都有验证命令）
## 测试计划
## 完成条件（Machine-checkable）
## STOP 条件（具体到本 spec）
## 维护说明
```

### 自包含检查（强制）

写完每个 spec 后，以「零上下文视角」通读：

- □ 没有「as discussed above」类引用
- □ 路径、摘录、命令精确到文件:行
- □ 每个验证步骤有命令 + 期望输出
- □ scope 边界写死，不会越界
- □ STOP 条件具体，不空泛
- □ 所有配置值/参数/常量是具体值，非模糊描述

---

## §4 Execute orchestration — 编排执行

### 依赖解析

读 `plans/README.md` 依赖图：

```
parallel（无依赖的任务并行发散）
  ├── 001 → │
  └── 003 → │  同时
        ↓ serial（有依赖的串行）
  002（依赖 001）
```

### 派发方式

| 策略 | 无 subagent 环境 | 有 subagent 环境 |
|------|------------------|-----------------|
| direct | 当前 session 串行 | 当前 session 串行 |
| parallel | 串行（按编号顺序） | `task()` / 子 agent 并行 |
| explore | 当前 session 只读调研 | `read_only_task()` |
| high-risk | 当前 session + 人工审查 | subagent + 严格 review |

### 执行报告格式

每个 subagent / 执行单元输出：

```
STATUS: COMPLETE | STOPPED
STEPS: 每步 → done/skipped + 验证结果
STOPPED BECAUSE:（仅 STOPPED）哪个条件 + 观察到什么
FILES CHANGED: 列表
NOTES: 偏差、意外、判断决策
```

### Drift check（执行前）

```bash
git diff --stat <spec SHA>..HEAD -- <in-scope paths>
```

scope 内文件有变更 → STOP，回到 reconcile 处理。

---

## §5 Review — 审查

### 审查流程

1. **重跑 done criteria** — 不信任报告，自己验证
2. **scope 合规** — `git diff --stat` 对照 in-scope，越界文件直接 FAIL
3. **读完整 diff** — 判质量 + 库约定一致
4. **审计新测试** — 读断言，确认不是空壳

### 标准输出：Before/After 表

```
| Before | After | 说明 |
|--------|-------|------|
| `旧代码` | `新代码` | 改了什么、为什么 |
```

### Verdict

| Verdict | 条件 | 行为 |
|---------|------|------|
| **APPROVE** | criteria 全过 + scope 干净 + 质量达标 | 更新 plans 状态为 DONE |
| **REVISE** | 有小瑕疵 | 退回，具体反馈（最多 2 轮，之后 BLOCK） |
| **BLOCK** | STOP 触发 / scope 严重越界 / revision 超限 | 更新 BLOCKED + 原因 |

**文档化偏差不自动阻止。** 未文档化的偏差才算失败。

---

## §6 Reconcile — 跨 session

进入条件：session 启动时 `plans/` 存在且非空。

### 按状态处理

| 状态 | 处理 |
|------|------|
| **DONE** | 轻量抽查 criteria 是否仍在当前 HEAD 上成立 |
| **BLOCKED** | 读原因，调查障碍，重写 spec 或标记 REJECTED |
| **IN PROGRESS** | 可能是上次执行中断，标记 TODO 并告知用户 |
| **TODO / PENDING** | 跑 drift check → 刷新摘录和 SHA。finding 已消失则 REJECTED |
| **STALE** | 同 TODO 处理 |
| **REJECTED** | 不动，保持记录 |

### 输出报告

简短报告：已确认的 / 已刷新的 / 已拒绝的 / 当前可执行的。

---

## 执行策略与环境映射

| 策略 | Cursor | Claude Code | Codex | 无 subagent |
|------|--------|-------------|-------|-------------|
| **direct** | `generalPurpose` | subagent | `worker` | 串行 |
| **parallel** | `generalPurpose` | subagent | `worker` | 串行 |
| **explore** | `explore` (readonly) | read-only subagent | `explorer` | 当前 session |
| **high-risk** | `best-of-n-runner` | subagent + review | `worker` + review | 串行 + 人工 |

---

## Plans 状态机

```
TODO → IN_PROGRESS → DONE → VERIFIED（reconcile）→ RETIRED
                   → STOPPED → BLOCKED → REJECTED
```

| 状态 | 含义 |
|------|------|
| **TODO** | spec 写好，未执行 |
| **IN_PROGRESS** | 执行中 |
| **DONE** | done criteria 全部通过 |
| **BLOCKED** | 遇到障碍，无法继续 |
| **STOPPED** | 触发 STOP 条件，中止执行 |
| **VERIFIED** | reconcile 确认仍有效 |
| **RETIRED** | 旧计划，不再需要 |
| **REJECTED** | 决定不做，原因已记录 |

---

## 附录：plans/README.md 模板

```markdown
# 执行计划

生成于 YYYY-MM-DD。

## 执行顺序与状态

| Plan | 标题 | 策略 | 代价 | 依赖 | 状态 |
|------|------|------|------|------|------|
| 001 | xxx | direct | S | — | TODO |

## 依赖说明

- 002 依赖 001 因为 xxx。

## 已拒绝的方案

- xxx：原因
```
