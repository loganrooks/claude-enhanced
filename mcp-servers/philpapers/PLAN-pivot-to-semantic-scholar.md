# Plan: Pivot PhilPapers MCP Server to Semantic Scholar Focus

## Summary

Simplify the MCP server by removing PhilPapers API code (blocked by Cloudflare) and focusing exclusively on Semantic Scholar for philosophy paper search. Design tools that support philosophy-informed design critique and self-improvement workflows.

**Decision**: No OpenAlex fallback needed. S2's unauthenticated rate limits (5k/5min) are sufficient for personal MCP use, and OpenAlex adds complexity without philosophy-specific value.

## Research Validation

### Empirical Testing Results (2026-01-22)

| Metric | Result | Source |
|--------|--------|--------|
| Philosophy papers in S2 | **414,636** | API query with `fieldsOfStudy=Philosophy` |
| Canonical paper coverage | **9/10 found** | Tested Rawls, Heidegger, Kripke, etc. |
| SPECTER embeddings | **67% available** | 4/6 papers tested had embeddings |
| Rate limiting | 429 after ~5-6 rapid requests | Unauthenticated shared pool |

### Critique Findings Addressed

| Critique Issue | Resolution |
|----------------|------------|
| "1.4M papers" unreliable | ✅ Empirically verified: 414K with Philosophy classification, 683K broad |
| OpenAlex requires API key Feb 13 | ✅ **Dropped OpenAlex from scope** - unnecessary complexity |
| S2 1 RPS limit restrictive | ✅ Using unauthenticated (5k/5min) - sufficient for personal use |
| TLDR not for philosophy | ✅ Confirmed - not relying on TLDR as feature |
| Philosophy classification gaps | ✅ Acknowledged - will use keyword search, not just fieldsOfStudy |

### Why Not OpenAlex?

- **Adds complexity**: Second API to maintain, different query patterns
- **No philosophy advantage**: Coverage fragmented across 9+ topics (~750K papers)
- **Requires API key**: As of Feb 13, 2026 (same burden as S2)
- **S2 is sufficient**: 5k/5min handles interactive MCP use
- **S2 has unique features**: SPECTER embeddings, citation intents, recommendations

## Current State

**Working:**
- Semantic Scholar adapter with: `searchSemanticScholar`, `getSemanticScholarPaper`, `getRelatedPapers`, `getCitations`, `getReferences`
- Returns: title, authors, year, abstract, openAccessPdfUrl, citations, fieldsOfStudy

**Not Working:**
- PhilPapers JSON API (Cloudflare blocked)
- PhilPapers search (no public endpoint)

**Validated Limitations:**
- TLDR not available for philosophy papers (CS/biomedical only)
- ~33% of papers lack SPECTER embeddings
- Classic works often missing abstracts
- Some major works misclassified (Rawls → Sociology, Heidegger → null)

## Scope

### In Scope
1. Remove PhilPapers API code (simplify)
2. Refactor MCP tools to use Semantic Scholar adapter
3. Add rate limit handling with exponential backoff
4. Add philosophy-focused search patterns
5. Document integration with self-improvement workflows

### Out of Scope
- ~~OpenAlex integration~~ (dropped - unnecessary)
- PDF text extraction
- Local paper caching/indexing
- Institutional API integration (Scopus, WoS)
- TLDR features (not available for philosophy)

## Proposed MCP Tool Set

### Core Tools

| Tool | Purpose | S2 Endpoint |
|------|---------|-------------|
| `search_papers` | Search papers with filters | `/paper/search` |
| `get_paper` | Get paper details by ID | `/paper/{id}` |
| `get_related` | Find similar papers | `/recommendations/v1/papers/{id}` |
| `get_citations` | Papers citing this paper | `/paper/{id}/citations` |
| `get_references` | Papers this paper cites | `/paper/{id}/references` |

### Tool Schemas

```typescript
// search_papers
{
  query: string,           // Search terms
  limit?: number,          // Default 10, max 100
  offset?: number,         // For pagination
  fields?: string[],       // Filter: ["Philosophy", "Computer Science"]
  yearFrom?: number,       // Published after
  yearTo?: number,         // Published before
  openAccessOnly?: boolean // Only papers with PDF
}

// get_paper
{
  paperId: string          // S2 paper ID, DOI, or arXiv ID
}

// get_related
{
  paperId: string,
  limit?: number           // Default 10
}

// get_citations / get_references
{
  paperId: string,
  limit?: number,          // Default 10, max 1000
  offset?: number
}
```

## Integration with Self-Improvement Workflows

### Use Case 1: Signal Enrichment
When a correction signal is captured, search for philosophical literature:
```
Signal: "stated assumptions as facts"
→ search_papers("epistemic humility certainty knowledge")
→ Find frameworks for handling uncertainty
```

### Use Case 2: Design Critique
When designing systems, query foundational philosophy:
```
Designing: knowledge base system
→ search_papers("epistemology knowledge definition justified belief")
→ Surface implicit assumptions about "knowledge"
```

### Use Case 3: Protocol Validation
When creating workflows, find methodological grounding:
```
Creating: research protocol
→ search_papers("philosophy of science methodology")
→ Validate against established frameworks
```

## Tasks

| # | Task | Complexity | Dependencies | Risk |
|---|------|------------|--------------|------|
| 1 | Remove PhilPapers code (browse.ts, search.ts PhilPapers parts, paper.ts PhilPapers parts) | Low | None | Low |
| 2 | Update types.ts - remove PhilPapers types | Low | 1 | Low |
| 3 | Refactor index.ts - replace tools with S2-based tools | Medium | 1, 2 | Medium |
| 4 | Add rate limit handling with exponential backoff | Medium | None | Low |
| 5 | Update/add tests for new tool structure | Medium | 3 | Low |
| 6 | Update README with new focus and usage | Low | 3 | Low |
| 7 | Test with real philosophy queries | Low | 3, 4 | Medium |

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| S2 rate limits hit | Medium | Low | Exponential backoff, can request API key later |
| Missing embeddings for some papers | High | Low | Text-based fallback for similarity |
| Missing abstracts for classics | High | Low | Display available metadata, link to sources |
| Misclassified papers | Medium | Low | Use keyword search, not just fieldsOfStudy |
| API changes | Low | High | Pin to current endpoint versions |

## Validation Strategy

1. **Unit tests**: Adapter functions with mocked responses
2. **Integration tests**: Real API calls (sparingly, rate limits)
3. **Manual testing**:
   - Search "epistemology belief revision" → returns relevant papers
   - Get Rawls "Theory of Justice" → returns correct paper
   - Get citations for Quine "Two Dogmas" → returns citation graph
   - Get related papers for Nagel "What Is It Like to Be a Bat?" → returns sensible recommendations

## Research Documents

| Document | Purpose |
|----------|---------|
| `RES-2026-01-22-002-semantic-scholar-api.md` | S2 API capabilities research |
| `RES-2026-01-22-005-alternative-academic-apis.md` | API landscape comparison |
| `RES-2026-01-22-006-semantic-scholar-empirical-validation.md` | **Empirical validation of S2 for philosophy** |
| `CRIT-2026-01-22-001-philpapers-pivot-research.md` | Adversarial critique of research |

## Next Steps

1. ✅ Research complete and validated
2. ✅ Critique addressed
3. **→ Review and approve this plan**
4. Execute tasks in order
5. Test with philosophy research queries
