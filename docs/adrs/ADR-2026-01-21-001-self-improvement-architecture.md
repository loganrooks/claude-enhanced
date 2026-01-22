---
# Instance Metadata
_template: docs/templates/adr-template.md
_template_version: 1.0.0

id: ADR-2026-01-21-001
title: "Self-Improvement Architecture with Traceability"
status: proposed
superseded_by: null
date_proposed: 2026-01-21
date_decided: null
date_assessed: null

decision_confidence: medium
reversibility: easy
scope: project
priority: p1

triggered_by:
  signals:
    - "checkpoint naming needs timestamps (2026-01-21)"
    - "signal command had wrong path reference (2026-01-21)"
    - "signals need priority field for triage (2026-01-21)"
  questions:
    - Q-2026-01-21-001  # ADR template improvements
    - Q-2026-01-21-004  # Critique agent approach
    - Q-2026-01-21-005  # Planning traceback
  prior_adrs: []
  user_request: "Design self-improvement architecture with traceability, debugging capability, and introspection"

supporting_research:
  claims: []  # Legacy research not yet converted to claim format
  reports:
    - docs/research/feedback-loops-self-improvement-research.md
    - docs/research/self-improvement-patterns.md
  gaps_identified:
    - "ADR patterns for AI self-improvement not researched"
    - "Progressive disclosure for decision tracing not covered"
    - "Backwards compatibility for evolving schemas not addressed"

implementation:
  artifacts: []
  signals_generated: []
  questions_generated:
    - Q-2026-01-21-001
    - Q-2026-01-21-002
    - Q-2026-01-21-003
    - Q-2026-01-21-004
    - Q-2026-01-21-005
    - Q-2026-01-21-006
    - Q-2026-01-21-007
    - Q-2026-01-21-008
  follow_up_adrs: []

review_schedule: 2026-02-21  # One month after implementation
dependencies:
  - "Serena MCP server available for memory operations"
  - "Research system design (docs/research-system-design.md) for claim structure"
tags: [self-improvement, traceability, architecture, meta]
---

# Self-Improvement Architecture with Traceability

## Summary

This ADR establishes a layered self-improvement architecture for claude-enhanced that enables full traceability from outcomes back to decisions, research, and signals. The architecture consists of five interconnected layers (Knowledge, Decision, Action, Outcome, Ideation) with standardized linking via IDs. Key innovations include: enhanced ADR template with predictions and process trace, question registry for tracking open questions, signal priority for triage, and support for legacy artifact handling.

## Context

### Triggering Signals

During session resume, several issues arose:
1. Checkpoint memory names use date-only format, making same-day ordering ambiguous
2. Signal command referenced wrong path for format spec (guides vs formats)
3. No mechanism to distinguish "fix now" vs "defer" for signals

These small issues revealed a larger gap: we lack systematic traceability from problems → decisions → implementations → outcomes.

### Constraints

- Must work with existing Serena memory system
- Should integrate with research system design (docs/research-system-design.md)
- Cannot require extensive migration of existing artifacts immediately
- Should support progressive disclosure (quick view to deep dive)

### Prior Decisions

- Research system design established claim-level tracking (docs/research-system-design.md)
- Signal format exists (.claude/formats/signal-format.md)
- Review workflows exist (.claude-template/guides/review-workflow.md)


## Research Consulted

| Claim | Source | Confidence | Applicable? |
|-------|--------|------------|-------------|
| Human gates at critical points - universal consensus | feedback-loops research | High | Yes |
| Graduated autonomy - start conservative | feedback-loops research | High | Yes |
| Risk tiers: Auto/notify/gate | feedback-loops research | High | Yes - maps to fix_now/defer |
| Audit trail essential | self-improvement-patterns | High | Yes - core requirement |
| claude-reflect pattern: regex + semantic + queue + human review | feedback-loops research | Medium | Partial - we're simpler |
| MetaGPT role-based review (architect, engineer, reviewer) | self-improvement-patterns | Medium | Inspiration for critique agent |
| Verification loops 2-3x quality | twitter-community-insights | Medium | Supports self-review emphasis |

