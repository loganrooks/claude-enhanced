# PhilPapers MCP Server Design

**Status**: Draft
**Date**: 2026-01-22
**Based on**: RES-2026-01-22-001-philpapers-api

---

## Purpose

Enable Claude to browse and retrieve philosophy papers for epistemology research, supporting the knowledge architecture's need for foundational philosophical sources.

## Data Sources

| Source | Access Method | Content | Priority |
|--------|---------------|---------|----------|
| **PhilPapers** | JSON API + OAI-PMH | Taxonomy + ~115k OA papers | Primary |
| **PhilArchive** | OAI-PMH | ~118k open access papers | Secondary |
| **PhilSci-Archive** | OAI-PMH | Philosophy of science preprints | Secondary |
| **Stanford Encyclopedia** | Scraping/unofficial | Encyclopedia entries | Tertiary |

## Proposed Tools

### 1. `philpapers_browse_taxonomy`

Browse the PhilPapers category hierarchy.

```typescript
{
  name: "philpapers_browse_taxonomy",
  description: "Browse PhilPapers category taxonomy. Start with no parent_id to get top-level categories.",
  inputSchema: {
    type: "object",
    properties: {
      parent_id: {
        type: "string",
        description: "Category ID to get children of. Omit for top-level categories."
      },
      depth: {
        type: "number",
        description: "How many levels deep to return (1-3). Default: 1"
      }
    }
  }
}
```

**Returns**: Category tree with IDs, names, paper counts

**Example use**: "Show me subcategories of Epistemology"

---

### 2. `philpapers_search`

Search for papers by topic, author, or keyword.

```typescript
{
  name: "philpapers_search",
  description: "Search PhilPapers for papers. Returns metadata and abstracts for open access papers.",
  inputSchema: {
    type: "object",
    properties: {
      query: {
        type: "string",
        description: "Search query (title, author, abstract keywords)"
      },
      category_id: {
        type: "string",
        description: "Limit to specific category (from browse_taxonomy)"
      },
      author: {
        type: "string",
        description: "Filter by author name"
      },
      year_from: {
        type: "number",
        description: "Publication year start"
      },
      year_to: {
        type: "number",
        description: "Publication year end"
      },
      limit: {
        type: "number",
        description: "Max results (default: 10, max: 50)"
      }
    },
    required: ["query"]
  }
}
```

**Returns**: List of papers with title, authors, year, abstract, category, URL

**Example use**: "Find papers on belief revision published after 2020"

---

### 3. `philpapers_get_paper`

Get full metadata for a specific paper.

```typescript
{
  name: "philpapers_get_paper",
  description: "Get detailed metadata for a specific paper by ID or URL.",
  inputSchema: {
    type: "object",
    properties: {
      paper_id: {
        type: "string",
        description: "PhilPapers paper ID or URL"
      }
    },
    required: ["paper_id"]
  }
}
```

**Returns**: Full metadata including abstract, authors, categories, citations, links

---

### 4. `philpapers_get_category_papers`

Get papers in a specific category.

```typescript
{
  name: "philpapers_get_category_papers",
  description: "Get papers in a specific PhilPapers category.",
  inputSchema: {
    type: "object",
    properties: {
      category_id: {
        type: "string",
        description: "Category ID from browse_taxonomy"
      },
      sort: {
        type: "string",
        enum: ["relevance", "date", "citations"],
        description: "Sort order (default: relevance)"
      },
      limit: {
        type: "number",
        description: "Max results (default: 20, max: 100)"
      },
      offset: {
        type: "number",
        description: "Pagination offset"
      }
    },
    required: ["category_id"]
  }
}
```

---

### 5. `sep_lookup` (Stanford Encyclopedia)

Look up Stanford Encyclopedia of Philosophy entries.

```typescript
{
  name: "sep_lookup",
  description: "Look up Stanford Encyclopedia of Philosophy entry for a topic.",
  inputSchema: {
    type: "object",
    properties: {
      topic: {
        type: "string",
        description: "Topic to look up (e.g., 'belief revision', 'epistemology')"
      }
    },
    required: ["topic"]
  }
}
```

**Returns**: Entry summary, sections, bibliography, related entries

---

## Proposed Resources

### 1. `philpapers://taxonomy`

Full taxonomy tree as a resource for reference.

