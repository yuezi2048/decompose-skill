# Decompose Skill — 设计文档

> 本会话完整记录。从三方 skill 调研到落地测试的全过程。

## 设计来源

| 来源 | 借鉴了什么 | 链接 |
|------|-----------|------|
| **shifu** (vikingmute) | 任务分解框架、三种执行策略（direct/parallel/explore）、plans 状态机 | `github.com/vikingmute/shifu` |
| **improve** (shadcn) | Recon 调研方法、Reconcile 跨 session 管理、drift check、Verdict 三态 | `github.com/shadcn/improve` |
| **emil-kowalski/skills** | 单 SKILL.md + references/ 文件形态、apple-design 知识编码 | `github.com/emilkowalski/skills` |

## 核心设计决策

### 1. 文件形态：单 SKILL.md
- decompose 各阶段（Recon→Decompose→Spec→Execute→Review→Reconcile）是强时序依赖的，拆成多文件需跨 skill 传中间状态，反而不自然
- 参考 improve 风格，主 SKILL.md + references/ 辅助文件
- 最终 SKILL.md 344 行，远小于 emil-design-eng 的 674 行，可控

### 2. 调用方式：`/decompose` 斜杠命令
- 和 shifu (`/shifu`)、improve (`/improve`) 保持一致
- Effort 控制：`/decompose quick <需求>`、`/decompose deep <需求>`（默认 standard）

### 3. plans/ 目录结构
```
plans/
  README.md         ← 索引：依赖图 + 策略 + 状态总表
  001-<slug>.md     ← 自包含 spec
  002-<slug>.md
```

### 4. 状态机
```
TODO → IN_PROGRESS → DONE → VERIFIED → RETIRED
                   → STOPPED → BLOCKED → REJECTED
```

### 5. 跨客户端兼容
| 客户端 | 安装方式 |
|--------|---------|
| Cursor | `.cursor/skills/decompose/` |
| Claude Code | `.claude/skills/decompose/` |
| Codex | `npx skills add` |
| 通用 | 追加到 AGENTS.md / CLAUDE.md |

## 工作流详情

### §0 门槛判断
```
修改 ≤3 文件，单模块，无 schema/API 变更 → 简单 → 跳过
涉及多模块、多文件、schema 变更、API 变更 → 复杂 → 进入 decompose
不确定 → 默认走 decompose（安全侧）
```

### §1 Recon（必做项）
1. 项目结构与入口（README、目录结构）
2. 构建/测试/检查命令（pyproject.toml / package.json / Makefile）
3. 库约定（命名、目录、错误处理模式）
4. git 热点（`git log --oneline -20`）
5. 设计文档/ADR（`docs/`、`docs/adr/`）

### §2 Decompose（Findings 表）
输出格式：
```
| # | 子任务 | 依赖 | 策略 | 代价 | 说明 |
|---|--------|------|------|------|------|
```

策略标记：direct（串行）/ parallel（subagent 并行）/ explore（只读调研）/ high-risk（严格 review）

### §3 Spec（自包含检查清单）
写完 spec 后逐项检查：
- □ 没有「as discussed above」类引用
- □ 路径、摘录、命令精确到文件:行
- □ 每个验证步骤有命令 + 期望输出
- □ scope 边界写死，不会越界
- □ STOP 条件具体，不空泛
- □ 所有配置值/参数/常量是具体值

### §4 Execute（依赖序编排）
- 无依赖的任务并行发散
- 有依赖的串行等待前置完成
- 执行前 drift check：`git diff --stat <spec SHA>..HEAD -- <in-scope paths>`
- 执行报告格式：
```
STATUS: COMPLETE | STOPPED
STEPS: 每步 → done/skipped + 验证
FILES CHANGED: 列表
NOTES: 偏差、意外
```

### §5 Review（三态 Verdict）
| Verdict | 条件 |
|---------|------|
| APPROVE | criteria 全过 + scope 干净 + 质量达标 |
| REVISE | 有小瑕疵，最多 2 轮 |
| BLOCK | STOP 触发 / scope 严重越界 / revision 超限 |

输出 Before/After 对比表：
```
| Before | After | 说明 |
|--------|-------|------|
```

### §6 Reconcile（跨 session）
按状态处理：DONE（轻量验证）/ BLOCKED（调查重写）/ TODO（drift check 刷新）/ STALE（同 TODO）/ REJECTED（不动）

## 实测结果

用「MCP Tool 黑名单配置」功能测试：

| 指标 | 第一次（含 STOP 踩坑）| 第二次（干净跑）|
|------|---------------------|---------------|
| 子任务数 | 4 | 3 |
| 修改文件 | config.py + tools.py | 同 |
| 耗时 | ~2min | ~56s |
| Token 估算 | ~46K | ~33K |
| 费用 | ~¥0.08 | ~¥0.05 |

STOP 条件触发记录：pydantic-settings 不兼容 `list[str]` 逗号分隔环境变量，按 spec 预案改为 `str` + 属性方法。

## 性能结论

```
任务复杂度           适用模式        额外代价
≤3 文件，单模块      跳过 decompose   0
3-8 文件，多模块     走 decompose     +~25s / ¥0.03
>8 文件，跨服务      走 decompose     +~25s（比例更低）
```

## 文件清单

```
decompose-skill/
├── README.md                       ← 英文文档（默认）
├── README_CN.md                    ← 中文文档
├── LICENSE                         ← MIT
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/decompose/
│   ├── SKILL.md                    ← 主 skill（344 行）
│   └── references/
│       └── plan-template.md        ← Spec 模板
├── examples/
│   └── 001-jwt-auth-example.md     ← 输出示例
└── doc/                            ← 本文件所在（从 BugVault 复制过来）
```
