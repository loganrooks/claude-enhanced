---
# Template Metadata
_template:
  id: adr-template
  version: 1.0.0
  applies_to:
    - pattern: "docs/adrs/*.md"
      relationship: instance
    - pattern: ".claude/**/guides/decision-capture.md"
      relationship: references
    - pattern: ".claude/**/commands/checkpoint.md"
      relationship: references
    - pattern: ".claude/**/guides/documentation.md"
      relationship: references
  on_change: prompt

# ADR Frontmatter (Level 0-1: Machine-readable, indexable)
id: ADR-YYYY-MM-DD-NNN
title: "[Short descriptive title]"
status: draft | proposed | accepted | implementing | implemented | assessed | superseded
superseded_by: null  # ADR-xxx if superseded
date_proposed: YYYY-MM-DD
date_decided: null
date_assessed: null

# Classification
decision_confidence: high | medium | low
reversibility: easy | hard | irreversible
scope: file | feature | project | cross-project
priority: p0 | p1 | p2

# Traceability
triggered_by:
  signals: []           # Signal IDs that prompted this
  questions: []         # Question IDs this addresses
  prior_adrs: []        # ADR IDs this depends on
  user_request: ""      # Direct user request if applicable

supporting_research:
  claims: []            # Claim IDs from research (CLM-xxx)
  reports: []           # Research report IDs (RES-xxx)
  gaps_identified: []   # Research gaps noted during deliberation

implementation:
  artifacts: []         # Files, commits, PRs created
  signals_generated: [] # New signals that arose from implementation
  questions_generated: [] # New questions added to backlog
  follow_up_adrs: []    # ADRs that resulted from this one

# Lifecycle
review_schedule: null   # When to proactively revisit
dependencies: []        # What must remain true for this to be valid
tags: []
---

# [Title]

## Summary
<!-- Level 1: 3-5 sentences. What was decided and why. -->



## Context
<!-- What prompted this decision? What problem are we solving? -->

### Triggering Signals
<!-- Signals or observations that led to this decision -->


### Constraints
<!-- Things we can't change, must work within -->


### Prior Decisions
<!-- Other ADRs this relates to or depends on -->



## Research Consulted
<!-- What research informed this? With confidence levels -->

| Claim | Source | Confidence | Applicable? |
|-------|--------|------------|-------------|
| | | | |

### Research Gaps
<!-- What wasn't covered by existing research? -->


### What Wasn't Investigated
<!-- Explicitly note areas we chose not to research -->



## Alternatives Considered

### Alternative 1: [Name]
**Description**:

**Pros**:
-

**Cons**:
-

**Why Rejected**:

**Reconsider If**:
<!-- Under what conditions would this become preferred? -->


### Alternative 2: [Name]
<!-- Repeat structure -->



## Decision

### What We're Doing


### Why This Over Alternatives


### Confidence Reasoning
<!-- Why is decision_confidence set to X? -->


### Assumptions Made
<!-- What are we taking for granted? -->



## Predictions
<!-- Turn this decision into a testable hypothesis -->

### Expected Outcome
<!-- What we predict will happen -->


### Success Criteria
<!-- How we'll know it worked (measurable if possible) -->


### Falsification Conditions
<!-- What would prove we were wrong? -->


### Assessment Timeline
<!-- When can we evaluate the outcome? -->



## Consequences

### Positive
-

### Negative
-

### Risks
| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| | | | |



## Process Trace
<!-- How was this decision made? For improving the process itself -->

### Deliberation Method
<!-- Solo thinking, agent consultation, user discussion, Sequential MCP, etc. -->


### What Was Consulted
- [ ] Existing research
- [ ] Question registry
- [ ] Prior ADRs
- [ ] User input
- [ ] Critique agent / second opinion
- [ ] Sequential thinking

### Time/Resource Constraints
<!-- Were we rushing? Did we have full information? -->


### Dissenting Views
<!-- If there was disagreement, capture it -->



## Uncertainty Acknowledgment
<!-- What are we uncertain about? What would reduce uncertainty? -->

| Uncertainty | Impact if Wrong | How to Reduce |
|-------------|-----------------|---------------|
| | | |



## Outcome Tracking
<!-- Filled in after implementation -->

### Actual Outcome
<!-- What really happened? -->


### Assessment
<!-- Did it work? Partially? Failed? -->


### Learning
<!-- What does this teach us about future decisions? -->


### Process Reflection
<!-- Did our decision-making process work well? What would we do differently? -->



## Links
<!-- Level 3: Pointers to deep context -->

- **Conversation/Session**:
- **Research Reports**:
- **Implementation PR/Commits**:
- **Related ADRs**:
- **Follow-up Questions**:


---
<!--
Progressive Disclosure Levels:
- Level 0: Frontmatter (id, title, status) - for indexes
- Level 1: Summary section - quick understanding
- Level 2: Full document - complete picture
- Level 3: Linked docs - deep investigation
-->
