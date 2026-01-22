# Memory Architectures for AI Coding Agents

**Research Date**: 2026-01-19
**Scope**: Production memory systems for AI coding assistants
**Focus**: MemGPT/Letta, Mem0, Claude-Flow, cognitive architectures, and practical implementations

## Executive Summary

Memory architecture has emerged as the critical differentiator for AI coding agents in 2025-2026. This research examines four major approaches: MemGPT/Letta's tiered memory with self-editing capabilities, Mem0's graph-enhanced persistence layer, Claude-Flow's SQLite-based swarm coordination, and classical cognitive architectures (SOAR, ACT-R) that inform modern designs.

Key findings:
- **Self-editing memory** (MemGPT/Letta) enables agents to autonomously manage what they remember
- **Graph-based memory** (Mem0) provides 26% accuracy improvements through relationship modeling
- **Citation-based verification** (GitHub Copilot) ensures memory validity against evolving codebases
- **Multi-agent coordination** requires fundamentally different memory structures than single-agent systems
- **Hybrid architectures** combining vector search with graph traversal outperform single-strategy approaches

For claude-enhanced, the research suggests a layered memory model with Serena as the foundation, extended by session-scoped working memory and code-aware episodic memory with source citations.

---

## MemGPT / Letta

### Tiered Memory Model

