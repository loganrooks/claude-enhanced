# Claude-Enhanced Project Overview

**Type**: Meta-project (Claude Code template generator)
**Stack**: Markdown documentation, no executable code
**Phase**: Active development
**Initialized**: 2026-01-09
**Health Score**: 66/100

## Purpose

Autonomous development system for Claude Code. Provides `.claude-template` that can be copied to any project for:
- Autonomous workflows with self-review gates
- Session continuity via Serena MCP
- Feedback capture with upstream routing

## Architecture

Two-level system:
1. **Level 1 (Generator)**: This project - contains guides, init-agents, templates
2. **Level 2 (Generated)**: Target projects receive CLAUDE.md, commands, agents

Key patterns:
- **Gatherers vs Analysts**: Sonnet collects data, Opus synthesizes
- **Guides, Not Templates**: Principles generate right-sized artifacts
- **Feedback Routing**: Level 1 (systemic) vs Level 2 (project-specific)

## Key Files

- `CLAUDE.md` - Project guidance (enhanced with health scores)
- `.claude-template/` - Distributable template
- `.claude/` - Dogfooding instance (untracked, mirrors template)
- `claudedocs/` - Design documentation

## Workflow Preferences

- **Autonomy**: Moderate - checkpoint before major changes
- **Uncertainty**: Explore first, then ask if still unclear
- **Testing**: Manual only (copy template, run init)

## Serena Memories

- `project_overview` - This file
- `improvement_roadmap` - P1/P2 issues to address
- 21+ session memories from previous work
