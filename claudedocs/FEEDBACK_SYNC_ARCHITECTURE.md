# Feedback Sync Architecture

**Status**: Designed, not yet implemented
**Created**: 2026-01-09
**Context**: Analysis of PHL410_CryptOfCogito deployment feedback

## Problem Statement

claude-enhanced generates `.claude/` configurations for target projects. After deployment:
1. **Upstream**: Target projects accumulate feedback (signals, improvements) that should flow back to claude-enhanced
2. **Downstream**: claude-enhanced improvements should optionally propagate to existing deployments

### Challenges

- Projects may be on different machines (e.g., desktop, M4 Mac)
- Projects customize `.claude/` after init (intentional divergence)
- No central registry of deployments
- Need human judgment to translate project-specific fixes to general improvements

## Architecture

### Upstream Flow (Target → claude-enhanced)

```
Target Project                    claude-enhanced
──────────────                   ───────────────
corrections.jsonl
.claude/ changes
       │
       ▼
/feedback export
       │
       ▼
feedback-bundle.md ──► [user transport] ──► /feedback import
                      (cloud/email/copy)         │
                                                 ▼
                                           Analysis
                                                 │
                                                 ▼
                                    Human review + approval
                                                 │
                                                 ▼
                                    Apply to .claude-template/
```

**Same-machine shortcut**: `/feedback pull <path>` skips export/import

### Downstream Flow (claude-enhanced → Targets)

Manual + Advisory approach:
1. Template has VERSION file (e.g., "1.0.0")
2. Init copies VERSION to target `.claude/VERSION`
3. Target can run `/feedback compare` to see diff against current template
4. Human decides what to adopt

## Feedback Bundle Format

```yaml
# feedback-bundle.md

## Metadata
- project: [project-name]
- exported: [ISO8601 timestamp]
- template_version: [version from .claude/VERSION, or "unknown"]
- signals_count: [number]
- changes_count: [number]

## Signals (Level 1 only)

### Signal 1
- ts: [timestamp]
- feedback: [user feedback]
- diagnosis: [what happened, why, should have]
- hint: [improvement suggestion]

[... more signals ...]

## Changes

### New Files
- [path]: [brief description]

### Modified Files
- [path]: [brief description of changes]

### Diffs
[actual diff content for modified files]
```

## Commands

### In claude-enhanced

**`/feedback import <file-or-path>`**
- If path to directory: reads directly (same-machine shortcut)
- If path to file: reads exported bundle
- Analyzes signals and changes
- Categorizes into: Direct Port, Generalize, New Pattern, Skip
- Presents recommendations with diffs
- For each candidate: interactive approve/modify/skip
- Applies approved changes to `.claude-template/`
- Mirrors to `.claude/` (dogfooding)
- Records in Serena memory

### In target projects (.claude-template/)

**`/feedback export`**
- Collects corrections.jsonl (Level 1 signals only)
- Computes diff against template (if VERSION known)
- Produces feedback-bundle.md
- Outputs path to bundle

**`/feedback compare`** (optional, for downstream)
- Compares local `.claude/` against current template version
- Shows what's new in template
- Human decides what to adopt

## Translation Categories

When processing feedback:

| Category | When | Action |
|----------|------|--------|
| Direct Port | Change applies as-is | Copy to template |
| Generalize | Project-specific but principle is general | Abstract language |
| New Pattern | Novel workflow worth adding | Design for template |
| Skip | Truly project-specific | Note but don't port |

## Version Tracking

```
.claude-template/
├── VERSION           # e.g., "1.0.0"
├── CHANGELOG.md      # What changed between versions
└── ...

Target .claude/
├── VERSION           # Copied at init time
└── ...
```

## Implementation Priority

1. **VERSION tracking** - Enable comparison
2. **`/feedback export`** - Let targets produce bundles
3. **`/feedback import`** - Let claude-enhanced consume bundles
4. **`/feedback compare`** - Let targets see downstream updates

## Open Questions

1. Should VERSION be semver or date-based?
2. How granular should CHANGELOG be?
3. Should bundles be JSON (machine-readable) or markdown (human-readable)?
4. How to handle conflicting changes (both template and local modified same file)?

## Evidence

This architecture was designed after analyzing:
- 19 signals from PHL410_CryptOfCogito (14 Level 1, 5 Level 2)
- Structural diff showing 7 new files, 3 modified files
- Cross-machine scenario (desktop + M4 Mac mentioned)
