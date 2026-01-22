---
# Instance Metadata
_template: docs/templates/hypothesis-template.md
_template_version: 1.0.0

id: HYP-2026-01-22-001
title: "Four-Layer Knowledge Architecture with TMS-Style Dependencies"
status: proposed
confidence: medium
date_proposed: 2026-01-22
date_tested: null
date_resolved: null

falsifiable_by:
  - "If TMS-style flagging creates excessive noise (>50% false positives)"
  - "If Bayesian confidence propagation compounds errors rather than improving calibration"
  - "If question dependency tracking provides no value for research prioritization"
  - "If the overhead of maintaining dependencies exceeds the benefit"

supporting_claims:
  - CLM-003  # TMS provides practical dependency tracking (high confidence)
  - CLM-004  # KGs with uncertainty actively researched (high confidence)
  - CLM-005  # Bayesian networks mature for belief propagation (high confidence)
  - CLM-006  # No formal question dependency frameworks exist (medium confidence)
  - CLM-010  # Semantic networks practical for knowledge representation (high confidence)
contradicting_claims:
  - CLM-002  # AGM has computational complexity issues (supports avoiding full AGM)
related_hypotheses: []
informs_adrs: []
tested_by: []

tags: [knowledge-representation, architecture, inquiry-modeling, belief-propagation, foundational]
---

# Four-Layer Knowledge Architecture with TMS-Style Dependencies

## Statement

**One-sentence hypothesis**: A four-layer knowledge architecture (Inquiry → Knowledge → Hypothesis → Decision) with TMS-style dependency tracking and Bayesian confidence propagation will enable effective belief management and research prioritization for AI self-improvement systems.

**Expanded**: By treating questions and claims as graph nodes with explicit dependency relationships, we can (1) automatically flag dependent beliefs when foundations change, (2) propagate confidence updates through the knowledge graph, (3) prioritize research by identifying foundational questions, and (4) maintain a living knowledge base that evolves with new evidence. This architecture avoids the computational complexity of full AGM belief revision while retaining practical benefits.

## Why This Matters

This architecture decision affects:
1. **How we track what we know** - claim structure and relationships
2. **How we track what we don't know** - question structure and research prioritization
3. **How beliefs update** - propagation when evidence changes
4. **How we avoid stale knowledge** - flagging outdated dependencies
5. **Our ability to debug decisions** - tracing ADRs back through hypotheses, claims, questions

Without this architecture, we risk:
- Missing cascading impacts when foundational claims are refuted
- Researching low-priority questions while foundational ones remain open
- Accumulating stale knowledge that misleads future decisions
- No systematic way to update interconnected beliefs

## Supporting Evidence

### From Research (RES-2026-01-22-004)

| Claim | Source | Confidence | Relevance |
|-------|--------|------------|-----------|
| TMS provides practical dependency tracking | CLM-003 | high | Core mechanism for claim dependencies |
| KGs with uncertainty actively researched | CLM-004 | high | Confidence propagation is viable |
| Bayesian networks mature for propagation | CLM-005 | high | Mathematical foundation for confidence updates |
| No question dependency frameworks exist | CLM-006 | medium | Our inquiry graph is novel work |
| Semantic networks practical | CLM-010 | high | Graph-based representation is proven |
| AGM has complexity issues | CLM-002 | high | Justifies avoiding full AGM |

### From Experience

- Manual dependency tracking during this session (Q-017 informed Q-013-016) demonstrated value
- Missing propagation in current system (no automatic flagging when claims change)
- Question clustering naturally emerged in conversation

### From Theory

- TMS architecture separates reasoning from consistency maintenance (clean separation of concerns)
- Bayesian networks have well-understood inference algorithms
- Graph-based knowledge representation is established in AI since 1960s

## Counterarguments

### Known Challenges

