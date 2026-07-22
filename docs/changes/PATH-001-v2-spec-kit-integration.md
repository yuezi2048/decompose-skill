# PATH-001: v2 改造 — spec-kit 集成 + 配套 Skill 纳入

> 日期: 2025-07-22
> 对应: ADR-001
> Commit: `待补充`

## S — Situation（背景）

decompose-skill 原本只有 1 个 skill（decompose）和 1 个模板。用户提出"为什么不用 spec-kit"，经分析发现两者互补而非竞争。同时，Reasonix 框架中有 6 个成熟的配套 skill（preflight/postflight/git-commit/doc-adr/doc-bug/doc-path）可以改写适配后纳入项目。

## T — Task（任务）

1. 安装 spec-kit（specify CLI）并初始化
2. 规划集成方案（弱集成）
3. 改写 6 个 Reasonix skill 为无外部依赖的通用版本
4. 更新 decompose SKILL.md 加入 spec-kit 检测
5. 更新 README/DESIGN.md

## A — Action（执行过程）

| 步骤 | 操作 | 关键文件 |
|------|------|---------|
| 1 | 创建 refer/ 目录，克隆 spec-kit | refer/spec-kit/ |
| 2 | 分析 spec-kit 的 README、AGENTS.md、spec-driven.md | — |
| 3 | 安装 specify CLI（v0.13.2），`specify init --here` | .specify/, .uv-cache/ |
| 4 | 更新 .gitignore（添加 .specify/, .uv-cache/, bin/） | .gitignore |
| 5 | 设计集成方案，写入 DESIGN.md | doc/DESIGN.md |
| 6 | 改写 preflight（去 BugVault 强依赖，加 spec-kit 检测） | skills/preflight/SKILL.md |
| 7 | 改写 postflight（去 run_skill 依赖，简化为独立分发） | skills/postflight/SKILL.md |
| 8 | 改写 git-commit（去 reasonix 授权标记） | skills/git-commit/SKILL.md |
| 9 | 改写 doc-adr/doc-bug/doc-path（reasonix-doc→docs/） | skills/doc-*/SKILL.md |
| 10 | 更新 §1 Recon 加入 spec-kit 检测块 + 配套流水线表 | skills/decompose/SKILL.md |
| 11 | 同步更新中英文 README | README.md, README_CN.md |
| 12 | 跑完整流水线：constitution→specify→decompose→review | .specify/, specs/ |

## R — Result（结果）

| 指标 | Before | After |
|------|--------|-------|
| Skill 数量 | 1 | 7 |
| 外部依赖 | Reasonix (BugVault MCP) | 零 |
| Recon 深度 | 5 项标准检查 | 8 项（+ 知识库 + spec-kit + 配套流水线）|
| 文件数 | 8 | ~20 |
| 文档覆盖面 | 仅 decompose 说明 | 完整流水线说明 + spec-kit 对比 |

验证门结果：
- ✅ 无 Reasonix 引用残留
- ✅ 7 个 skill 均有完整 frontmatter
- ✅ SKILL.md §1 Recon 含 spec-kit 检测
- ✅ README 中英文同步更新
