# MCP Memory Service (doobidoo) - Research Report

**Date**: 2026-01-19
**Repository**: https://github.com/doobidoo/mcp-memory-service
**Current Version**: v8.38.1+ (as of January 2026)
**License**: Apache-2.0

---

## 1. Overview

The MCP Memory Service is a persistent context management system designed to eliminate the need to re-explain project details to AI assistants across sessions. It automatically captures project context, architecture decisions, and code patterns, making them available through semantic search.

### Core Value Proposition

- **Problem**: AI assistants forget context between sessions, requiring repeated re-explanation
- **Solution**: Automatic memory capture with semantic retrieval across 1700+ memories
- **Target Users**: Developers using Claude Desktop, VS Code, Cursor, and 13+ other AI tools

### "Dream-Inspired" Consolidation Approach

The system uses a biologically-inspired memory consolidation mechanism featuring:
- **Decay scoring**: Exponential decay calculator deprioritizes stale memories over time
- **Association discovery**: Identifies connected concepts across memories
- **Compression**: Reduces redundancy in stored information
- **Archival**: Ages out low-value entries automatically

This mimics human memory consolidation during sleep, where the brain strengthens important connections and prunes irrelevant information.

**Sources**:
- [GitHub Repository](https://github.com/doobidoo/mcp-memory-service)
- [PyPI Package](https://pypi.org/project/mcp-memory-service/)

---

## 2. Architecture

### Vector Database Storage

The service uses **SQLite-vec** with **MiniLM-L6-v2 ONNX embeddings** for local vector storage and semantic search. This provides:
- 5ms local read latency
- Zero network dependency for local operations
- Lightweight embedding model (~25MB)

### Storage Backend Options

| Backend | Read Time | Best For | Limitations |
|---------|-----------|----------|-------------|
| **Hybrid** (recommended) | ~5ms | Production with sync needs | Requires Cloudflare setup |
| **SQLite-vec** | ~5ms | Development, single-user | No cross-device sync |
| **ChromaDB** | ~15ms | Multi-client local teams | Higher memory consumption |
| **Cloudflare** | 50-500ms+ | Global distribution | Network latency, rate limits |

### Dream Consolidation Mechanism

The consolidation system operates through several components:

1. **ExponentialDecayCalculator** (`consolidation/decay.py`):
   - Generates `RelevanceScore` objects for each memory
   - Decay factor ranges 0-1 based on memory age
   - Older memories receive lower scores unless frequently accessed

2. **Association Tracking** (`consolidation/associations.py`):
   - Classifies relationships as: causes, fixes, contradicts, supports, follows, related
   - Confidence scoring (0.0-1.0) for each association
   - Enables knowledge graph visualization

3. **Consolidation Scheduler**:
   - 24/7 automatic operation via HTTP server
   - Configurable daily/weekly/monthly cycles
   - Real performance: 4-6 minutes for 2,495 memories

### Memory Type Ontology (v9.0.0+)

Formal taxonomy with 5 base types and 21 subtypes:
- **Observation**: Facts and discoveries
- **Decision**: Planning and architecture choices
- **Learning**: Insights and patterns
- **Error**: Debugging information
- **Pattern**: Recurring behaviors

### Auto-Scheduling Features

```
24/7 HTTP Server Scheduling:
- Daily consolidation: Routine cleanup
- Weekly consolidation: Association discovery
- Monthly consolidation: Deep archival and compression

Manual Triggers:
- HTTP API endpoint
- MCP tools (consolidate_memories)
- Python API direct calls
```

**Sources**:
- [Performance Optimization Wiki](https://github.com/doobidoo/mcp-memory-service/wiki/05-Performance-Optimization)
- [Development Roadmap](https://github.com/doobidoo/mcp-memory-service/wiki/13-Development-Roadmap)
- [Glama MCP Listing](https://glama.ai/mcp/servers/@doobidoo/mcp-memory-service)

---

## 3. Features

### Automatic Context Capture

- Captures code, documentation, and commit history
- Converts artifacts to vector embeddings
- Exposes retrieval APIs for context injection
- Natural language time queries ("yesterday", "last week")

### Semantic Search

- Vector similarity search with relevance scoring
- Tag-based organization with smart categorization
- Document-aware search across uploads
- 24 MCP tools (12 read-only, 9 destructive, 3 additive)

### Memory Consolidation

- Dream-inspired decay, association, compression, archival
- Relationship inference with confidence scoring
- 21,428x faster batch updates (v8.31.0)
- Global caching: 248,500x faster on cache hits

### Scheduled Operations

- Autonomous 24/7 consolidation via HTTP server
- Configurable intervals (daily/weekly/monthly)
- Background sync for hybrid backend
- Zero database locks during concurrent access

### Enterprise Features

- OAuth 2.1 Dynamic Client Registration (RFC 7591/8414)
- JWT authentication with scope validation
- Web dashboard at port 8000
- Document ingestion (PDF, TXT, MD, JSON)
- Knowledge graph visualization with D3.js

**Sources**:
- [README.md](https://github.com/doobidoo/mcp-memory-service/blob/main/README.md)
- [Wiki Home](https://github.com/doobidoo/mcp-memory-service/wiki/)

---

## 4. Installation & Configuration

### Setup Complexity

**Express Setup** (60 seconds):
```bash
pip install mcp-memory-service
python -m mcp_memory_service.scripts.installation.install --quick
```

**Standard Installation**:
```bash
pip install mcp-memory-service
```

### Dependencies

| Component | Requirement |
|-----------|-------------|
| Python | 3.10, 3.11, 3.12 (3.13 pending) |
| Core | FastAPI, SQLite with vector extensions |
| Full ML | PyTorch, sentence-transformers (7.7GB) |
| Lite | ONNX-only embeddings (805MB) |

### Configuration Options

**Environment Variables**:
```bash
# Storage backend
MCP_MEMORY_STORAGE_BACKEND=hybrid|sqlite_vec|cloudflare

# Performance tuning
MCP_MAX_RESPONSE_CHARS=50000
MCP_MEMORY_SQLITE_PRAGMAS="busy_timeout=15000,cache_size=20000"

# HTTP API
MCP_HTTP_ENABLED=true
MCP_HTTP_PORT=8000
MCP_API_KEY="your-secure-key"

# Cloudflare (if using)
CLOUDFLARE_API_TOKEN="your-token"
CLOUDFLARE_ACCOUNT_ID="your-account"
CLOUDFLARE_D1_DATABASE_ID="your-db-id"
```

**Claude Desktop Integration**:
```json
{
  "mcpServers": {
    "memory": {
      "command": "python",
      "args": ["-m", "mcp_memory_service.server"],
      "env": {
        "MCP_MEMORY_STORAGE_BACKEND": "sqlite_vec"
      }
    }
  }
}
```

### Hardware Requirements

| Level | CPU | RAM | Storage |
|-------|-----|-----|---------|
| Minimum | Dual-core | 8GB | SATA SSD |
| Recommended | Quad-core | 16GB | NVMe SSD |
| Optimal | 8+ cores | 32GB+ | NVMe Gen 3/4 |

**Note**: SSD is mandatory. HDD results in 10-50x slower operations.

### Platform Notes

- **macOS**: Use Homebrew Python (system Python lacks SQLite extensions)
- **Windows**: Task Scheduler for automatic startup
- **First run**: 1-2 minute model download (~25MB)

**Sources**:
- [PyPI Installation](https://pypi.org/project/mcp-memory-service/)
- [Performance Wiki](https://github.com/doobidoo/mcp-memory-service/wiki/05-Performance-Optimization)

---

## 5. Comparison to Serena Memory

| Feature | MCP Memory Service | Serena Memory |
|---------|-------------------|---------------|
| **Storage Model** | Vector embeddings (SQLite-vec) | Plain markdown files |
| **Search Type** | Semantic similarity search | Filename/manual lookup |
| **Consolidation** | Automatic decay, association, archival | Manual management |
| **Infrastructure** | Requires dedicated server, database | Zero infrastructure (files only) |
| **Setup Complexity** | Moderate (pip install + config) | Zero (built into Serena) |
| **Memory Size** | Can handle 1700+ memories efficiently | Practical limit ~50-100 files |
| **Cross-Session** | Automatic retrieval by relevance | Manual read_memory() calls |
| **AI Context Capture** | Automatic during interactions | Agent decides what to save |
| **Dependencies** | Python 3.10+, 800MB-7.7GB | None (Serena built-in) |
| **Multi-Device Sync** | Yes (Cloudflare backend) | Git-based (manual) |
| **Query Interface** | Natural language, temporal, tags | Direct filename access |
| **Maintenance** | Automatic consolidation | Manual cleanup |
| **Learning Curve** | Moderate | Minimal |
| **Best For** | Heavy context needs, large teams | Project-specific knowledge |

### Key Differences

**MCP Memory Service** is designed for:
- Automatic, continuous memory capture
- Semantic retrieval without knowing exact filenames
- Large-scale memory management (thousands of entries)
- Cross-device synchronization

**Serena Memory** is designed for:
- Explicit, intentional knowledge storage
- Project-specific context preservation
- Zero-overhead session handoffs
- Simple, predictable file-based storage

**Sources**:
- [Serena MCP Documentation](https://mcpservers.org/servers/oraios/serena)
- [Context7 vs Serena Comparison](https://medium.com/@bbangjoa/context7-vs-serena-mcp-strengths-weaknesses-and-which-one-id-recommend-f3142424435d)
- [Serena Deep Dive](https://skywork.ai/skypage/en/Serena-MCP-Server-A-Deep-Dive-for-AI-Engineers/1970677982547734528)

---

## 6. Complexity Analysis

### Setup Overhead

| Aspect | Complexity | Notes |
|--------|------------|-------|
| Initial Install | Low | Single pip install + config |
| Backend Configuration | Medium | Requires env vars, backend choice |
| Cloudflare Setup | High | API tokens, account IDs, database setup |
| Claude Integration | Low | JSON config addition |
| First-Time Model Download | Low | 1-2 minutes, automatic |

### Maintenance Burden

| Task | Frequency | Effort |
|------|-----------|--------|
| Consolidation Monitoring | Ongoing | Low (automated) |
| Storage Capacity Checks | Monthly | Low |
| Backend Health Monitoring | Weekly | Low-Medium |
| Cloudflare Limit Tracking | Monthly | Medium |
| Version Updates | As released | Low |

### Infrastructure Requirements

**Minimal Setup (SQLite-vec)**:
- Single machine
- 8GB RAM minimum
- SSD storage
- No external services

**Production Setup (Hybrid)**:
- Cloudflare account (free tier available)
- D1 database (10GB limit)
- Vectorize index (5M vectors limit)
- HTTP port exposure for dashboard

**Enterprise Setup**:
- OAuth 2.1 provider configuration
- JWT secret management
- Multi-client coordination
- 16-32GB RAM recommended

### Hidden Costs

1. **Storage Growth**: Vector embeddings consume ~4-8x raw text size
2. **Cloudflare Limits**: Hard caps at 10GB D1, 5M vectors
3. **Memory Overhead**: Full ML stack is 7.7GB
4. **Network Dependency**: Hybrid mode requires internet for sync

**Sources**:
- [Performance Optimization](https://github.com/doobidoo/mcp-memory-service/wiki/05-Performance-Optimization)
- [PyPI Package Details](https://pypi.org/project/mcp-memory-service/)

---

## 7. Recommendation

### Is the Complexity Justified?

**Yes, if**:
- You have 100+ memories to manage across sessions
- You need semantic search (finding by meaning, not filename)
- Multiple team members need shared context
- Cross-device synchronization is required
- You want automatic, hands-off memory management

**No, if**:
- You have fewer than 50 project-specific memories
- You can name and organize memories predictably
- Single-user, single-machine workflow
- You prefer explicit control over what gets remembered
- Infrastructure overhead is a concern

### Best Use Cases

1. **Long-running projects** with extensive history requiring semantic retrieval
2. **Team environments** needing shared context across developers
3. **Multi-project workflows** where context switching is frequent
4. **Heavy AI assistant usage** with continuous interaction patterns

### Not Ideal For

1. **Simple project handoffs** where Serena's explicit memories suffice
2. **Infrastructure-minimal environments** preferring file-based storage
3. **Deterministic retrieval** where you know exactly what memory you need
4. **Privacy-sensitive contexts** where cloud sync is problematic

### Our Fit Assessment

**For claude-enhanced specifically**: **Not recommended at this time**

Rationale:
1. **Current Serena memory works well** - We have 21+ session memories with effective handoff patterns
2. **Project is documentation-only** - Lower memory volume than code-heavy projects
3. **Explicit > Implicit** - Our workflow benefits from intentional memory creation via `write_memory()`
4. **Infrastructure overhead** - Adds complexity without clear benefit for our use case
5. **Single developer** - No team sync needs

**Potential Future Consideration**:
- If claude-enhanced grows to manage 100+ target projects
- If we need to search across deployment patterns semantically
- If multi-developer contribution becomes common

### Alternative Recommendation

Continue with **Serena Memory** for project-specific knowledge, enhanced by:
1. **Structured memory naming** conventions for easier retrieval
2. **Periodic cleanup** of stale session memories
3. **Index memory** listing all memories with descriptions

This provides 80% of the benefit with 10% of the complexity.

---

## Sources Summary

### Primary Sources
- [GitHub Repository](https://github.com/doobidoo/mcp-memory-service)
- [PyPI Package](https://pypi.org/project/mcp-memory-service/)
- [Wiki Documentation](https://github.com/doobidoo/mcp-memory-service/wiki/)
- [Performance Optimization Guide](https://github.com/doobidoo/mcp-memory-service/wiki/05-Performance-Optimization)
- [Development Roadmap](https://github.com/doobidoo/mcp-memory-service/wiki/13-Development-Roadmap)

### Secondary Sources
- [Glama MCP Listing](https://glama.ai/mcp/servers/@doobidoo/mcp-memory-service)
- [PulseMCP Server Page](https://www.pulsemcp.com/servers/doobidoo-memory-service)
- [Skywork AI Guide](https://skywork.ai/skypage/en/doobidoo-mcp-memory-service-guide-ai-engineers/1977994913645006848)

### Comparison Sources
- [Context7 vs Serena](https://medium.com/@bbangjoa/context7-vs-serena-mcp-strengths-weaknesses-and-which-one-id-recommend-f3142424435d)
- [Serena Deep Dive](https://skywork.ai/skypage/en/Serena-MCP-Server-A-Deep-Dive-for-AI-Engineers/1970677982547734528)
- [MCPServers.org Serena](https://mcpservers.org/servers/oraios/serena)
