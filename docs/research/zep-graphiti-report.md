# Zep Graphiti MCP: Temporal Knowledge Graphs for AI Agents

**Research Report**
**Date**: 2026-01-19
**Author**: Claude (Deep Research Agent)

---

## Executive Summary

Zep Graphiti is a temporal knowledge graph framework designed for AI agent memory, offering sophisticated entity-relationship tracking with time-awareness. While powerful for enterprise applications requiring cross-session memory and complex relationship evolution, it represents significant infrastructure overhead compared to simpler file-based memory solutions like Serena. For individual developers and meta-projects like claude-enhanced, Graphiti is likely overkill unless specific requirements demand temporal relationship tracking across multiple users or sessions.

---

## 1. Overview

### What is Zep Graphiti?

Zep is a context engineering platform for AI agents, founded in 2023 and backed by Y Combinator. The platform's core technology is **Graphiti**, an open-source framework for building temporally-aware knowledge graphs specifically designed for AI agents operating in dynamic environments.

Unlike traditional Retrieval-Augmented Generation (RAG) systems that handle static documents, Graphiti continuously integrates:
- User interactions and conversational data
- Structured business data (JSON payloads)
- Unstructured text and documents
- Real-time environmental changes

**Key Innovation**: Graphiti maintains a bi-temporal data model that tracks both when events occurred and when they were ingested, enabling accurate point-in-time queries and automatic invalidation of outdated facts.

### Website and Resources

