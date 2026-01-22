---
description: Systematic debugging of issues
allowed-tools: Read, Glob, Grep, Bash, mcp__serena__*, mcp__sequential-thinking__*
argument-hint: <issue description>
---

# Debug: $ARGUMENTS

**Systematically diagnose and understand issues.**

## Purpose

Isolate root causes through methodical investigation rather than guessing.

## When to Use

- Init produces unexpected output
- Template generates wrong content
- Commands don't work as expected
- Something is broken and unclear why

---

## Phase 1: UNDERSTAND

```
1. What is the expected behavior?
2. What is the actual behavior?
3. What error messages exist?
4. When did it start failing?
5. What changed recently?
```

For this project specifically:
- Was it working before a recent change?
- Does it affect `.claude-template/` or `.claude/` or both?
- Is it a generation issue or a runtime issue?

---

## Phase 2: REPRODUCE

1. Identify exact steps to trigger the issue
2. For init issues: test on a fresh project
3. Note: Is it consistent or intermittent?

```bash
# For init issues:
# 1. Create fresh test directory
# 2. Copy template
cp -r .claude-template/ /tmp/test-project/.claude/
# 3. Run init and observe
```

---

## Phase 3: ISOLATE

### Binary Search

1. If init fails at Phase X, check Phase X inputs
2. If guide produces wrong output, check guide structure
3. If agent misses data, check agent scope

### Check Recent Changes

```bash
git log --oneline -10
git diff HEAD~3
```

### Check Component Interactions

| Component | Dependencies |
|-----------|--------------|
| init.md | All init-agents, templates, guides |
| Guides | command-structure.md, agent-structure.md |
| Init-agents | Project structure, tools available |
| Templates | Detected values from init |

---

## Phase 4: DIAGNOSE

Form hypothesis based on evidence:

```markdown
## Hypothesis
[What I think is wrong]

## Evidence
[What supports this hypothesis]

## Test
[How to verify the hypothesis]
```

Use Sequential-Thinking for complex diagnosis:
```
mcp__sequential-thinking__sequentialthinking(...)
```

---

## Phase 5: REPORT

```markdown
## Debug Report: [Issue]

### Problem
[Expected vs actual behavior]

### Root Cause
[What's actually wrong]

### Location
[File:line where the issue is]

### Fix
[Proposed solution]

### Prevention
[How to prevent recurrence]
```

---

## Common Issues in This Project

| Symptom | Likely Cause | Where to Look |
|---------|--------------|---------------|
| Init hangs | Agent timeout | init.md Phase 1 |
| Missing commands | Generation skipped | init.md Phase 4 |
| Wrong content | Template issue | templates/*.md |
| Placeholder in output | Incomplete generation | grep for `{{` |
| Memory not found | Serena activation | Check project active |
| Template/instance drift | Manual edit in one only | Diff both directories |

---

## Debug Checklist

- [ ] Can reproduce the issue
- [ ] Root cause identified (not just symptom)
- [ ] Location pinpointed (file:line)
- [ ] Fix addresses root cause
- [ ] Similar issues checked elsewhere
- [ ] Findings documented if non-trivial

---

## After Debugging

If fix is identified:
1. Document in debug report
2. Use `/plan` if complex
3. Use `/auto` to implement
4. Use `/signal` if this reveals a systemic issue
