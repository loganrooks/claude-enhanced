---
description: Investigate codebase without making changes
allowed-tools: Read, Glob, Grep, Bash, mcp__serena__*
argument-hint: <topic or question to investigate>
---

# Explore: $ARGUMENTS

**Investigate claude-enhanced systematically without making changes.**

## Purpose

Understand how something works, find relevant code, or answer questions about the project. Read-only exploration.

## When to Use

- Before planning changes
- To understand existing patterns
- To find where something is implemented
- To answer architecture questions

---

## Exploration Approach

### Start Broad

1. **Project structure**:
   - `.claude-template/` - distributable source
   - `.claude/` - dogfooding instance
   - `docs/` - reference documentation
   - `claudedocs/` - design documents

2. **Check memories**:
```
mcp__serena__read_memory("project_overview")
```

3. **Key entry points**:
   - `CLAUDE.md` - project guidance
   - `README.md` - user documentation
   - `.claude/commands/init.md` - main orchestrator

### Then Focus

Based on `$ARGUMENTS`, investigate:

| Topic | Where to Look |
|-------|---------------|
| Commands | `.claude/commands/`, `guides/command-structure.md` |
| Guides | `.claude/guides/`, see structure patterns |
| Init agents | `.claude/init-agents/`, `guides/agent-structure.md` |
| Architecture | `claudedocs/INIT_SYSTEM_ARCHITECTURE.md` |
| Feedback system | `claudedocs/FEEDBACK_ROUTING_ARCHITECTURE.md` |
| Memory schemas | `guides/serena-memory-schemas.md` |

### Trace Connections

1. What references this code?
2. What does this code reference?
3. How does data flow?

---

## Report Format

```markdown
## Exploration: [topic]

### Findings
- What was discovered
- Key file locations (file:line format)
- How things currently work

### Patterns Observed
- Conventions in use
- Structure patterns
- Naming conventions

### Architecture Notes
- Component interactions
- Dependencies

### Open Questions
- Ambiguities discovered
- Things needing clarification
```

---

## Key Project Patterns

### Guide Structure
```markdown
## Purpose
## Principles
## Process / Workflow Phases
## Quality Criteria
## Anti-patterns
## Adaptation Notes
```

### Init-Agent Structure (Gatherer)
```markdown
## Findings
## Concerns
## Uncertainties
```
Agents collect data, don't judge. Opus synthesizes.

### Two-Level System
- Level 1: This project (the generator)
- Level 2: Target projects (the generated)

---

## Examples

```
/explore How does the init command orchestrate phases?

/explore What's the signal capture flow?

/explore How are guides structured?

/explore Where is memory schema defined?
```
