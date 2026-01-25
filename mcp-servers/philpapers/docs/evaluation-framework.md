# Evaluation Framework for Self-Improvement System

**Version**: 1.0.0
**Date**: 2026-01-21
**Status**: Draft
**Based on**: SYNTH-2026-01-21-001

---

## Executive Summary

This framework evaluates the claude-enhanced self-improvement system across three layers (Technical, Process, Outcome) with calibration as the foundational metric. It implements temporal tracking, risk-based evaluation depth, and meta-evaluation of the evaluation system itself.

---

## Design Principles

Derived from research synthesis (SYNTH-2026-01-21-001):

| Principle | Implementation |
|-----------|----------------|
| **Hierarchical** | Three layers with different feedback speeds |
| **Temporal** | All metrics timestamped; time-series queries |
| **Calibrated** | Confidence tracked; calibration error measured |
| **Hybrid** | Automation for volume; humans for judgment |
| **Baseline-Anchored** | Ground truth established; drift from baseline |
| **Self-Aware** | Meta-evaluate; detect gaming; rotate metrics |
| **Staged** | MVP → Production → Advanced maturity |
| **Multi-Speed** | Risk-based routing to evaluation depth |
| **Continuous** | Evaluation on every change |
| **Adaptive** | Criteria evolve as capabilities improve |

---

## Three-Layer Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ LAYER 3: OUTCOME                                            │
│ "Did system capabilities improve?"                          │
│ Feedback: Long (weeks/months)                               │
│ Metrics: Capability benchmarks, development velocity,       │
│          user satisfaction, task success rate               │
├─────────────────────────────────────────────────────────────┤
│ LAYER 2: PROCESS                                            │
│ "Were decisions/improvements well-reasoned?"                │
│ Feedback: Medium (days/weeks)                               │
│ Metrics: Decision quality (6-element), calibration,         │
│          learning velocity, hypothesis verification rate    │
├─────────────────────────────────────────────────────────────┤
│ LAYER 1: TECHNICAL                                          │
│ "Are individual changes correct?"                           │
│ Feedback: Fast (minutes/hours)                              │
│ Metrics: Test pass rate, lint errors, type coverage,        │
│          regression detection, signal recurrence            │
└─────────────────────────────────────────────────────────────┘
```

### Layer 1: Technical Evaluation

**Purpose**: Verify individual changes are correct
**Feedback loop**: Minutes to hours
**Automation**: High (mostly automated)

| Metric | Measurement | Target | Source |
|--------|-------------|--------|--------|
| Test pass rate | # passed / # total | 100% | Test suite |
| Lint/type errors | Error count | 0 | Linter |
| Regression detection | Baseline comparison | No regressions | Diff vs baseline |
| Signal recurrence | Same error repeated | Decreasing | Signal log |
| Build success | Build completes | 100% | CI |

**Triggers**: Every commit, every PR, every session end

### Layer 2: Process Evaluation

**Purpose**: Assess decision-making quality
**Feedback loop**: Days to weeks
**Automation**: Medium (automated collection, human judgment)

| Metric | Measurement | Target | Source |
|--------|-------------|--------|--------|
| Decision quality score | Six-element framework | ≥ 4/6 elements | ADR review |
| Calibration error (ECE) | \|confidence - accuracy\| | < 0.1 | Prediction log |
| Hypothesis verification rate | Hypotheses tested / proposed | > 50% | Hypothesis index |
| Research → decision latency | Time from finding to action | Decreasing | Timestamps |
| Signal → fix latency | Time from signal to resolution | Decreasing | Signal log |

**Six-Element Decision Quality** (from RES-003):
1. Frame: Problem well-defined?
2. Alternatives: Multiple options considered?
3. Information: Relevant data gathered?
4. Reasoning: Logic documented and sound?
5. Values: Trade-offs explicit?
6. Commitment: Clear action and owner?

**Triggers**: Weekly review, ADR completion, hypothesis status change

### Layer 3: Outcome Evaluation

**Purpose**: Measure actual capability improvement
**Feedback loop**: Weeks to months
**Automation**: Low (requires human judgment)

| Metric | Measurement | Target | Source |
|--------|-------------|--------|--------|
| Capability benchmark | Task success on standard suite | Increasing | Benchmark runs |
| Development velocity | Features/improvements per period | Stable or increasing | Commit history |
| User satisfaction | Override rate, correction rate | Decreasing | Signal analysis |
| Learning velocity | Improvement rate over time | Positive | Trend analysis |
| Plateau detection | Improvement stagnation | Early warning | Trend analysis |

**Triggers**: Monthly review, major version release, user feedback

---

## Calibration Infrastructure

**Rationale**: Consensus across all three research reports that calibration is foundational.

### What to Track

Every prediction/decision with confidence:
- ADR predicted outcomes (confidence + actual)
- Hypothesis confidence (initial + after testing)
- Research claim confidence (stated + verified)
- Session estimates (complexity, risk)

### Calibration Metrics

| Metric | Formula | Target | Interpretation |
|--------|---------|--------|----------------|
| **Brier Score** | Σ(predicted - actual)² / n | < 0.25 | Lower = better calibrated |
| **ECE** | Σ \|acc(bin) - conf(bin)\| × n(bin)/N | < 0.10 | Lower = better calibrated |
| **Per-level accuracy** | Verified / Total for each confidence level | High→80%+, Med→50-70%, Low→20-40% | Match confidence to accuracy |

### Calibration Log Schema

```yaml
# docs/research/meta/calibration-log.yaml
entries:
  - id: CAL-001
    source_type: adr | hypothesis | claim | estimate
    source_id: ADR-2026-01-21-001
    prediction: "Five-layer architecture will enable traceability"
    stated_confidence: medium  # 0.5-0.7
    date_predicted: 2026-01-21
    outcome: null | verified | refuted | inconclusive
    outcome_date: null
    outcome_notes: ""

