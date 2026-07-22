# Feature Specification: Spec Kit Integration & Companion Skills

**Feature Branch**: `001-spec-kit-integration`

**Created**: 2025-07-22

**Status**: Draft

**Input**: User description: "为 decompose-skill 集成 spec-kit 弱集成检测，并纳入 preflight/postflight/git-commit/doc-adr/doc-bug/doc-path 六个配套 skill，形成完整流水线"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Decompose auto-detects Spec Kit (Priority: P1)

A developer has initialized Spec Kit in their project via `specify init`. When they invoke `/decompose`, the skill automatically detects `.specify/`, reads the constitution, and incorporates project principles into the Findings table — without any manual configuration.

**Why this priority**: This is the core integration feature. Without it, Spec Kit and decompose remain entirely separate.

### User Story 2 - Pre-flight bug checking (Priority: P1)

Before starting work, a developer invokes preflight to check if the project has historical bug records or conventions that apply to the current task. Preflight scans `.specify/memory/constitution.md`, project README, and any available bug history — then outputs a concise risk checklist.

**Why this priority**: Preflight prevents repeating past mistakes. It's the first line of defense.

### User Story 3 - Post-flight archive and commit (Priority: P2)

After completing a change, a developer invokes postflight to classify the change type (bug fix, feature, refactor) and trigger appropriate documentation (doc-bug, doc-adr, or doc-path), followed by a standard git commit.

**Why this priority**: Post-flight completes the cycle. It's important but doesn't block the decompose core.

### User Story 4 - Cross-client installation (Priority: P2)

A developer on Cursor, Claude Code, or Codex installs the full skill suite by copying the `skills/` directory. All six companion skills work without external dependencies (no BugVault MCP, no Reasonix runtime).

**Why this priority**: Cross-client compatibility is a core decompose principle but the companion skills are optional — users can use decompose alone.

## Functional Requirements

### FR1: Spec Kit Detection
- `/decompose` §1 Recon MUST check for `.specify/` directory existence
- When `.specify/memory/constitution.md` exists, its principles MUST be included in the Findings table as reference constraints
- When existing `specs/` or `tasks.md` artifacts are detected, their task breakdown MUST be mapped to decompose's dependency graph

### FR2: Preflight Risk Assessment
- preflight MUST extract keywords from the task description (module, tech stack, operation type)
- preflight MUST check `.specify/memory/constitution.md` for relevant principles
- preflight MUST output a structured checklist with known risks, conventions, and a go/no-go conclusion
- preflight MUST work without BugVault MCP — if no history database is available, it skips history lookup gracefully

### FR3: Postflight Change Classification
- postflight MUST classify changes into: bug fix, feature/refactor (with or without ADR), or config/style/doc
- postflight MUST recommend the appropriate doc-* skill based on change type
- postflight MUST NOT depend on Reasonix-specific tools (`run_skill`, auth markers)

### FR4: Documentation Skills
- doc-bug MUST write to `docs/bug/BUG-NNN-<description>.md` using STAR template
- doc-adr MUST write to `docs/adr/ADR-NNN-<description>.md` with options comparison
- doc-path MUST write to `docs/changes/PATH-NNN-<description>.md` with execution trace
- git-commit MUST provide a standard `git add + commit` workflow with conventional commit format

## Success Criteria

1. User can run the full pipeline on any project without installing external dependencies
2. decompose detects `.specify/` and loads constitution in §1 Recon
3. All 6 companion skills have valid SKILL.md files with frontmatter and are independently installable
4. No Reasonix-specific tool references remain in any skill file (BugVault MCP, `run_skill`, auth markers)
5. README documents the full skill suite and the relationship with Spec Kit

## Key Entities

| Entity | Description |
|--------|-------------|
| `.specify/` | Spec Kit project marker directory (detected by decompose §1 Recon) |
| `constitution.md` | Project principles file (read as Findings reference) |
| `skills/*/SKILL.md` | Each skill's entry point (name + description frontmatter + instructions) |
| `plans/` | Decompose's execution plan directory (source of truth for execution) |
| `docs/*/` | Documentation output directories (bug/adr/changes) |

## Assumptions

- decompose remains the primary execution orchestrator; Spec Kit is a complementary input source
- Companion skills are optional — decompose works standalone without them
- Users who want the full pipeline install the entire `skills/` directory
- No runtime dependencies (Python, Node, etc.) are introduced by any skill

## Out of Scope

- Spec Kit's own installation flow (`specify init`) — this is handled by Spec Kit itself
- Deep Spec Kit integration beyond §1 Recon detection (no plan-template replacement, no implement takeover)
- BugVault MCP server implementation — preflight works without it, and BugVault remains a separate optional enhancement
