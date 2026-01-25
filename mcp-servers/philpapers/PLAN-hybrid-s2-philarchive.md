# Plan: Hybrid Semantic Scholar + PhilArchive MCP Server

## Summary

Build a hybrid MCP server that uses:
- **Semantic Scholar** for search, metadata, citations, and SPECTER embeddings
- **PhilArchive** for philosophy-specific PDF downloads when S2 lacks open access

## Architecture

```
User Query
    |
    v
+-------------------+
| MCP Server        |
|                   |
| search_papers     |-----> Semantic Scholar API
| get_paper         |         |
| get_citations     |         v
| get_references    |       S2 Result
|                   |         |
| get_pdf           |----+--> Has openAccessPdfUrl?
|                   |    |      |
+-------------------+    |      +-- Yes --> Return S2 PDF URL
                         |      |
                         |      +-- No --> Fuzzy match to PhilArchive
                         |                    |
                         +-------------------> PhilArchive OAI-PMH
                                              |
                                              v
                                          Download PDF
```

## Why Hybrid?

| Source | Strengths | Weaknesses |
|--------|-----------|------------|
| Semantic Scholar | Better API, DOIs, citations, embeddings, 414K philosophy papers | ~30-50% have OA PDFs |
| PhilArchive | 118K philosophy PDFs, full-text access | Poor OAI metadata, no DOIs in OAI, 90%+ deleted records |

**Hybrid benefit**: S2's metadata quality + PhilArchive's PDF coverage

## Cross-Referencing Strategy

Since PhilArchive OAI doesn't include DOIs, we need fuzzy matching:

```
1. Get paper from S2 (has title, authors, year)
2. Search PhilArchive OAI records for matching title
3. Score matches with:
   - Title similarity (Levenshtein/Jaro-Winkler) - 50% weight
   - Author similarity - 35% weight
   - Year match - 15% weight
4. Accept matches with score > 0.85
```

## Components

### 1. Semantic Scholar Adapter (DONE)
Location: `src/adapters/semantic-scholar.ts`

Functions:
- `searchSemanticScholar(options)` - search papers
- `getSemanticScholarPaper(id)` - get paper by ID/DOI
- `getRelatedPapers(id)` - recommendations
- `getCitations(id)` - papers citing this paper
- `getReferences(id)` - papers this paper cites

### 2. PhilArchive Adapter (TODO)
Location: `src/adapters/philarchive.ts`

Functions:
- `harvestPhilArchive(options)` - incremental OAI-PMH harvest
- `getPhilArchiveRecord(id)` - get single record
- `searchPhilArchiveLocal(query)` - search cached records
- `downloadPhilArchivePdf(id)` - download PDF by identifier

Data:
- Cache harvested records in SQLite
- Store: id, title, authors, year, abstract, pdf_url, harvested_at
- Incremental updates via datestamp

### 3. Fuzzy Matching Utility (TODO)
Location: `src/utils/fuzzy-match.ts`

Functions:
- `normalizeTitle(title)` - lowercase, remove punctuation
- `normalizeAuthor(name)` - lastname, initials handling
- `matchPapers(paper1, paper2)` - combined similarity score
- `findBestMatch(s2Paper, philarchiveRecords)` - find best PhilArchive match

### 4. Unified MCP Tools (TODO)
Location: `src/tools/` (update existing)

Tools:
| Tool | Primary Source | Fallback |
|------|---------------|----------|
| `search_papers` | S2 | None (S2 has better search) |
| `get_paper` | S2 | None |
| `get_citations` | S2 | None |
| `get_references` | S2 | None |
| `get_related` | S2 | None |
| `get_pdf` | S2 openAccessPdfUrl | PhilArchive fuzzy match |

## Rate Limits

| Source | Limit | Implementation |
|--------|-------|----------------|
| Semantic Scholar | 5000 req / 5 min (unauthenticated) | Token bucket, 15 req/sec max |
| PhilArchive OAI | 2 req/sec | 500ms delay between requests |

## Data Storage

```
mcp-servers/philpapers/
├── data/
│   ├── philarchive.sqlite     # Cached OAI records
│   └── crossref-cache.sqlite  # S2 <-> PhilArchive mappings
```

SQLite schema:
```sql
-- PhilArchive records
CREATE TABLE philarchive_records (
  id TEXT PRIMARY KEY,           -- e.g., "NAGWII"
  title TEXT NOT NULL,
  authors TEXT,                   -- JSON array
  year INTEGER,
  abstract TEXT,
  pdf_url TEXT,
  language TEXT,
  record_type TEXT,               -- article, book, etc.
  datestamp TEXT,                 -- OAI datestamp
  deleted INTEGER DEFAULT 0,
  harvested_at TEXT
);

CREATE INDEX idx_title ON philarchive_records(title);
CREATE INDEX idx_year ON philarchive_records(year);

-- Cross-reference cache
CREATE TABLE crossref_cache (
  s2_paper_id TEXT PRIMARY KEY,
  philarchive_id TEXT,
  match_method TEXT,              -- 'doi', 'fuzzy_title', 'manual'
  match_score REAL,
  created_at TEXT
);
```

## Tasks

| # | Task | Status | Dependencies |
|---|------|--------|--------------|
| 1 | Create PhilArchive OAI-PMH adapter | TODO | None |
| 2 | Add fuzzy matching utility | TODO | None |
| 3 | Implement PhilArchive PDF download | TODO | 1 |
| 4 | Update MCP tools to hybrid | TODO | 1, 2, 3 |
| 5 | Add rate limiting for both APIs | TODO | 1 |
| 6 | Write tests | TODO | 1-5 |
| 7 | Update README | TODO | 4 |

## Validation

1. **Search test**: "epistemology belief revision" → returns relevant S2 papers
2. **PDF test**: Get Nagel "What Is It Like to Be a Bat?" → returns PDF (either S2 or PhilArchive)
3. **Cross-ref test**: Paper with no S2 PDF → finds PhilArchive match
4. **Rate limit test**: Rapid requests don't trigger 429s

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Fuzzy matching false positives | Medium | Medium | High threshold (0.85), log matches for review |
| PhilArchive harvest slow | High | Low | Incremental updates, background job |
| S2 rate limits | Low | Low | Token bucket, backoff |
| PhilArchive blocks us | Low | High | Respect rate limits, User-Agent |
