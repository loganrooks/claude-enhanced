# Claude-Mem Research Report

**Research Date**: 2026-01-19
**Author**: Claude (Opus 4.5)
**Purpose**: Comprehensive evaluation of claude-mem for Claude Code memory management

---

## 1. Overview

### What is claude-mem?

Claude-mem is a Claude Code plugin that automatically captures everything Claude does during coding sessions, compresses observations using AI (via Claude's Agent SDK), and injects relevant context back into future sessions. It provides persistent memory across sessions through a combination of SQLite storage, vector embeddings, and a 3-layer search workflow.

The plugin operates invisibly in the background, capturing tool outputs through five lifecycle hooks and compressing them into semantic observations categorized by type (decision, bugfix, feature, refactor, discovery, change).

### Who Created It?

- **Author**: Alex Newman (GitHub: [thedotmack](https://github.com/thedotmack))
- **Repository**: [github.com/thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
- **Website**: [claude-mem.ai](https://claude-mem.ai/)
- **Documentation**: [docs.claude-mem.ai](https://docs.claude-mem.ai/)

### Current Version and Maturity Level

| Metric | Value |
|--------|-------|
| Current Version | v9.0.5 |
| Release Date | January 14, 2026 |
| GitHub Stars | ~14,600 |
| Forks | ~978 |
| Total Commits | ~1,023 |
| License | AGPL-3.0 |

**Maturity Assessment**: Active development with frequent releases (multiple per week). The v9.0.0 release (January 6, 2026) introduced significant architectural changes including a modular architecture refactor and Live Context System. However, the project has numerous open issues affecting core stability (see Section 6).

### Activity Timeline

Recent releases indicate rapid iteration:
- v9.0.5 (Jan 14): Worker service cleanup, security fix
- v9.0.4 (Jan 10): Development commands distribution
- v9.0.3 (Jan 10): Hook framework JSON fixes
- v9.0.2 (Jan 10): Windows compatibility improvements
- v9.0.0 (Jan 6): Major architectural refactor

**Sources**:
- [GitHub Repository](https://github.com/thedotmack/claude-mem)
- [Releases Page](https://github.com/thedotmack/claude-mem/releases)

---

## 2. Architecture

### Storage Format

Claude-mem uses a dual-storage architecture:

| Component | Technology | Purpose |
|-----------|------------|---------|
| Primary Database | SQLite with FTS5 | Persistent storage with full-text search |
| Vector Store | ChromaDB | Semantic embeddings for hybrid search |
| Transcripts | Disk files | Full tool output preservation |

### Storage Locations

All data is stored in `~/.claude-mem/`:

```
~/.claude-mem/
├── claude-mem.db       # SQLite database
├── chroma/             # Vector embeddings
├── settings.json       # Configuration
├── logs/               # Daily log files
│   └── worker-YYYY-MM-DD.log
├── .worker.pid         # Process ID file
└── .worker.port        # Port file
```

The data directory can be overridden via environment variable:
```bash
export CLAUDE_MEM_DATA_DIR=/custom/path
```

### System Components

**Five Lifecycle Hooks**:
1. `SessionStart` - Initialize session context
2. `UserPromptSubmit` - Capture user prompts
3. `PostToolUse` - Compress tool outputs (primary capture point)
4. `Stop` - Handle interruptions
5. `SessionEnd` - Finalize session

**Worker Service**:
- Runs on port 37777 (configurable)
- Express API managed by Bun runtime
- Handles async AI processing
- Web viewer UI at `http://localhost:37777`

### Compression Mechanism

When a tool executes, claude-mem:
1. Captures the output (typically 1,000-10,000 tokens)
2. Sends to Claude Agent SDK for compression
3. Generates ~500-token semantic observation
4. Categorizes by type (decision, bugfix, feature, etc.)
5. Stores compressed observation + full transcript

**Compression Claims**:
- ~500 tokens per observation vs 1,000-10,000 raw
- ~95% token reduction in context window
- Full fidelity preserved in transcript archive

**Sources**:
- [CLAUDE.md Documentation](https://github.com/thedotmack/claude-mem/blob/main/CLAUDE.md)
- [Installation Guide](https://docs.claude-mem.ai/installation)

---

## 3. Features

### Auto-Capture Capabilities

Claude-mem captures automatically through lifecycle hooks:
- **Tool outputs**: Every tool invocation's result
- **Session metadata**: Timestamps, project context
- **User prompts**: Submitted user inputs
- **Decisions and changes**: Categorized by observation type

Context from the last 10 sessions is automatically injected at session start.

### 3-Layer Search System

The token-efficient search workflow uses progressive disclosure:

**Layer 1: Search (Index)**
- Returns compact index with IDs (~50-100 tokens/result)
- Includes titles, dates, types without full content

**Layer 2: Timeline (Context)**
- Provides chronological narrative around results
- ~100-200 tokens per observation

**Layer 3: Get Observations (Details)**
- Fetches complete observation data for specific IDs
- ~500-1,000 tokens per observation

**Token Efficiency Example**:
| Approach | Tokens Used | Relevance |
|----------|-------------|-----------|
| Traditional RAG | 20,000 | ~10% relevant |
| 3-Layer Workflow | 3,000 | ~100% relevant |

This achieves approximately **10x token savings** compared to fetching everything upfront.

### 4 MCP Tools

1. `__IMPORTANT` - Workflow documentation (always visible)
2. `search` - Query memory index with filters (query, limit, type, project, date range)
3. `timeline` - Chronological context around observations
4. `get_observations` - Fetch full details by IDs

**Search Capabilities**:
- Boolean operators (AND, OR, NOT)
- Phrase searches
- Column-specific filtering
- Hybrid search (semantic + lexical + categorical)
- Claimed 85% precision@5 vs 45% for pure vector DBs

### AI Compression

The compression system uses Claude's Agent SDK to:
- Generate semantic summaries preserving meaning
- Categorize observations automatically
- Maintain searchable metadata
- Enable context reconstruction

### Session Management

- Automatic session detection and tracking
- Last 10 sessions auto-injected at startup
- Session resume capability (v9.0.0+)
- Configurable context observation limits

### Integration with Claude Code

- Plugin marketplace installation
- Hook-based integration (5 lifecycle points)
- Worker service for async processing
- Native Claude Code plugin architecture

### Beta Features: Endless Mode

The flagship experimental feature implements "biomimetic memory architecture":

**Two-Tier Memory System**:
- **Working Memory**: Compressed observations in context window
- **Archive Memory**: Full transcripts on disk

**Performance Claims** (theoretical, not production-verified):
- ~20x more tool uses before context exhaustion
- O(N) linear scaling vs O(N²) standard
- ~95% context window reduction

**Important Caveats**:
- Adds latency (60-90s per tool for observation generation)
- Experimental status with potential bugs
- Based on simulations, not real-world production data

**Sources**:
- [Search Tools Documentation](https://docs.claude-mem.ai/usage/search-tools)
- [Beta Features](https://docs.claude-mem.ai/beta-features)

---

## 4. Installation and Configuration

### Installation Methods

**Quick Install (Recommended)**:
```bash
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
# Restart Claude Code
```

**From Source**:
```bash
git clone https://github.com/thedotmack/claude-mem.git
cd claude-mem
npm install
npm run build
npm run worker:start
```

### System Requirements

| Requirement | Version |
|-------------|---------|
| Node.js | >= 18.0.0 |
| Claude Code | Latest with plugin support |
| Bun | Auto-installed if missing |
| uv | Auto-installed for Python/Chroma |
| SQLite 3 | Bundled |

### Configuration Options

Settings stored in `~/.claude-mem/settings.json` (auto-created):

| Option | Description |
|--------|-------------|
| AI model | Model for compression |
| Worker port | Default 37777 |
| Data directory | Storage location |
| Log level | Verbosity |
| Context injection | Auto-inject settings |
| Observation limits | CLAUDE_MEM_CONTEXT_OBSERVATIONS |

### Verification

```bash
# Check hooks
cat plugin/hooks/hooks.json

# View logs
npm run worker:logs

# Test retrieval
npm run test:context

# Check worker status
npm run worker:status
```

### Hook Integration

Hooks are automatically configured during installation:
- `plugin/hooks/hooks.json` defines hook bindings
- Worker service spawned by Bun at session start
- Exit codes follow Claude Code contract (0=success, 1=non-blocking error, 2=blocking error)

**Sources**:
- [Installation Documentation](https://docs.claude-mem.ai/installation)
- [GitHub Repository](https://github.com/thedotmack/claude-mem)

---

## 5. Comparison to Serena Memory

| Feature | claude-mem | Serena Memory |
|---------|------------|---------------|
| **Auto-Capture** | Full auto-capture via 5 lifecycle hooks | Manual via write_memory tool |
| **Storage Format** | SQLite + ChromaDB vector store | Markdown files in `.serena/memories/` |
| **Search** | 3-layer progressive disclosure, hybrid semantic+lexical | File-based, agent reads relevant memories |
| **Compression** | AI-powered ~500 token summaries | No compression, full markdown |
| **Session Handling** | Automatic session tracking, last 10 injected | Manual checkpoint/resume workflow |
| **Context Injection** | Automatic at session start | Manual read_memory calls |
| **Token Efficiency** | ~10x savings via progressive disclosure | No optimization, full memory loaded |
| **Maturity** | v9.0.5, active but many open issues | Stable, part of established MCP ecosystem |
| **Dependencies** | Node.js, Bun, uv, ChromaDB | Python, language servers |
| **Ease of Setup** | 2-command install | MCP server configuration |
| **Persistence Model** | Database + vector embeddings | Plain files, git-friendly |
| **Multi-Project** | Project-scoped databases | Per-project `.serena/` directory |
| **Semantic Understanding** | Vector embeddings for search | LSP-based code understanding |
| **Memory Tools** | 4 MCP tools (search, timeline, get_observations) | 5 tools (write, read, list, delete, edit) |
| **Observation Types** | decision, bugfix, feature, refactor, discovery, change | Free-form markdown |

### Key Differences

**Philosophy**:
- claude-mem: Automatic capture with AI compression
- Serena: Manual, intentional memory with code semantics

**Strengths**:
- claude-mem: Zero-effort capture, token efficiency, hybrid search
- Serena: Git-friendly files, LSP integration, explicit control

**Trade-offs**:
- claude-mem: Higher complexity, more dependencies, less stable
- Serena: More manual effort, no auto-compression, simpler architecture

---

## 6. Limitations and Risks

### Known Critical Issues

Based on [GitHub Issues](https://github.com/thedotmack/claude-mem/issues) (as of 2026-01-19):

**Worker Service Stability**:
- Worker spawns unterminated subagents causing "zombie accumulation" (#737)
- Worker startup blocks Claude Code when initialization exceeds 15s (#729)
- Worker service fails to start automatically (#728)
- Chroma MCP stability concerns (#753)

**Session Management Problems**:
- VSCode reuses defunct session IDs triggering abort loops (#718)
- Orphaned active sessions block pending queue (#740)
- Empty prompts cause initialization crashes (#744)

**Data Integrity Issues**:
- Empty CLAUDE.md files generated across directories (#758)
- CLAUDE.md created inside .git folders causing pull failures (#734)
- v9.0.5 produces empty .mcp.json (#736)
- Vector database folder grows to 1TB+ with Docker (#730)

**Platform-Specific**:
- Windows terminal popup repeatedly with realtime hooks (#748)
- Hooks non-functional except PostToolUse (#727)

### Maturity Concerns

| Concern | Severity | Notes |
|---------|----------|-------|
| Active critical bugs | High | Multiple issues affect core functionality |
| Rapid version churn | Medium | 4 releases in one week suggests instability |
| Endless Mode theoretical | Medium | Performance claims from simulations only |
| Resource consumption | High | ChromaDB RAM usage, zombie processes reported |
| Data growth | High | 1TB+ vector folders reported |
| Windows support | Medium | Ongoing compatibility fixes |

### Migration Complexity

**From Serena to claude-mem**:
- Different storage paradigms (markdown vs database)
- No direct migration path
- Would require manual export/import
- Loss of git-friendly history

**From claude-mem to Serena**:
- Export observations to markdown manually
- Lose vector search capabilities
- Gain explicit control over memories

### Security Considerations

- AGPL-3.0 license requires source disclosure for network services
- ragtime/ directory uses PolyForm Noncommercial License
- Recent fix removed dangerous API key check (v9.0.5)
- Local-only storage (no cloud sync)

**Sources**:
- [GitHub Issues](https://github.com/thedotmack/claude-mem/issues)
- [Releases](https://github.com/thedotmack/claude-mem/releases)

---

## 7. Recommendation

### Production Readiness Assessment

**NOT RECOMMENDED for production use at this time.**

| Criterion | Assessment | Score |
|-----------|------------|-------|
| Stability | Multiple critical open issues | 3/10 |
| Maturity | Rapid iteration, unstable architecture | 4/10 |
| Documentation | Comprehensive but claims unverified | 7/10 |
| Community | Active development, responsive maintainer | 7/10 |
| Innovation | Novel 3-layer search, compression | 8/10 |
| **Overall** | **Promising but premature** | **5/10** |

### When to Consider claude-mem

**Good fit if**:
- You want zero-effort session capture
- Token efficiency is critical
- You're comfortable with experimental software
- You can tolerate occasional failures
- You need powerful search across history

**Poor fit if**:
- You need reliable production tooling
- You prefer explicit control over memories
- You value git-friendly storage
- You need minimal dependencies
- Windows is your primary platform

### Migration Path from Serena

**Recommendation: Do not migrate at this time.**

Current approach with Serena provides:
- Stable, well-tested memory management
- Git-friendly markdown storage
- Explicit control over what gets remembered
- Integration with LSP-based code understanding

If claude-mem matures (reaching v10+ with resolved critical issues), consider:
1. Running both systems in parallel initially
2. Using claude-mem for auto-capture, Serena for intentional memories
3. Evaluating data quality over 2-4 weeks
4. Gradual transition if benefits proven

### Use Cases Where claude-mem Excels (When Stable)

1. **Long-running projects**: Automatic history capture without manual effort
2. **Context-limited sessions**: 3-layer search minimizes token usage
3. **Discovery workflows**: Semantic search across all past work
4. **Team knowledge base**: Centralized observation archive (when multi-user supported)

### Recommended Action

1. **Monitor** claude-mem development (GitHub releases, issue tracker)
2. **Maintain** current Serena-based memory workflow
3. **Evaluate** claude-mem in isolated test projects when v10+ releases
4. **Consider** hybrid approach only after stability proven

---

## Appendix: Source URLs

### Primary Sources
- [GitHub Repository](https://github.com/thedotmack/claude-mem)
- [Official Documentation](https://docs.claude-mem.ai/)
- [Installation Guide](https://docs.claude-mem.ai/installation)
- [Search Tools](https://docs.claude-mem.ai/usage/search-tools)
- [Beta Features](https://docs.claude-mem.ai/beta-features)
- [Releases](https://github.com/thedotmack/claude-mem/releases)
- [Issues Tracker](https://github.com/thedotmack/claude-mem/issues)

### Comparison Sources
- [Serena MCP GitHub](https://github.com/oraios/serena)
- [Serena Documentation](https://oraios.github.io/serena/)

### Community Sources
- [awesome-claude-code listing](https://github.com/hesreallyhim/awesome-claude-code/issues/167)
- [Product Hunt](https://www.producthunt.com/products/claude-mem)
- [DeepWiki Analysis](https://deepwiki.com/thedotmack/claude-mem)

---

*Report generated: 2026-01-19*
*Next review recommended: 2026-02-19 or upon v10.0 release*
