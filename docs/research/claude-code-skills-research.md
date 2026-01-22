# Claude Code Skills Research

**Date**: 2026-01-20
**Status**: Complete

## Executive Summary

Agent Skills are a cross-platform open standard for extending AI agent capabilities with specialized knowledge and workflows. Unlike slash commands (user-initiated shortcuts), Skills are model-invoked - Claude automatically discovers and loads them based on context matching. The ecosystem includes official Anthropic skills, a meta-learning "Claudeception" skill that extracts new skills from debugging sessions, and an emerging marketplace with 1000+ community contributions.

---

## 1. What Are Skills?

### Definition

Skills are modular, filesystem-based capabilities that extend Claude's functionality. Each Skill packages instructions, metadata, and optional resources (scripts, templates) that Claude uses automatically when relevant.

**Key Characteristics**:
- **Model-invoked**: Claude decides when to use them based on description matching
- **Progressive disclosure**: Only essential info loads initially; detailed content loads on-demand
- **Cross-platform**: Open standard adopted by Claude, Copilot, Cursor, Codex CLI, and others
- **Portable**: Write once, use everywhere

### Skill Structure

```
skill-name/
├── SKILL.md           # Required - YAML frontmatter + markdown instructions
├── scripts/           # Optional - Executable code (Python/Bash/JS)
├── references/        # Optional - Additional documentation
└── assets/            # Optional - Templates, images, data files
```

### SKILL.md Format

```yaml
---
name: my-skill-name        # Required: 1-64 chars, lowercase, hyphens only
description: |             # Required: 1-1024 chars, describes WHAT and WHEN
  What this skill does and when Claude should use it.
  Include trigger keywords for semantic matching.
license: Apache-2.0        # Optional
compatibility: Requires Python 3.8+  # Optional
metadata:                  # Optional
  author: example-org
  version: "1.0"
---

# My Skill Name

[Instructions that Claude will follow]

## Examples
- Example usage patterns

## Guidelines
- Best practices
```

### Progressive Disclosure Architecture

| Stage | Token Cost | Content |
|-------|------------|---------|
| 1. Metadata | ~100 tokens | name + description only (loaded at startup) |
| 2. Instructions | <5000 tokens | Full SKILL.md body (loaded on activation) |
| 3. Resources | As needed | scripts/, references/, assets/ (loaded on demand) |

**Best Practice**: Keep SKILL.md under 500 lines. Move detailed reference material to separate files.

---

## 2. Skills vs Commands

| Aspect | Skills | Slash Commands |
|--------|--------|----------------|
| **Invocation** | Automatic (model-decided) | Manual (`/command`) |
| **Trigger** | Semantic description matching | User types command |
| **Complexity** | Can include scripts, workflows, references | Simple prompt shortcuts |
| **Persistence** | Loaded on-demand, cached | Loaded when invoked |
| **Use Case** | Domain expertise, complex workflows | Repetitive manual tasks |
| **Architecture** | Can contain sub-workflows | Leaf nodes only |

### When to Use Each

**Use Slash Commands for**:
- Quick, repetitive manual tasks
- Explicit user control needed
- Simple prompt shortcuts

**Use Skills for**:
- Domain-specific expertise
- Complex multi-step workflows
- Context that would bloat CLAUDE.md
- Capabilities Claude should discover automatically

**Practitioner Quote**: "I default to slash commands. I want control. I use skills for domain-specific instructions that would bloat my CLAUDE.md unnecessarily. My post summarizer skill doesn't need to be in context when I'm debugging Python."

---

## 3. Meta-Learning Skills

### Claudeception (blader/claude-code-continuous-learning-skill)

A groundbreaking skill that enables Claude Code to extract and persist knowledge as new skills autonomously.

