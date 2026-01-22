# Improvement Roadmap

**Project**: claude-enhanced
**Health Score**: 68/100 (improved from 66)
**Created**: 2026-01-09

## P0 - Critical

None. Documentation-only project with no executable code or secrets.

## P1 - Important

### 1. Add Root .gitignore
**Status**: Open
**Evidence**: Only `.serena/.gitignore` exists (contains `/cache`)
**Risk**: Future code additions won't have standard ignore patterns
**Action**: Create root `.gitignore` with common patterns

### 2. Automated Testing Strategy
**Status**: Open
**Evidence**: Zero test files, manual testing only documented
**Risk**: Init system changes may break without detection
**Action**: Consider shell-based validation tests for init phases

### 3. .claude/ Directory Strategy
**Status**: Clarified - intentional dogfooding
**Evidence**: 423+ files mirroring `.claude-template/`, untracked
**Decision**: Keep separate - `.claude/` for this project, `.claude-template/` is distributable
**Action**: Document this distinction; consider adding `.claude/` to gitignore

## P2 - Recommended

### Date-Versioned Docs
**Issue**: `docs/` files use date suffixes (e.g., `*-2025-12-09.md`)
**Risk**: May become stale if not updated
**Action**: Review for current accuracy

### Serena Memory Accumulation
**Issue**: 22+ memory files in `.serena/memories/`
**Action**: Consider cleanup of old session memories

### MCP Server Enablement
**Issue**: morphllm-fast-apply, tavily installed but not in enabled list
**Action**: Enable if needed for specific workflows

## Health Breakdown

| Category | Score | Priority |
|----------|-------|----------|
| Testing | 2/10 | P1 |
| Workflow | 5/10 | P2 |
| Hygiene | 6/10 | P1 |
| Quality | 7/10 | - |
| Architecture | 8/10 | - |
| Documentation | 9/10 | - |
| Security | 9/10 | - |