aggregate:
  brier_score: 0.0
  ece: 0.0
  by_confidence:
    high:
      count: 0
      verified: 0
      accuracy: null
    medium:
      count: 0
      verified: 0
      accuracy: null
    low:
      count: 0
      verified: 0
      accuracy: null
```

---

## Temporal Tracking

**Rationale**: All domains require time-series, not snapshots.

### Metric History Schema

```yaml
# Store in docs/evaluation/metrics-history.yaml or similar
metrics:
  - timestamp: 2026-01-21T15:30:00Z
    layer: 1 | 2 | 3
    metric_name: "test_pass_rate"
    value: 0.95
    context:
      version: "1.0.0"
      commit: "abc123"
      session: "session-2026-01-21"

  - timestamp: 2026-01-21T16:00:00Z
    layer: 2
    metric_name: "calibration_ece"
    value: 0.12
    context:
      sample_size: 15
      period: "2026-01-01 to 2026-01-21"
```

### Time-Series Queries Needed

| Query | Purpose |
|-------|---------|
| Trend (metric over time) | Is this improving? |
| Rate of change | How fast? |
| Plateau detection | Has improvement stopped? |
| Regression detection | Did something get worse? |
| Comparison to baseline | Where are we vs start? |

---

## Risk-Based Evaluation Depth

**Rationale**: Fast iteration for low-risk; deliberate process for high-risk.

### Risk Classification

| Risk Level | Criteria | Evaluation Depth |
|------------|----------|------------------|
| **Low** | Reversible, local scope, no user impact | Layer 1 only; auto-approve |
| **Medium** | Reversible with effort, module scope | Layer 1+2; review required |
| **High** | Difficult to reverse, system-wide, user-facing | All layers; human gate |
| **Critical** | Irreversible, security, data integrity | Full deliberation; premortem |

### Routing Logic

```
IF change is:
  - Documentation only → Low risk
  - Single file, with tests → Low risk
  - Multiple files, one module → Medium risk
  - Cross-module, no breaking changes → Medium risk
  - Breaking changes, user-facing → High risk
  - Security-related, data-related → Critical risk