### Research Gaps

- ADR patterns specifically for AI self-improvement (not standard software ADRs)
- Progressive disclosure mechanisms for decision tracing
- Backwards compatibility strategies for evolving schemas
- Ideation/brainstorming pipelines informed by signals

### What Wasn't Investigated

- Specific tools for implementing the architecture (deferred to implementation phase)
- Performance implications of extensive linking
- How other AI coding assistants handle decision traceability


## Alternatives Considered

### Alternative 1: Minimal - Just Extend Signals

**Description**: Only add priority field to signals, don't create new structures

**Pros**:
- Minimal change
- Low overhead
- Quick to implement

**Cons**:
- Doesn't enable traceback from outcomes to decisions
- No structured decision recording
- Doesn't address research integration

**Why Rejected**: Doesn't solve the core problem of traceability

**Reconsider If**: Overhead of full architecture proves too heavy in practice


### Alternative 2: Heavy - Full Formal System

**Description**: Complete formal system with strict schemas, required fields, automated validation

**Pros**:
- Maximum rigor
- Automated consistency checking
- Complete audit trail

**Cons**:
- High overhead for small decisions
- Might discourage recording decisions
- Harder to evolve schemas

**Why Rejected**: Violates progressive disclosure - not everything needs full formality

**Reconsider If**: We find that informal decisions are causing untraceable problems


### Alternative 3: Tool-Based - Build Custom Tooling

**Description**: Build CLI tools or scripts to manage ADRs, questions, signals

**Pros**:
- Automated linking
- Validation built-in
- Better UX

**Cons**:
- Requires development time
- Another thing to maintain
- May over-engineer early

**Why Rejected**: Premature - should validate the structure manually first

**Reconsider If**: Manual linking becomes burdensome after 20+ ADRs


## Decision

### What We're Doing

Implementing a five-layer architecture with ID-based linking:

```
KNOWLEDGE LAYER
├── Research claims (CLM-xxx) with confidence
├── Questions (Q-xxx) with status tracking
└── Acquisition protocols (research system)

DECISION LAYER
├── ADRs (ADR-xxx) with enhanced template
├── Links to supporting claims
├── Predicted outcomes
└── Process trace

ACTION LAYER
├── Modifications linked to ADRs
├── Implementation artifacts
└── Signals generated

OUTCOME LAYER
├── Signal outcomes (verified/refuted)
├── ADR assessments
└── Claim verification updates

IDEATION LAYER
├── Question generation from signals
├── Hypothesis formation
└── Research backlog prioritization
```

Key components:
1. **Enhanced ADR template** (created: docs/templates/adr-template.md)
2. **Question registry** (created: docs/questions.yaml)
3. **Signal enhancement** with priority field
4. **Legacy artifact handling** via on-demand upgrade

### Why This Over Alternatives

This approach balances:
- Rigor (structured, linkable) with pragmatism (not everything requires full ADR)
- Traceability (ID-based links) with flexibility (progressive disclosure)
- Immediate utility (can use now) with evolution (schemas can change)

### Confidence Reasoning

Medium confidence because:
- Research supports the general approach (high confidence elements)
- Specific structure is novel for AI self-improvement context (lower confidence)
- Haven't tested in practice yet (unknown unknowns)

### Assumptions Made

1. ID-based linking is sufficient for traceability
2. YAML + Markdown is appropriate format
3. Manual linking is acceptable initially (no tooling needed)
4. Five layers is the right abstraction level
5. Serena memories can handle the linking structure


## Predictions

### Expected Outcome

After implementing this architecture:
1. When something goes wrong, we can trace back to the decision and its inputs
2. Open questions are tracked and not forgotten
3. Signals lead to either immediate fixes or queued research
4. Planning failures become identifiable and improvable

