# Claude-Mem Research Report

**Date**: 2026-01-19
**Researcher**: Claude Opus 4.5
**Purpose**: Evaluate claude-mem plugin for Claude Code memory management

---

## 1. Overview

### What is claude-mem?

Claude-mem is a Claude Code plugin that automatically captures everything Claude does during coding sessions, compresses observations using AI (via Claude's agent-sdk), and injects relevant context back into future sessions. It provides persistent memory through automatic observation capture, semantic search, and timeline-based retrieval.

### Creator & Project Details

| Attribute | Value |
|-----------|-------|
| Creator | Alex Newman (thedotmack) |
| Current Version | 9.0.5 (Jan 14, 2026) |
| GitHub Stars | 14,600+ |
| Forks | 978 |
| Total Commits | 1,023 |
| Releases | 168 |
| License | AGPL-3.0 (ragtime/ uses PolyForm Noncommercial 1.0.0) |
| Activity Level | Very High - multiple releases per week |

### Repository

- GitHub: [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
- Documentation: [docs.claude-mem.ai](https://docs.claude-mem.ai)
- Website: [claude-mem.ai](https://claude-mem.ai)

---

## 2. Architecture

### Core Components

Claude-mem operates through six key architectural components:

1. **5 Lifecycle Hooks**
   - SessionStart - initializes context injection
   - UserPromptSubmit - captures user intent
   - PostToolUse - records tool outputs
   - Stop - handles interruptions
   - SessionEnd - generates session summaries

2. **Smart Install** - Cached dependency checker (pre-hook script)

3. **Worker Service** - HTTP API on port 37,777
   - Web viewer UI
   - 10 search endpoints
   - Managed by Bun runtime

4. **SQLite Database** - Persists at `~/.claude-mem/claude-mem.db`
   - Sessions
   - Observations
   - Summaries

5. **mem-search Skill** - Natural language query interface

6. **ChromaDB Vector Database** - Hybrid semantic and keyword search

### 3-Layer Search System

The system implements progressive disclosure for token efficiency:

| Layer | Tool | Purpose | Token Cost |
|-------|------|---------|------------|
| 1 | `search` | Returns compact index with IDs | ~50-100 tokens/result |
| 2 | `timeline` | Provides chronological context | Moderate |
| 3 | `get_observations` | Fetches full details for filtered IDs | ~500-1,000 tokens |

**Result**: ~10x token savings by filtering before fetching

### AI Compression Mechanism

- Real-time observation AI watches coding sessions
- Captures decisions, bug fixes, architectural choices automatically
- Generates searchable observations with ~500 token compressed summaries
- Full tool outputs preserved in archive (transcript file) on disk
- Transforms O(N^2) context complexity to O(N) linear

### Auto-Capture vs Manual

| Mode | Behavior |
|------|----------|
| Auto-Capture | PostToolUse hook automatically records all tool outputs |
| Manual | Use `<private>` tags to exclude sensitive content |
| Search | On-demand retrieval via mem-search skill |

---

## 3. Features Comparison: claude-mem vs Serena Memory

| Feature | claude-mem | Serena Memory |
|---------|------------|---------------|
| **Session Persistence** | Automatic via hooks; context injected at SessionStart | Manual via write_memory(); requires explicit calls |
| **Selective Loading** | 3-layer progressive disclosure; search -> timeline -> full | read_memory() for specific named memories |
| **Surgical Edits** | Not supported; memories are append-only observations | edit_memory() with literal/regex modes |
| **Compaction Survival** | Endless Mode (beta) transforms context to survive compaction | N/A - Serena operates outside Claude's context |
| **Session-Start Injection** | Automatic; recent observations injected via SessionStart hook | Manual; must call read_memory() or use resume command |
| **Cross-Session Learning** | Automatic via observation capture and semantic search | Requires explicit memory creation and naming |
| **Project Scoping** | Stored in ~/.claude-mem/ (global); file-path filtering available | Stored in .serena/memories/ (project-specific) |
| **Named Memories** | Observations have IDs; no user-defined names | Yes - meaningful names like "auth_refactor_plan" |
| **Vector Search** | ChromaDB for semantic + keyword hybrid search | No vector search; exact name matching only |
| **Timeline View** | Yes - chronological context with before/after | No - memories are standalone documents |
| **Token Efficiency** | ~10x savings via progressive disclosure | Efficient via LSP indexing (different approach) |
| **Web UI** | Yes - localhost:37777 viewer | No |
| **Citation System** | Observation IDs for references | No formal citation system |
| **Delete/Cleanup** | Not emphasized; archive grows indefinitely | delete_memory() available |
| **Multi-Language Support** | N/A - session memory, not code analysis | 19+ languages via LSP |
| **Code Understanding** | None - purely session memory | Full semantic code analysis |

### Key Architectural Difference

- **claude-mem**: Observes and remembers what Claude *does* (tool usage, decisions, outcomes)
- **Serena**: Understands what the *code* is (symbols, references, structure) and stores explicit knowledge

---

## 4. Installation & Setup

### Quick Install

```bash
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
# Restart Claude Code
```

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Node.js | 18.0.0+ | Required |
| Claude Code | Latest | Plugin support required |
| Bun | Any | Auto-installed if missing |
| uv | Any | Python package manager, auto-installed |
| SQLite 3 | Any | Bundled |

### Configuration

Settings auto-generate at `~/.claude-mem/settings.json`:

```json
{
  "ai_model": "claude-3-5-sonnet-...",
  "worker_port": 37777,
  "data_dir": "~/.claude-mem",
  "context_injection": { ... },
  "log_level": "info"
}
```

**Custom Data Directory**: Set `CLAUDE_MEM_DATA_DIR` environment variable

### Verification

```bash
cat plugin/hooks/hooks.json  # Check hooks
npm run worker:logs          # View logs
npm run worker:status        # Check worker
npm run test:context         # Test retrieval
```

---

## 5. Limitations & Risks

### Maturity Level

**Status**: Production with Active Beta Channel

- Stable channel: Production-ready but rapidly evolving
- Beta channel: Experimental features (Endless Mode)
- 168 releases indicates active development but also instability

### Known Issues (January 2026)

#### Critical Bugs

| Issue | Description | Status |
|-------|-------------|--------|
| #736 | Empty `.mcp.json` causing MCP server failures | Open |
| #730 | Vector database growing to 1TB+ in Docker | Open |
| #723 | "Database not initialized" crashes on Windows 11 | Open |
| #737 | Subagents spawn but don't terminate (zombie processes) | Open |
| #740 | Orphaned sessions block pending queue | Open |

#### Worker Service Problems

- Worker startup blocks Claude Code for 15+ seconds (#729)
- Service fails to start automatically (#728)
- Most hooks non-functional except PostToolUse (which hangs) (#727)
- Connection errors to claude-mem endpoints (#724)

#### File System Issues

- CLAUDE.md files created inside `.git` directories (#734)
- Empty CLAUDE.md files generated everywhere despite disabled settings (#758, #760)

#### Platform-Specific

- Terminal windows pop up on Windows with realtime hooks (#748)
- API key precedence issues with `.env` files (#733)

### Architectural Limitations

1. **Global Storage**: `~/.claude-mem/` is not project-scoped by default
2. **No Direct Editing**: Observations are append-only; cannot modify past entries
3. **No Named Memories**: Cannot create semantic categories like "architecture_decisions"
4. **Database Growth**: No automatic cleanup; archive grows indefinitely
5. **RAM Usage**: ChromaDB vector database consumes significant memory
6. **Past Memory Leak**: Critical bug where child processes consumed 40GB+ RAM (fixed in recent version)

### Beta Feature Risks (Endless Mode)

- Not in stable release
- Still in development with potential bugs and breaking changes
- Slower than standard mode
- Based on theoretical projections, not production measurements
- Requires working database
- Less battle-tested architecture

---

## 6. Migration Path

### Can We Migrate from Serena Memories?

**Partial Migration Possible**

| Aspect | Migration Path |
|--------|----------------|
| Named memories | Would become search-findable observations, but lose semantic naming |
| Session handoffs | Natural fit - claude-mem excels at session continuity |
| Project context | Would need per-project filtering or multiple data directories |
| Architecture decisions | Can be captured but not as discrete, editable documents |

### What Would We Lose?

1. **Project-Scoped Storage**: Serena's `.serena/memories/` is per-project; claude-mem is global
2. **Surgical Edits**: Cannot use edit_memory() with literal/regex modes
3. **Named Knowledge**: "auth_refactor_plan" becomes just another observation
4. **Delete Capability**: Cannot remove outdated decisions
5. **Integration with Code Tools**: Serena memories work with find_symbol, etc.
6. **Control**: Automatic capture vs. intentional documentation

### What Would We Gain?

1. **Automatic Capture**: No need to remember to write_memory()
2. **Timeline Context**: Before/after causality tracking
3. **Semantic Search**: "What decisions affected auth?" across all sessions
4. **Token Efficiency**: 3-layer progressive disclosure
5. **Web UI**: Visual exploration at localhost:37777
6. **Citation System**: Reference specific observations by ID
7. **Cross-Session Learning**: Automatic knowledge accumulation

### Hybrid Approach Possible

Both systems can coexist:
- **Serena**: Explicit architectural knowledge, project-specific context
- **claude-mem**: Automatic session history, searchable decisions

---

## 7. Verdict

### Recommendation: Do Not Replace Serena; Consider Complementary Use

#### For claude-enhanced Project Specifically

**Not Recommended as Serena Replacement**

| Factor | Assessment |
|--------|------------|
| Project Scope | claude-enhanced needs project-specific memory (Level 1 vs Level 2 patterns) |
| Explicit Knowledge | Guides, architecture decisions need named, editable memories |
| Edit Capability | We actively use edit_memory() for roadmap updates |
| Code Integration | Serena's symbol tools integrate with memory system |
| Stability | 20+ open bugs; rapid releases introduce instability |

#### When claude-mem Makes Sense

| Use Case | Fit |
|----------|-----|
| Long exploratory sessions | Excellent |
| Teams wanting automatic history | Excellent |
| Debugging session recall | Excellent |
| Projects without existing memory system | Good |
| Simple projects needing "just memory" | Good |

#### When Serena is Better

| Use Case | Fit |
|----------|-----|
| Project-specific knowledge management | Excellent |
| Large codebases needing semantic understanding | Excellent |
| Explicit architectural documentation | Excellent |
| Memory + code analysis integration | Excellent |
| Teams wanting control over what's remembered | Excellent |

### Final Assessment

**claude-mem Score**: 7/10 for its intended purpose (automatic session memory)

**For claude-enhanced**: 4/10 fit

- Our workflow relies on explicit, editable, project-scoped memories
- The gatherer/analyst pattern benefits from intentional documentation
- Session handoff works well with Serena's checkpoint/resume pattern
- Too many open bugs for production reliance

### When to Reconsider

1. When claude-mem reaches stable 10.x with resolved issues
2. If project-scoped storage is added
3. If edit_memory equivalent is introduced
4. For new projects without existing memory infrastructure
5. If automatic capture becomes more valuable than intentional documentation

---

## Sources

- [GitHub - thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
- [Claude-Mem Documentation](https://docs.claude-mem.ai/installation)
- [Claude-Mem Beta Features](https://docs.claude-mem.ai/beta-features)
- [Claude-Mem Issues](https://github.com/thedotmack/claude-mem/issues)
- [GitHub - oraios/serena](https://github.com/oraios/serena)
- [Serena Tools Documentation](https://oraios.github.io/serena/01-about/035_tools.html)
- [Serena MCP Beginners Guide](https://smartscope.blog/en/generative-ai/claude/serena-mcp-claude-code-beginners-guide/)
- [Awesome Claude Code - claude-mem Resource](https://github.com/hesreallyhim/awesome-claude-code/issues/167)
