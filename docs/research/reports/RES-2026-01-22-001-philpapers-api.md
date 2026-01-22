---
id: RES-2026-01-22-001
title: "PhilPapers API and Philosophy Paper Access for MCP Server Development"
date: 2026-01-22
version_context: "PhilPapers index: 2,981,847 entries in 6,146 categories"
methodology: web-research
status: current
tags: [philpapers, philosophy, api, mcp-server, epistemology, academic-papers]
---

# PhilPapers API and Philosophy Paper Access for MCP Server Development

## Summary

PhilPapers offers limited but usable API access for an MCP server. The JSON API provides taxonomy/category data, the Embedding API enables paper listings, and OAI-PMH grants access to ~115,800 open access entries. Full bibliographic data access requires contacting PhilPapers directly. Terms of service prohibit mass-querying via scripts but permit API usage. Alternative sources (PhilSci-Archive, SEP) provide complementary access.

## Research Questions

1. Does PhilPapers have a public API?
2. What data is available (papers, abstracts, categories, authors)?
3. How is the taxonomy/category structure organized?
4. Are there existing tools or libraries for accessing PhilPapers?
5. What are the terms of service for automated access?
6. Are there alternative philosophy paper repositories with better API access?

## Prior Beliefs (if provided)

| Belief | Stated Confidence | Confirmed/Challenged? |
|--------|-------------------|----------------------|
| None provided | N/A | N/A |

## Methodology

- **Search queries used**: "PhilPapers API documentation", "PhilPapers JSON API endpoints", "PhilPapers OAI-PMH", "PhilPapers terms of service automated access", "GitHub PhilPapers library", "PhilArchive API", "PhilSci-Archive EPrints OAI-PMH", "MCP server academic papers"
- **Sources consulted**: 8 primary (official PhilPapers docs), 5 secondary (GitHub projects, academic guides), 3 community (GitHub issues, discussions)
- **Date range**: 2019-2026 (most sources current as of Jan 2026)
- **Limitations**: Direct web fetch to philpapers.org returned 403 errors; relied on search result snippets and cached content

---

## Claims

### CLM-001: PhilPapers provides two official APIs - an Embedding API and a JSON API

**Confidence**: high

**Confidence Reasoning**:
Multiple official PhilPapers documentation pages confirm this. The distinction is clearly articulated across several sources.