```

---

## Ground Truth / Baseline System

**Rationale**: Consensus that baseline quality is foundational.

### Baseline Components

1. **Golden Test Suite**: Validated expected behaviors
2. **Capability Benchmark**: Standard tasks with known-good performance
3. **Baseline Metrics Snapshot**: All metrics at system start
4. **Regression Tests**: Prevent capability loss

### Drift Detection

| Type | Detection Method | Response |
|------|------------------|----------|
| **Performance drift** | Metric vs baseline | Alert if > 10% degradation |
| **Distribution drift** | Signal pattern changes | Investigate new error types |
| **Capability drift** | Benchmark regression | Block deployment |

---

## Meta-Evaluation (Layer 0)

**Rationale**: Need to evaluate if evaluation system itself is working.

### Meta-Metrics

| Metric | What It Measures | Target |
|--------|------------------|--------|
| Calibration of calibration | Are our confidence estimates improving? | ECE decreasing over time |
| Evaluation coverage | % of changes evaluated | 100% for Layer 1 |
| False positive rate | Evaluation flags non-issues | < 5% |
| False negative rate | Evaluation misses real issues | < 1% |
| Evaluation latency | Time from change to evaluation | Minutes for L1, days for L2 |
| Gaming detection | Metrics improve but outcomes don't | Alert on divergence |

### Meta-Evaluation Triggers

- Monthly: Review calibration scores
- Quarterly: Assess evaluation system effectiveness
- On anomaly: Investigate metric-outcome divergence

---

## Implementation Stages

### Stage 1: MVP (P0)

- [ ] Calibration log schema and tracking
- [ ] Three-layer metric definitions
- [ ] Baseline/ground truth for current state
- [ ] Basic temporal tracking (append-only log)
- [ ] Manual review checklist for Layer 2

**Success criteria**: Can track confidence, measure calibration, detect regressions

### Stage 2: Production (P1)

- [ ] Automated Layer 1 evaluation pipeline
- [ ] Decision journal integration with ADRs
- [ ] Drift detection alerts
- [ ] Risk classification routing
- [ ] Weekly Layer 2 review process

**Success criteria**: Continuous evaluation running; risk-appropriate depth

### Stage 3: Advanced (P2)

- [ ] Full meta-evaluation (Layer 0)
- [ ] Plateau detection and alerting
- [ ] Learning velocity tracking
- [ ] Multi-agent evaluation (if applicable)
- [ ] Self-improving evaluation criteria

**Success criteria**: Evaluation system improves itself

---

## Automation vs Human Judgment

| Task | Automation | Human |
|------|------------|-------|
| Metric collection | ✓ | |
| Test execution | ✓ | |
| Drift detection | ✓ | |
| Calibration calculation | ✓ | |
| Risk classification | ✓ (initial) | Override |
| Decision quality assessment | | ✓ |
| Outcome evaluation | | ✓ |
| Plateau interpretation | Alert | ✓ |
| Gaming detection | Alert | ✓ |
| Framework evolution | Propose | ✓ |

---

## Integration Points

### With Knowledge Base

| Component | Integration |
|-----------|-------------|
| Research claims | Verification status updated by outcomes |
| Hypotheses | Tested via experiments; confidence updated |
| ADRs | Predictions tracked in calibration log |
| Questions | Closed when answered with evidence |
| Signals | Recurrence tracked; fix latency measured |

### With Workflow

| Workflow Step | Evaluation Hook |
|---------------|-----------------|
| Commit | Layer 1 automated checks |
| PR | Layer 1 + risk classification |
| ADR creation | Decision quality checklist |
| ADR review | Prediction logging |
| Session end | Checkpoint + metrics snapshot |
| Weekly review | Layer 2 evaluation |
| Monthly review | Layer 3 + meta-evaluation |

---

## Research Gaps to Address

From synthesis, these gaps affect evaluation:

| Gap | Impact on Evaluation | Priority |
|-----|---------------------|----------|
| Prompt quality metrics | Can't evaluate prompt improvements | High |
| Multi-agent evaluation | Can't evaluate agent orchestration | High |
| Plateau detection strategies | Can't predict/prevent stagnation | High |
| Process-focused rewards | Can't reward good reasoning vs luck | Medium |
| Cost-effectiveness thresholds | Don't know minimal viable evaluation | Medium |

---

## Success Criteria for This Framework

### Short-term (1 month)

- [ ] Calibration tracking operational
- [ ] Layer 1 evaluation automated
- [ ] Baseline established
- [ ] First calibration score computed

### Medium-term (3 months)

- [ ] Calibration ECE < 0.15
- [ ] All ADRs have predictions logged
- [ ] Drift detection catching real issues
- [ ] Layer 2 reviews happening weekly

### Long-term (6 months)

- [ ] Calibration ECE < 0.10
- [ ] Clear evidence of learning velocity
- [ ] Meta-evaluation showing framework is effective
- [ ] Framework has evolved based on its own feedback

---

## Links

- **Research**:
  - SYNTH-2026-01-21-001 (synthesis informing this framework)
  - RES-2026-01-21-001 (meta-evaluation)
  - RES-2026-01-21-002 (learning velocity)
  - RES-2026-01-21-003 (decision quality)
- **ADR**: ADR-2026-01-21-001 (self-improvement architecture)
- **Templates**: hypothesis-template.md, adr-template.md
