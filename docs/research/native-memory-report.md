# Claude Code Native Memory System Research Report

**Research Date**: 2026-01-19
**Scope**: Claude Code's native memory system (CLAUDE.md, rules, imports)
**Purpose**: Evaluate native memory capabilities and compare with Serena MCP memory

---

## 1. Overview

Claude Code's native memory system provides persistent project context through markdown files that Claude automatically loads at session start. Unlike traditional session-based AI interactions, this system enables Claude to maintain awareness of project conventions, architecture decisions, and team preferences.

### Core Components

| Component | Purpose | Location |
|-----------|---------|----------|
| CLAUDE.md | Primary project memory | `./CLAUDE.md` or `./.claude/CLAUDE.md` |
| CLAUDE.local.md | Private/personal settings | `./CLAUDE.local.md` (gitignored) |
| Rules Directory | Modular, path-specific rules | `.claude/rules/*.md` |
| User Memory | Global preferences | `~/.claude/CLAUDE.md` |
| @import Syntax | File inclusion mechanism | Within any CLAUDE.md file |

### Key Design Principles

- **Explicit over implicit**: Memory is stored in version-controllable markdown files
- **Hierarchical loading**: Multiple files combine with priority rules
- **Team-friendly**: Shared files commit to git; private files are gitignored
- **On-demand loading**: Subdirectory memories load only when needed

