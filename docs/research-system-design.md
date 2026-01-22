# Research System Design

**Version**: 1.0.0
**Created**: 2026-01-21
**Status**: Draft

---

## Executive Summary

This document specifies a rigorous, responsible, extensive, and self-improving research system for the claude-enhanced project. The system treats research as a collection of **claims** (not monolithic reports), tracks confidence at the claim level, enables cross-referencing and synthesis, and learns from its own outcomes over time.

---

## Table of Contents

1. [Purpose and Use Cases](#1-purpose-and-use-cases)
2. [Core Concepts](#2-core-concepts)
3. [System Architecture](#3-system-architecture)
4. [Research Workflow](#4-research-workflow)
5. [Data Structures](#5-data-structures)
6. [Quality Dimensions](#6-quality-dimensions)
7. [Self-Improvement Mechanisms](#7-self-improvement-mechanisms)
8. [Agent Specifications](#8-agent-specifications)
9. [Integration Points](#9-integration-points)
10. [Implementation Roadmap](#10-implementation-roadmap)

---

## 1. Purpose and Use Cases

### 1.1 Why Research?

Research in claude-enhanced serves to:
- Inform hypothesis formation about problems and solutions
- Justify design decisions with evidence
- Validate transferability of practices from other tools
- Track what we know, don't know, and need to learn
- Connect findings to outcomes for continuous improvement

### 1.2 Use Cases

| Use Case | Query Type | Example |
|----------|------------|---------|
| Inform hypothesis | By topic/problem | "What does research say about verification failures?" |
| Justify decision | By claim | "What evidence supports using verification gates?" |
| Check coverage | By topic | "Have we researched parallelization workflows?" |
| Validate transfer | By mechanism | "Does Claude Code have the affordances for this technique?" |
| Track currency | By date/version | "Is this research still valid for v2.1.14?" |
| Connect outcomes | By hypothesis | "Research R led to hypothesis H—did it work?" |

---

## 2. Core Concepts

### 2.1 Claims vs Reports

**Key insight**: Research produces **claims**, not monolithic reports. Each claim has independent:
- Confidence level
- Evidence basis
- Verification status
- Transferability assessment

A report is a container for related claims, but claims are the atomic unit of knowledge.

### 2.2 Confidence Levels

| Level | Criteria | Example |
|-------|----------|---------|
| **High** | Multiple independent sources, official documentation, or empirically verified | "Claude Code hooks support exit code 2 for blocking" |
| **Medium** | Single authoritative source or multiple community sources agreeing | "Feedback loops improve quality 2-3x" |
| **Low** | Single community source, inference, or speculation | "Mode-specific tool restrictions reduce errors" |

Confidence is assigned with **reasoning**—not just a label but an explanation of why.

### 2.3 Verification Status

| Status | Meaning |
|--------|---------|
| **Untested** | Claim from research, not empirically verified |
| **Testing** | Currently being tested in deployed projects |
| **Verified** | Empirical evidence confirms the claim |
| **Refuted** | Empirical evidence contradicts the claim |
| **Inconclusive** | Testing produced mixed results |

### 2.4 Transferability Assessment

For claims about practices from other tools:

| Component | Question |
|-----------|----------|
| **Mechanism required** | What makes this work in the source tool? |
| **Claude Code equivalent** | Do we have the same mechanism? |
| **Adaptation needed** | What would we need to build/change? |
| **Transferability rating** | High / Partial / Low / None |

---

## 3. System Architecture

### 3.1 Directory Structure

```
docs/research/
├── index.yaml                    # Central registry
├── reports/                      # Research reports (flat, ID-prefixed)
│   ├── RES-2026-01-21-001-roocode-analysis.md
│   ├── RES-2026-01-21-002-codex-analysis.md
│   └── ...
├── synthesis/                    # Cross-cutting synthesis reports
│   └── SYNTH-2026-01-21-001-competitive-patterns.md
├── critiques/                    # Adversarial review outputs
│   └── CRIT-2026-01-21-001-competitive-review.md
├── templates/                    # Report templates
│   ├── research-report-template.md
│   ├── synthesis-template.md
│   └── critique-template.md
└── meta/                         # Self-improvement data
    ├── calibration-log.yaml      # Confidence vs outcomes
    ├── source-quality.yaml       # Source credibility scores
    └── methodology-notes.md      # What works, what doesn't
```

### 3.2 Index Structure

The index (`index.yaml`) is the central registry and source of truth:

```yaml
meta:
  last_updated: 2026-01-21
  schema_version: "1.0.0"
  total_reports: 15
  total_claims: 47
  calibration_score: 0.72  # Computed from outcomes

# Research backlog
backlog:
  - id: TOPIC-001
    title: "Parallelization workflows"
    questions:
      - "What patterns are documented as working?"
      - "How do parallel agents coordinate?"
    priority: high
    related_hypotheses: [HYP-VERIFY-001]
    added: 2026-01-21

# Completed reports
reports:
  RES-2026-01-21-001:
    title: "RooCode Practices Analysis"
    file: "reports/RES-2026-01-21-001-roocode-analysis.md"
    date: 2026-01-21
    version_context: "Claude Code v2.1.14"
    methodology: web-research
    tags: [competitive, roocode, verification, orchestration]
    summary: "Analysis of RooCode practices identifying 6 potentially transferable patterns"
    status: current
    last_reviewed: 2026-01-21
    claim_ids: [CLM-001, CLM-002, CLM-003]

# Individual claims
claims:
  CLM-001:
    report_id: RES-2026-01-21-001
    statement: "RooCode's Boomerang pattern delegates to specialized modes and receives only summaries back"
    confidence: medium
    confidence_reasoning: "Official docs describe pattern; one external review confirms; no quantitative data"
    evidence:
      - source: "RooCode official docs"
        url: "https://docs.roocode.com/features/boomerang-tasks"
        type: primary
      - source: "InfoWorld review"
        url: "https://..."
        type: secondary
    limitations:
      - "No quantitative data on effectiveness"
      - "Single tool context—may not generalize"
    falsifiable_by: "If orchestrated tasks show no quality improvement over direct execution"
    verification_status: untested
    transferability:
      mechanism_required: "Mode system with isolated contexts per subtask"
      claude_code_has: "Partial—commands exist but no context isolation"
      adaptation_needed: "Implement context isolation between command phases"
      rating: partial
    tags: [orchestration, delegation, quality]
    informs_hypotheses: [HYP-VERIFY-001]

# Aggregations for querying
by_tag:
  verification: [CLM-001, CLM-005, CLM-012]
  orchestration: [CLM-001, CLM-003]

by_hypothesis:
  HYP-VERIFY-001: [CLM-001, CLM-002, CLM-005]

by_verification_status:
  untested: [CLM-001, CLM-002]
  verified: [CLM-005]
  refuted: []

by_confidence:
  high: [CLM-005]
  medium: [CLM-001, CLM-002]
  low: [CLM-003]

by_transferability:
  high: [CLM-005]
  partial: [CLM-001]
  low: [CLM-003]
  none: []
```

---

## 4. Research Workflow

### 4.1 Seven-Phase Process

```
┌─────────────────────────────────────────────────────────────────┐
│                     RESEARCH WORKFLOW                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PHASE 1: PRE-REGISTRATION                                      │
│  ├── State research questions                                   │
│  ├── Document prior beliefs / predictions                       │
│  ├── Define what would falsify expected findings                │
│  └── Output: Pre-registration record                            │
│                                                                 │
│  PHASE 2: GATHERING (parallel)                                  │
│  ├── Multiple agents research independently                     │
│  ├── Multiple source types required                             │
│  ├── Provenance for every claim                                 │
│  ├── Claim-level confidence with reasoning                      │
│  └── Output: Individual research reports (RES-xxx)              │
│                                                                 │
│  PHASE 3: SYNTHESIS                                             │
│  ├── Cross-reference claims across reports                      │
│  ├── Identify consensus (3+ sources agree)                      │
│  ├── Identify contradictions                                    │
│  ├── Detect gaps (topics mentioned but not covered)             │
│  ├── Build claim dependency graph                               │
│  └── Output: Synthesis report (SYNTH-xxx)                       │
│                                                                 │
│  PHASE 4: ADVERSARIAL REVIEW                                    │
│  ├── Red team tries to disprove claims                          │
│  ├── Steel-man alternative interpretations                      │
│  ├── Challenge mechanism/transferability analysis               │
│  ├── Impact assessment: "What if we're wrong?"                  │
│  └── Output: Critique report (CRIT-xxx)                         │
│                                                                 │
│  PHASE 5: INTEGRATION (human gate)                              │
│  ├── Review findings and critiques                              │
│  ├── Decide what to act on                                      │
│  ├── Update index with final assessments                        │
│  ├── Link claims to hypotheses                                  │
│  └── Output: Updated index.yaml                                 │
│                                                                 │
│  PHASE 6: OUTCOME TRACKING                                      │
│  ├── Track: Did claims predict outcomes?                        │
│  ├── Update verification_status based on signals                │
│  ├── Compute calibration scores                                 │
│  └── Output: Updated claims, calibration-log.yaml               │
│                                                                 │
│  PHASE 7: SELF-IMPROVEMENT                                      │
│  ├── Update source credibility weights                          │
│  ├── Adjust confidence calibration                              │
│  ├── Improve research agent prompts                             │
│  ├── Extract meta-patterns                                      │
│  └── Output: Updated meta/, improved agents                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Phase Details

#### Phase 1: Pre-Registration

Before researching a topic, document:

```yaml
pre_registration:
  topic: "Parallelization workflows"
  date: 2026-01-21
  questions:
    - "What parallelization patterns exist in AI coding assistants?"
    - "How do they handle coordination and conflicts?"
  prior_beliefs:
    - belief: "Git worktrees are the recommended approach"
      confidence: medium
      basis: "Mentioned in Anthropic best practices"
    - belief: "Parallel instances need coordination mechanism"
      confidence: high
      basis: "Basic distributed systems knowledge"
  predictions:
    - "Will find 2-3 distinct patterns across tools"
    - "Coordination will be identified as a gap"
  falsification:
    - "If no tools support parallelization, predictions wrong"
    - "If coordination is solved, prior belief wrong"
```

#### Phase 2: Gathering

Requirements for gathering agents:
- Must cite sources for every claim
- Must assess confidence with reasoning
- Must note limitations and gaps
- Must assess transferability for external practices
- Must write to `docs/research/reports/`

#### Phase 3: Synthesis

The synthesis agent:
- Reads all Phase 2 reports
- Creates cross-reference matrix
- Identifies:
  - **Consensus**: Claims supported by 3+ sources
  - **Contradictions**: Claims that conflict
  - **Gaps**: Topics mentioned but not covered
  - **Dependencies**: Claims that assume other claims

#### Phase 4: Adversarial Review

The critique agent:
- Attempts to disprove each high-impact claim
- Steel-mans alternative interpretations
- Checks: Is confidence level justified by evidence?
- Checks: Is transferability analysis rigorous?
- Assesses: What's the impact if this is wrong?

#### Phase 5: Integration

Human reviews all outputs and decides:
- Which claims to accept
- Which need more research
- Which hypotheses to form/update
- What to act on

#### Phase 6: Outcome Tracking

As claims inform actions:
- Track what happened
- Update verification_status
- Compute calibration: `actual_success_rate / predicted_confidence`

#### Phase 7: Self-Improvement

Based on outcomes:
- Adjust source credibility scores
- Recalibrate confidence levels
- Update research methodology
- Improve agent prompts

---

## 5. Data Structures

### 5.1 Research Report Template

```markdown
---
id: RES-YYYY-MM-DD-NNN
title: "[Descriptive Title]"
date: YYYY-MM-DD
version_context: "Claude Code vX.Y.Z"
methodology: [web-research | issue-mining | empirical | mixed]
status: [current | needs-update | superseded]
tags: [tag1, tag2, ...]
related_reports: [RES-xxx, RES-yyy]
supersedes: RES-xxx  # if applicable
---

# [Title]

## Pre-Registration Reference
Link to pre-registration record if exists.

## Summary
2-3 sentence overview of findings.

## Methodology
- Sources consulted
- Search strategies
- Limitations of approach

## Claims

### CLM-NNN-01: [Claim statement]

**Confidence**: [high | medium | low]

**Confidence Reasoning**:
Why this confidence level? What evidence supports it?

**Evidence**:
- [Source 1](url) - [type: primary/secondary/anecdotal] - [what it says]
- [Source 2](url) - [type] - [what it says]

**Limitations**:
- [Gap or weakness 1]
- [Gap or weakness 2]

**Falsifiable By**:
What evidence would disprove this claim?

**Verification Status**: [untested | testing | verified | refuted | inconclusive]

**Transferability** (if applicable):
- **Mechanism Required**: What makes this work in source context?
- **Claude Code Has**: Do we have equivalent mechanism?
- **Adaptation Needed**: What would we need to build?
- **Rating**: [high | partial | low | none]

**Tags**: [tag1, tag2]

**Informs Hypotheses**: [HYP-xxx, HYP-yyy]

---

### CLM-NNN-02: [Next claim]
...

## Open Questions
- Questions that emerged during research
- Topics needing follow-up

## Sources
Complete list with access dates.
```

### 5.2 Synthesis Report Template

```markdown
---
id: SYNTH-YYYY-MM-DD-NNN
title: "[Synthesis Title]"
date: YYYY-MM-DD
input_reports: [RES-xxx, RES-yyy, RES-zzz]
---

# [Title]

## Consensus Findings
Claims supported by 3+ independent sources:

| Claim | Supporting Reports | Confidence |
|-------|-------------------|------------|
| [claim] | RES-xxx, RES-yyy, RES-zzz | high |

## Contradictions
Claims that conflict across sources:

| Claim A | Source | Claim B | Source | Resolution |
|---------|--------|---------|--------|------------|
| [claim] | RES-xxx | [contradicting claim] | RES-yyy | [how to resolve] |

## Gaps Identified
Topics mentioned but not adequately covered:

| Gap | Mentioned In | Priority | Added to Backlog |
|-----|--------------|----------|------------------|
| [topic] | RES-xxx | high | TOPIC-xxx |

## Claim Dependencies
Claims that assume other claims:

```
CLM-005 assumes CLM-002
CLM-007 assumes CLM-005 AND CLM-003
```

## Cross-Cutting Patterns
Patterns observed across multiple reports.

## Recommendations
What should we do based on this synthesis?
```

### 5.3 Critique Report Template

```markdown
---
id: CRIT-YYYY-MM-DD-NNN
title: "[Critique Title]"
date: YYYY-MM-DD
target_reports: [RES-xxx, SYNTH-xxx]
---

# [Title]

## Claim Challenges

### CLM-xxx: [Claim statement]

**Challenge**: Why might this be wrong?

**Alternative Interpretation**: Steel-manned alternative view.

**Evidence Against**: Any evidence that contradicts this?

**Confidence Assessment**: Is stated confidence justified?
- Evidence provided: [adequate | insufficient]
- Source quality: [high | mixed | low]
- Recommended adjustment: [none | downgrade to X]

**Transferability Assessment**: Is transferability analysis rigorous?
- Mechanism analysis: [complete | partial | missing]
- Claude Code equivalence check: [verified | assumed | unchecked]
- Recommended adjustment: [none | downgrade to X]

**Impact if Wrong**: What happens if we act on this and it's false?
- Severity: [high | medium | low]
- Reversibility: [easy | difficult | irreversible]

---

## Overall Assessment

| Category | Count |
|----------|-------|
| Claims reviewed | N |
| Confidence downgrades recommended | N |
| Transferability downgrades recommended | N |
| High-impact-if-wrong claims | N |

## Recommendations
- Claims needing more evidence before acting
- Claims safe to act on despite uncertainty
- Research gaps that increase risk
```

---

## 6. Quality Dimensions

### 6.1 Rigor

| Mechanism | Purpose |
|-----------|---------|
| Pre-registration | Prevent confirmation bias |
| Evidence hierarchy | Weight sources appropriately |
| Adversarial review | Active disproof attempts |
| Calibration tracking | Verify confidence accuracy |
| Replication option | Independent verification |

**Evidence Hierarchy**:
```
Primary (weight: 1.0)
├── Official documentation
├── Empirical testing results
└── Peer-reviewed research

Secondary (weight: 0.7)
├── Expert blog posts
├── Conference talks
└── Detailed tutorials

Anecdotal (weight: 0.3)
├── Reddit/forum comments
├── Twitter threads
└── Single user reports
```

### 6.2 Responsibility

| Mechanism | Purpose |
|-----------|---------|
| Provenance requirement | Every claim traceable to source |
| Uncertainty documentation | Explicit "we don't know" sections |
| Assumption documentation | What we're taking for granted |
| Impact assessment | "What if we're wrong?" |
| Decision audit trail | Why we acted on which findings |

### 6.3 Extensiveness

| Mechanism | Purpose |
|-----------|---------|
| Topic backlog | Track what needs researching |
| Coverage tracking | What % of relevant topics covered |
| Source diversity | Multiple source types required |
| Gap detection | Synthesis identifies unstudied areas |
| Temporal coverage | Past, present, future |

### 6.4 Self-Improvement

See Section 7.

---

## 7. Self-Improvement Mechanisms

### 7.1 Calibration Tracking

Track confidence vs outcomes:

```yaml
# meta/calibration-log.yaml
entries:
  - claim_id: CLM-001
    stated_confidence: medium  # ~0.6
    prediction: "Boomerang pattern will improve task quality"
    outcome: verified
    outcome_date: 2026-02-15
    notes: "Implemented, saw 30% reduction in incomplete tasks"

  - claim_id: CLM-003
    stated_confidence: low  # ~0.3
    prediction: "Mode restrictions reduce errors"
    outcome: inconclusive
    outcome_date: 2026-02-20
    notes: "Implemented but other changes confounded measurement"

calibration_scores:
  high_confidence:
    claims: 10
    verified: 8
    refuted: 1
    inconclusive: 1
    accuracy: 0.80
  medium_confidence:
    claims: 15
    verified: 9
    refuted: 3
    inconclusive: 3
    accuracy: 0.60
  low_confidence:
    claims: 8
    verified: 2
    refuted: 4
    inconclusive: 2
    accuracy: 0.25

assessment: "Medium confidence claims performing as expected. Low confidence claims slightly overconfident—consider downgrading future low-confidence claims."
```

### 7.2 Source Quality Tracking

Track which sources lead to accurate claims:

```yaml
# meta/source-quality.yaml
sources:
  "Official Claude Code docs":
    claims_sourced: 12
    verified: 10
    refuted: 0
    inconclusive: 2
    accuracy: 0.83
    credibility_weight: 1.0

  "Reddit r/ClaudeAI":
    claims_sourced: 8
    verified: 3
    refuted: 2
    inconclusive: 3
    accuracy: 0.38
    credibility_weight: 0.4
    notes: "High noise; good for identifying issues, poor for solutions"

  "GitHub issues":
    claims_sourced: 15
    verified: 11
    refuted: 2
    inconclusive: 2
    accuracy: 0.73
    credibility_weight: 0.8
    notes: "Good for bug existence; variable for workarounds"
```

### 7.3 Methodology Learning

Track what research approaches work:

```yaml
# meta/methodology-notes.md excerpts

## Effective Approaches

### Issue Mining
- High yield for problem identification
- Good for version-specific bugs
- Cross-reference with release notes for currency

### Official Docs + Community Validation
- Start with official docs for ground truth
- Validate with community reports for real-world applicability
- Gap between docs and practice is itself a finding

## Less Effective Approaches

### Twitter/X Search
- High noise-to-signal ratio
- Better for trend identification than specific claims
- Use only as starting point, not evidence

### Single Source Reliance
- Multiple claims from one source often correlated in accuracy
- If source is wrong, all claims wrong
- Always seek independent corroboration
```

### 7.4 Agent Prompt Improvement

Track agent performance and iterate:

```yaml
# meta/agent-performance.yaml
gathering_agent_v1:
  reports_produced: 5
  claims_verified: 12
  claims_refuted: 4
  common_issues:
    - "Transferability analysis often shallow"
    - "Confidence levels not well-justified"
  prompt_improvements:
    - "Added explicit transferability template"
    - "Required confidence reasoning"

gathering_agent_v2:
  reports_produced: 8
  claims_verified: 18
  claims_refuted: 2
  improvements_observed:
    - "Transferability analysis more rigorous"
    - "Confidence better calibrated"
```

### 7.5 The Meta-Loop

```
Research produces claims
         ↓
Claims inform hypotheses
         ↓
Hypotheses drive actions
         ↓
Actions produce signals
         ↓
Signals verify/refute claims
         ↓
Verification updates:
├── Claim status
├── Calibration scores
├── Source credibility
├── Methodology notes
└── Agent prompts
         ↓
Better research next cycle
```

---

## 8. Agent Specifications

### 8.1 Gathering Agent

**Purpose**: Research a specific topic and produce a structured report.

**Inputs**:
- Topic and research questions
- Pre-registration record (if exists)
- Research protocol reference

**Outputs**:
- Research report written to `docs/research/reports/RES-xxx.md`
- Claims structured per template
- Index update recommendations

**Requirements**:
- Must cite sources for every claim
- Must assess confidence with reasoning
- Must assess transferability for external practices
- Must note limitations and open questions
- Must write to file (not just return in output)

### 8.2 Synthesis Agent

**Purpose**: Cross-reference multiple reports and identify patterns.

**Inputs**:
- List of report IDs to synthesize
- Current index.yaml

**Outputs**:
- Synthesis report written to `docs/research/synthesis/SYNTH-xxx.md`
- Consensus findings
- Contradictions identified
- Gaps identified
- Claim dependency graph

**Requirements**:
- Must read all input reports
- Must identify cross-report patterns
- Must flag contradictions for resolution
- Must add gaps to backlog

### 8.3 Critique Agent

**Purpose**: Adversarial review of claims and findings.

**Inputs**:
- Reports and/or synthesis to critique
- Current index.yaml

**Outputs**:
- Critique report written to `docs/research/critiques/CRIT-xxx.md`
- Claim challenges
- Confidence adjustment recommendations
- Impact assessments

**Requirements**:
- Must attempt to disprove each significant claim
- Must steel-man alternatives
- Must assess impact if wrong
- Must recommend confidence adjustments

### 8.4 Integration Agent (Human-Assisted)

**Purpose**: Final integration of research into index.

**Inputs**:
- All reports, synthesis, critiques
- Human decisions

**Outputs**:
- Updated index.yaml
- Claims linked to hypotheses
- Backlog updated

**Requirements**:
- Human must approve final assessments
- Must update all aggregations
- Must link to hypothesis system

---

## 9. Integration Points

### 9.1 Hypothesis System

Research claims feed into hypotheses:

```yaml
# In hypothesis registry
hypothesis:
  id: HYP-VERIFY-001
  supporting_claims:
    - id: CLM-001
      contribution: "Suggests verification gates pattern"
      confidence: medium
    - id: CLM-005
      contribution: "Confirms hooks can implement gates"
      confidence: high
  aggregate_confidence: medium
  notes: "Strong on mechanism, weaker on effectiveness evidence"
```

When claim verification_status changes, hypothesis confidence may need recalculation.

### 9.2 Signal System

Signals can challenge claims:

```jsonl
{"type": "correction", "challenges_claim": "CLM-001", "observation": "Implemented Boomerang pattern but saw no quality improvement", "context": {...}}
```

This triggers claim review and potential verification_status update.

### 9.3 Update/Propagation System

Research informs guide changes:
- Claim verified → Guide updated with confidence
- Claim refuted → Guide updated to remove/warn
- Research gap → Documented in guide limitations

Guide changes tracked back to supporting research.

---

## 10. Implementation Roadmap

### Phase 1: Foundation (Immediate)

- [ ] Create directory structure
- [ ] Create index.yaml with schema
- [ ] Create report templates
- [ ] Document existing research in new format

### Phase 2: Workflow (Short-term)

- [ ] Implement gathering agent prompt
- [ ] Implement synthesis agent prompt
- [ ] Implement critique agent prompt
- [ ] Create pre-registration template

### Phase 3: Self-Improvement (Medium-term)

- [ ] Implement calibration tracking
- [ ] Implement source quality tracking
- [ ] Create methodology notes
- [ ] Build agent performance tracking

### Phase 4: Integration (Ongoing)

- [ ] Connect to hypothesis system
- [ ] Connect to signal system
- [ ] Connect to update/propagation system

---

## Appendix A: Research Backlog (Initial)

| ID | Topic | Priority | Questions |
|----|-------|----------|-----------|
| TOPIC-001 | Parallelization workflows | High | How do AI coding assistants handle parallel work? |
| TOPIC-002 | Self-review workflows | High | What patterns improve self-review quality? |
| TOPIC-003 | Context management patterns | Medium | How do tools handle context exhaustion? |
| TOPIC-004 | Memory/persistence patterns | Medium | What memory architectures work in practice? |

---

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| **Claim** | Atomic unit of knowledge with independent confidence and verification status |
| **Report** | Container for related claims from a single research effort |
| **Synthesis** | Cross-referencing multiple reports to find patterns |
| **Critique** | Adversarial review attempting to disprove claims |
| **Calibration** | Accuracy of confidence levels vs actual outcomes |
| **Transferability** | Whether a practice from one tool applies to another |
| **Mechanism** | The underlying capability that makes a practice work |

---

## Appendix C: Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-01-21 | Claim-level confidence, not report-level | Reports contain diverse claims; granular tracking more useful |
| 2026-01-21 | YAML index + Markdown reports | Machine-queryable index, human-readable reports |
| 2026-01-21 | Flat reports directory with ID prefixes | Avoids categorization debates; tags handle discovery |
| 2026-01-21 | 7-phase workflow with human gate | Rigor requires adversarial review; responsibility requires human judgment |
| 2026-01-21 | Self-improvement via calibration tracking | Research system should learn from its own outcomes |
