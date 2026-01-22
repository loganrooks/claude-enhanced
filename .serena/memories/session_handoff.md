# Session Handoff

**For**: Next session
**Date**: 2026-01-21
**Status**: Self-improvement architecture designed and partially implemented

## What Was Done This Session

### 1. Signal Capture Improvements
- Captured 4 signals:
  - Checkpoint naming needs timestamps (YYYYMMDD_HHMM)
  - Signal command had wrong path reference
  - Signals need priority field (fix_now vs defer)
  - Reference updates should be automatic when standards change

### 2. Question Registry Created
- `docs/questions.yaml` - 9 questions captured
- Tracks: status, addressed_by, implemented_in, related_research
- Enables tracing from questions → research → decisions

### 3. Enhanced ADR Template
- `docs/templates/adr-template.md` - Major enhancement
- New features:
  - YAML frontmatter for machine-readable indexing
  - Triggered_by: signals, questions, prior ADRs
  - Supporting_research: claims, reports, gaps
  - Predictions with falsification conditions
  - Process trace (how decision was made)
  - Outcome tracking (post-implementation learning)
  - Progressive disclosure (4 levels of detail)

### 4. First ADR Created
- `docs/adrs/ADR-2026-01-21-001-self-improvement-architecture.md`
- Documents the five-layer architecture:
  - Knowledge Layer (claims, questions, acquisition protocols)
  - Decision Layer (ADRs with predictions)
  - Action Layer (modifications linked to ADRs)
  - Outcome Layer (signals, assessments)
  - Ideation Layer (brainstorming from signals/gaps)

### 5. Dependency Tracking Design
- Templates declare `applies_to` patterns
- Instances declare `_template` reference
- Enables automatic detection of what needs updating when standards change
- Implemented in ADR template metadata

### 6. Reference Updates
- Updated .claude-template/: templates, guides, commands
- Synced to .claude/ dogfooding instance
- Key files: adr-template.md, decision-capture.md, documentation.md, checkpoint.md

## Key Artifacts Created

| Artifact | Location |
|----------|----------|
| Question Registry | `docs/questions.yaml` |
| Enhanced ADR Template | `docs/templates/adr-template.md` |
| First ADR | `docs/adrs/ADR-2026-01-21-001-...` |
| Signals | `.claude/signals/corrections.jsonl` |

## Process Learnings (Meta)

1. **Should consult research BEFORE proposing designs** - User had to prompt this
2. **Should seek second opinions** - Didn't deploy critique agent
3. **Reference updates should be automatic** - Manual search is error-prone
4. **Commands need restart to take effect** - Practical Claude Code knowledge

## Next Session Priority

**Evaluation Framework for Self-Improvement System**

User's framing: "How we ought to evaluate interventions, our current system/architecture, the metrics we use, how we can measure them... what would we like to improve/maximize and how might we measure/capture this?"

Key questions to explore:
1. What are we trying to maximize? (Code quality? Speed? Minimal human intervention?)
2. How do we measure if an intervention worked?
3. Can we use agents/skills for automated evaluation?
4. How do we connect outcomes back to the claims/decisions that led to them?

This connects to:
- Research system's calibration tracking (confidence vs outcomes)
- ADR outcome tracking section
- Signal verification status

## Research to Consult

- `docs/research/self-improvement-patterns.md` - Has metrics section
- `docs/research/feedback-loops-self-improvement-research.md` - Signal types, DSPy
- `docs/research-system-design.md` - Calibration tracking design

## Open Questions (High Priority)

From `docs/questions.yaml`:
- Q-001: ADR template improvements (partially addressed)
- Q-004: Critique agent vs other approaches
- Q-005: Planning → implementation traceback
- Q-009: Automatic dependency tracking

## Files Modified (Uncommitted)

```
.claude-template/commands/checkpoint.md
.claude-template/guides/decision-capture.md
.claude-template/guides/documentation.md
.claude-template/templates/adr-template.md
+ docs/adrs/ADR-2026-01-21-001-self-improvement-architecture.md
+ docs/questions.yaml
+ docs/templates/adr-template.md
+ .claude/signals/corrections.jsonl
```

## To Resume

1. Load this handoff + `docs/questions.yaml`
2. Read research on metrics: `docs/research/self-improvement-patterns.md` (Section 5: Metrics)
3. Design evaluation framework for the self-improvement architecture
4. Consider: What signals indicate the system is working? How to measure?
