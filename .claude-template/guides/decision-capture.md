# Decision Capture Guide

## Purpose

Automatically capture architectural decisions during development and formalize them to ADRs (Architecture Decision Records) at checkpoints.

## Why This Matters

Decisions made during spikes and development often get lost in conversation or checkpoint memories. ADRs provide:
- Durable record of what was decided and why
- Context for future sessions
- Reference for AI to check before making conflicting choices

## Two-Layer System

### Layer 1: Real-time Capture (During Session)

When a significant decision is made, append to `pending_decisions` memory:

```markdown
### Decision: [short title]
- Context: [what problem/question prompted this]
- Choice: [what we decided]
- Alternatives: [what we considered but didn't choose]
- Rationale: [why this choice]
```

**Do this without interrupting workflow** - just note the decision and continue.

### Layer 2: Formalization (At Checkpoint)

1. Read `pending_decisions` memory
2. For each decision:
   - If significant (architectural, answers open question): Create ADR
   - If minor (implementation detail): Note in status memory or discard
3. Clear `pending_decisions` memory

## What Counts as a Decision?

### Capture (ADR-worthy)

| Signal | Example |
|--------|---------|
| Choosing between approaches | "Use library X instead of library Y" |
| Answering open question | "Storage format: JSON files per document" |
| Establishing patterns | "Requirements in markdown, status in memories" |
| Defining workflows | "Desktop for preprocessing, laptop for server" |

### Don't Capture

| Signal | Example |
|--------|---------|
| Experiments | "Let's try this threshold and see" |
| Implementation details | "Set timeout to 5000ms" |
| Discoveries | "Found the bug in line 42" |
| Temporary choices | "Using this mock for now" |

## Detection Phrases

Watch for these in conversation:

- "Let's go with..."
- "We'll use X instead of Y"
- "The approach will be..."
- "After evaluating, we decided..."
- "That answers the question of..."
- Resolving an item from requirements doc "Open Questions"

## ADR Format

Template: `.claude/templates/adr-template.md`
Store in: `docs/decisions/NNN-title.md`

```markdown
# ADR-NNN: [Title]

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-XXX]

## Context
[What is the issue? What forces are at play?]

## Decision
[What is the change being proposed/adopted?]

## Consequences
[What becomes easier? What becomes harder?]

## Alternatives Considered
[What else was evaluated? Why not chosen?]
```

## Integration Points

### CLAUDE.md
Projects may include summary instructions for decision capture behavior.

### checkpoint.md
Includes Step 0 to review and formalize pending decisions.

### resume.md
Loads roadmap which may reference recent decisions.

## Memory Lifecycle

```
Session Start:
  pending_decisions = empty (or residual from interrupted session)

During Session:
  Decision detected → append to pending_decisions
  (No interruption to flow)

At Checkpoint:
  Read pending_decisions
  Create ADRs for significant decisions
  Clear pending_decisions
  Update roadmap if priorities changed
```

## Quality Criteria

Good decision capture:
- [ ] Decisions noted in real-time, not retroactively
- [ ] Context preserved (why was this decided?)
- [ ] Alternatives documented (what wasn't chosen?)
- [ ] ADRs created at checkpoint, not scattered throughout session
- [ ] pending_decisions cleared after checkpoint

## Anti-patterns

- **Retroactive capture**: Trying to remember decisions at end of session
- **Over-capture**: Every tiny implementation choice as an ADR
- **Under-capture**: Missing architectural decisions because "obvious"
- **Stale ADRs**: Decisions changed but ADR not updated/superseded
- **Building without using**: Creating decision system but not following it

## Adaptation Notes

When generating for a project:
- Include decision capture instructions in CLAUDE.md if project involves exploration
- Create `docs/decisions/` directory during init
- Add adr-template.md to templates
- Reference decision-capture workflow in checkpoint command