**Sources**:
- [Official Claude Code Memory Documentation](https://code.claude.com/docs/en/memory)
- [Claude Code: Memory - Teaching Claude Your Project's DNA](https://medium.com/@luongnv89/claude-code-memory-teaching-claude-your-projects-dna-45c4beca6121)

---

## 2. Architecture

### File Locations and Hierarchy

Claude Code uses a 4-tier memory architecture with cascading precedence:

```
Priority (highest to lowest):
1. Enterprise Policy (organization IT rules)
2. Project Memory (./CLAUDE.md)
3. Project Rules (.claude/rules/)
4. User Memory (~/.claude/CLAUDE.md)
```

#### Detailed File Locations

| Level | File Path | Scope | Version Control |
|-------|-----------|-------|-----------------|
| Global | `~/.claude/CLAUDE.md` | All projects | No (user-specific) |
| Project Root | `./CLAUDE.md` | Team-shared | Yes (recommended) |
| Project Alt | `./.claude/CLAUDE.md` | Team-shared | Yes |
| Local Override | `./CLAUDE.local.md` | Personal | No (auto-gitignored) |
| Rules | `.claude/rules/*.md` | Conditional/modular | Yes |
| Subdirectory | `./subdir/CLAUDE.md` | On-demand | Yes |

### Loading Order and Priority

1. **Recursive upward loading**: Starting from the current working directory, Claude recursively scans upward (stopping before root `/`) and loads all `CLAUDE.md` and `CLAUDE.local.md` files found
2. **On-demand subdirectory loading**: CLAUDE.md files in subdirectories are only loaded when Claude accesses files in those directories
3. **Rules directory**: All `.md` files in `.claude/rules/` load with same priority as `.claude/CLAUDE.md`
4. **Import resolution**: `@import` files load after the importing file, with recursive imports up to 5 levels deep

**Priority rule**: Later-loaded rules take precedence. Order: `Project-specific > @import > User Memory`

### Token Consumption

Memory files consume context window tokens at session start. Key considerations:

| Factor | Impact |
|--------|--------|
| Aggregate memory size | Directly affects available context for conversation |
| 200K token limit | Standard context window for most Claude models |
| Performance threshold | Quality degrades significantly in final 20% of context |
| Compaction trigger | Claude Code triggers compaction at 75% utilization |

**Warning from official docs**: "The aggregate size of all loaded memory files will impact performance."

### Scope Levels

| Scope | Files | Inheritance |
|-------|-------|-------------|
| Global | `~/.claude/CLAUDE.md` | Applied to all projects |
| Project | `./CLAUDE.md`, `.claude/rules/` | Applied to project root and below |
| Directory | `./subdir/CLAUDE.md` | Applied only within that subtree |
| Personal | `*.local.md` | Never inherited, never committed |

**Sources**:
- [The Complete Guide to CLAUDE.md](https://www.builder.io/blog/claude-md-guide)
- [Claude Code Tips & Tricks: Maximising Memory](https://cloudartisan.com/posts/2025-04-16-claude-code-tips-memory/)
- [Memory and Configuration - DeepWiki](https://deepwiki.com/FlorianBruniaux/claude-code-ultimate-guide/4-memory-and-configuration)

---

## 3. Features

### Hierarchical Loading

- Files combine (don't replace) - all rules apply simultaneously
- More specific levels override on conflicts
- Upward recursion stops at filesystem root
- Convenient for monorepos with shared and package-specific rules

### Subdirectory-Specific Rules

Subdirectory CLAUDE.md files enable:
- **On-demand loading**: Only included when Claude reads files in those subtrees
- **Context efficiency**: Prevents token waste on irrelevant codebase sections
- **Scalability**: Large repositories can have domain-specific rules

Example structure:
```
project/
├── CLAUDE.md           # Global project rules
├── frontend/
│   └── CLAUDE.md       # React/styling rules (loaded when accessing frontend/)
├── backend/
│   └── CLAUDE.md       # API/database rules (loaded when accessing backend/)
└── .claude/
    └── rules/
        ├── security.md # Always loaded
        └── testing.md  # Always loaded
```

### Path-Specific Rules with YAML Frontmatter

Rules in `.claude/rules/` can be conditionally applied using glob patterns:

```yaml
---
paths: src/api/**/*.ts
---
# API Endpoint Rules
- All API handlers must validate input
- Use standardized error responses
```

These rules only load when Claude works with matching files, reducing context noise.

### CLAUDE.local.md for Private Settings

- Automatically added to `.gitignore` by Claude Code
- Ideal for personal preferences not shared with team
- Use cases: sandbox URLs, debugging strategies, individual workflow preferences
- Combined with (not replacing) team CLAUDE.md

### Team Sharing via Git

- `CLAUDE.md` and `.claude/rules/` should be committed
- Team conventions, architectural decisions, coding standards persist
- New team members get context automatically
- Changes tracked through version control

### @import Syntax

Include external files with `@path/to/file` syntax:

```markdown
# CLAUDE.md
@README.md                    # Project overview
@docs/architecture.md         # Architecture decisions
@~/.claude/personal-prefs.md  # Personal imports (home directory)
```

Features:
- Relative and absolute paths supported
- Recursive imports allowed (max depth: 5)
- Enables modular organization
- Team can import shared files; individuals can import personal preferences

**Sources**:
- [Official Claude Code Memory Documentation](https://code.claude.com/docs/en/memory)
- [Modular Rules in Claude Code](https://claude-blog.setec.rs/blog/claude-code-rules-directory)
- [Rules Directory - Claude Fast](https://claudefa.st/blog/guide/mechanics/rules-directory)

---

## 4. Limitations

### "Context Rot" at High Token Counts

**Problem**: As memory files grow larger, model performance degrades even before hitting technical limits.

- "Fading memory" phenomenon: Large CLAUDE.md files reduce ability to pinpoint relevant information
- Signal gets lost in noise as instruction count increases
- Research shows LLMs can follow approximately 150-200 instructions with reasonable consistency
- Quality decreases uniformly as instruction count increases

### "Lost in the Middle" Effect

The academic "Lost in the Middle" phenomenon affects all transformer-based LLMs:

- Performance highest for information at the **beginning and end** of context
- Performance can degrade by **30%+** for information in the middle
- Caused by attention mechanisms and positional encoding biases (RoPE)
- U-shaped performance curve persists regardless of content ordering

**Implication**: Instructions buried in large CLAUDE.md files may be ignored.

### No Semantic Search

- Memory is loaded wholesale into context - no selective retrieval
- Cannot query "what did we decide about authentication?" - must load all or nothing
- No relevance ranking or intelligent filtering
- All loaded content competes for attention equally

### No Session Persistence (Starts Fresh Each Time)

**Critical limitation**: Claude Code starts every session with zero context of previous sessions.

- No memory of previous conversations
- No accumulated understanding from prior work
- Session interruption (IDE crash, restart) loses all context
- Must rely on CLAUDE.md + manual session notes to reconstruct state
- `/clear` and `/compact` operations reset conversation context

**Workaround**: `claude --continue` or `claude --resume` can continue recent sessions, but:
- Depends on local session storage
- Not a cross-device solution
- Not truly persistent memory - just session history replay

### Manual Maintenance Required

- Memory files must be manually updated
- No automatic learning from conversations
- Stale information accumulates without active curation
- No mechanism to detect outdated content
- Requires discipline to keep files lean and current

### No Cross-Session Learning

- Claude cannot update CLAUDE.md based on conversation insights
- No automatic pattern recognition from repeated behaviors
- Team must manually codify learnings
- Knowledge capture depends entirely on human effort

**Sources**:
- [Stop Repeating Yourself: Give Claude Code a Memory](https://www.producttalk.org/give-claude-code-a-memory/)
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- [Feature Request: Persistent Memory Between Claude Code Sessions](https://github.com/anthropics/claude-code/issues/14227)
- [Context Issues - DeepWiki](https://deepwiki.com/FlorianBruniaux/claude-code-ultimate-guide/13.1-context-issues)

---

## 5. Comparison to Serena Memory

| Feature | Native CLAUDE.md | Serena Memory |
|---------|------------------|---------------|
| **Persistence** | Files persist; sessions don't | True cross-session persistence |
| **Search** | No semantic search (full context load) | Semantic code analysis via LSP |
| **Auto-loading** | Automatic at session start | On-demand via `read_memory()` |
| **Session Continuity** | None (fresh start each time) | Checkpoint/resume across sessions |
| **Update Mechanism** | Manual file editing | `write_memory()`, `edit_memory()` tools |
| **Storage Location** | Project root (`.claude/`) | `.serena/memories/` directory |
| **Cross-Session Learning** | None | Memories persist and accumulate |
| **Token Efficiency** | All loaded upfront | Selective loading reduces waste |
| **Team Sharing** | Git-based sharing | Project-specific, can be committed |
| **Query Capability** | None | `list_memories()`, selective retrieval |
| **Compaction Survival** | Survives (loaded fresh each message) | Survives `/clear` and `/compact` |
| **IDE Integration** | None | LSP-based semantic understanding |

### Key Differentiators

**Native CLAUDE.md Advantages**:
- Zero configuration required
- Built-in to Claude Code
- Git-based team sharing workflow
- No external dependencies
- Familiar markdown format

**Serena Memory Advantages**:
- True session continuity ("continue where we left off")
- Semantic code understanding beyond text matching
- Selective memory retrieval (load what's needed)
- Active memory management (write/read/delete)
- Checkpoint/resume workflow for long tasks
- Cross-session context accumulation

**Sources**:
- [Serena MCP Server GitHub](https://github.com/oraios/serena)
- [Serena MCP Server - DeepWiki](https://deepwiki.com/FlorianBruniaux/claude-code-ultimate-guide/6.2-serena-mcp-server)
- [How Claude's Memory and MCP Work](https://www.mintlify.com/blog/how-claudes-memory-and-mcp-work)

---

## 6. Best Practices

### Keeping Files Lean

**Guiding principle**: "We need to tightly manage what we load into Claude's context. We want small, targeted files - not long, comprehensive ones."

Recommendations:
- Keep individual rule files under 500 lines
- Target 150-200 instructions maximum for reliable following
- Remove obsolete information aggressively
- Use subdirectory memories to defer loading
- Prefer specific instructions over comprehensive ones

### Organization Strategies

**By Topic (small/medium projects)**:
```
.claude/rules/
├── code-style.md
├── testing.md
├── security.md
├── api-design.md
└── deployment.md
```

**By Stack (full-stack projects)**:
```
.claude/rules/
├── frontend/
│   ├── react-patterns.md
│   └── styling.md
├── backend/
│   ├── api-design.md
│   └── database.md
└── shared/
    ├── typescript.md
    └── testing.md
```

**By Domain (large projects)**:
```
.claude/rules/
├── user-management/
├── payments/
├── analytics/
└── shared/
```

### When to Use rules/ vs Single File

**Use single CLAUDE.md when**:
- Small project (<10 key instructions)
- Single-stack codebase
- Team is small and aligned
- Instructions are universally applicable

**Use .claude/rules/ when**:
- Large project with diverse concerns
- Different rules for different file types
- Team members work on different areas
- Path-specific rules would reduce noise

### Content Guidelines

**Be specific**: "Use 2-space indentation" beats "Format code properly"

**Include**:
- Frequently used commands (build, test, lint)
- Code style preferences and naming conventions
- Important architectural patterns
- Tech stack details (especially in monorepos)
- How to verify changes

**Exclude**:
- Information already in README
- Rarely-needed reference material
- Verbose explanations (link instead)
- Historical context (use separate docs)

### Team Workflow

1. **Commit** `CLAUDE.md` and `.claude/rules/` to git
2. **Review** memory changes in PRs like code
3. **Gitignore** `CLAUDE.local.md` and `.claude/settings.local.json`
4. **Document** personal preferences separately
5. **Curate** regularly to prevent rot

**Sources**:
- [Claude Code: Best practices for agentic coding](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Writing a Good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- [Using CLAUDE.MD files: Customizing Claude Code](https://claude.com/blog/using-claude-md-files)

---

## 7. Can Native Replace Serena Memory?

### Gap Analysis

| Requirement | Native Support | Gap Severity |
|-------------|----------------|--------------|
| Static project rules | Full | None |
| Team conventions | Full | None |
| Session continuity | None | **Critical** |
| Progress checkpoints | None | **Critical** |
| Cross-session learning | None | **High** |
| Semantic code queries | None | **High** |
| Selective memory retrieval | None | **Medium** |
| Dynamic memory updates | Manual only | **Medium** |
| Long-task state preservation | None | **Critical** |

### What's Missing for Our Use Case (claude-enhanced)

Our project requires:

1. **Session Handoff**: The `/checkpoint` and `/resume` commands depend on storing session state that survives session termination. Native memory cannot do this - it's static, not dynamic.

2. **Progress Tracking**: Multi-phase init operations need to track "where we left off." Native CLAUDE.md would require manual updates after each phase.

3. **Improvement Roadmap Accumulation**: Learning from `/signal` feedback requires writing to memory. Native memory is read-only during sessions.

4. **Semantic Code Understanding**: Our init agents need to understand code structure, not just text patterns. Native memory has no semantic capabilities.

5. **Cross-Session Context**: The autonomous workflow (`/auto`) expects to build on previous session decisions. Native memory provides no mechanism for this.

### Hybrid Approach Options

**Option 1: Complement, Don't Replace**
- Use CLAUDE.md for **static** team rules (code style, conventions, commands)
- Use Serena for **dynamic** session state (checkpoints, progress, learnings)
- Native: "How we work"
- Serena: "What we're working on"

**Option 2: Tiered Memory Strategy**
```
Tier 1 (Native - Always Loaded):
  - Core principles (~/.claude/CLAUDE.md)
  - Project rules (./CLAUDE.md)
  - Current priorities (.claude/rules/)

Tier 2 (Serena - On-Demand):
  - Session state (session_handoff.md)
  - Decision history (improvement_roadmap.md)
  - Progress tracking (checkpoint files)
  - Accumulated learnings (project_overview.md)
```

**Option 3: Migration Path**
For projects without Serena:
- Start with comprehensive CLAUDE.md
- Accept session discontinuity as a limitation
- Use `claude --continue` for short-term continuity
- Document session summaries manually in CLAUDE.md

### Recommendation

**Native memory cannot replace Serena for claude-enhanced's requirements.**

The fundamental gap is **session persistence with dynamic updates**. Native memory excels at static, team-shared configuration but lacks:
- Write capability during sessions
- Session state preservation
- Semantic code understanding
- Selective retrieval to manage context

**Recommended approach**: Hybrid strategy using:
- Native CLAUDE.md for team conventions and static rules
- Serena memory for session continuity, checkpoints, and accumulated learnings
- Clear separation between "what to do" (native) and "what we've done" (Serena)

---

## Appendix: Quick Reference

### Commands

| Command | Purpose |
|---------|---------|
| `/memory` | Open memory file in editor |
| `/init` | Bootstrap CLAUDE.md for new project |
| `#` | Quick-add to memory |
| `claude --continue` | Resume most recent session |
| `claude --resume <id>` | Resume specific session |

### File Quick Reference

| File | Purpose | Git |
|------|---------|-----|
| `~/.claude/CLAUDE.md` | Global personal preferences | No |
| `./CLAUDE.md` | Team project rules | Yes |
| `./.claude/CLAUDE.md` | Alternative team location | Yes |
| `./CLAUDE.local.md` | Personal project overrides | No |
| `.claude/rules/*.md` | Modular/conditional rules | Yes |
| `.claude/settings.json` | Team settings | Yes |
| `.claude/settings.local.json` | Personal settings | No |

### Token Budget Guidelines

| Context Size | Recommendation |
|--------------|----------------|
| 0-75% | Full capabilities, normal operation |
| 75-85% | Reduce verbosity, enable efficiency mode |
| 85%+ | Essential operations only, defer complex tasks |

---

**Report prepared for**: claude-enhanced project
**Primary source**: [Claude Code Official Documentation](https://code.claude.com/docs/en/memory)
**Research method**: Web search synthesis from official docs, community guides, and GitHub issues
