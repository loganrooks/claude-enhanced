---
description: Periodic analysis of signals and session quality
allowed-tools: Read, Write, Glob, Grep, Bash, mcp__serena__*, mcp__sequential-thinking__*
argument-hint: [--week | --pr <number> | --full]
---

# Review: $ARGUMENTS

**Analyze development signals and propose improvements.**

## Purpose

Periodic review of explicit and implicit signals to identify improvement opportunities. Produces proposals, doesn't implement them.

## When to Use

- Weekly review of accumulated signals
- After significant milestones
- After PR merges
- When something feels off but no explicit signal

---

## Phase 1: Gather Data

### 1.1 Explicit Signals
```bash
cat .claude/signals/corrections.jsonl 2>/dev/null | tail -20
```

### 1.2 Session Memories
```
mcp__serena__list_memories()
# Look for: session_*, improvement_*, feedback_*
```

### 1.3 Git Activity
```bash
git log --oneline --since="1 week ago"
git log --oneline --since="1 week ago" | grep -iE "fix|revert|oops"
```

### 1.4 Previous Review
```
mcp__serena__read_memory("last_review")
```

---

## Phase 2: Analyze Signals

### Signal Categories

| Tier | Source | Confidence |
|------|--------|------------|
| Explicit | `/signal` corrections | High |
| Observable | Session patterns, reverts | Medium |
| Latent | Retrospective audit | Lower |

### Look For

- Same issue 2+ times → Pattern
- Frustrated language in sessions
- Reverted commits
- Repeated instructions
- Abandoned approaches

---

## Phase 3: Retrospective Audit

Check recent changes against quality standards:

| Area | Question | How to Check |
|------|----------|--------------|
| Guides | Following structure? | Compare to guide-structure.md |
| Agents | Gatherer pattern followed? | Check for judgment vs data |
| Commands | Size appropriate? | Line count vs guidelines |
| Templates | No placeholders? | grep for `{{` |
| Docs | Accurate references? | Verify links exist |

---

## Phase 4: Diagnose Root Causes

For significant signals, trace to root:

```
Signal
  → Immediate cause
    → Component (guide/agent/command/template)
      → Root cause
```

---

## Phase 5: Generate Proposals

For each diagnosed issue:

```markdown
## Proposal: [Title]

**Signal**: [What triggered this]
**Severity**: [P0|P1|P2]
**Component**: [guide|agent|command|template]

### Diagnosis
[Root cause analysis]

### Proposed Change
**File**: [path]
**Change**: [specific modification]

### Expected Outcome
[How this prevents recurrence]
```

---

## Phase 6: Write Output

### Create Review File
```bash
# Create timestamped review
touch .claude/reviews/review_$(date +%Y%m%d).md
```

### Update Memories
```
mcp__serena__write_memory("last_review", {
  date: "[today]",
  signals_processed: [count],
  proposals: [count],
  next_review: "[date]"
})
```

---

## Output Format

```markdown
# Review: [Date]

**Scope**: [week|pr|full]
**Period**: [date range]

## Summary

| Severity | Count |
|----------|-------|
| P0 | |
| P1 | |
| P2 | |

## Proposals

### P0 - Critical
[proposals...]

### P1 - Important
[proposals...]

### P2 - Minor
[proposals...]

## Needs Validation
[Low-confidence items for human review]

## Next Review
Recommended: [date]
```

---

## After Review

Proposals sit in `.claude/reviews/` until human:
1. Reads proposals
2. Decides which to implement
3. Asks Claude to apply selected improvements

Use `/improve` to implement approved proposals.
