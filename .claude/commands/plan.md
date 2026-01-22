---
description: Create implementation plan before making changes
allowed-tools: Read, Glob, Grep, Bash, AskUserQuestion, mcp__serena__*, mcp__sequential-thinking__*
argument-hint: <feature or change to plan>
---

# Plan: $ARGUMENTS

**Create a clear implementation plan before writing code.**

## Purpose

Research, design, and plan changes to claude-enhanced before implementation. Produces a plan document for review.

## When to Use

- Before any non-trivial change
- When scope or approach is unclear
- For changes affecting multiple files
- Before modifying core components (init.md, guides)

---

## Phase 1: Research

### 1.1 Understand Current State

```
mcp__serena__read_memory("project_overview")
mcp__serena__read_memory("improvement_roadmap")
```

### 1.2 Explore Relevant Code

Key locations for this project:
- **Guides**: `.claude/guides/` - principles for generation
- **Init-agents**: `.claude/init-agents/` - data gatherers
- **Commands**: `.claude/commands/` - workflow commands
- **Templates**: `.claude/templates/` - generation targets
- **Design docs**: `claudedocs/` - architecture decisions

### 1.3 Identify Patterns

Look at existing similar components:
- How are other guides structured?
- What format do init-agents use?
- What's the command size guideline?

---

## Phase 2: Scope Definition

### In Scope
List specific changes to make:
- Files to create
- Files to modify
- Patterns to follow

### Out of Scope
What this does NOT include:
- Related improvements for later
- Alternative approaches not taken

---

## Phase 3: Task Breakdown

| # | Task | Complexity | Dependencies | Risk |
|---|------|------------|--------------|------|
| 1 | ... | Low/Med/High | None | Low/Med/High |

Ordering principles:
- Prerequisites before dependents
- High-risk items early (fail fast)
- Template changes before dogfooding instance

---

## Phase 4: Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Template/instance drift | Medium | High | Update both simultaneously |
| Breaking existing usage | Low | High | Check cross-references |
| ... | ... | ... | ... |

---

## Phase 5: Validation Strategy

Since this is a documentation project:

1. **Static validation**:
   - No placeholders (grep for `{{`)
   - Valid cross-references
   - Consistent structure

2. **Manual testing**:
   - Copy `.claude-template/` to fresh project
   - Run `/init` and verify behavior

---

## Phase 6: Open Questions

List blockers needing human decision:
- Architectural choices
- Design tradeoffs
- Unclear requirements

**Do not proceed past blocking questions.**

---

## Output Format

```markdown
# Plan: [Title]

## Summary
[One sentence: what and why]

## Research Findings
[What was learned from exploration]

## Scope
**In**: [list]
**Out**: [list]

## Tasks
[Ordered task table]

## Risks
[Risk table with mitigations]

## Validation
[How we'll verify success]

## Open Questions
[Blockers for human decision]
```

---

## After Planning

Present plan to user for approval before implementation.

If approved, use `/auto` to execute the plan.
