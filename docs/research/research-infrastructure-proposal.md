# Research Infrastructure Proposal for claude-enhanced

**Date**: 2026-01-19
**Status**: Draft Proposal
**Context**: Improving research practices with skills, commands, and automated loops

## Problem Statement

Current research practices have gaps:
1. **Source breadth** - Over-reliance on official docs; missing community insights (Reddit, Twitter, forums)
2. **Source quality** - No systematic evaluation criteria; recency not tracked; version mapping absent
3. **Skills utilization** - Skills not integrated into meta-learning pipeline
4. **Automation** - Manual research loops; no automatic context management or checkpointing
5. **Knowledge extraction** - No Claudeception-style skill generation from research discoveries

## Key Discovery: Claudeception

Found the meta-learning skill you mentioned: **[Claudeception by blader](https://github.com/blader/Claudeception)**

### How It Works
- Activates when Claude discovers non-obvious solutions through investigation
- Only extracts knowledge that: required actual discovery, will help future tasks, has clear triggers, has been verified
- **Writes to Claude Code's native skill system** - creates new skills optimized for future retrieval
- Uses hooks to evaluate every session for extractable knowledge

### Academic Foundations
- **Voyager** (Wang et al., 2023) - Game-playing agents build reusable skill libraries
- **CASCADE** (2024) - "Meta-skills" (skills for acquiring skills)
- **SEAgent** (2025) - Learning new environments through trial and error
- **Reflexion** (Shinn et al., 2023) - Self-reflection and persisting learnings

### Integration Opportunity
The Claudeception pattern could be adapted for **research skill extraction**:
- When research discovers non-obvious insights, extract as reusable knowledge
- Build a growing library of research patterns and source evaluation heuristics

---

## Proposed Architecture

### Taxonomy Clarification

From [everything-claude-code](https://github.com/affaan-m/everything-claude-code):

| Type | Purpose | Example |
|------|---------|---------|
| **Skills** | Domain knowledge, methodology | "How to evaluate source quality" |
| **Commands** | Quick-execution workflows | `/research <topic>` |
| **Agents** | Specialized task handlers | `research/web-searcher.md` |
| **Rules** | Mandatory constraints | "Always cite sources" |

### Proposed Structure

```
.claude-template/
├── skills/
│   └── research/
│       ├── SKILL.md                    # Main skill with YAML frontmatter
│       ├── methodology.md              # How to research well
│       ├── source-evaluation.md        # Criteria for grading sources
│       ├── version-mapping.md          # Mapping articles to CC versions
│       └── multi-source-triangulation.md
│
├── commands/
│   └── research.md                     # /research command
│
├── agents/
│   └── research/
│       ├── orchestrator.md             # Coordinates research phases
│       ├── web-researcher.md           # WebSearch specialist
│       ├── reddit-explorer.md          # Reddit-specific patterns
│       ├── github-explorer.md          # Repo analysis
│       ├── source-evaluator.md         # Grades sources
│       └── synthesizer.md              # Combines findings
│
└── hooks/
    └── research-extraction-hook.sh     # Claudeception-style knowledge extraction
```

---

## Research Skill: Source Evaluation Framework

### Evaluation Criteria

| Criterion | Weight | Description | Scoring |
|-----------|--------|-------------|---------|
| **Recency** | High | How recent is the source? | 2026=10, 2025=8, 2024=5, older=3 |
| **Authority** | High | Source credibility | Official docs=10, Expert blog=8, Random post=4 |
| **Specificity** | Medium | Concrete examples vs vague advice | Concrete=10, Mixed=6, Vague=3 |
| **Verifiability** | Medium | Can claims be tested? | Testable=10, Partially=5, Not testable=2 |
| **Version Mapping** | Low | Maps to specific CC version? | Yes=10, Implied=5, Unknown=0 |

### Source Type Characteristics

| Source Type | Strengths | Weaknesses | Best For |
|-------------|-----------|------------|----------|
| **Official Docs** | Authoritative, accurate | May be outdated, incomplete | Reference, API |
| **Reddit/Forums** | Real user pain points, workarounds | Variable quality, may be outdated | Pain points, tricks |
| **Twitter/X** | Latest discussions, expert tips | Hard to access, ephemeral | Cutting edge, opinions |
| **Blog Posts** | Detailed walkthroughs | May be promotional, version-specific | Tutorials, deep dives |
| **GitHub Repos** | Actual code, working examples | May be abandoned, undocumented | Patterns, implementations |

### Version Mapping Guidelines

Claude Code versions evolve rapidly. When citing sources:
1. Note the publication date
2. Look for version mentions in the article
3. Check against [Claude Code changelog](https://docs.claude.com/changelog)
4. Mark confidence: `[v2.1, confirmed]` vs `[v2.0?, inferred]`

---

## Research Command: `/research`

### Phases

```
/research <topic> [--depth quick|medium|deep] [--sources official|community|all]

Phase 1: SCOPING
├── Parse topic and identify key questions
├── Identify relevant source types
├── Estimate research depth needed
└── Output: Research plan

Phase 2: DISCOVERY (parallelizable)
├── Official docs (Context7, WebFetch)
├── GitHub repos (WebFetch, explore)
├── Reddit/forums (WebSearch)
├── Twitter/X (WebSearch with site:x.com)
└── Output: Raw findings with source metadata

Phase 3: EVALUATION
├── Apply source evaluation criteria
├── Score and rank sources
├── Flag low-quality or outdated sources
└── Output: Filtered, graded findings

Phase 4: DEEP DIVE
├── Follow promising leads
├── Cross-reference conflicting information
├── Verify claims where possible
└── Output: Verified insights

Phase 5: SYNTHESIS
├── Combine findings across sources
├── Note consensus vs controversy
├── Generate actionable recommendations
└── Output: Research report

Phase 6: EXTRACTION (Claudeception-style)
├── Identify non-obvious discoveries
├── Create reusable skills from patterns
├── Update research methodology if improved
└── Output: New skills added to library
```

### Context Management

- **Auto-checkpoint** every 2 phases
- **Summarize** completed threads before moving on
- **Track** open questions vs answered
- **Delegate** to sub-agents for parallel discovery

---

## Research Agents

### orchestrator.md

```markdown
---
name: research-orchestrator
description: Coordinates multi-phase research with context management
tools: [Task, TodoWrite, mcp__serena__write_memory]
---

# Research Orchestrator

You coordinate research by:
1. Creating a research plan with TodoWrite
2. Delegating discovery to specialized agents in parallel
3. Checkpointing progress to Serena memory
4. Synthesizing findings into actionable recommendations
5. Extracting reusable knowledge as new skills

## Context Management
- Checkpoint after each phase
- Keep running summary of key findings
- Track open questions vs answered
- Estimate remaining context budget

## Delegation Patterns
- Web search: delegate to web-researcher
- Reddit: delegate to reddit-explorer
- GitHub: delegate to github-explorer
- Evaluation: delegate to source-evaluator
```

### reddit-explorer.md

```markdown
---
name: reddit-explorer
description: Finds community insights on Reddit and forums
tools: [WebSearch]
---

# Reddit Explorer

Search patterns:
- "site:reddit.com r/ClaudeAI <topic>"
- "site:reddit.com r/LocalLLaMA <topic>"
- "site:reddit.com r/ChatGPT <topic>"
- "<topic> reddit discussion"

Look for:
- Pain points users report
- Workarounds and undocumented tricks
- Feature requests and wishlists
- Comparisons with alternatives

Evaluate:
- Post date and engagement (upvotes, comments)
- Are solutions confirmed working?
- Multiple users corroborating?
```

---

## Integration with Meta-Learning Pipeline

### Current Pipeline
```
Signal capture → Classification → Manual review → Manual improvement
```

### Enhanced Pipeline with Skills
```
Signal capture → Classification → Pattern clustering
                                        ↓
                               Constitution derivation
                                        ↓
                               Skill generation (Claudeception-style)
                                        ↓
                               Research skill triggers investigation
                                        ↓
                               Findings → Template improvements
```

### Skill-Driven Research Loop

1. **Signal triggers research**: Cluster of signals about a topic → auto-trigger `/research`
2. **Research generates skills**: Non-obvious findings → new skill documents
3. **Skills improve future research**: Methodology skills get better over time
4. **Self-improving system**: Research teaches research

---

## Implementation Plan

### Phase 1: Foundation (Now)

1. **Create research skill structure**
   ```
   .claude-template/skills/research/
   ├── SKILL.md
   ├── source-evaluation.md
   └── version-mapping.md
   ```

2. **Create research command**
   ```
   .claude-template/commands/research.md
   ```

3. **Document in CLAUDE.md**
   - When to use `/research`
   - Source evaluation criteria
   - Version mapping guidelines

### Phase 2: Agent Architecture (Next)

4. **Create research agents**
   - orchestrator.md
   - web-researcher.md
   - reddit-explorer.md
   - github-explorer.md
   - source-evaluator.md
   - synthesizer.md

5. **Add hooks**
   - Research extraction hook (Claudeception-style)

### Phase 3: Integration (Later)

6. **Connect to signal system**
   - Auto-trigger research from signal clusters
   - Feed research findings into improvement pipeline

7. **Self-improvement**
   - Track research quality metrics
   - Evolve methodology skills from experience

---

## Key Resources Found

### Skill Collections
- [Anthropic Skills Repo](https://github.com/anthropics/skills) - 46k stars, official skills
- [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) - Curated list
- [obra/superpowers](https://github.com/obra/superpowers) - 20+ battle-tested skills

### Meta-Learning
- [Claudeception](https://github.com/blader/Claudeception) - Autonomous skill extraction
- [skill-creator](https://github.com/anthropics/skills) - Interactive skill building tool

### Community Sources
- [r/ClaudeAI](https://reddit.com/r/ClaudeAI) - Main subreddit
- [r/ClaudeCode](https://reddit.com/r/ClaudeCode) - Dedicated CC subreddit
- [everything-claude-code](https://github.com/affaan-m/everything-claude-code) - Hackathon-winning setup

### Twitter/X Insights (Accessible via WebSearch)
- Boris Cherny's workflow discussions
- Power user tips threads
- Framework announcements

---

## Questions for User

1. **Skill vs Command priority**: Start with the skill (methodology) or command (execution)?
2. **Integration with existing skills**: Use Skill tool to invoke research, or separate command?
3. **Claudeception integration**: Install Claudeception directly, or adapt its patterns into our system?
4. **Depth levels**: How many depth levels for `/research`? (quick/medium/deep or more granular?)
5. **Auto-trigger threshold**: What signal cluster size should auto-trigger research?

---

## Next Steps

1. Review and approve this proposal
2. Fetch remaining sources from sources.md
3. Create initial skill and command files
4. Test with a research topic
5. Iterate based on experience
