---
description: Process improvement based on signals and patterns
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, mcp__serena__*, mcp__sequential-thinking__*
argument-hint: [--review | signal description]
---

# Improve: $ARGUMENTS

**Systematically improve claude-enhanced based on signals and evidence.**

## Purpose

This IS Level 1 - the generator itself. Improvements here flow to all future projects. Process signals, identify patterns, and make proportionate fixes.

## When to Use

- After receiving user corrections (`/signal`)
- During periodic review
- When patterns emerge from multiple projects
- To process accumulated feedback

---

## Phase 1: Gather Signals

### Explicit Signals
```bash
cat .claude/signals/corrections.jsonl 2>/dev/null
```

### Serena Memories
```
mcp__serena__read_memory("improvement_roadmap")
mcp__serena__list_memories()  # Look for session handoffs with noted issues
```

### Git History
```bash
git log --oneline --since="1 week ago" | grep -iE "fix|revert|oops"
```

---

## Phase 2: Pattern Recognition

Don't fix individual incidents. Look for patterns:

| Pattern Type | Indicator |
|--------------|-----------|
| Repeated | Same issue 2+ times |
| Systemic | Multiple signals pointing to same root cause |
| Cross-project | Same feedback from different target projects |

Categorize:
```markdown
| Pattern | Frequency | Severity | Component |
|---------|-----------|----------|-----------|
| ... | ... | P0/P1/P2 | guide/agent/command |
```

---

## Phase 3: Root Cause Diagnosis

Trace signal to system component:

```
Signal
  → Immediate cause (what directly failed)
    → System component (which guide/agent/command)
      → Root cause (why that component failed)
```

### System Components

| Component | Location | Typical Issues |
|-----------|----------|----------------|
| Guides | `.claude/guides/` | Missing principle, bad structure |
| Init-agents | `.claude/init-agents/` | Incomplete gathering, missing scope |
| Commands | `.claude/commands/` | Missing step, unclear instruction |
| Templates | `.claude/templates/` | Wrong defaults, missing sections |
| Documentation | `CLAUDE.md`, `docs/` | Outdated, incomplete |

---

## Phase 4: Propose Improvement

| Improvement Type | When | Target |
|-----------------|------|--------|
| GUIDE_UPDATE | Principle missing | `.claude/guides/` |
| AGENT_REFINEMENT | Gatherer incomplete | `.claude/init-agents/` |
| COMMAND_REFINEMENT | Workflow broken | `.claude/commands/` |
| TEMPLATE_UPDATE | Generation wrong | `.claude/templates/` |
| DOC_UPDATE | Information gap | CLAUDE.md, README |

Priority:
- **P0**: Blocking - init fails, bad output
- **P1**: Significant friction - recurring complaints
- **P2**: Nice-to-have - minor improvements

---

## Phase 5: Implement

1. Make the change in `.claude-template/` (source of truth)
2. Mirror to `.claude/` (dogfooding instance)
3. Update Serena memory

```
mcp__serena__write_memory("improvement_history", append: {
  date: "[today]",
  signal: "[summary]",
  change: "[what was modified]",
  component: "[guide/agent/command]"
})
```

---

## Phase 6: Verify

1. Check no placeholders introduced
2. Verify cross-references still valid
3. Self-review the change

For significant changes:
```
To fully test: copy .claude-template/ to a fresh project and run /init
```

---

## System Health Check

Track to prevent bloat:

| Metric | Target | Current |
|--------|--------|---------|
| Guides count | <25 | [check] |
| Commands count | <15 | [check] |
| Init-agents count | ~9 | [check] |
| CLAUDE.md size | <500 lines | [check] |

If exceeding targets, consider consolidation.

---

## Examples

```
/improve The init command didn't generate auto.md for projects

/improve --review  # Run full review of accumulated signals

/improve Multiple users report unclear guide structure
```