| Challenge | Source | Severity | Response |
|-----------|--------|----------|----------|
| TMS from 1980s-90s, unclear if scales | CLM-003 limitations | medium | Prototype on modern graph DB; monitor performance |
| Bayesian requires independence assumptions | CLM-005 limitations | medium | Use approximate inference; accept some error |
| Maintaining dependencies is overhead | Practical concern | medium | Start minimal; only track high-impact dependencies |
| No existing inquiry graph frameworks | CLM-006 | low | Novel work is opportunity, not just risk |
| Confidence propagation may compound errors | Theoretical concern | medium | Calibration tracking will detect this |

### Alternative Interpretations

- **Simpler approach**: Just use flat claims without dependencies, rely on human memory
  - Counter: Doesn't scale, misses cascading updates, loses institutional knowledge

- **More complex approach**: Full AGM belief revision with formal logic
  - Counter: Computationally expensive (CLM-002), overkill for our needs

- **Embedding-based approach**: Use neural embeddings for similarity, not explicit dependencies
  - Counter: Less interpretable, harder to debug, novel research itself

## Predictions

If this hypothesis is true, we should observe:

| Prediction | Timeframe | Observable | Measurement |
|------------|-----------|------------|-------------|
| Dependency flagging catches cascading updates | 1 month | When a claim is refuted, dependents are flagged | Count of flagged items vs missed updates |
| Question graph helps prioritize research | 2 months | Answering foundational Q informs multiple others | Questions addressed per research session |
| Confidence propagation improves calibration | 3 months | Propagated confidence closer to actual outcomes | ECE before/after propagation |
| Overhead is manageable | 1 month | Time spent maintaining dependencies | % of session time on dependency management |
| Novel inquiry graph provides unique value | 3 months | Research prioritization improved | Subjective assessment, question closure rate |

## Testing Strategy

### Proposed Experiments

1. **Dependency Flagging Test**
   - Method: Implement `assumes:` field on claims; when claim status changes, generate "impact report"
   - Success criteria: Impact report catches >80% of actual dependencies (validated by human review)
   - Failure criteria: >50% false positives, or misses >30% of real dependencies
   - Effort: medium

2. **Question Graph Value Test**
   - Method: Add relationships to questions; track which questions get answered; measure if answering foundational Q helps others
   - Success criteria: Answering a "would_inform" question demonstrably helps inform the dependent question
   - Failure criteria: Relationships provide no predictive value for research prioritization
   - Effort: low

3. **Confidence Propagation Test**
   - Method: Implement simple propagation (e.g., dependent confidence ≤ min(own confidence, dependency confidences))
   - Success criteria: Propagated confidence has lower ECE than unpropagated
   - Failure criteria: Propagation degrades calibration
   - Effort: medium

### Proxy Indicators

If direct testing is expensive, these proxies could provide evidence:
- Frequency of "I wish I'd known X was invalidated" moments (should decrease)
- Time to identify research priorities (should decrease)
- Staleness of knowledge base (should decrease with automated flagging)

## Confidence Reasoning

**Current confidence**: medium

**Reasoning**:
- Strong theoretical foundation (TMS, Bayesian networks are proven)
- High-confidence supporting claims from research
- BUT: Novel integration (no existing system combines these for AI self-improvement)
- BUT: Untested in our specific context
- BUT: Question graph component is entirely novel (no prior art)

**What would increase confidence**:
- Successful prototype implementation
- Positive results from flagging and propagation tests
- Evidence that overhead is acceptable

**What would decrease confidence**:
- TMS doesn't scale to our knowledge base size
- Propagation compounds errors
- Maintaining dependencies takes more time than it saves

## Evolution Log

| Date | Change | Trigger |
|------|--------|---------|
| 2026-01-22 | Created | Research RES-2026-01-22-004 completed, answering Q-013 through Q-017 |

## Links

- **Research**:
  - [RES-2026-01-22-004: Inquiry Modeling](../research/reports/RES-2026-01-22-004-inquiry-modeling.md)
- **Questions Addressed**: Q-2026-01-21-013, Q-2026-01-21-014, Q-2026-01-21-015, Q-2026-01-21-016, Q-2026-01-21-017
- **ADRs**: (none yet - hypothesis needs validation before ADR)
- **Related Docs**:
  - [Evaluation Framework](../evaluation-framework.md)
  - [Research System Design](../research-system-design.md)
