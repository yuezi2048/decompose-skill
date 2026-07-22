# ADR-001: spec-kit 弱集成方案

> 日期: 2025-07-22
> 状态: 已接受
> Commit: `待补充`

## 背景

decompose-skill 在需求定义层是空白——它擅长"怎么拆怎么做"，但不擅长"要做什么"。GitHub Spec Kit 正好填补这个空缺（constitution → specify → plan → tasks）。需要决定集成的深度和方式。

## 选项

### 方案 A：强集成（替换 decompose 的 §3 Spec 模板）

直接用 spec-kit 的 spec-template 取代 decompose 的 plan-template，把 decompose 变成 spec-kit 的执行后端。

**优点：** 完全对齐 spec-kit 生态，用户只需学一套模板。
**缺点：** plan-template 专为"执行指南"设计（验证门 + STOP 条件 + scope 约束），spec-kit 的 spec-template 是"需求定义"模板，不适合做执行 spec。强行替换会丢失 decompose 的核心差异化能力。

### 方案 B：弱集成（§1 Recon 检测）

在 §1 Recon 中检测 `.specify/` 目录，读取 constitution 作为 Findings 参考输入，保留各自模板不变。

**优点：**
- 零侵入——不破坏 decompose 现有工作流
- 渐进增强——有 spec-kit 就利用，没有也完全不影响
- 责任清晰——spec-kit 管定义层，decompose 管执行层

**缺点：** 集成深度浅，两个工具仍是独立调用。

### 方案 C：外部串接（用户手动编排）

用户先调 `/speckit.specify → /speckit.plan → /speckit.tasks`，再调 `/decompose`。decompose 完全不感知 spec-kit。

**优点：** decompose 零改动。
**缺点：** 用户需要手动串接两个工具，体验割裂。

## 决策

选择了方案 B（弱集成）。

## 理由

1. **保留核心差异化：** decompose 的核心价值是执行编排（parallel/serial）、STOP 条件、scope 约束、标准化 review、reconcile——这些与 spec-kit 完全不重叠，不应为集成而牺牲。
2. **渐进采用：** 用户可以先单独用 decompose，后续再引入 spec-kit，无需迁移成本。
3. **不增加依赖：** decompose 保持零外部依赖，spec-kit 只是可选的输入源。
4. **实测可行：** 已在 decompose-skill 项目自身验证了集成流程。

## 影响

- 正面：decompose ⇒ spec-kit 互补而非竞争，两个工具的社区可以互相导流
- 正面：用户可以在同一个项目中同时使用 `/speckit.*` 和 `/decompose` 命令
- 负面：用户需要理解两个工具的分工边界（定义层 vs 执行层）
- 迁移成本：无需迁移，改动向后兼容

## 相关记录

- DESIGN.md: spec-kit 集成章节
- SKILL.md §1 Recon: spec-kit 集成检测块
