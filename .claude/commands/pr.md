---
description: Create or review pull requests
allowed-tools: Read, Glob, Grep, Bash, mcp__serena__*
argument-hint: [create | review <number>]
---

# PR: $ARGUMENTS

**Create or review pull requests for claude-enhanced.**

## Purpose

Manage PRs with proper context, description, and review process.

---

## Mode: CREATE

### Pre-flight Checks

```bash
# Current branch and status
git branch --show-current
git status

# Diff from main
git diff main...HEAD --stat
```

### Verify Before PR

1. All changes intentional
2. `.claude/` and `.claude-template/` in sync (if applicable)
3. No placeholders (`grep -r "{{" .claude/ .claude-template/`)
4. Cross-references valid

### Create PR

```bash
# Push branch
git push -u origin $(git branch --show-current)

# Create PR with description
gh pr create --title "type: description" --body "$(cat <<'EOF'
## Summary
[What this PR does]

## Changes
- Change 1
- Change 2

## Testing
- [ ] Verified no placeholders
- [ ] Cross-references valid
- [ ] Template/instance in sync
- [ ] (If significant) Tested on fresh project with /init

## Related
Closes #[issue] (if applicable)
EOF
)"
```

### PR Title Format

```
feat: add new guide for X
fix: correct init phase ordering
docs: update CLAUDE.md
refactor: simplify agent structure
chore: update template defaults
```

---

## Mode: REVIEW <number>

### Fetch PR Details

```bash
gh pr view $ARGUMENTS
gh pr diff $ARGUMENTS
```

### Review Checklist

**For Guides:**
- [ ] Follows Purpose → Principles → Process → Quality → Anti-patterns structure
- [ ] Adaptation Notes included
- [ ] No implementation details (guides are principles)

**For Init-Agents:**
- [ ] Gatherer pattern (collects data, doesn't judge)
- [ ] Returns: Findings, Concerns, Uncertainties
- [ ] Scope is clear and non-overlapping

**For Commands:**
- [ ] Size appropriate (50-400 lines typical)
- [ ] Tools properly scoped
- [ ] Examples included
- [ ] Self-contained (doesn't rely on CLAUDE.md)

**For Templates:**
- [ ] No placeholders remain after generation
- [ ] Valid cross-references
- [ ] Appropriate defaults

**General:**
- [ ] `.claude/` and `.claude-template/` in sync
- [ ] No unintended changes
- [ ] Commit messages follow convention

### Leave Review

```bash
# Approve
gh pr review $ARGUMENTS --approve --body "LGTM - [comments]"

# Request changes
gh pr review $ARGUMENTS --request-changes --body "[feedback]"

# Comment only
gh pr review $ARGUMENTS --comment --body "[questions or observations]"
```

---

## Comment Format

```
# Blocking (must fix)
:red_circle: Bug: [description]

# Suggestion (should consider)
:yellow_circle: Suggestion: [description]

# Question
:question: Question: [description]

# Nitpick (optional)
:green_circle: Nit: [description]
```

---

## Examples

```
/pr create

/pr review 5
```