- **Main Site**: [https://www.getzep.com/](https://www.getzep.com/)
- **GitHub**: [https://github.com/getzep/graphiti](https://github.com/getzep/graphiti) (22.1k+ stars)
- **Research Paper**: [arXiv:2501.13956](https://arxiv.org/abs/2501.13956) - "Zep: A Temporal Knowledge Graph Architecture for Agent Memory"
- **Documentation**: [https://help.getzep.com/](https://help.getzep.com/)

### Target Market

**Primary Verticals**:
- Sales and marketing automation
- Customer support and service
- E-commerce personalization
- Education and tutoring
- Healthcare (HIPAA-compliant tier available)

**User Segments**:
- Developers requiring straightforward APIs and rapid deployment
- Engineering leaders seeking production-ready solutions
- Enterprise customers needing compliance (SOC 2 Type II, HIPAA)

**Notable Customers**: WebMD, Swiggy, AWS, and various AI-focused companies

---

## 2. Architecture

### Knowledge Graph Model

Graphiti represents memory as a formal graph structure:

```
G = (N, E, phi)
where:
  N = nodes (entities)
  E = edges (relationships/facts)
  phi: E -> N x N (incidence function)
```

Each edge includes explicit validity intervals:
- `t_valid`: When the fact became true
- `t_invalid`: When the fact ceased to be true (if applicable)

### Database Backends

Graphiti supports multiple graph database backends:

| Database | Version | Notes |
|----------|---------|-------|
| **Neo4j** | 5.26+ | Default option, extensive index support |
| **FalkorDB** | 1.1.2+ | Redis-based, 496x faster at P99 latency |
| **Kuzu** | 0.11.2+ | Embedded graph database |
| **Amazon Neptune** | - | Requires OpenSearch Serverless for full-text search |

**FalkorDB Performance Claims** (per FalkorDB benchmarks):
- 496x faster performance at P99 latency vs alternatives
- 6x better memory efficiency
- Sub-10ms queries for multi-agent environments

### Retrieval Architecture

Graphiti employs a hybrid search approach:

1. **Semantic Search**: Vector embeddings for similarity matching
2. **BM25 Keyword Search**: Full-text search for precise matches
3. **Graph Traversal**: Direct relationship navigation

This combination achieves:
- P95 latency under 200ms (Zep cloud)
- P95 latency of 300ms (self-hosted Graphiti)
- No LLM calls during retrieval (unlike GraphRAG)

### LLM Provider Support

- OpenAI (default)
- Azure OpenAI
- Anthropic
- Google Gemini
- Groq
- Ollama (local models via OpenAI-compatible API)

---

## 3. Features

### Cross-Session Persistence

Graphiti converts conversations into persistent knowledge graphs with:
- **Group ID Multi-tenancy**: Isolates data between users/projects
- **Durable Storage**: Backed by production-grade graph databases
- **Incremental Updates**: No batch recomputation required

### Temporal Queries

The bi-temporal model enables:
- Point-in-time queries ("What did user prefer last month?")
- Change tracking ("When did this preference change?")
- Automatic fact invalidation when relationships evolve
- Historical context retrieval for any timestamp

### Entity Relationship Management

- **Custom Entity Definitions**: Define domain-specific entities via Pydantic models
- **Automatic Entity Extraction**: LLM-powered extraction from unstructured text
- **Relationship Type Flexibility**: Define custom relationship semantics
- **Entity Resolution**: Deduplication and merging of entities across episodes

### Memory Evolution Tracking

Every fact in the graph carries metadata:
```python
{
    "valid_at": "2026-01-15T10:00:00Z",
    "invalid_at": null,  # or timestamp if superseded
    "source_episode": "episode_123",
    "confidence": 0.95
}
```

### MCP Server Capabilities

The Graphiti MCP server exposes:
- **Episode Management**: Add, retrieve, delete episodes (text/messages/JSON)
- **Entity Management**: Search and manage nodes and relationships
- **Search Capabilities**: Semantic and hybrid search for facts/summaries
- **Group Management**: Multi-user/multi-project isolation
- **Graph Maintenance**: Clear graph, rebuild indices

---

## 4. Installation and Configuration

### Infrastructure Requirements

**Minimum Requirements**:
- Python 3.10+
- Docker and Docker Compose (for default setup)
- One graph database instance
- OpenAI API key (or alternative LLM provider)

**Production Requirements**:
- Dedicated graph database cluster
- Load balancing for MCP server
- Monitoring and observability stack

### Setup Complexity

**Quick Start (Docker)**:
```bash
# Clone repository
git clone https://github.com/getzep/graphiti
cd graphiti/mcp_server

# Start with FalkorDB (default)
docker compose up

# Or with Neo4j
docker compose -f docker/docker-compose-neo4j.yml up
```

**Claude Desktop Configuration**:
```json
{
  "mcpServers": {
    "graphiti-memory": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "http://localhost:8000/mcp/"
      ]
    }
  }
}
```

Note: Claude Desktop requires `mcp-remote` gateway for HTTP transport.

### Pricing Model

**Self-Hosted (Graphiti Open Source)**:
- Apache 2.0 license
- Free to use
- You provide infrastructure

**Zep Cloud Service**:

| Plan | Cost | Credits | Features |
|------|------|---------|----------|
| **Free** | $0 | 1,000/month | Low rate limits, variable priority |
| **Flex** | $25/month | 20,000/month | Auto-topup, 60-day rollover, 5 projects |
| **Enterprise** | Contact sales | Custom | SOC 2, HIPAA, guaranteed SLAs |

**Credit Consumption**:
- 1 credit = 1 episode (up to 350 bytes)
- Larger episodes count as multiples
- Retrieval is free (no credit cost)

**Startup Program**: $2,500 credit for VC-funded startups

---

## 5. Comparison to Serena Memory

| Feature | Zep Graphiti | Serena Memory |
|---------|--------------|---------------|
| **Primary Purpose** | General-purpose temporal knowledge graph | Code-specific project memory |
| **Memory Model** | Graph with nodes, edges, temporal metadata | File-based markdown in `.serena/memories/` |
| **Infrastructure** | Requires graph database (Neo4j/FalkorDB) | Zero external dependencies |
| **Setup Complexity** | Moderate (Docker, database, config) | Minimal (automatic directory creation) |
| **Temporal Awareness** | Full bi-temporal model with validity intervals | None (simple key-value snapshots) |
| **Entity Extraction** | Automatic LLM-powered extraction | Manual (user writes memory content) |
| **Relationship Tracking** | Native graph relationships with types | Implicit via markdown links/references |
| **Cross-Session** | Yes, with group ID isolation | Yes, per-project memory files |
| **Multi-User/Tenant** | Built-in group_id support | Per-project isolation only |
| **Query Capability** | Semantic, BM25, graph traversal | Simple file read |
| **Scalability** | Production-grade, horizontal scaling | Limited to file system |
| **Cost** | Free tier limited; $25+/month for serious use | Free (open source) |
| **Best For** | Enterprise AI agents, user profiling, evolving data | Developer coding assistants, project context |

### Key Differentiators

**Graphiti Advantages**:
- Sophisticated temporal reasoning
- Automatic fact extraction and invalidation
- Production-grade multi-tenancy
- Complex relationship queries
- Enterprise compliance (SOC 2, HIPAA)

**Serena Memory Advantages**:
- Zero infrastructure overhead
- Immediate setup (no Docker, no database)
- Human-readable memory files (markdown)
- Tightly integrated with code semantics
- Free and fully open source
- Simpler mental model

---

## 6. Enterprise vs Individual Use Cases

### When Graphiti Makes Sense

**Enterprise Scenarios**:
- Customer support agents tracking evolving user preferences
- Sales assistants maintaining relationship history across touchpoints
- Healthcare applications requiring temporal patient context
- E-commerce personalization with changing user behavior
- Multi-tenant SaaS with isolated user memory

**Requirements That Justify Complexity**:
- Need to track how facts change over time
- Multiple users/tenants requiring isolation
- Production SLAs and compliance requirements
- Integration with existing enterprise data pipelines
- Complex queries across entity relationships

### When Graphiti is Overkill

**Individual Developer Scenarios**:
- Single-user coding assistants
- Project-specific context (documentation, patterns)
- Session handoff without temporal evolution
- Simple key-value memory needs
- Cost-sensitive personal projects

**Simpler Alternatives Suffice When**:
- Memory is primarily "current state" not "evolution over time"
- No need for automatic entity extraction
- Single project/user context
- File-based memory is sufficient
- Infrastructure minimization is priority

### Cost/Benefit Analysis

**For Individual Developers**:

| Factor | Graphiti | Serena/Simple Memory |
|--------|----------|----------------------|
| Setup Time | 1-2 hours | 5 minutes |
| Monthly Cost | $0-25+ | $0 |
| Infrastructure | Docker + DB + MCP | None |
| Maintenance | Database ops required | None |
| Value Add | Temporal queries, entity graph | Sufficient for most needs |

**Verdict**: For individual developers, the marginal benefit of temporal knowledge graphs rarely justifies the infrastructure complexity. File-based memory (Serena) covers 90%+ of use cases.

**For Enterprise**:

| Factor | Graphiti | File-Based Alternative |
|--------|----------|------------------------|
| Multi-tenancy | Built-in | Manual implementation |
| Compliance | SOC 2, HIPAA available | DIY |
| Scale | Horizontal scaling | Limited |
| Temporal | Native support | Not available |
| Cost | Predictable SaaS | Hidden engineering cost |

**Verdict**: For production enterprise applications with multiple users and compliance needs, Graphiti provides significant value over building from scratch.

---

## 7. Recommendation for claude-enhanced

### Our Use Case Analysis

**claude-enhanced characteristics**:
- Meta-project generating Claude Code configurations
- Single developer (individual use)
- Memory needs: session handoff, project context, improvement tracking
- No multi-tenancy requirement
- No temporal relationship tracking needed
- No compliance requirements

### Assessment

| Graphiti Capability | Our Need | Assessment |
|---------------------|----------|------------|
| Temporal knowledge graph | Low | Session handoff is snapshots, not evolution |
| Entity extraction | Low | We manually define what to remember |
| Multi-tenancy | None | Single user, single project |
| Production SLAs | None | Development/personal use |
| Complex queries | Low | Simple "what's the current state" queries |
| Infrastructure | Overhead | Adds complexity without clear benefit |

### Verdict: Not Recommended for This Project

**Rationale**:

1. **Complexity Mismatch**: Graphiti solves enterprise-scale memory problems we don't have. Our memory needs (session handoff, improvement tracking, project context) are well-served by Serena's file-based approach.

2. **Infrastructure Overhead**: Maintaining a graph database (Neo4j or FalkorDB) adds operational complexity without proportional benefit for a single-developer meta-project.

3. **Cost Considerations**: Even at $25/month (Flex tier), the cost adds up for minimal marginal value over free file-based alternatives.

4. **Temporal Overkill**: Our memories are primarily "current state" snapshots, not evolving relationship graphs. We don't need to query "what did we think about X three weeks ago."

5. **Serena Integration**: We already have Serena MCP integrated with its memory system working well for our use case.

### When to Reconsider

Graphiti would become relevant if:
- claude-enhanced evolves into a multi-user SaaS
- We need to track how project patterns evolve across many users
- Compliance requirements emerge (SOC 2, HIPAA)
- We build agents that need to reason about relationship changes over time

### Alternative Recommendation

**Continue with Serena Memory** for:
- Session handoff (`session_*.md` files)
- Project context (`project_overview.md`)
- Improvement tracking (`improvement_roadmap.md`)

**Consider lightweight enhancement**:
- Add timestamped entries to existing memories
- Create a simple `changelog.md` for tracking evolution
- Use git history for temporal reasoning when needed

This approach provides 90% of the benefit at <10% of the complexity.

---

## Sources

1. [Zep Official Website](https://www.getzep.com/)
2. [Graphiti GitHub Repository](https://github.com/getzep/graphiti)
3. [Zep: A Temporal Knowledge Graph Architecture for Agent Memory (arXiv)](https://arxiv.org/abs/2501.13956)
4. [Zep Pricing Page](https://www.getzep.com/pricing/)
5. [Knowledge Graph MCP Server Documentation](https://help.getzep.com/graphiti/getting-started/mcp-server)
6. [Graphiti: Knowledge Graph Memory for an Agentic World (Neo4j Blog)](https://neo4j.com/blog/developer/graphiti-knowledge-graph-memory/)
7. [Building Temporal Knowledge Graphs with Graphiti (FalkorDB)](https://www.falkordb.com/blog/building-temporal-knowledge-graphs-graphiti/)
8. [Graphiti + FalkorDB Integration](https://www.falkordb.com/blog/graphiti-falkordb-multi-agent-performance/)
9. [Cognee AI Memory Tools Evaluation](https://www.cognee.ai/blog/deep-dives/ai-memory-tools-evaluation)
10. [Serena MCP Server (GitHub)](https://github.com/oraios/serena)
11. [MemoryGraph vs Graphiti Comparison (DEV Community)](https://dev.to/gregory_dickson_6dd6e2b55/memorygraph-vs-graphiti-choosing-the-right-memory-for-your-ai-agent-526k)
12. [Survey of AI Agent Memory Frameworks (Graphlit)](https://www.graphlit.com/blog/survey-of-ai-agent-memory-frameworks)

---

*Report generated by Claude Deep Research Agent using WebSearch and WebFetch tools. All claims verified against source documentation as of January 2026.*
