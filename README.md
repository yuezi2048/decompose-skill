# decompose

[![skills.sh](https://skills.sh/b/decompose/decompose)](https://skills.sh/)
> [中文版](README_CN.md) | [English](README.md)

An Agent Skill that decomposes complex tasks into self-contained specs, orchestrates execution, and reviews results with a standardized verdict system.

```
you (expensive model) → understand requirements, split into sub-tasks, write specs
plans/                → 001-add-auth-middleware.md (self-contained, zero context needed)
other agent (cheap)   → execute per spec, test, ship
```

## The Problem

Agents tackling complex tasks often suffer from:

- **Incomplete thinking** — half-way through realizing more modules need changes
- **No discipline** — "while I'm here, let me fix this too" creeps in
- **Untraceable** — no record of why A was chosen over B
- **No handover** — switching sessions means starting over

Decompose standardizes this workflow.

## Installation

```bash
# Agent Skills (recommended, supports Cursor / Claude Code / Codex)
npx skills add yuezi2048/decompose-skill

# Or manual copy:
# Cursor:    copy skills/decompose/ → .cursor/skills/decompose/
# Claude:    copy skills/decompose/ → .claude/skills/decompose/
# Generic:   append SKILL.md content to AGENTS.md or CLAUDE.md
```

## Quick Start

Just tell the agent what you need via the `/decompose` command:

**Step 1 — You invoke decompose:**
```
/decompose Add JWT auth to this Express app
```

**Step 2 — Agent outputs a Findings table:**
```
| # | Sub-task | Depends on | Strategy | Effort |
|---|----------|------------|----------|--------|
| 1 | Survey existing auth mechanism | — | explore | S |
| 2 | Add JWT dependency & config | 1 | direct | S |
| 3 | Implement auth middleware | 1 | direct | M |
| 4 | Add login/register routes | 2,3 | parallel | M |
| 5 | Protect existing routes | 3 | direct | S |
| 6 | Add tests | 4,5 | parallel | S |

Rejected alternatives:
  - OAuth2 integration: not needed now, extra dep > benefit
```

**Step 3 — You confirm the breakdown.** Then agent writes specs and executes.

### Effort Control

Use `quick` or `deep` modifiers:

```
/decompose quick add JWT auth     # lightweight: core steps + verification gates
/decompose deep refactor payments  # exhaustive: edge cases + rollback steps
```

Default is `standard` when neither is specified.

## Workflow

```
User says requirement
  ↓
§0 Triage ── simple task → skip, write code directly
  │                   ↘ complex task → enter decompose
  ↓
§1 Recon (project structure, commands, conventions, git hotspots)
  ↓
§2 Decompose (break down → Findings table → user confirms)
  ↓
§3 Spec (write spec to plans/, self-containment check)
  ↓
§4 Execute (dependency-ordered, serial/parallel/explore)
  ↓
§5 Review (Before/After table, APPROVE/REVISE/BLOCK)
  ↓
§6 Reconcile (cross-session: verify DONE, refresh drifted, retire DEAD)
```

## Core Features

| Feature | Description |
|---------|-------------|
| **Self-contained specs** | All context inlined. "As discussed above" is forbidden. Another agent can execute it cold |
| **Verification gates** | Every step has a command + expected output. Done criteria are machine-checkable |
| **Scope enforcement** | In-scope / out-of-scope locked down. No wandering into unrelated files |
| **STOP conditions** | When reality doesn't match the spec, stop and report — never improvise |
| **Three execution strategies** | direct (serial) / parallel (sub-agents) / explore (read-only) |
| **Standardized review** | Before/After diff table + APPROVE/REVISE/BLOCK verdict |
| **Cross-session** | Reconcile detects drift, refreshes stale plans, retires dead findings |
| **Cross-client** | Works with Cursor / Claude Code / Codex / any agent |
| **spec-kit integration** | §1 Recon auto-detects `.specify/`, loads constitution & spec artifacts |

## Companion Skills

| Skill | Role | Location |
|-------|------|----------|
| **decompose** (core) | Decompose → orchestrate → review | `skills/decompose/` |
| **preflight** (optional) | Pre-work: check historical bugs + conventions | `skills/preflight/` |
| **postflight** (optional) | Post-work: change type dispatch | `skills/postflight/` |
| **doc-adr** (optional) | Record architecture decisions | `skills/doc-adr/` |
| **doc-bug** (optional) | Record bug fixes | `skills/doc-bug/` |
| **doc-path** (optional) | Record optimizations/refactors | `skills/doc-path/` |
| **git-commit** (optional) | Standard commit flow | `skills/git-commit/` |

Full pipeline: `preflight → decompose → postflight → doc-* → git-commit`

## spec-kit Integration

This project complements [GitHub Spec Kit](https://github.com/github/spec-kit) rather than competing:

| Phase | spec-kit | decompose |
|-------|----------|-----------|
| Requirements (specify) | ✅ `/speckit.specify` | ❌ N/A |
| Tech plan (plan) | ✅ `/speckit.plan` | ❌ N/A |
| Task breakdown | ⚠️ `/speckit.tasks` (checklist) | ✅ Findings table + dependency graph |
| Execution orchestration | ❌ serial-only implement | ✅ parallel/serial adaptive |
| Standardized review | ❌ N/A | ✅ 3-state Verdict |
| Cross-session | ❌ N/A | ✅ Reconcile |

decompose auto-detects `.specify/` in §1 Recon and loads constitution as reference.
Both can coexist — spec-kit defines what to build, decompose orchestrates how to build it.

## Comparison with shifu / improve

| | decompose | shifu | improve |
|---|-----------|-------|---------|
| **Scope** | Task decomposition + execution | Task decomposition | Codebase auditing |
| **Execution** | ✅ Adaptive orchestration | ✅ execute all | ✅ execute |
| **Review** | ✅ Standardized Before/After | ✅ 3-state verdict | ✅ 3-state verdict |
| **Reconcile** | ✅ Cross-session | ✅ reconcile | ✅ reconcile |
| **Knowledge base** | ✅ Optional (query history) | ❌ | ❌ |

decompose = shifu's task decomposition + improve's audit/review mechanism + pluggable knowledge base.

## Example Output

See [examples/001-jwt-auth-example.md](examples/001-jwt-auth-example.md) for a complete walkthrough.

## License

MIT
