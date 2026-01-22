---
description: Autonomous development workflow with self-review gates
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Task, AskUserQuestion, mcp__serena__*, mcp__sequential-thinking__*
argument-hint: <task description>
---

# Auto: $ARGUMENTS

**Autonomous development for claude-enhanced with appropriate oversight and quality gates.**

## Purpose

Execute development tasks on this meta-project with structured phases, self-review gates, and human checkpoints at critical decision points.

## When to Use

- Implementing new guides or init-agents
- Modifying existing commands or templates
- Making systematic improvements based on signals
- Any multi-step development task

## Context: This is a Meta-Project

This project generates configurations for OTHER projects. Remember:
- `.claude-template/` is the distributable source of truth
- `.claude/` is the dogfooding instance (mirrors template)
- Changes may need to be made in BOTH locations
- "Testing" means copying template to a fresh project and running init
- There is no Level 1 escalation - this IS Level 1

---

## Phase 0: Requirements Lock-in
**Human-in-loop required**

1. Parse `$ARGUMENTS` for intent
2. Identify ambiguities, unknowns, implicit assumptions
3. Ask clarifying questions (scope, success criteria, constraints)
4. Present requirements summary for approval

```
AskUserQuestion: "I understand you want [X]. Here's my understanding:
- Scope: [what's included]
- Success criteria: [how we'll know it's done]
- Constraints: [limitations]

Is this correct? Any adjustments?"
```

**Gate**: Human approves before proceeding

---

## Phase 1: Exploration

1. Investigate relevant guides, agents, commands, templates
2. Map dependencies (what references what)
3. Identify patterns to follow from existing code
4. Check Serena memories for prior decisions

```
mcp__serena__read_memory("project_overview")
mcp__serena__read_memory("improvement_roadmap")
```

Key locations:
- Guides: `.claude/guides/` and `.claude-template/guides/`
- Commands: `.claude/commands/` and `.claude-template/commands/`
- Agents: `.claude/init-agents/` and `.claude-template/init-agents/`
- Templates: `.claude/templates/` and `.claude-template/templates/`
- Design docs: `claudedocs/`

**Gate**: Have I understood the relevant patterns and dependencies?

---

## Phase 2: Planning

1. Define scope (in/out)
2. Break into ordered tasks
3. Identify which files need changes
4. Assess risks (breaking existing functionality, template drift)

```markdown
## Plan Summary
[One sentence: what are we doing and why]

## Files to Modify
- [ ] File 1 - reason
- [ ] File 2 - reason

## Risks
- Risk 1 → Mitigation
```

**Gate**: Plan is clear and achievable

---

## Phase 3: Implementation

For each task:

1. Read the relevant file(s)
2. Make the change
3. If changing `.claude-template/`, also update `.claude/` (or vice versa)
4. Update Serena memory with progress

```
mcp__serena__write_memory("current_task", {status, progress})
```

**Checkpoint**: After each significant change, briefly report:
- What was changed
- What's next

---

## Phase 4: Validation

Since this is a documentation project, validation is manual:

1. **Structure check**: Files exist, no placeholders
2. **Consistency check**: `.claude/` matches `.claude-template/`
3. **Reference check**: Cross-references are valid
4. **Self-review**: Read changes critically

```bash
# Check for placeholders
grep -r "{{" .claude/ .claude-template/ || echo "No placeholders found"

# Check structure
ls -la .claude/commands/
ls -la .claude/guides/
```

For significant changes, suggest:
```
To fully test: copy .claude-template/ to a fresh project and run /init
```

**Gate**: All checks pass

---

## Phase 5: Completion

1. Summarize what was done
2. Update Serena memory with outcomes
3. Note any follow-up tasks
4. Report to human

```
mcp__serena__write_memory("session_summary", {
  task: "[original task]",
  outcome: "[what was accomplished]",
  changes: [list of files],
  follow_up: [any remaining items]
})
```

---

## Escalation Triggers

Return to human when:
- Requirements change during development
- Unclear which location should be source of truth
- Potential breaking change to existing functionality
- Same issue fails 3+ attempts
- Uncertainty about design decisions

When escalating, provide:
- Current state
- Nature of the blocker
- Options considered
- Recommended path

---

## Examples

```
/auto Add a new guide for API integration

/auto Update init.md to handle monorepo detection

/auto Improve the code-quality init-agent to detect TypeScript projects
```