MemGPT, now productized as [Letta](https://docs.letta.com/concepts/memgpt/), introduced the "LLM Operating System" paradigm that treats memory management like a computer's virtual memory system. The architecture divides memory into two fundamental tiers:

**In-Context Memory (Main Context)**: Analogous to RAM, this tier contains everything visible in the LLM's context window. It is inherently limited by token constraints but provides immediate access. Letta implements this through "memory blocks"---persistent, structured sections that the agent actively maintains.

**Out-of-Context Memory (External Context)**: Analogous to disk storage, this tier provides theoretically unlimited storage for data requiring on-demand retrieval. It includes:
- **Archival Memory**: Long-term storage backed by vector databases (Chroma, pgvector, LanceDB)
- **Recall Memory**: Searchable conversation history for reconstructing specific interactions

### Working Memory Management

MemGPT's innovation lies in treating memory management as an LLM capability rather than an external system. The agent itself decides what to remember, forget, summarize, or retrieve through dedicated [memory-editing tools](https://docs.letta.com/advanced/memory-management/):

| Tool | Function |
|------|----------|
| `memory_replace` | Search-and-replace edits within memory blocks |
| `memory_insert` | Insert new lines into structured memory sections |
| `memory_rethink` | Complete rewrites of memory blocks |
| `archival_memory_insert` | Store information in long-term vector storage |
| `archival_memory_search` | Semantic search across archival memory |
| `conversation_search` | Query conversation history |

This self-editing capability means agents autonomously update their memory when users change preferences, learn new patterns, or need to condense information due to context pressure.

### Archival Memory

Archival memory serves as the agent's long-term knowledge store, [typically backed by vector databases](https://informationmatters.org/2025/10/memgpt-engineering-semantic-memory-through-adaptive-retention-and-context-summarization/) that enable semantic search. Unlike recall memory (raw conversation logs), archival memory contains processed, indexed information that the agent has explicitly chosen to preserve.

The architecture is pluggable---tools can be configured to connect archival memory to traditional databases, graph databases, or custom storage backends. This flexibility enables domain-specific memory implementations.

### Implementation Details

Letta's implementation extends a `BaseMemory` class with a dictionary mapping labeled sections (e.g., "human", "persona") to `MemoryModule` objects. Each module contains:
- Raw data content
- Character limits (default: 2,000 characters per section)
- Editing functions for programmatic updates

The system employs [recursive summarization](https://www.emergentmind.com/topics/memgpt-style-memory-management) when evicting messages from the context window, maintaining compressed representations for future retrieval. This approach provides an "illusion of unlimited memory" while operating within fixed context constraints.

---

## Mem0

### Architecture

[Mem0](https://mem0.ai/) operates as a memory orchestration layer between AI agents and storage systems, providing a unified API for multiple memory types. Unlike MemGPT's agent-centric approach, Mem0 focuses on infrastructure-level memory management that multiple agents can share.

The system supports three memory scopes:
- **User Memory**: Persists across all conversations with a specific user
- **Session Memory**: Tracks context within a single conversation
- **Agent Memory**: Stores information specific to an AI agent instance

### Persistence Strategy

Mem0's core innovation is its [dual-store architecture](https://aws.amazon.com/blogs/database/build-persistent-memory-for-agentic-ai-applications-with-mem0-open-source-amazon-elasticache-for-valkey-and-amazon-neptune-analytics/):

**Vector Store (ElastiCache for Valkey/Qdrant/Chroma)**: Handles semantic memory retrieval through high-dimensional embeddings. Enables finding relevant memories based on meaning rather than exact keyword matches.

**Graph Store (Neptune Analytics/Neo4j)**: Captures relational structures between conversational elements. Enables multi-hop reasoning across connected memories through relationship path traversal.

The hybrid approach combines the strengths of both: vector similarity for broad semantic matching and graph traversal for structured relationship reasoning.

### Retrieval Mechanisms

Mem0's retrieval system operates through three phases:

1. **Extraction**: LLMs convert conversation messages into entities and relation triplets
2. **Update**: Conflict detection identifies overlapping or contradictory information; an update resolver decides whether to add, merge, invalidate, or skip elements
3. **Retrieval**: Hybrid queries combine vector similarity search with graph subgraph retrieval

The [graph-enhanced variant (Mem0^g)](https://arxiv.org/abs/2504.19413) explicitly models temporal relationships and enables complex multi-hop queries that pure vector search cannot handle efficiently.

### Performance Benchmarks

Mem0's production metrics demonstrate significant improvements:

| Metric | Improvement |
|--------|-------------|
| Accuracy (LLM-as-a-Judge) | +26% vs OpenAI |
| p95 Latency | -91% reduction |
| Token Cost | -90% savings |
| Graph Variant Accuracy | +2% over base |

End-to-end response times: 0.71s median, 1.44s p95 for base Mem0; 1.09s median, 2.59s p95 for graph variant. These numbers demonstrate that structured memory can be both accurate and fast at scale.

---

## Claude-Flow

### Architecture

[Claude-Flow](https://github.com/ruvnet/claude-flow) represents a different paradigm: memory as the coordination substrate for multi-agent swarms. The system uses SQLite stored at `.swarm/memory.db` with [12 specialized tables](https://github.com/ruvnet/claude-flow/wiki/Memory-System) designed for specific memory operations:

**Primary Storage**:
- `memory_store`: Key-value pairs with namespace support and TTL
- `sessions`: Cross-session persistence with expiration handling
- `agents`: Agent registry with capabilities and swarm membership
- `tasks`: Task tracking with dependency management

**Coordination**:
- `agent_memory`: Individual agent state isolation
- `shared_state`: Versioned cross-agent communication
- `swarm_topology`: Network topology and inter-agent relationships
- `consensus_state`: Distributed agreement tracking

**Intelligence**:
- `patterns`: Learned patterns with confidence scoring
- `events`: Audit trails with timestamps
- `workflow_state`: Checkpoint-based recovery
- `performance_metrics`: Optimization data

### Memory Patterns

Claude-Flow implements several coordination patterns critical for multi-agent systems:

**Hierarchical Coordination**: A queen agent maintains global memory while worker agents keep local memories. The orchestrator's memory holds high-level team context; specialist agents record task execution details.

**Shared State Versioning**: Updates to `shared_state` include version tracking, enabling conflict detection and resolution when multiple agents modify the same data.

**Pattern Learning**: The `patterns` table stores successful solutions with confidence metrics and usage counts. Agents apply learned patterns from historical operations, creating an evolving procedural knowledge base.

**Consensus Building**: The `consensus_state` table implements proposer-acceptor models for distributed agreement, critical for coordinating agent actions that require synchronization.

The system achieves microsecond-level query performance through optimized indexing and WAL mode for concurrent reads.

---

## Cognitive Architecture Influences

### SOAR

[Soar](https://arxiv.org/pdf/2205.03854) provides a theoretical foundation for agent memory through its modular architecture:

**Working Memory (WM)**: Maintains situational awareness including perceptions, goals, and reasoning states. Corresponds to in-context memory in LLM agents.

**Long-Term Memories**:
- **Procedural Memory**: Production rules encoding "if-then" knowledge for behavior
- **Semantic Memory**: Facts about the world and the agent
- **Episodic Memory**: Memories of specific experiences with temporal grounding

Soar's key insight is the separation between agent data (facts, goals) and metadata (architectural information for retrievals, decision-making, and learning). This "wall" between data and metadata ensures agents cannot accidentally corrupt their own cognitive mechanisms.

### ACT-R

[ACT-R](https://arxiv.org/abs/2201.09305) emphasizes the distinction between:
- **Declarative Memory**: Factual knowledge accessible through content-addressed retrieval
- **Procedural Memory**: Production rules that fire based on working memory contents

ACT-R's activation-based retrieval mechanism---where memories have varying accessibility based on recency and frequency of use---directly influences modern memory decay and relevance scoring systems.

### Relevance to AI Agents

Recent research (2025) has focused on integrating cognitive architectures with LLMs:

- [Ganeriwala et al. (2025)](https://soar.eecs.umich.edu/home/Publications/) explored LLM translation for prompt-enhanced ACT-R and Soar models
- [Wray, Kirk, & Laird (2025)](https://soar.eecs.umich.edu/home/Publications/) published "Applying Cognitive Design Patterns to General LLM Agents"

The cognitive architecture perspective suggests that AI agents need distinct memory systems for different cognitive functions, not a single unified store. This principle underlies the multi-memory approaches in MemGPT, Mem0, and Claude-Flow.

---

## Memory Types for Coding Agents

### Episodic Memory (Past Sessions, Actions)

Episodic memory captures [time-stamped events and temporally grounded interactions](https://medium.com/womenintechnology/semantic-vs-episodic-vs-procedural-memory-in-ai-agents-and-why-you-need-all-three-8479cd1c7ba6). For coding agents, this includes:

- **Session histories**: What files were modified, what errors occurred, what solutions worked
- **User interactions**: Questions asked, preferences expressed, feedback given
- **Decision traces**: Why certain architectural choices were made

GitHub Copilot's [citation-based memory](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/) exemplifies code-aware episodic memory: memories include references to specific code locations that support each fact. When retrieving memories, the system verifies citations in real-time against the current branch, ensuring information remains valid despite code evolution.

**Implementation Pattern**: Store episodes with:
- Timestamp and session identifier
- Actor (user, agent, or system)
- Action type and details
- Outcome and any feedback
- Code citations (file:line references)

### Semantic Memory (Learned Facts, Patterns)

Semantic memory holds abstract knowledge independent of when it was learned:

- **Codebase facts**: "The project uses TypeScript", "Authentication is handled by auth-service"
- **User preferences**: "User prefers async/await over promises", "User dislikes inline comments"
- **Domain knowledge**: API patterns, framework conventions, architectural styles

Unlike episodic memory, semantic facts are extracted and deduplicated. When a user expresses a preference multiple times, it should consolidate into a single semantic fact with high confidence rather than multiple episodic records.

**Implementation Pattern**: Store semantic facts with:
- Fact content (natural language or structured)
- Confidence score (updated with corroborating evidence)
- Source citations (which episodes derived this fact)
- Last validation timestamp

### Procedural Memory (How to Do Things)

Procedural memory encodes [learned skills and adaptations](https://arxiv.org/html/2508.06433v2) as executable knowledge:

- **Workflow patterns**: How to set up a new service, how to add a database migration
- **Tool usage**: Preferred testing commands, deployment procedures
- **Error resolution**: Successful fixes for common issues

For coding agents, procedural memory often manifests as:
- Few-shot examples of successful completions
- Prompt templates for recurring tasks
- Decision trees for debugging workflows

[LEGOMem (2025)](https://arxiv.org/html/2508.06433v2) proposes modular procedural memory that can be composed and adapted, treating procedures as reusable building blocks.

**Implementation Pattern**: Store procedures with:
- Trigger conditions (when to apply)
- Action sequence (steps to execute)
- Success criteria (how to know it worked)
- Adaptation history (how it evolved from experience)

---

## Multi-Agent Memory Coordination

Multi-agent systems require [fundamentally different memory structures](https://www.mongodb.com/company/blog/technical/why-multi-agent-systems-need-memory-engineering) than single-agent systems:

### Memory Placement Patterns

**Per-Agent Memory**: Each agent maintains a private memory store. Suitable for specialized agents with distinct domains but creates information silos.

**Orchestrator-Level Memory**: A central coordinator acts as the memory hub. The orchestrator maintains global context while workers handle local task details. This is Claude-Flow's primary pattern.

**Shared Memory Pool**: A common repository accessible by all agents with access control. Enables collective intelligence but requires synchronization and conflict resolution.

### Coordination Challenges

Anthropic's multi-agent research revealed coordination failures like [spawning excessive subagents and overwhelming each other with updates](https://www.mongodb.com/company/blog/technical/why-multi-agent-systems-need-memory-engineering). Proper memory engineering addresses:

- **Information asymmetry**: Different agents have different knowledge and permissions
- **Consistency**: Ensuring agents have coherent views of shared state
- **Synchronization**: Coordinating memory updates across distributed agents
- **Cross-agent learning**: Enabling knowledge transfer between specialized agents

### Emerging Patterns

[Collaborative Memory frameworks](https://arxiv.org/html/2505.18279v1) address multi-user, multi-agent environments with:
- **Private memory**: Visible only to originating user/agent
- **Shared memory**: Selectively shared with access controls
- **Dynamic permissions**: Access rights that evolve over time

[Environmental traces](https://arxiv.org/html/2512.10166v1) provide an alternative coordination mechanism: agents deposit persistent markers in the environment that other agents can interpret, creating spatially distributed collective memory without centralized control.

---

## Comparison Table

| System | Persistence | Retrieval | Compression | Code-Aware | Multi-Agent |
|--------|-------------|-----------|-------------|------------|-------------|
| **MemGPT/Letta** | Vector DB (Chroma, pgvector) | Semantic search + self-directed | Recursive summarization | No native support | Single-agent focused |
| **Mem0** | Vector + Graph hybrid | Hybrid vector/graph queries | Conflict-aware consolidation | No native support | Multi-scope (user/session/agent) |
| **Claude-Flow** | SQLite | Pattern matching + SQL | N/A | No native support | Full swarm coordination |
| **GitHub Copilot** | Custom with citations | Citation-verified retrieval | N/A | Yes (file:line refs) | Cross-agent knowledge sharing |
| **SOAR/ACT-R** | Procedural + Semantic + Episodic | Activation-based | N/A | N/A (theoretical) | N/A |
| **Serena MCP** | Markdown files | Pattern search | N/A | Symbol-aware | Single-project focused |

### Key Trade-offs

**Vector-only (MemGPT)**: Fast semantic search but loses relational structure. Best for broad similarity matching.

**Graph-only**: Preserves relationships but slower for large-scale similarity. Best for complex multi-hop reasoning.

**Hybrid (Mem0)**: Combines both at cost of complexity. Best for production systems needing both capabilities.

**Citation-based (Copilot)**: Lightweight storage but requires runtime verification. Best for rapidly evolving codebases.

**SQLite (Claude-Flow)**: ACID compliance and microsecond queries. Best for multi-agent coordination with structured data.

---

## Implications for claude-enhanced Template

Based on this research, the claude-enhanced template should evolve its memory architecture along these dimensions:

### 1. Leverage Serena as Foundation

Serena MCP already provides project memory through markdown files with pattern search. This aligns with the semantic memory tier. Enhancements should build on this foundation rather than replace it:

```
Serena Memories (Semantic Layer)
├── project_overview.md     → Project facts
├── improvement_roadmap.md  → Procedural patterns
├── session_handoff.md      → Cross-session episodic context
└── research_findings_*.md  → Domain knowledge
```

### 2. Add Code-Aware Episodic Memory

GitHub Copilot's citation-based approach is particularly relevant for coding agents. Each memory should include:
- Source file references (verified at retrieval time)
- Git commit context (branch, SHA when learned)
- Confidence decay based on code changes

This prevents stale memories from misguiding the agent when code evolves.

### 3. Implement Session-Scoped Working Memory

MemGPT's self-editing memory blocks provide a model for active context management:
- **Core context**: Always-visible project facts and user preferences
- **Task context**: Current goals, progress, blockers (maps to TodoWrite)
- **Scratchpad**: Temporary reasoning state (maps to think_about_* tools)

### 4. Consider Multi-Agent Coordination Patterns

If claude-enhanced supports spawning sub-agents (gatherer agents, reviewers), memory coordination becomes critical:
- Shared state for cross-agent knowledge (project facts)
- Private memory for agent-specific context (task details)
- Consensus patterns for conflicting information

### 5. Implement Memory Lifecycle Management

Modern systems implement:
- **TTL/expiration**: Automatic cleanup of stale session data
- **Confidence decay**: Reduce weight of unverified old memories
- **Conflict resolution**: Handle contradictory information explicitly
- **Citation verification**: Validate code references before using memories

### 6. Recommended Memory Schema

```markdown
## Memory Types for claude-enhanced

### Semantic (Serena memories)
- Project structure and conventions
- User preferences and coding style
- Learned patterns from feedback

### Episodic (New: session_episodes/)
- Session summaries with outcomes
- Code citations for key decisions
- Feedback traces (signal captures)

### Procedural (Existing: commands/, agents/)
- Command definitions as executable procedures
- Agent prompts as behavioral patterns
- Workflow templates for common tasks

### Working (Transient)
- TodoWrite state (current task context)
- think_about_* outputs (reasoning traces)
- Active file context (recently read/edited)
```

### 7. Implementation Priority

1. **P0**: Code-aware episodic memory with citations (prevents stale knowledge)
2. **P1**: Session summaries with outcome tracking (enables learning)
3. **P2**: Confidence scoring for memories (enables prioritization)
4. **P3**: Multi-agent memory coordination (enables swarm capabilities)

The research demonstrates that memory architecture is not a solved problem---active development continues across industry and academia. The claude-enhanced template should adopt proven patterns (Serena's markdown memories, citation-based verification) while remaining adaptable to emerging approaches (graph-based memory, hybrid retrieval).

---

## Sources

- [Letta Documentation - MemGPT Concepts](https://docs.letta.com/concepts/memgpt/)
- [Letta Documentation - Memory Management](https://docs.letta.com/advanced/memory-management/)
- [Mem0 Research Paper](https://arxiv.org/abs/2504.19413)
- [AWS - Building Persistent Memory with Mem0](https://aws.amazon.com/blogs/database/build-persistent-memory-for-agentic-ai-applications-with-mem0-open-source-amazon-elasticache-for-valkey-and-amazon-neptone-analytics/)
- [Claude-Flow Memory System Wiki](https://github.com/ruvnet/claude-flow/wiki/Memory-System)
- [GitHub Blog - Building Agentic Memory for Copilot](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)
- [Soar Cognitive Architecture Paper](https://arxiv.org/pdf/2205.03854)
- [ACT-R and Soar Comparison](https://arxiv.org/abs/2201.09305)
- [Memory Types in AI Agents - Medium](https://medium.com/womenintechnology/semantic-vs-episodic-vs-procedural-memory-in-ai-agents-and-why-you-need-all-three-8479cd1c7ba6)
- [Procedural Memory for Agents](https://arxiv.org/html/2508.06433v2)
- [Multi-Agent Memory Systems](https://www.mongodb.com/company/blog/technical/why-multi-agent-systems-need-memory-engineering)
- [Collaborative Memory Framework](https://arxiv.org/html/2505.18279v1)
- [Emergent Collective Memory](https://arxiv.org/html/2512.10166v1)