```typescript
{
  uri: "philpapers://taxonomy",
  name: "PhilPapers Taxonomy",
  description: "Complete category hierarchy (cached, updated weekly)",
  mimeType: "application/json"
}
```

### 2. `philpapers://category/{id}`

Category details and recent papers.

```typescript
{
  uri: "philpapers://category/{category_id}",
  name: "Category: {name}",
  description: "Category details with recent papers",
  mimeType: "application/json"
}
```

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   MCP Server                            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  Taxonomy   │  │   Search    │  │    Paper    │     │
│  │   Cache     │  │   Handler   │  │   Fetcher   │     │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘     │
│         │                │                │             │
│  ┌──────┴────────────────┴────────────────┴──────┐     │
│  │              Data Source Adapters              │     │
│  ├───────────┬───────────┬───────────┬──────────┤     │
│  │PhilPapers │PhilArchive│PhilSci    │   SEP    │     │
│  │  JSON +   │  OAI-PMH  │ OAI-PMH   │ Scraper  │     │
│  │  OAI-PMH  │           │           │          │     │
│  └───────────┴───────────┴───────────┴──────────┘     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Implementation Considerations

### Rate Limiting

- PhilPapers: No documented limits, be conservative (1 req/sec)
- OAI-PMH: Typically allows bulk harvesting, but respect `Retry-After`
- SEP: Unofficial, be very conservative (1 req/5sec)

### Caching

| Data | Cache Duration | Storage |
|------|----------------|---------|
| Taxonomy | 1 week | Local JSON file |
| Search results | 1 hour | In-memory LRU |
| Paper metadata | 24 hours | SQLite |
| SEP entries | 1 week | Local files |

### Error Handling

- Graceful degradation if source unavailable
- Clear error messages about access restrictions
- Fallback to cached data when possible

### Credentials

- PhilPapers API: Free credentials from https://philpapers.org/help/api/
- Store in environment variables: `PHILPAPERS_API_KEY`

---

## MVP Scope

**Phase 1** (MVP):
- [ ] Taxonomy browsing via JSON API
- [ ] Basic search via OAI-PMH
- [ ] Paper metadata retrieval
- [ ] Local taxonomy cache

**Phase 2**:
- [ ] PhilArchive integration
- [ ] SEP lookup
- [ ] Citation tracking
- [ ] Full-text links where available

**Phase 3**:
- [ ] PhilSci-Archive
- [ ] Semantic Scholar fallback
- [ ] Advanced filtering
- [ ] Reading list management

---

## Technical Stack

- **Language**: TypeScript (matches MCP SDK)
- **MCP SDK**: `@modelcontextprotocol/sdk`
- **HTTP Client**: `fetch` or `axios`
- **OAI-PMH**: `oai-pmh` npm package or custom
- **Cache**: SQLite via `better-sqlite3`
- **Config**: Environment variables + JSON config

---

## Directory Structure

```
philpapers-mcp/
├── src/
│   ├── index.ts           # MCP server entry
│   ├── tools/
│   │   ├── browse.ts      # Taxonomy browsing
│   │   ├── search.ts      # Paper search
│   │   ├── paper.ts       # Paper details
│   │   └── sep.ts         # SEP lookup
│   ├── adapters/
│   │   ├── philpapers.ts  # PhilPapers API adapter
│   │   ├── oaipmh.ts      # OAI-PMH client
│   │   └── sep.ts         # SEP scraper
│   ├── cache/
│   │   └── taxonomy.ts    # Taxonomy cache
│   └── types.ts           # Shared types
├── data/
│   └── taxonomy.json      # Cached taxonomy
├── package.json
├── tsconfig.json
└── README.md
```

---

## Open Questions

1. **Full bibliographic API**: Need to contact PhilPapers for access beyond taxonomy
2. **Search implementation**: OAI-PMH is for harvesting, not search - may need to build local index
3. **Licensing**: Can we redistribute cached metadata?
4. **Authentication**: How to handle API key distribution?

---

## Next Steps

1. [ ] Get PhilPapers API credentials
2. [ ] Test JSON API for taxonomy
3. [ ] Test OAI-PMH endpoint
4. [ ] Scaffold MCP server with TypeScript
5. [ ] Implement taxonomy browsing (MVP)
6. [ ] Add search via local index of OAI-PMH data
