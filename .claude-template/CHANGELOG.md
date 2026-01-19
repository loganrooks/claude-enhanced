# Changelog

All notable changes to the claude-enhanced template.

## [1.1.0] - 2026-01-09

### Added
- `formats/` directory for schema/format specifications (separated from guides)
- `decision-capture.md` guide for ADR workflow
- `adr-template.md` template for Architecture Decision Records
- `session-handoff.md` template with correct audience guidance
- `session-log-entry.md` template for durable session history
- VERSION file for tracking template version
- CHANGELOG.md for tracking changes

### Changed
- `resume.md`: Added Step 0 requiring Serena activation before memory operations
- `resume.md`: Now loads both `project_overview` and `roadmap` as core memories
- `checkpoint.md`: Added Step 0 for persisting decisions (pending_decisions → ADRs)
- `checkpoint.md`: Added Step 2.5 verification gate before git operations
- `checkpoint.md`: Emphasized timestamp format (YYYYMMDD_HHMM) for uniqueness
- `signal.md`: Updated references from guides/ to formats/ for signal-format.md

### Moved
- `signal-format.md`: guides/ → formats/
- `serena-memory-schemas.md`: guides/ → formats/

### Fixed
- Serena memory operations now reliably work by requiring activation first
- Checkpoint verification prevents stale memories being committed

## [1.0.0] - 2026-01-08

Initial release with:
- Core commands: init, signal, checkpoint, resume
- 17 guides for development workflows
- 9 init-agents for project analysis
- 2 templates for CLAUDE.md and settings.json generation
