---
# Hypothesis Document Template
# Progressive disclosure: index.yaml has summary, this doc has full reasoning

id: HYP-YYYY-MM-DD-NNN
title: "[Concise hypothesis statement]"
status: proposed | testing | supported | refuted | superseded
confidence: high | medium | low
date_proposed: YYYY-MM-DD
date_tested: null
date_resolved: null

# What would change our mind?
falsifiable_by:
  - "[Specific observable outcome that would refute this]"
  - "[Another falsification condition]"

# Traceability
supporting_claims: [CLM-xxx, CLM-yyy]  # From research reports
contradicting_claims: []
related_hypotheses: [HYP-xxx]
informs_adrs: []  # ADRs that depend on this hypothesis
tested_by: []  # Experiments or implementations that test this

tags: [tag1, tag2]
---

# [Hypothesis Title]

## Statement

**One-sentence hypothesis**: [Clear, testable statement]

**Expanded**: [2-3 sentences elaborating on what this means]

## Why This Matters

[Why should we care? What decisions depend on this being true or false?]

## Supporting Evidence

### From Research

| Claim | Source | Confidence | Relevance |
|-------|--------|------------|-----------|
| [claim] | CLM-xxx | high | [how it supports this hypothesis] |

### From Experience

- [Observation from our own work that supports this]

### From Theory

- [Theoretical reasoning that supports this]

## Counterarguments

### Known Challenges

| Challenge | Source | Severity | Response |
|-----------|--------|----------|----------|
| [counterargument] | [where from] | high/med/low | [how we address it] |

### Alternative Interpretations

- [What else could explain the evidence?]

## Predictions

If this hypothesis is true, we should observe:

| Prediction | Timeframe | Observable | Measurement |
|------------|-----------|------------|-------------|
| [what we expect] | [when] | [how to see it] | [how to measure] |

## Testing Strategy

### Proposed Experiments

1. **[Experiment name]**
   - Method: [how to test]
   - Success criteria: [what would confirm]
   - Failure criteria: [what would refute]
   - Effort: low/medium/high

### Proxy Indicators

If direct testing is expensive, these proxies could provide evidence:
- [Indirect indicator 1]
- [Indirect indicator 2]

## Confidence Reasoning

**Current confidence**: [level]

**Reasoning**:
- [Why this confidence level, not higher or lower]
- [What would increase confidence]
- [What would decrease confidence]

## Evolution Log

| Date | Change | Trigger |
|------|--------|---------|
| YYYY-MM-DD | Created | [initial research/observation] |
| YYYY-MM-DD | Confidence adjusted | [new evidence] |
| YYYY-MM-DD | Status changed to X | [experiment result] |

## Links

- **Research**: [links to supporting research reports]
- **ADRs**: [ADRs informed by this hypothesis]
- **Experiments**: [implementations that tested this]
- **Discussions**: [session references where this was discussed]