**GitHub**: [blader/Claudeception](https://github.com/blader/Claudeception)

**Academic Foundations**:
- **Voyager (Wang et al., 2023)**: Game agents building skill libraries over time
- **CASCADE (2024)**: Introduced "meta-skills" (skills for acquiring skills)
- **SEAgent (2025)**: Agents learning software environments through trial-and-error
- **Reflexion (Shinn et al., 2023)**: Self-reflection and persistent learning

**How It Works**:
1. Monitors Claude Code sessions for extractable knowledge
2. Identifies non-obvious discoveries (not just documentation lookups)
3. Creates new skills with descriptions optimized for future retrieval
4. Skills integrate into Claude's native retrieval system

**Activation Triggers**:
- Completed debugging with non-obvious solution
- Found workarounds through trial-and-error
- Resolved errors where root cause wasn't immediately apparent
- Learned project-specific patterns through investigation

**Quality Gates** (only extracts if):
- Required actual discovery (not docs lookup)
- Will benefit future tasks
- Has clear trigger conditions
- Has been verified to work
- Would help someone hitting this problem in 6 months

**Example Extracted Skills**:
- `nextjs-server-side-error-debugging`: Errors invisible in browser consoles
- `prisma-connection-pool-exhaustion`: Database connections in serverless
- `typescript-circular-dependency`: Detecting and resolving import cycles

### Claude Reflect (BayramAnnakov/claude-reflect)

A self-learning system that captures corrections and discovers workflow patterns.

**Features**:
- Persists corrections forever ("no, use gpt-5.1 not gpt-5")
- Semantic pattern discovery across sessions
- Converts repeated intents into reusable skills

### Agent Skill Creator (FrancyJGLisboa/agent-skill-creator)

Meta-skill teaching Claude Code to create complete agents autonomously.

---

## 4. Official Resources

### Anthropic Skills Repository

**GitHub**: [anthropics/skills](https://github.com/anthropics/skills) (46k stars)

**Categories**:
1. **Creative & Design**: algorithmic-art, canvas-design, slack-gif-creator
2. **Development & Technical**: mcp-builder, webapp-testing, frontend-design
3. **Enterprise & Communication**: brand-guidelines, internal-comms
4. **Document Skills**: docx, pdf, pptx, xlsx (production-ready)

**Notable Skills**:
- `skill-creator`: Interactive guidance for building new skills
- `artifacts-builder`: Creates Claude artifacts
- `mcp-builder`: Generates MCP servers

### Agent Skills Specification

**Website**: [agentskills.io](https://agentskills.io)

**Key Points**:
- Open standard released December 18, 2025
- Specification and SDK available for any platform
- Already adopted by Microsoft, OpenAI, Atlassian, Figma, Cursor, GitHub

**Validation Tool**:
```bash
skills-ref validate ./my-skill
```

---

## 5. Community Ecosystem

### Awesome Lists

| Repository | Focus |
|------------|-------|
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | Comprehensive curation |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | App integrations (1000+ apps) |
| [VoltAgent/awesome-claude-skills](https://github.com/VoltAgent/awesome-claude-skills) | Security-focused |

### Notable Community Skills

| Skill | Description |
|-------|-------------|
| obra/superpowers | 20+ battle-tested skills (TDD, debugging, collaboration) |
| Trail of Bits Security Skills | Security-focused workflows |
| claude-scientific-skills | Research and analysis patterns |
| playwright-skill | Browser automation |
| Skill_Seekers | Converts documentation to Skills |
| loki-mode | Multi-agent startup system |

### Skill Development Tools

| Tool | Purpose |
|------|---------|
| [claude-code-skill-factory](https://github.com/alirezarezvani/claude-code-skill-factory) | Production-ready skill generation |
| [claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase) | Complete project configuration example |
| [openskills](https://github.com/numman-ali/openskills) | Universal skills loader (`npm i -g openskills`) |

### Skills Marketplace

**Website**: [skillsmp.com](https://skillsmp.com/)

**Features**:
- Smart search across thousands of skills
- Category filtering
- Quality indicators
- Compatible with SKILL.md standard

---

## 6. Research Workflow Skills

### Planning with Files Pattern

**GitHub**: [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)

Uses persistent markdown files for planning and progress tracking:
- `task_plan.md` - Track phases and progress
- `findings.md` - Store research findings
- `progress.md` - Session log and test results

### Deep Research Template

**GitHub**: [danielrosehill/Claude-Deep-Research-Template](https://github.com/danielrosehill/Claude-Deep-Research-Template)

Structured workflow for systematic research with clear phases.

### Packaging Research Workflows

From [claude.com/resources](https://claude.com/resources/use-cases/package-your-research-workflow-in-a-skill):

- Package your research process into a skill
- Create reports without re-explaining standards
- Workflow-based structure with concrete examples

---

## 7. Platform Availability

| Platform | Access Method |
|----------|---------------|
| Claude Code | Plugin marketplace, `~/.claude/skills/`, `.claude/skills/` |
| Claude.ai | Upload via settings (Pro, Max, Team, Enterprise) |
| Claude API | `/v1/skills` endpoint (requires Code Execution beta) |
| VS Code | Copilot integration |
| GitHub Copilot CLI | Native support |
| Cursor | Native support |

### Installation Locations

| Scope | Path | Use Case |
|-------|------|----------|
| User-global | `~/.claude/skills/` | General-purpose skills |
| Project-specific | `.claude/skills/` | Team conventions, project workflows |

---

## 8. Writing Effective Skills

### Description Best Practices

The description field determines when Claude uses your skill. Answer:
1. **What does this Skill do?** (specific capabilities)
2. **When should Claude use it?** (trigger terms)

**Bad**: "Helps with documents"
**Good**: "Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs. Use when working with PDF documents or when the user mentions PDFs, forms, or document extraction."

### Progressive Disclosure Guidelines

- Keep SKILL.md under 500 lines
- Move detailed reference material to separate files
- Use `references/` for documentation Claude reads on-demand
- Keep file references one level deep from SKILL.md

### Script Guidelines

- Self-contained or clearly document dependencies
- Include helpful error messages
- Handle edge cases gracefully
- Support Python, Bash, or JavaScript

---

## 9. Implications for Claude-Enhanced

### Potential Integration Points

1. **Init System Enhancement**
   - Generate project-specific skills during initialization
   - Convert exploration agent findings into skills

2. **Signal Routing**
   - Level 1 signals could generate upstream skills
   - Level 2 signals become project-specific skills

3. **Session Continuity**
   - Skills complement Serena memory system
   - Package session patterns as skills

4. **Autonomous Workflow**
   - Self-review gates could extract learned patterns
   - Meta-skill for continuous improvement

### Skill vs Command Decision

For claude-enhanced, consider:
- **Keep as Commands**: `/init`, `/checkpoint`, `/resume` (explicit user control)
- **Convert to Skills**: Domain expertise, project patterns, review criteria

### Meta-Learning Opportunity

The Claudeception pattern aligns with claude-enhanced's feedback routing:
- Capture corrections as skills (not just signals)
- Route systemic patterns to Level 1 skills
- Project-specific patterns become Level 2 skills

---

## 10. Sources

### Official Documentation
- [Agent Skills - Claude Code Docs](https://code.claude.com/docs/en/skills)
- [Agent Skills - Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Agent Skills Specification](https://agentskills.io/specification)
- [Anthropic Engineering Blog](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

### Repositories
- [anthropics/skills](https://github.com/anthropics/skills) - Official skills repository
- [blader/Claudeception](https://github.com/blader/Claudeception) - Meta-learning skill
- [BayramAnnakov/claude-reflect](https://github.com/BayramAnnakov/claude-reflect) - Self-learning system
- [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) - Curated list
- [agentskills/agentskills](https://github.com/agentskills/agentskills) - Specification repo

### Analysis & Guides
- [Claude Agent Skills: A First Principles Deep Dive](https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/)
- [Inside Claude Code Skills](https://mikhail.io/2025/10/claude-code-skills/)
- [Skills vs Commands Comparison](https://danielmiessler.com/blog/when-to-use-skills-vs-commands-vs-agents)
- [Claude Skills Compared to Slash Commands](https://egghead.io/claude-skills-compared-to-slash-commands~lhdor)

### Marketplace & Tools
- [Skills Marketplace](https://skillsmp.com/)
- [Claude Code Skill Factory](https://github.com/alirezarezvani/claude-code-skill-factory)
