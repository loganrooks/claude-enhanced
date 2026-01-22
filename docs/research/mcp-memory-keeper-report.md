# MCP Memory Keeper Research Report

**Research Date**: 2026-01-19
**Author**: Claude (Opus 4.5)
**Purpose**: Evaluate MCP Memory Keeper for Claude Code memory management

---

## 1. Overview

### What is MCP Memory Keeper?

MCP Memory Keeper is a Model Context Protocol (MCP) server designed to provide persistent context management for Claude AI coding assistants. It addresses a critical limitation in AI-assisted development: context loss during conversation window constraints (compaction).

The project's tagline is "Never lose context during compaction again!" - emphasizing its core value proposition of preserving work history, decisions, and progress across Claude Code sessions.

### Repository Information

| Property | Value |
|----------|-------|
| **Repository** | [github.com/mkreyman/mcp-memory-keeper](https://github.com/mkreyman/mcp-memory-keeper) |
| **Current Version** | v0.11.0 (latest stable) |
| **License** | MIT |
| **Language** | TypeScript |
| **Stars** | 85 |
| **Forks** | 15 |
| **Contributors** | 2 |
| **Commits** | 107 |
| **Test Coverage** | 97%+ on critical modules |
| **Activity** | Active development with Phase 4 features in progress |

### Design Philosophy

The system prioritizes:

1. **Never losing context**: Smart compaction prevents critical context loss during window constraints
2. **Developer transparency**: Clear visibility into what's cached and why
3. **Flexible organization**: Channels and categories adapt to various workflows
4. **Incremental adoption**: Teams can start with basic save/retrieve and progressively adopt advanced features

Sources:
- [GitHub - mkreyman/mcp-memory-keeper](https://github.com/mkreyman/mcp-memory-keeper)
- [MCP Memory Keeper - LobeHub](https://lobehub.com/mcp/mkreyman-mcp-memory-keeper)

---

## 2. Architecture

### SQLite-Based Storage

MCP Memory Keeper uses SQLite with Write-Ahead Logging (WAL) mode as its persistence backend:

- **Database location**: `~/mcp-data/memory-keeper/context.db`
- **WAL mode benefits**: Enables concurrent read/write access, critical for multi-session scenarios
- **Transaction handling**: Uses `BEGIN IMMEDIATE` transactions with graceful database lock handling

#### Database Schema

| Table | Purpose |
|-------|---------|
| `sessions` | User session metadata with git branch tracking |
| `context_items` | Primary storage with category, priority, channel assignment |
| `checkpoints` | State snapshots with git status preservation |
| `file_cache` | Content caching with SHA-256 hashing |
| `context_watchers` | Real-time change monitoring configuration |
| `context_changes` | Audit trail with sequence-based tracking |
| `entities/relations` | Knowledge graph storage |
| `vector_embeddings` | Semantic search indexes |

### Session Branching/Merging

The system supports advanced session workflows:

- **Branching**: Create branches to explore alternatives without losing original context
- **Merging**: Merge branches back with conflict resolution options
- **Shallow copies**: High-priority items only
- **Deep copies**: Complete context preservation

### Journaling Approach

Time-stamped journal entries with:
- Optional mood tracking
- Tag-based organization
- Timeline visualization integration
- Pattern analysis capabilities

### File Structure

```
mcp-memory-keeper/
├── src/
│   ├── index.ts              # Main MCP server (2000+ lines)
│   ├── utils/
│   │   ├── database.ts       # DatabaseManager, schema creation
│   │   ├── validation.ts     # Input sanitization
│   │   ├── git.ts            # Repository integration
│   │   ├── knowledge-graph.ts # Entity extraction
│   │   ├── vector-store.ts   # Semantic search
│   │   ├── agents.ts         # Multi-agent system
│   │   └── migrationHealthCheck.ts
│   └── repositories/
│       ├── RepositoryManager.ts
│       ├── ContextRepository.ts  # 1300+ lines
│       ├── SessionRepository.ts
│       └── CheckpointRepository.ts
└── __tests__/
    ├── security/
    ├── integration/
    └── utils/
```

### Repository Pattern

Three primary repository classes handle data operations:

- **ContextRepository**: `save()`, `queryEnhanced()`, `searchAcrossSessionsEnhanced()` with sophisticated filtering
- **SessionRepository**: Session lifecycle management with git branch detection
- **CheckpointRepository**: State snapshots with automatic git status capture

Sources:
- [DeepWiki - mkreyman/mcp-memory-keeper](https://deepwiki.com/mkreyman/mcp-memory-keeper)
- [MCPServers.org - MCP Memory Keeper](https://mcpservers.org/servers/mkreyman/mcp-memory-keeper)

---

## 3. Features

### Session Management

| Feature | Description |
|---------|-------------|
| Multi-session support | Multiple concurrent sessions with isolation |
| Channel-based organization | Auto-derived from git branches (20-char max) |
| Session branching | Explore alternatives without losing original context |
| Session merging | Conflict resolution options when merging branches |
| Git integration | Automatic branch detection for channel assignment |

### Memory Persistence

| Feature | Description |
|---------|-------------|
| Context categorization | Tasks, decisions, progress notes, general notes |
| Priority filtering | High, normal, low priority levels |
| Checkpoint system | Complete context snapshots with restore capability |
| File caching | SHA-256 hashing for change detection |
| Export/import | JSON format for portability |

### Search Capabilities

| Search Type | Description |
|-------------|-------------|
| Full-text search | Across all stored context |
| Semantic search | Natural language using vector embeddings |
| Time-based filtering | ISO 8601 date support, relative expressions ("today", "last week") |
| Regex patterns | Key-based queries with pattern matching |
| Pagination | Configurable limits with offset support |

### Compaction Handling

The system addresses context window limitations through:

1. **Smart compaction**: Prevents critical context loss during window constraints
2. **Progressive compression**: Intelligently compress old context to save space
3. **Token limit enforcement**: `calculateSafeItemCount()` ensures responses stay within limits
4. **Automatic pagination**: Warnings when results are truncated

### API Tools (30+ available)

**Core Operations**:
- `mcp_context_save` / `mcp_context_get` / `mcp_context_delete`
- `mcp_context_batch_save` / `mcp_context_batch_update` / `mcp_context_batch_delete`

**Session Management**:
- `mcp_context_session_start` / `mcp_context_session_list`
- `mcp_context_set_project_dir`

**Advanced Features**:
- `mcp_context_checkpoint` / `mcp_context_restore`
- `mcp_context_search` / `mcp_context_semantic_search`
- `mcp_context_timeline` / `mcp_context_analyze`
- `mcp_context_delegate` (multi-agent analysis)
- `mcp_context_watch` (real-time monitoring)

### Development Status

| Phase | Status | Features |
|-------|--------|----------|
| Phase 1-3 | Stable | Sessions, channels, basic operations |
| Phase 4 | In Development | Knowledge graphs, semantic search, multi-agent |
| Phase 5 | Planned | Documentation polish, cross-tool integration |

Sources:
- [GitHub - mkreyman/mcp-memory-keeper](https://github.com/mkreyman/mcp-memory-keeper)
- [MCPServers.org - MCP Memory Keeper](https://mcpservers.org/servers/mkreyman/mcp-memory-keeper)

---

## 4. Installation and Configuration

### Installation Methods

**Recommended (NPX - simplest)**:
```bash
claude mcp add memory-keeper npx mcp-memory-keeper
```
This method automatically manages dependencies and updates.

**Global npm installation**:
```bash
npm install -g mcp-memory-keeper
```

**Local build from source**:
```bash
git clone https://github.com/mkreyman/mcp-memory-keeper.git
cd mcp-memory-keeper
npm install
npm run build
```

### Configuration Options

#### Token Management

| Variable | Default | Range | Purpose |
|----------|---------|-------|---------|
| `MCP_MAX_TOKENS` | 25,000 | 1,000-100,000 | Maximum tokens in responses |
| `MCP_TOKEN_SAFETY_BUFFER` | 0.8 | 0.1-1.0 | Buffer percentage for overflow prevention |
| `MCP_MIN_ITEMS` | 1 | - | Minimum results despite limits |
| `MCP_MAX_ITEMS` | 100 | 10-1,000 | Hard ceiling on returned items |
| `MCP_CHARS_PER_TOKEN` | 3.5 | - | Token estimation ratio |

#### Storage Configuration

| Variable | Default | Purpose |
|----------|---------|---------|
| `DATA_DIR` | `~/mcp-data/memory-keeper/` | Database location |
| `MEMORY_KEEPER_INSTALL_DIR` | - | Server installation path |
| `MEMORY_KEEPER_AUTO_UPDATE` | - | Automatic version updates |

### Integration Patterns

**Project-specific** (default):
- Context isolated to individual projects
- Channels derived from git branches

**Shared team configuration**:
- Central database location
- Cross-project context sharing

**User-wide availability**:
- Single context store across all projects
- Global knowledge persistence

### Basic Usage Example

```javascript
// Save context
mcp_context_save({
  key: "project_context",
  value: "Working on authentication system...",
  category: "progress",
  priority: "high"
})

// Retrieve context
mcp_context_get({ key: "project_context" })

// Create checkpoint before major changes
mcp_context_checkpoint({
  name: "pre-refactor-checkpoint",
  description: "State before authentication refactor"
})

// Restore after context loss
mcp_context_restore({ checkpoint: "pre-refactor-checkpoint" })
```

Sources:
- [GitHub - mkreyman/mcp-memory-keeper](https://github.com/mkreyman/mcp-memory-keeper)
- [MCPServers.org - MCP Memory Keeper](https://mcpservers.org/servers/mkreyman/mcp-memory-keeper)

---

## 5. Comparison to Serena Memory

| Feature | MCP Memory Keeper | Serena Memory |
|---------|-------------------|---------------|
| **Primary Focus** | Context persistence via checkpoints | Token-efficient code navigation + memory |
| **Storage Backend** | SQLite database with WAL mode | Markdown files in `.serena/memories/` |
| **Storage Location** | `~/mcp-data/memory-keeper/` | Project-local `.serena/memories/` |
| **Memory Model** | Structured key-value with metadata | Free-form markdown documents |
| **Session Handling** | Explicit checkpoint/restore workflow | Summary-based state preservation |
| **Branching** | Session branching with merge support | Not supported |
| **Search** | Full-text + semantic (vector embeddings) | Manual file-based lookup |
| **Git Integration** | Auto-channel from branches, status capture | None (project-agnostic) |
| **Multi-Session** | Concurrent access via WAL mode | Single-session focus |
| **Token Efficiency** | Focus on persistence, not token savings | LSP-based, reduces token usage |
| **Project Scale** | Any project size | Better for larger projects |
| **Best Use Case** | Long sessions, context compaction survival | Large codebases, semantic code understanding |
| **Additional Features** | Knowledge graph, timeline, journal entries | Symbol operations, refactoring support |
| **Onboarding** | None required | Project onboarding process |
| **API Complexity** | 30+ specialized tools | Simple read/write/list/delete |

### Key Architectural Differences

**MCP Memory Keeper**:
- Centralized SQLite database with structured schema
- Rich metadata (categories, priorities, channels)
- Advanced querying (time-based, regex, semantic)
- Designed for context survival across compaction

**Serena Memory**:
- Distributed markdown files per memory item
- Human-readable storage format
- Part of larger semantic code understanding system
- Designed as auxiliary to code navigation features

### Complementary Use

The two systems can work together:

- **Serena**: Provides semantic code understanding, symbol operations, and basic session memory
- **Memory Keeper**: Adds structured context persistence, checkpoints, and advanced search

Sources:
- [GitHub - oraios/serena Discussion #297](https://github.com/oraios/serena/discussions/297)
- [GitHub - mkreyman/mcp-memory-keeper](https://github.com/mkreyman/mcp-memory-keeper)
- [Mintlify - How Claude's memory and MCP work](https://www.mintlify.com/blog/how-claudes-memory-and-mcp-work)

---

## 6. Strengths and Weaknesses

### Strengths

1. **Robust persistence**: SQLite with WAL mode provides reliable, concurrent-safe storage
2. **Rich metadata**: Categories, priorities, channels enable organized context management
3. **Checkpoint system**: Complete state snapshots with restore capability
4. **Advanced search**: Full-text, semantic, and time-based filtering
5. **Git integration**: Automatic channel derivation from branches
6. **Multi-session support**: Concurrent Claude sessions can share discoveries
7. **Comprehensive API**: 30+ tools cover diverse use cases
8. **Active development**: Regular updates, Phase 4 features in progress
9. **High test coverage**: 97%+ on critical modules
10. **Easy installation**: NPX method requires no manual configuration

### Weaknesses

1. **Server dependency**: Requires MCP server to be running; no fallback
2. **Manual checkpoint management**: Users must explicitly create/restore checkpoints
3. **Memory constrained**: Limited by available RAM
4. **Data loss risk**: Process crashes without backup could lose data
5. **Context file proliferation**: Files can accumulate and become disorganized
6. **Static documentation**: Stored content doesn't automatically update
7. **Windows registration issues**: Some users report connection problems
8. **Learning curve**: 30+ tools require understanding to use effectively
9. **No cross-project isolation**: May mix information from different projects
10. **In-development features**: Knowledge graph, semantic search not yet stable

### Best Use Cases

**Ideal for**:
- Long debugging sessions spanning multiple context windows
- Complex refactoring across multiple files
- Multi-session collaborative workflows
- Projects requiring detailed decision history
- Teams needing shared context persistence

**Less suitable for**:
- Small, quick tasks
- Projects with strict data isolation requirements
- Environments where MCP server stability is uncertain
- Users preferring implicit over explicit memory management

Sources:
- [GitHub - mkreyman/mcp-memory-keeper Issues](https://github.com/mkreyman/mcp-memory-keeper/issues)
- [DEV Community - Fixing Claude Code's Concurrent Session Problem](https://dev.to/daichikudo/fixing-claude-codes-concurrent-session-problem-implementing-memory-mcp-with-sqlite-wal-mode-o7k)
- [Medium - MCP Memory: The Missing Piece](https://medium.com/@brentwpeterson/mcp-memory-the-missing-piece-that-makes-claude-remember-your-code-89bcb13ebf64)

---

## 7. Recommendation

### Suitability Assessment for Our Use Cases

| Use Case | Suitability | Notes |
|----------|-------------|-------|
| **Session handoffs** | High | Checkpoint system directly addresses this need |
| **Project memory** | Medium | Overlaps with existing Serena memory capabilities |
| **Research artifacts** | High | Structured storage with search ideal for research notes |

### Recommendation: Complementary Addition

**For session handoffs**: MCP Memory Keeper provides superior checkpoint/restore functionality compared to Serena's summary-based approach. The explicit checkpoint system with restore keys (`authentication-service-checkpoint-20250126-143026`) enables precise session resumption.

**For project memory**: Continue using Serena memory for project-specific knowledge (architectural decisions, session summaries) as it integrates with Serena's broader semantic understanding. Memory Keeper would add structured, searchable context but introduces redundancy.

**For research artifacts**: MCP Memory Keeper's categorization, tagging, and semantic search make it excellent for storing and retrieving research findings.

### Integration Strategy

**Option A: Replace Serena Memory (Not Recommended)**
- Lose integration with Serena's code navigation
- Gain structured storage and advanced search
- High migration effort

**Option B: Complementary Use (Recommended)**
```
Serena Memory:
  - Project architecture decisions
  - Session handoff summaries
  - Code-related context

MCP Memory Keeper:
  - Research artifacts
  - Long-running task progress
  - Cross-session checkpoints
  - Multi-session shared discoveries
```

**Option C: Evaluation Period**
- Add Memory Keeper to test projects
- Use for research tasks specifically
- Evaluate overlap with Serena memory
- Decide on permanent integration after 2-4 weeks

### Installation Recommendation

If adopting Memory Keeper, use the NPX method for simplest setup:

```bash
claude mcp add memory-keeper npx mcp-memory-keeper
```

Configure for project-local storage to avoid cross-project contamination:
```bash
export DATA_DIR="./.mcp-memory-keeper/"
```

### Final Verdict

**Do NOT replace Serena** - Memory Keeper lacks code understanding (LSP integration) which is critical for autonomous development workflows.

**Consider adding Memory Keeper** as a complementary tool IF:
- Compaction survival becomes a blocking issue with current Serena setup
- Session branching/exploration is needed for parallel development paths
- Current checkpoint mechanism proves insufficient for long sessions

**Immediate Action**: None required. Continue monitoring Serena memory performance and revisit if session continuity degrades significantly.

**Future Consideration**: Re-evaluate when Memory Keeper's knowledge graph and semantic search mature (projected: v1.0).

### Assessment Summary

| Criterion | Score | Notes |
|-----------|-------|-------|
| Session persistence | 9/10 | Excellent checkpoint/restore system |
| Selective loading | 8/10 | Rich filtering, but requires explicit calls |
| Surgical edits | 7/10 | Batch operations available, more complex API |
| Compaction survival | 9/10 | Core design goal, well-implemented |
| Auto-injection | 4/10 | No automatic session-start loading |
| Cross-session learning | 6/10 | Knowledge graph in beta, requires explicit retrieval |
| Project scoping | 8/10 | Channel-based isolation works well |
| Serena compatibility | 5/10 | No code understanding, would need both |

**Overall Score**: 7/10 - Strong tool for its specific purpose, but not a Serena replacement for our use case.

---

## Sources

1. [GitHub - mkreyman/mcp-memory-keeper](https://github.com/mkreyman/mcp-memory-keeper) - Primary repository
2. [MCP Memory Keeper - LobeHub](https://lobehub.com/mcp/mkreyman-mcp-memory-keeper) - Feature overview
3. [MCPServers.org - MCP Memory Keeper](https://mcpservers.org/servers/mkreyman/mcp-memory-keeper) - Server documentation
4. [DeepWiki - mkreyman/mcp-memory-keeper](https://deepwiki.com/mkreyman/mcp-memory-keeper) - Architecture details
5. [GitHub - oraios/serena Discussion #297](https://github.com/oraios/serena/discussions/297) - Serena memory management
6. [DEV Community - Fixing Claude Code's Concurrent Session Problem](https://dev.to/daichikudo/fixing-claude-codes-concurrent-session-problem-implementing-memory-mcp-with-sqlite-wal-mode-o7k) - SQLite WAL implementation
7. [Mintlify - How Claude's memory and MCP work](https://www.mintlify.com/blog/how-claudes-memory-and-mcp-work) - Memory system comparison
8. [Medium - MCP Memory: The Missing Piece](https://medium.com/@brentwpeterson/mcp-memory-the-missing-piece-that-makes-claude-remember-your-code-89bcb13ebf64) - Practical usage
9. [AIMultiple - MCP Memory Benchmark](https://research.aimultiple.com/memory-mcp/) - Memory server benchmarks
10. [npm - mcp-memory-keeper](https://www.npmjs.com/package/mcp-memory-keeper) - Package information
