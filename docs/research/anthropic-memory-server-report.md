# Anthropic Knowledge Graph Memory MCP Server

**Research Report** | Date: 2026-01-19

---

## 1. Overview

The **Knowledge Graph Memory Server** is an official, open-source MCP (Model Context Protocol) server provided by Anthropic. Its purpose is to give AI models persistent memory by storing information in a local file structured as a knowledge graph.

### Key Details

| Attribute | Value |
|-----------|-------|
| Repository | [github.com/modelcontextprotocol/servers/tree/main/src/memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) |
| NPM Package | `@modelcontextprotocol/server-memory` |
| License | MIT License |
| Storage Format | JSONL (JSON Lines) |
| Default File | `memory.jsonl` |

### Design Philosophy

Unlike simple chat logs or unstructured text summaries, the Knowledge Graph Memory Server stores information as **interconnected facts** that can be queried, reasoned about, and updated over time. This enables:

- Structured relational queries (e.g., "Who works on Python projects?")
- Precise entity-relationship modeling
- Full local control over data storage
- Session-persistent memory across conversations

The approach differs fundamentally from ChatGPT's built-in memory, which uses unstructured text summaries rather than a queryable graph structure.

**Sources:**
- [Knowledge Graph Memory Server README](https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md)
- [Skywork Deep Dive](https://skywork.ai/skypage/en/anthropics-knowledge-graph-memory/1977576322715676672)

---

## 2. Architecture

### Entity-Relation-Observation Model

The system organizes data into three fundamental components:

```
+-------------+          +-------------+          +-------------+
|   Entity    |--------->|  Relation   |--------->|   Entity    |
|  (Node)     |          | (Edge)      |          |  (Node)     |
+-------------+          +-------------+          +-------------+
      |
      v
+-------------+
| Observations|
| (Facts)     |
+-------------+
```

### Entities

Entities are the primary **nodes** in the knowledge graph. Each entity has:

| Attribute | Description | Example |
|-----------|-------------|---------|
| `name` | Unique identifier | `"John_Smith"` |
| `entityType` | Classification category | `"person"`, `"organization"`, `"event"` |
| `observations` | List of attached facts | `["Speaks fluent Spanish", "Lives in Seattle"]` |

**Example Entity:**
```json
{
  "name": "John_Smith",
  "entityType": "person",
  "observations": ["Speaks fluent Spanish", "Works remotely"]
}
```

### Relations

Relations define **directed connections** between entities. They are always stored in active voice.

| Attribute | Description | Example |
|-----------|-------------|---------|
| `from` | Source entity name | `"John_Smith"` |
| `to` | Target entity name | `"Anthropic"` |
| `relationType` | Connection type | `"works_at"` |

**Example Relation:**
```json
{
  "from": "John_Smith",
  "to": "Anthropic",
  "relationType": "works_at"
}
```

### Observations

Observations are **discrete, atomic facts** attached to entities. Key characteristics:

- Stored as individual strings
- Should be atomic (one fact per observation)
- Can be independently added or removed
- Enable granular information management

**Best Practice:** Keep observations focused and specific rather than combining multiple facts into single strings.

### Storage Format and Location

- **Format:** JSONL (JSON Lines) - one JSON object per line
- **Default Location:** `memory.jsonl` in the server directory
- **Custom Location:** Set via `MEMORY_FILE_PATH` environment variable
- **Docker Volume:** `claude-memory:/app/dist` when using Docker

**Sources:**
- [Knowledge Graph Memory Server README](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)
- [PulseMCP Server Documentation](https://www.pulsemcp.com/servers/modelcontextprotocol-knowledge-graph-memory)

---

## 3. Features

### Available Tools

The server exposes nine tools for knowledge graph manipulation:

#### Create Operations

| Tool | Purpose | Input | Behavior |
|------|---------|-------|----------|
| `create_entities` | Add new graph nodes | Array of entities with name, entityType, observations | Silently ignores duplicates |
| `create_relations` | Establish connections | Array of relations with from, to, relationType | Skips duplicate relationships |
| `add_observations` | Append facts to entities | Entity name + new observations | **Fails if entity doesn't exist** |

#### Delete Operations

| Tool | Purpose | Behavior |
|------|---------|----------|
| `delete_entities` | Remove nodes | Cascading deletion of associated relations |
| `delete_observations` | Remove specific facts | Silent if observation doesn't exist |
| `delete_relations` | Remove connections | Silent if relation doesn't exist |

#### Query Operations

| Tool | Purpose | Returns |
|------|---------|---------|
| `read_graph` | Retrieve complete knowledge graph | All entities and relations |
| `search_nodes` | Query by name, type, or observation content | Matching entities and their connections |
| `open_nodes` | Fetch specific entities by name | Requested entities and relations between them |

### Tool Usage Examples

**Creating an entity with observations:**
```json
{
  "tool": "create_entities",
  "input": {
    "entities": [
      {
        "name": "ProjectAlpha",
        "entityType": "project",
        "observations": ["Uses Python 3.11", "Deployed on AWS"]
      }
    ]
  }
}
```

**Searching for related information:**
```json
{
  "tool": "search_nodes",
  "input": {
    "query": "Python"
  }
}
```

**Sources:**
- [Knowledge Graph Memory Server README](https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md)
- [Playbooks.com Server Documentation](https://playbooks.com/mcp/modelcontextprotocol-knowledge-graph-memory)

---

## 4. Installation and Configuration

### NPX Installation (Recommended)

**Claude Desktop Configuration** (`~/.config/claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

**With Custom Storage Path:**
```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"],
      "env": {
        "MEMORY_FILE_PATH": "/path/to/custom/memory.jsonl"
      }
    }
  }
}
```

### Docker Installation

```json
{
  "mcpServers": {
    "memory": {
      "command": "docker",
      "args": ["run", "-i", "-v", "claude-memory:/app/dist", "--rm", "mcp/memory"]
    }
  }
}
```

**Building Docker Image:**
```bash
docker build -t mcp/memory -f src/memory/Dockerfile .
```

### VS Code Configuration

**User-level** (`~/.vscode/mcp.json`) or **Workspace-level** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

### Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `MEMORY_FILE_PATH` | Custom storage location | `memory.jsonl` in server directory |

### Recommended System Prompt

Anthropic suggests a system prompt pattern for effective memory usage:

1. **Retrieve memories** before responding to queries
2. **Identify users** proactively (default: `default_user`)
3. **Categorize new information** across five dimensions:
   - Identity details (name, background)
   - Behavioral patterns (habits, routines)
   - Communication preferences (style, tone)
   - Objectives (goals, projects)
   - Relationships (professional, personal)
4. **Update the graph** with discovered entities and observations

**Sources:**
- [Knowledge Graph Memory Server README](https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md)
- [MCP Index Documentation](https://mcpindex.net/en/mcpserver/modelcontextprotocol-server-memory)

---

## 5. Comparison to Serena Memory

| Feature | Anthropic Memory Server | Serena Memory |
|---------|------------------------|---------------|
| **Storage Model** | Knowledge graph (entities, relations, observations) | File-based (markdown files) |
| **Storage Location** | Single JSONL file (`memory.jsonl`) | Directory structure (`.serena/memories/`) |
| **Storage Format** | JSONL (machine-optimized) | Markdown (human-readable) |
| **Query Capability** | Semantic search across names, types, observations | File listing + content reading |
| **Relationship Modeling** | First-class relations between entities | Implicit (within file content) |
| **Session Handling** | Cross-session via persistent file | Cross-session via memory files |
| **Edit Granularity** | Atomic observation-level | File-level or regex patterns |
| **Primary Use Case** | User/entity memory across conversations | Project context and code understanding |
| **Indexing** | Automatic graph indexing | Project onboarding analysis |

### Serena Memory Tools

| Tool | Purpose |
|------|---------|
| `write_memory` | Create named memory files (markdown) |
| `read_memory` | Retrieve memory content |
| `list_memories` | Show available memories |
| `edit_memory` | Modify existing memories (literal or regex) |
| `delete_memory` | Remove memory files |

### Key Differences

**Graph vs File-Based:**
- Anthropic: Structured graph enables relational queries ("Who works at Anthropic?")
- Serena: Freeform markdown enables rich context documentation

**Search Capabilities:**
- Anthropic: Built-in semantic search across entity attributes
- Serena: File-based selection; content search via external tools

**Session Handling:**
- Anthropic: Designed for conversational memory across chat sessions
- Serena: Designed for development session continuity and project understanding

**Sources:**
- [Serena GitHub Repository](https://github.com/oraios/serena)
- [Glama Serena write_memory Documentation](https://glama.ai/mcp/servers/@oraios/serena/tools/write_memory)
- [Serena Deep Dive](https://skywork.ai/skypage/en/Serena-MCP-Server-A-Deep-Dive-for-AI-Engineers/1970677982547734528)

---

## 6. Use Cases

### When to Use Knowledge Graphs

**Ideal Scenarios:**

1. **User Profile Memory**
   - Tracking preferences, background, communication style
   - Building long-term user relationships
   - Personalizing responses across sessions

2. **Multi-Entity Relationship Modeling**
   - Organization hierarchies (who reports to whom)
   - Project dependencies (what depends on what)
   - Social networks (who knows whom)

3. **Fact Accumulation Over Time**
   - Learning user preferences incrementally
   - Building domain knowledge bases
   - Tracking entity state changes

4. **Complex Relational Queries**
   - "Find all people who work on Python projects"
   - "What projects does the engineering team own?"
   - "How is this entity connected to that one?"

**Real-World Adoption:**
Block's "Goose" AI agent reportedly reduced task completion time by up to 75% using knowledge graph memory for codebase understanding.

### When NOT to Use (May Be Overkill)

**Less Suitable Scenarios:**

1. **Code-Focused Projects**
   - Code context better served by file-based memory
   - Symbol relationships handled by LSP/semantic tools
   - Project structure already in filesystem

2. **Simple Session State**
   - Basic "remember this for later" needs
   - Single-purpose memory without relations
   - Short-term context that doesn't persist

3. **Document-Centric Memory**
   - Rich narrative context (meeting notes, decisions)
   - Markdown-friendly content (README-style)
   - Human-readable memory requirements

4. **High-Velocity Updates**
   - Frequently changing state
   - Bulk operations on many entities
   - Real-time synchronization needs

### Best Fit Scenarios

| Scenario | Recommended Memory |
|----------|-------------------|
| Personal assistant remembering user | Anthropic Knowledge Graph |
| Code project context | Serena Memory |
| Team/organization modeling | Anthropic Knowledge Graph |
| Session handoff documentation | Serena Memory |
| Multi-hop relationship queries | Anthropic Knowledge Graph |
| Rich narrative context | Serena Memory |
| Incremental fact accumulation | Anthropic Knowledge Graph |
| Project configuration/setup docs | Serena Memory |

**Sources:**
- [Letta Memory Benchmarking](https://www.letta.com/blog/benchmarking-ai-agent-memory)
- [Graphlit AI Agent Memory Survey](https://www.graphlit.com/blog/survey-of-ai-agent-memory-frameworks)
- [Skywork Knowledge Graph Deep Dive](https://skywork.ai/skypage/en/anthropics-knowledge-graph-memory/1977576322715676672)

---

## 7. Recommendation

### Suitability for claude-enhanced

**Assessment: Not recommended as primary memory system**

The claude-enhanced project is a code-focused meta-project (template generator) where:

1. **Memory needs are project-centric**, not user-centric
2. **Session continuity** requires rich narrative context (handoff notes, progress summaries)
3. **Relationships** are between code concepts, not named entities
4. **Human readability** of memory files aids debugging and manual review

### Complexity vs Benefit Analysis

| Factor | Knowledge Graph | Serena Memory | Winner for claude-enhanced |
|--------|----------------|---------------|---------------------------|
| Setup Complexity | Low (NPX) | Already configured | Serena (no change needed) |
| Learning Curve | New paradigm (entities/relations) | Familiar (markdown files) | Serena |
| Query Power | High (semantic graph search) | Medium (file-based) | Knowledge Graph |
| Code Context Fit | Low (designed for user memory) | High (designed for projects) | Serena |
| Human Review | Low (JSONL format) | High (markdown) | Serena |
| Integration Effort | Would need migration | Already integrated | Serena |

### Key Research Insight

According to [Letta's benchmarking research](https://www.letta.com/blog/benchmarking-ai-agent-memory):

> "Agents today are highly effective at using tools, especially those likely to have been in their training data (such as filesystem operations). As a result, specialized memory tools that may have originally been designed for single-hop retrieval are less effective than simply allowing the agent to autonomously search through data with iterative querying."

Their filesystem-based approach achieved **74.0% accuracy** on the LoCoMo benchmark, outperforming Mem0's graph-based approach at **68.5%**.

### Recommendation Summary

| Consideration | Verdict |
|---------------|---------|
| **Add to claude-enhanced?** | No - Serena memory better fits project needs |
| **Worth knowing about?** | Yes - valuable for user-centric applications |
| **Future consideration?** | If building personal assistant features |
| **Alternative use?** | Could complement Serena for user preference tracking |

### When to Reconsider

Consider adopting Anthropic's Knowledge Graph Memory if claude-enhanced evolves to include:

- User preference learning across projects
- Multi-user team collaboration features
- Complex entity relationship modeling (people, organizations)
- Personal assistant capabilities beyond code assistance

---

## Sources

### Primary Sources
- [Anthropic Knowledge Graph Memory Server (GitHub)](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)
- [Server README](https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md)

### Technical Documentation
- [PulseMCP Knowledge Graph Memory](https://www.pulsemcp.com/servers/modelcontextprotocol-knowledge-graph-memory)
- [Playbooks.com MCP Documentation](https://playbooks.com/mcp/modelcontextprotocol-knowledge-graph-memory)
- [MCP Index Server Memory](https://mcpindex.net/en/mcpserver/modelcontextprotocol-server-memory)

### Serena Memory References
- [Serena GitHub Repository](https://github.com/oraios/serena)
- [Glama Serena Tools](https://glama.ai/mcp/servers/@oraios/serena/tools/write_memory)
- [Serena Deep Dive (Skywork)](https://skywork.ai/skypage/en/Serena-MCP-Server-A-Deep-Dive-for-AI-Engineers/1970677982547734528)

### Comparative Analysis
- [Letta Memory Benchmarking](https://www.letta.com/blog/benchmarking-ai-agent-memory)
- [Graphlit AI Agent Memory Survey](https://www.graphlit.com/blog/survey-of-ai-agent-memory-frameworks)
- [Anthropic Knowledge Graph Deep Dive (Skywork)](https://skywork.ai/skypage/en/anthropics-knowledge-graph-memory/1977576322715676672)
- [Neo4j Graphiti Article](https://neo4j.com/blog/developer/graphiti-knowledge-graph-memory/)

### Related Tools
- [Memory Visualizer (GitHub)](https://github.com/mjherich/memory-visualizer) - Interactive visualization for memory.json files
- [Memento MCP (GitHub)](https://github.com/gannonh/memento-mcp) - Alternative knowledge graph memory system