### Success Criteria

1. **Traceability test**: Given a failed implementation, can we trace to the ADR, its supporting claims, and identify what was wrong?
2. **Question tracking**: Are questions being captured and addressed (not lost)?
3. **Signal triage**: Is priority field helping distinguish fix-now vs defer?
4. **Usage**: Are ADRs actually being created for non-trivial decisions?

### Falsification Conditions

1. If after 3 months, tracing fails because links are stale or missing
2. If the overhead causes us to stop recording decisions
3. If questions accumulate but are never addressed
4. If we can't identify planning failures when implementations fail

### Assessment Timeline

- Initial check: 2 weeks (is it usable?)
- Interim review: 1 month (is it being used?)
- Full assessment: 3 months (is it working?)


## Consequences

### Positive
- Enables debugging of decision-making process
- Creates institutional memory for the project
- Supports self-improvement of self-improvement
- Makes research investment reusable

### Negative
- Overhead for creating ADRs
- More files to maintain
- Links can become stale
- Learning curve for the structure

### Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Overhead discourages use | Medium | High | Progressive disclosure - only use what's needed |
| Links become stale | Medium | Medium | Regular review, tooling if needed |
| Schema evolution breaks old docs | Low | Medium | Version fields, graceful degradation |
| Over-engineering | Medium | Medium | Start minimal, add only when needed |


## Process Trace

### Deliberation Method

1. User-guided conversation exploring requirements
2. Sequential MCP thinking for ADR template design
3. Research consultation (partial - should have done earlier)
4. Self-critique prompted by user

### What Was Consulted

- [x] Existing research (belatedly - user prompted)
- [x] Question registry (created during session)
- [ ] Prior ADRs (none exist yet)
- [x] User input (extensive guidance)
- [ ] Critique agent / second opinion (not deployed - gap noted)
- [x] Sequential thinking (for ADR template design)

### Time/Resource Constraints

Extended design session, not time-pressured. However:
- Did not consult research proactively (failure mode)
- Did not deploy critique agent (gap in process)

### Dissenting Views

User challenged several aspects:
1. "Did you consult research?" - No, I hadn't. This was a process failure.
2. "Is an agent the right approach for critique?" - Question remains open
3. "Research docs aren't in claim format" - Valid concern, addressed via on-demand upgrade strategy


## Uncertainty Acknowledgment

| Uncertainty | Impact if Wrong | How to Reduce |
|-------------|-----------------|---------------|
| Five layers is right abstraction | Medium - might need restructuring | Test with real use over time |
| ID-based linking sufficient | High - core of traceability | Build and test |
| No tooling needed initially | Low - can add later | Monitor friction |
| ADR template isn't too heavy | Medium - could discourage use | Get user feedback |
| Legacy handling via on-demand upgrade works | Low - can try other approaches | Try it and see |


## Outcome Tracking

### Actual Outcome
<!-- To be filled after implementation -->


### Assessment
<!-- To be filled after assessment period -->


### Learning
<!-- To be filled after reflection -->


### Process Reflection
<!-- To be filled after reflection -->

**Initial process observation**: Should have consulted research BEFORE proposing architecture, not after. User had to prompt this. Future ADRs should have "research consulted" as early step, not afterthought.


## Links

- **Conversation/Session**: Session 2026-01-21 (resumed via /resume)
- **Research Reports**:
  - docs/research/feedback-loops-self-improvement-research.md
  - docs/research/self-improvement-patterns.md
  - docs/research-system-design.md
- **Implementation Artifacts**:
  - docs/templates/adr-template.md (this template)
  - docs/questions.yaml (question registry)
  - docs/adrs/ADR-2026-01-21-001-self-improvement-architecture.md (this ADR)
- **Related ADRs**: None (this is first)
- **Follow-up Questions**:
  - Q-2026-01-21-001 through Q-2026-01-21-008 (see docs/questions.yaml)