**Evidence**:
- [PhilPapers API Documentation](https://philpapers.org/help/api/) - primary - "The Embedding API is designed to let third-parties embed PhilPapers paper listings on third-party web sites. The JSON API is designed to let third-parties download and process data from PhilPapers' index."
- [PhilPapers Help](https://philpapers.org/help/) - primary - Confirms API documentation is available

**Limitations**:
- Could not access the full API documentation page directly (403 error)
- Exact endpoint URLs and full parameter lists not confirmed

**Falsifiable By**:
Evidence that PhilPapers has discontinued or significantly changed their API offering.

**Tags**: [api, philpapers, embedding, json]

---

### CLM-002: The JSON API primarily provides taxonomy/category data, not full paper bibliographic data

**Confidence**: medium

**Confidence Reasoning**:
Official documentation describes the categories endpoint explicitly. Paper data access appears to require special arrangements.

**Evidence**:
- [PhilPapers JSON API Documentation](https://philpapers.org/help/api/json.html) - primary - "We provide a JSON feed containing the entire PhilPapers taxonomy" at URL: `https://philpapers.org/philpapers/raw/categories.json?apiId=[API_ID]&apiKey=[API_KEY]`
- [PhilPapers JSON API](https://philpapers.org/help/api/json.html) - primary - "PhilPapers can provide a JSON API for third parties to download all bibliographic data of limited subsets of their index and display them on their site under certain conditions."
- [BassP97/Philpapers-API](https://github.com/BassP97/Philpapers-API) - secondary - Confirms the API returns category data structured as ["category name", "category ID", "list of parent IDs", "Primary Parent ID"]

**Limitations**:
- Full paper bibliographic data access requires contacting PhilPapers directly
- Unclear what "certain conditions" entail for bibliographic data access
- Search functionality not documented in public API

**Falsifiable By**:
Discovery of a public JSON endpoint that returns full paper metadata without special arrangements.

**Tags**: [api, json, taxonomy, categories, bibliographic-data]

---

### CLM-003: PhilPapers taxonomy uses a 5-level hierarchical structure with 6,146 categories

**Confidence**: high

**Confidence Reasoning**:
Multiple official sources describe the same structure. The taxonomy design is well-documented.

**Evidence**:
- [PhilPapers Categorization Project](https://philpapers.org/help/categorization.html) - primary - "This system includes five levels: Level 1: Clusters (5 main clusters: Metaphysics and Epistemology, Value Theory, Science Logic and Mathematics, History of Western Philosophy, Philosophical Traditions, plus 'Philosophy, Misc' and 'Other Academic Areas'). Level 2: Areas (traditional fields like Epistemology, Metaphilosophy, Metaphysics, etc.)"
- [PhilPapers Categories](https://philpapers.org/categories.pl) - primary - "The bibliography currently counts 6146 categories managed by 993 volunteer editors"
- [David Chalmers Taxonomy](https://consc.net/taxonomy.html) - secondary - Confirms PhilPapers taxonomy is an extension of the MindPapers taxonomy

**Limitations**:
- Category structure may evolve over time
- A single paper can appear in up to 3 categories (cross-categorization)
- Subcategory can have multiple parent categories

**Falsifiable By**:
Official announcement of taxonomy restructuring.

**Tags**: [taxonomy, categories, hierarchy, philosophy]

---

### CLM-004: OAI-PMH access provides metadata for approximately 115,800 open access entries only

**Confidence**: high

**Confidence Reasoning**:
Official PhilPapers documentation explicitly states this limitation. The OAI-PMH endpoint is standard.

**Evidence**:
- [PhilPapers OAI-PMH](https://philpapers.org/help/oai.html) - primary - "All (and only) Open Access content is available through the OAI-PMH interface. Content from other sources is not available due to licensing restrictions. Entries currently available through OAI: 115,800"
- [PhilPapers OAI-PMH](https://philpapers.org/help/oai.html) - primary - "PhilPapers' OAI handler complies with version 2.0 of the OAI-PMH protocol"

**Limitations**:
- Only ~3.9% of the 2.98M entries are accessible via OAI-PMH
- Does not include licensed/subscription content
- Metadata only, not full text

**Falsifiable By**:
Significant increase in OAI-PMH available entries or change in licensing policy.

**Transferability**:
- **Mechanism Required**: OAI-PMH harvesting capability
- **We Have**: Standard OAI-PMH libraries available (pyoaiharvest, etc.)
- **Adaptation Needed**: Build harvester, implement caching, handle incremental updates
- **Rating**: high

**Tags**: [oai-pmh, open-access, metadata, harvesting]

---

### CLM-005: Mass-querying via scripts is prohibited but API usage is permitted

**Confidence**: high

**Confidence Reasoning**:
Official terms of service explicitly address both scenarios.

**Evidence**:
- [PhilPapers Terms of Service](https://philpapers.org/help/terms.html) - primary - "PhilPapers reserves the right to deny access to the Services to individuals or organizations that abuse the Services. Mass-querying of the site using scripts is considered a form of abuse."
- [PhilPapers API Documentation](https://philpapers.org/help/api/) - primary - "Access to certain services, such as the public API and the Open Access Archive, remains free"
- [PhilPapers Subscriptions](https://philpapers.org/subscriptions/) - primary - "PhilPapers supports hundreds of independent sites that draw on its content through its open access Application Programming Interface (API)"

**Limitations**:
- "Mass-querying" is not precisely defined
- No explicit rate limits documented
- Redistribution of data is severely restricted

**Falsifiable By**:
Documented rate limits or explicit allowance of scraping.

**Tags**: [terms-of-service, api-usage, restrictions, rate-limits]

---

### CLM-006: API credentials (ID and Key) can be obtained for free but registration is recommended

**Confidence**: high

**Confidence Reasoning**:
Multiple official sources confirm free credential availability.

**Evidence**:
- [PhilPapers API Documentation](https://philpapers.org/help/api/) - primary - "Registration is not required to use the API, but PhilPapers recommends letting them know if you are using it so they can contact you in case changes are made that could break your application"
- [PhilPapers API Account](https://philpapers.org/utils/create_api_user.html) - primary - API key and user ID obtainable at this URL
- [BassP97/Philpapers-API](https://github.com/BassP97/Philpapers-API) - secondary - "You need your own philpapers.org API key and user ID (both of which you can obtain at https://philpapers.org/help/api)"

**Limitations**:
- Registration process details not confirmed
- Unclear if any quotas apply to free accounts

**Falsifiable By**:
Evidence of paid API tiers or credential restrictions.

**Tags**: [authentication, api-key, registration]

---

### CLM-007: Two existing GitHub projects provide PhilPapers data access tools

**Confidence**: high

**Confidence Reasoning**:
Projects are publicly available and documented on GitHub.

**Evidence**:
- [BassP97/Philpapers-API](https://github.com/BassP97/Philpapers-API) - secondary - Python tool that restructures PhilPapers category data into tree format using anytree library. Last updated 2019. Serves restructured JSON on port 8008. Requires API credentials.
- [thoppe/The-Pile-PhilPapers](https://github.com/thoppe/The-Pile-PhilPapers) - secondary - OAI-PMH harvester for The-Pile dataset. Harvested 42,464 publications (Pile-V2, Dec 2021). Uses pyoaiharvest.py and pdfbox for text extraction. Outputs JSONL format.

**Limitations**:
- BassP97 project inactive since 2019 (1 star, 0 forks)
- The-Pile project focused on dataset creation, not ongoing access
- Neither provides search or paper retrieval functionality

**Falsifiable By**:
Discovery of more active/comprehensive PhilPapers libraries.

**Transferability**:
- **Mechanism Required**: Python OAI-PMH harvesting, JSON transformation
- **We Have**: Python ecosystem, similar patterns
- **Adaptation Needed**: Modernize dependencies, add MCP tool interfaces
- **Rating**: partial

**Tags**: [github, tools, python, oai-pmh, existing-projects]

---

### CLM-008: PhilArchive (philarchive.org) provides 118,756 open access philosophy papers integrated with PhilPapers

**Confidence**: high

**Confidence Reasoning**:
Official PhilArchive documentation and PhilPapers integration confirmed.

**Evidence**:
- [PhilArchive](https://philarchive.org/) - primary - "PhilArchive is the largest open access e-print archive in philosophy... There are currently 118,756 works in the archive. These works fall under 6,146 topics."
- [PhilPapers OAI Archives](https://philpapers.org/archives/list.html) - primary - PhilArchive was "first launched in 2009 as the PhilPapers Archive" and "remains fully integrated within PhilPapers"
- [FAQ - PhilArchive](https://philarchive.org/help/faq.html) - primary - "allows you to download as many metadata records and papers as you want using their OAI-PMH interface"

**Limitations**:
- Submissions are user-contributed (not comprehensive journal coverage)
- Same OAI-PMH limitations as PhilPapers proper
- Separate website but shared taxonomy

**Falsifiable By**:
Evidence of PhilArchive independence from PhilPapers.

**Tags**: [philarchive, open-access, e-print, integration]

---

### CLM-009: PhilSci-Archive provides EPrints-based OAI-PMH access for philosophy of science papers

**Confidence**: medium

**Confidence Reasoning**:
Repository platform (EPrints 3) confirmed; OAI-PMH endpoint follows standard EPrints convention.

**Evidence**:
- [PhilSci-Archive](https://philsci-archive.pitt.edu/) - primary - "PhilSci-Archive is an electronic archive for preprints in the philosophy of science offered as a free service to the philosophy-of-science community"
- [Philosophy of Science Association](https://www.philsci.org/philsci_archive.php) - secondary - "PhilSci-Archive is an electronic archive specifically tailored to and run by philosophers of science"
- [EPrints OAI Documentation](https://wiki.eprints.org/w/Oai.pl) - secondary - EPrints OAI-PMH base URL is `/cgi/oai2`, so endpoint likely: `https://philsci-archive.pitt.edu/cgi/oai2`

**Limitations**:
- OAI-PMH endpoint not directly verified
- Focus limited to philosophy of science subdomain
- Pre-print emphasis may miss published papers

**Falsifiable By**:
Testing the EPrints OAI-PMH endpoint returns error.

**Transferability**:
- **Mechanism Required**: Standard EPrints/OAI-PMH harvesting
- **We Have**: OAI-PMH libraries work with EPrints
- **Adaptation Needed**: Minimal - standard protocol
- **Rating**: high

**Tags**: [philsci-archive, eprints, philosophy-of-science, oai-pmh]

---

### CLM-010: Stanford Encyclopedia of Philosophy has an unofficial REST API available

**Confidence**: medium

**Confidence Reasoning**:
GitHub project exists and is documented, but unofficial and scraping-based.

**Evidence**:
- [writeonlycode/sep-api](https://github.com/writeonlycode/sep-api) - secondary - "An unofficial API for the Stanford Encyclopedia of Philosophy. The official SEP website is scraped periodically, and access to its entries' contents is provided through a modern RESTful API."
- [SEP Advanced Tools](https://plato.stanford.edu/tools/) - primary - Official SEP only offers search plugin for browsers, no API

**Limitations**:
- Unofficial, may break with SEP website changes
- Scraping-based raises ToS concerns
- Limited community adoption (7 stars)
- SEP is encyclopedia content, not research papers

**Falsifiable By**:
SEP announces official API or shuts down unofficial access.

**Tags**: [sep, stanford, encyclopedia, unofficial-api, scraping]

---

### CLM-011: Existing academic paper MCP servers cover Semantic Scholar, arXiv, and Crossref but not philosophy-specific sources

**Confidence**: high

**Confidence Reasoning**:
Multiple MCP servers documented; none specifically target philosophy repositories.

**Evidence**:
- [afrise/academic-search-mcp-server](https://github.com/afrise/academic-search-mcp-server) - secondary - "Academic Paper Search MCP Server for Claude Desktop integration. Allows Claude to access data from Semantic Scholar and Crossref." Provides tools: search_papers, fetch_paper_details, search_by_topic
- [blazickjp/arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server) - secondary - "A Model Context Protocol server for searching and analyzing arXiv papers"
- [openags/paper-search-mcp](https://github.com/openags/paper-search-mcp) - secondary - Supports arXiv, PubMed, bioRxiv, medRxiv, Google Scholar, IACR ePrint, Semantic Scholar

**Limitations**:
- Philosophy papers may appear in Semantic Scholar but without discipline-specific categorization
- No existing MCP server targets PhilPapers or PhilArchive
- Existing servers provide model for implementation

**Falsifiable By**:
Discovery of philosophy-focused MCP server.

**Transferability**:
- **Mechanism Required**: MCP server architecture, API integration patterns
- **We Have**: Existing MCP servers as templates
- **Adaptation Needed**: Build PhilPapers/OAI-PMH integration
- **Rating**: high

**Tags**: [mcp-server, academic-papers, semantic-scholar, arxiv, gap]

---

### CLM-012: PhilPapers Embedding API allows category bibliography embedding with restrictions

**Confidence**: medium

**Confidence Reasoning**:
Official documentation describes embedding capability with noted limitations.

**Evidence**:
- [PhilPapers Embedding API](https://philpapers.org/help/api/embed-public.html) - primary - Embed category using: `http://philpapers.org/browse/[category-name]?format=embed&apiId=[API_ID]&apiKey=[API_KEY]`
- [PhilPapers Widget Discussion](https://philpapers.org/bbs/thread.pl?tId=841) - community - Users discuss widget functionality
- [PhilWidgets](https://widgets.philpapers.org/) - primary - Dedicated widgets service exists

**Limitations**:
- "Embedding will not work with categories that have sub-categories"
- Designed for web embedding, not programmatic data extraction
- Widget format may not suit MCP server needs

**Falsifiable By**:
Evidence of subcategory embedding support or widget deprecation.

**Tags**: [embedding-api, widgets, categories, web-integration]

---

## Gaps and Open Questions

| Gap | Why It Matters | Suggested Follow-up |
|-----|----------------|---------------------|
| Exact rate limits for PhilPapers API | Need to avoid service abuse and design caching strategy | Contact PhilPapers directly to ask about rate limits |
| Full bibliographic data API access process | Determines if paper metadata (authors, abstracts, citations) is programmatically accessible | Email PhilPapers about "certain conditions" for JSON bibliographic data |
| PhilPapers search API endpoint | Core functionality for useful MCP server | Test if `?format=json` works on search URLs, or contact for documentation |
| OAI-PMH base URL confirmation | Need exact endpoint for harvesting | Test `https://philpapers.org/oai.pl?verb=Identify` |
| PhilSci-Archive API verification | Confirm EPrints OAI-PMH works as expected | Test `https://philsci-archive.pitt.edu/cgi/oai2?verb=Identify` |

## Contradictions Found

| Claim A | Source | Claim B | Source | Notes |
|---------|--------|---------|--------|-------|
| ~115,800 OAI entries | PhilPapers OAI docs | 118,756 PhilArchive works | PhilArchive homepage | Slight discrepancy, likely timing difference or different counting methods |

## Sources

### Primary Sources
- [PhilPapers API Documentation](https://philpapers.org/help/api/) - accessed 2026-01-22
- [PhilPapers JSON API Documentation](https://philpapers.org/help/api/json.html) - accessed 2026-01-22
- [PhilPapers OAI-PMH Access](https://philpapers.org/help/oai.html) - accessed 2026-01-22
- [PhilPapers Terms of Service](https://philpapers.org/help/terms.html) - accessed 2026-01-22
- [PhilPapers Categorization Project](https://philpapers.org/help/categorization.html) - accessed 2026-01-22
- [PhilPapers Categories](https://philpapers.org/categories.pl) - accessed 2026-01-22
- [PhilArchive](https://philarchive.org/) - accessed 2026-01-22
- [PhilSci-Archive](https://philsci-archive.pitt.edu/) - accessed 2026-01-22

### Secondary Sources
- [BassP97/Philpapers-API](https://github.com/BassP97/Philpapers-API) - accessed 2026-01-22
- [thoppe/The-Pile-PhilPapers](https://github.com/thoppe/The-Pile-PhilPapers) - accessed 2026-01-22
- [writeonlycode/sep-api](https://github.com/writeonlycode/sep-api) - accessed 2026-01-22
- [afrise/academic-search-mcp-server](https://github.com/afrise/academic-search-mcp-server) - accessed 2026-01-22
- [David Chalmers Taxonomy](https://consc.net/taxonomy.html) - accessed 2026-01-22

### Community Sources
- [PhilPapers Widget Discussion](https://philpapers.org/bbs/thread.pl?tId=841) - accessed 2026-01-22
- [The-Pile PhilPapers Issue](https://github.com/EleutherAI/The-Pile/issues/43) - accessed 2026-01-22

---

## Index Update Recommendations

```yaml
# Add to docs/research/index.yaml
reports:
  RES-2026-01-22-001:
    title: "PhilPapers API and Philosophy Paper Access for MCP Server Development"
    file: "reports/RES-2026-01-22-001-philpapers-api.md"
    date: 2026-01-22
    tags: [philpapers, philosophy, api, mcp-server, epistemology, academic-papers]
    claim_ids: [CLM-001, CLM-002, CLM-003, CLM-004, CLM-005, CLM-006, CLM-007, CLM-008, CLM-009, CLM-010, CLM-011, CLM-012]

claims:
  CLM-001:
    report_id: RES-2026-01-22-001
    statement: "PhilPapers provides two official APIs - an Embedding API and a JSON API"
    confidence: high
    verification_status: untested
    tags: [api, philpapers]
  CLM-002:
    report_id: RES-2026-01-22-001
    statement: "The JSON API primarily provides taxonomy/category data, not full paper bibliographic data"
    confidence: medium
    verification_status: untested
    tags: [api, json, taxonomy]
  CLM-003:
    report_id: RES-2026-01-22-001
    statement: "PhilPapers taxonomy uses a 5-level hierarchical structure with 6,146 categories"
    confidence: high
    verification_status: untested
    tags: [taxonomy, categories]
  CLM-004:
    report_id: RES-2026-01-22-001
    statement: "OAI-PMH access provides metadata for approximately 115,800 open access entries only"
    confidence: high
    verification_status: untested
    tags: [oai-pmh, open-access]
  CLM-005:
    report_id: RES-2026-01-22-001
    statement: "Mass-querying via scripts is prohibited but API usage is permitted"
    confidence: high
    verification_status: untested
    tags: [terms-of-service, api-usage]
  CLM-006:
    report_id: RES-2026-01-22-001
    statement: "API credentials can be obtained for free but registration is recommended"
    confidence: high
    verification_status: untested
    tags: [authentication, api-key]
  CLM-007:
    report_id: RES-2026-01-22-001
    statement: "Two existing GitHub projects provide PhilPapers data access tools"
    confidence: high
    verification_status: untested
    tags: [github, tools, existing-projects]
  CLM-008:
    report_id: RES-2026-01-22-001
    statement: "PhilArchive provides 118,756 open access philosophy papers integrated with PhilPapers"
    confidence: high
    verification_status: untested
    tags: [philarchive, open-access]
  CLM-009:
    report_id: RES-2026-01-22-001
    statement: "PhilSci-Archive provides EPrints-based OAI-PMH access for philosophy of science papers"
    confidence: medium
    verification_status: untested
    tags: [philsci-archive, eprints, oai-pmh]
  CLM-010:
    report_id: RES-2026-01-22-001
    statement: "Stanford Encyclopedia of Philosophy has an unofficial REST API available"
    confidence: medium
    verification_status: untested
    tags: [sep, unofficial-api]
  CLM-011:
    report_id: RES-2026-01-22-001
    statement: "Existing academic paper MCP servers cover Semantic Scholar, arXiv, and Crossref but not philosophy-specific sources"
    confidence: high
    verification_status: untested
    tags: [mcp-server, gap]
  CLM-012:
    report_id: RES-2026-01-22-001
    statement: "PhilPapers Embedding API allows category bibliography embedding with restrictions"
    confidence: medium
    verification_status: untested
    tags: [embedding-api, widgets]
```

---

## Implementation Recommendations (for synthesis phase)

Based on this research, a PhilPapers MCP server could feasibly implement:

1. **Taxonomy Browser** (high confidence)
   - Use JSON API to fetch category hierarchy
   - Enable browsing by philosophical area/subdomain
   - Map to epistemology categories for focused research

2. **OAI-PMH Harvester** (high confidence)
   - Harvest ~115k open access papers
   - Build local cache with incremental updates
   - Extract abstracts, authors, categories

3. **Search Proxy** (needs verification)
   - Test if search URLs accept JSON format parameter
   - May require contacting PhilPapers for access

4. **Multi-Source Aggregation** (high transferability)
   - Combine PhilPapers OAI with PhilSci-Archive
   - Use existing MCP servers (Semantic Scholar) for broader coverage
   - Deduplicate across sources

**Key constraints**: No rate limits documented (be conservative), redistribution restricted (local use only), full bibliographic access requires special arrangement.
