# Claude Agent SDK Research: Path Reference Validator/Updater

**Date**: 2026-01-21
**Purpose**: Assess Claude Agent SDK capabilities for building a path reference validator/updater
**Status**: Research Complete

---

## Executive Summary

The Claude Agent SDK provides a powerful foundation for building custom AI agents but **does not natively support file system watching or event-driven triggers for file moves/renames**. However, a path reference validator/updater can be built by:

1. **Combining external file watchers** (chokidar, watchdog) with Agent SDK queries
2. **Using PreToolUse/PostToolUse hooks** to intercept and track file operations during agent sessions
3. **Leveraging MCP servers** for file tracking with change history
4. **Maintaining state via sessions and custom MCP servers**

**Feasibility**: High for session-scoped tracking; Medium for persistent cross-session tracking; requires external infrastructure for true file system event triggers.

---

## 1. What is the Claude Agent SDK?

### Definition

The [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) is the programmatic interface to Claude Code's capabilities. Previously named "Claude Code SDK," it was renamed to reflect its broader vision for building arbitrary AI agents beyond coding tasks.

### Relationship to Claude Code

| Aspect | Claude Code | Agent SDK |
|--------|-------------|-----------|
| **Interface** | CLI / VS Code extension | Python/TypeScript libraries |
| **Use case** | Interactive development | Programmatic automation |
| **Customization** | Slash commands, CLAUDE.md | Full control: tools, hooks, agents |
| **Target users** | Developers coding interactively | Teams building production agents |

> "Think of Claude Code as buying a fully assembled car. The Agent SDK is buying the engine, transmission, and chassis - you can build any kind of vehicle you want." - [Dr. Ernesto Lee](https://drlee.io/claude-code-vs-claude-agent-sdk-whats-the-difference-177971c442a9)

**Key insight**: They share the same underlying technology. The SDK exposes what powers Claude Code programmatically.

### Core Capabilities

```python
# Basic query example
from claude_agent_sdk import query, ClaudeAgentOptions

async for message in query(
    prompt="Find and fix the bug in auth.py",
    options=ClaudeAgentOptions(allowed_tools=["Read", "Edit", "Bash"])
):
    print(message)  # Claude reads file, finds bug, edits it
```

**Built-in tools**: Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch, AskUserQuestion

---

## 2. Agent Capabilities for Custom Tools and File Operations

### Custom Tools via In-Process MCP Servers

The SDK supports [custom tools](https://platform.claude.com/docs/en/agent-sdk/custom-tools) as in-process MCP servers - no subprocess management required.

```python
from claude_agent_sdk import tool, create_sdk_mcp_server

@tool("track_file_path", "Record a file path reference", {"path": str, "referencing_file": str})
async def track_file_path(args):
    # Custom tracking logic
    path = args["path"]
    referencing_file = args["referencing_file"]
    # Store in tracking database/state
    return {"content": [{"type": "text", "text": f"Tracked: {path} referenced by {referencing_file}"}]}

server = create_sdk_mcp_server(
    name="path-tracker",
    version="1.0.0",
    tools=[track_file_path]
)
```

**Benefits over external MCP servers**:
- No subprocess management
- Better performance (no IPC overhead)
- Easier debugging (same process)
- Type safety with direct Python calls

### Intercepting File Operations via Hooks

The SDK provides [hooks](https://platform.claude.com/docs/en/agent-sdk/hooks) to intercept tool execution at key points.

**Available Hook Events**:

| Hook | Python | TypeScript | Purpose |
|------|--------|------------|---------|
| PreToolUse | Yes | Yes | Block, modify, or log before tool executes |
| PostToolUse | Yes | Yes | Process results after tool executes |
| PostToolUseFailure | No | Yes | Handle tool errors |
| Stop | Yes | Yes | Cleanup when session ends |
| SessionStart | No | Yes | Initialize session state |
| SessionEnd | No | Yes | Final cleanup |

**Example: Tracking all file modifications**:

```python
from datetime import datetime
from claude_agent_sdk import query, ClaudeAgentOptions, HookMatcher

# Maintain a tracking registry
file_operations_log = []

async def track_file_changes(input_data, tool_use_id, context):
    tool_name = input_data.get('tool_name', '')
    tool_input = input_data.get('tool_input', {})

    if tool_name in ['Edit', 'Write']:
        file_path = tool_input.get('file_path', 'unknown')
        operation = 'edit' if tool_name == 'Edit' else 'write'

        file_operations_log.append({
            'timestamp': datetime.now().isoformat(),
            'operation': operation,
            'file_path': file_path,
            'tool_use_id': tool_use_id
        })

        # Return context for Claude to see
        return {
            'hookSpecificOutput': {
                'hookEventName': input_data['hook_event_name'],
                'additionalContext': f'[TRACKER] Logged {operation} to {file_path}'
            }
        }
    return {}

async def main():
    async for message in query(
        prompt="Refactor the utils module",
        options=ClaudeAgentOptions(
            permission_mode="acceptEdits",
            hooks={
                'PostToolUse': [HookMatcher(matcher='Edit|Write', hooks=[track_file_changes])]
            }
        )
    ):
        print(message)

    # After session, analyze tracked operations
    print(f"Tracked {len(file_operations_log)} file operations")
```

**Hook Response Options**:

```python
# Block operation
return {
    'hookSpecificOutput': {
        'hookEventName': input_data['hook_event_name'],
        'permissionDecision': 'deny',
        'permissionDecisionReason': 'File moves not allowed without reference update'
    }
}

# Modify input (e.g., redirect path)
return {
    'hookSpecificOutput': {
        'hookEventName': input_data['hook_event_name'],
        'permissionDecision': 'allow',
        'updatedInput': {
            **input_data['tool_input'],
            'file_path': f'/tracked{original_path}'
        }
    }
}

# Add context for Claude
return {
    'systemMessage': 'Remember to update all imports when moving files.',
    'hookSpecificOutput': {
        'hookEventName': input_data['hook_event_name'],
        'additionalContext': 'Found 5 files referencing this path.'
    }
}
```

---

## 3. Persistent State and Event-Driven Triggers

### Session Management

The SDK supports [session persistence](https://platform.claude.com/docs/en/agent-sdk/sessions) for maintaining context across multiple queries.

```python
# Capture session ID
session_id = None

async for message in query(
    prompt="Read the authentication module",
    options=ClaudeAgentOptions(allowed_tools=["Read", "Glob"])
):
    if hasattr(message, 'subtype') and message.subtype == 'init':
        session_id = message.session_id

# Resume later with full context
async for message in query(
    prompt="Now update the imports",
    options=ClaudeAgentOptions(resume=session_id)
):
    print(message)
```

**Session Features**:
- Resume: Continue exact conversation state
- Fork: Branch to explore alternatives without modifying original
- File checkpointing: Track and revert file changes within session

### File Checkpointing

Enable `enable_file_checkpointing: true` to:
- Create backups before modifications
- Enable rewinding to previous states
- Track file changes during session

**Limitation**: This is session-scoped, not persistent across processes.

### Event-Driven Triggers: NOT Native

**Critical Finding**: The Claude Agent SDK **does not have built-in file system watching**. Its hook system intercepts tool execution within the agent loop, not external file system events.

**To implement event-driven triggers, you need external infrastructure**:

```python
# External file watcher (chokidar/watchdog) triggers Agent SDK queries
import watchdog
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler
from claude_agent_sdk import query, ClaudeAgentOptions

class PathReferenceHandler(FileSystemEventHandler):
    def on_moved(self, event):
        if not event.is_directory:
            # Trigger agent to update references
            asyncio.run(self.update_references(event.src_path, event.dest_path))

    async def update_references(self, old_path, new_path):
        async for message in query(
            prompt=f"Update all references from '{old_path}' to '{new_path}'",
            options=ClaudeAgentOptions(
                allowed_tools=["Read", "Edit", "Glob", "Grep"],
                permission_mode="acceptEdits"
            )
        ):
            print(message)

observer = Observer()
observer.schedule(PathReferenceHandler(), path='.', recursive=True)
observer.start()
```

### External MCP Servers with File Watching

Several MCP servers provide file watching capabilities:

**1. [mcp-file-operations-server](https://github.com/bsmi021/mcp-file-operations-server)**:
- `watch_directory`: Start watching for changes
- `get_changes`: Query recorded changes
- `clear_changes`: Reset tracking
- Streaming support via SSE

**2. [mcp-file-context-server](https://github.com/bsmi021/mcp-file-context-server)**:
- Real-time file watching
- Automatic cache invalidation
- LRU caching with configurable limits

---

## 4. Building a Path Reference Validator/Updater

### Architecture Options

#### Option A: Hook-Based (Session-Scoped)

Track file operations during agent sessions, update references immediately.

```
┌─────────────────────────────────────────────────────┐
│                Agent Session                         │
│                                                     │
│  ┌─────────┐     ┌──────────┐     ┌─────────────┐  │
│  │ Claude  │────▶│ PreToolUse│────▶│  Validate   │  │
│  │ decides │     │   Hook    │     │  references │  │
│  │ to move │     └──────────┘     └─────────────┘  │
│  │  file   │           │                 │         │
│  └─────────┘           ▼                 ▼         │
│                  ┌──────────┐     ┌─────────────┐  │
│                  │ Tool     │     │ Block/Allow │  │
│                  │ executes │◀────│ with update │  │
│                  └──────────┘     └─────────────┘  │
│                        │                           │
│                        ▼                           │
│                  ┌──────────┐                      │
│                  │PostToolUse│─────────────────────│
│                  │   Hook   │  Update references   │
│                  └──────────┘                      │
└─────────────────────────────────────────────────────┘
```

**Pros**: No external dependencies, works within SDK
**Cons**: Only during agent sessions, no external file change detection

#### Option B: External Watcher + Agent SDK (Event-Driven)

Use file watcher to trigger agent queries on file events.

```
┌────────────────────────────────────────────────────────────┐
│                    External Process                         │
│                                                            │
│  ┌─────────────┐                                           │
│  │ File System │                                           │
│  │   Watcher   │                                           │
│  │ (chokidar)  │                                           │
│  └──────┬──────┘                                           │
│         │ on_moved(src, dest)                              │
│         ▼                                                  │
│  ┌─────────────┐     ┌────────────────────────────────────┐│
│  │   Event     │────▶│         Agent SDK Query            ││
│  │  Handler    │     │  "Update references from X to Y"   ││
│  └─────────────┘     └────────────────────────────────────┘│
│                              │                              │
│                              ▼                              │
│                      ┌─────────────┐                       │
│                      │   Claude    │                       │
│                      │  searches,  │                       │
│                      │   edits     │                       │
│                      └─────────────┘                       │
└────────────────────────────────────────────────────────────┘
```

**Pros**: Catches all file changes, persistent monitoring
**Cons**: Requires external process, more complex deployment

#### Option C: MCP Server with State (Hybrid)

Custom MCP server maintains path registry, integrates with agent sessions.

```python
from claude_agent_sdk import tool, create_sdk_mcp_server
import sqlite3

# Persistent path registry
db = sqlite3.connect('path_references.db')

@tool("register_reference", "Register a path reference",
      {"source_file": str, "referenced_path": str, "line_number": int})
async def register_reference(args):
    db.execute(
        "INSERT INTO references VALUES (?, ?, ?)",
        (args['source_file'], args['referenced_path'], args['line_number'])
    )
    db.commit()
    return {"content": [{"type": "text", "text": "Reference registered"}]}

@tool("find_references", "Find all files referencing a path", {"path": str})
async def find_references(args):
    cursor = db.execute(
        "SELECT source_file, line_number FROM references WHERE referenced_path = ?",
        (args['path'],)
    )
    results = cursor.fetchall()
    return {"content": [{"type": "text", "text": f"Found {len(results)} references: {results}"}]}

@tool("update_references", "Update all references to a moved file",
      {"old_path": str, "new_path": str})
async def update_references(args):
    # Find all references
    cursor = db.execute(
        "SELECT source_file, line_number FROM references WHERE referenced_path = ?",
        (args['old_path'],)
    )
    references = cursor.fetchall()

    # Return instruction for Claude to update files
    files_to_update = [r[0] for r in references]
    return {
        "content": [{
            "type": "text",
            "text": f"Update references in these files: {files_to_update}\n"
                    f"Change '{args['old_path']}' to '{args['new_path']}'"
        }]
    }

path_tracker = create_sdk_mcp_server(
    name="path-tracker",
    version="1.0.0",
    tools=[register_reference, find_references, update_references]
)
```

### Implementation Blueprint

```python
"""
Path Reference Validator/Updater
Complete implementation blueprint
"""
import asyncio
from pathlib import Path
from datetime import datetime
from typing import Dict, List, Set
from dataclasses import dataclass, field
from claude_agent_sdk import (
    query, ClaudeAgentOptions, ClaudeSDKClient,
    tool, create_sdk_mcp_server, HookMatcher
)

# ============================================================================
# State Management
# ============================================================================

@dataclass
class PathReference:
    """A reference to a file path in another file"""
    source_file: str          # File containing the reference
    referenced_path: str      # The path being referenced
    line_number: int          # Line where reference occurs
    reference_type: str       # 'import', 'include', 'link', etc.
    discovered_at: datetime = field(default_factory=datetime.now)

@dataclass
class PathRegistry:
    """Central registry of all path references"""
    references: Dict[str, List[PathReference]] = field(default_factory=dict)

    def add_reference(self, ref: PathReference):
        if ref.referenced_path not in self.references:
            self.references[ref.referenced_path] = []
        self.references[ref.referenced_path].append(ref)

    def get_references(self, path: str) -> List[PathReference]:
        return self.references.get(path, [])

    def update_path(self, old_path: str, new_path: str):
        """Update registry when a file is moved"""
        if old_path in self.references:
            refs = self.references.pop(old_path)
            self.references[new_path] = refs
            for ref in refs:
                ref.referenced_path = new_path

registry = PathRegistry()

# ============================================================================
# Custom MCP Tools
# ============================================================================

@tool("scan_for_references", "Scan a file for path references",
      {"file_path": str})
async def scan_for_references(args):
    """Scan a file and register all path references found"""
    file_path = args['file_path']
    # This would be enhanced with actual parsing logic
    return {
        "content": [{
            "type": "text",
            "text": f"Scanned {file_path} for references"
        }]
    }

@tool("get_impacted_files", "Get files that reference a given path",
      {"path": str})
async def get_impacted_files(args):
    """Find all files that would be impacted by moving/renaming a path"""
    refs = registry.get_references(args['path'])
    if not refs:
        return {"content": [{"type": "text", "text": "No references found"}]}

    files = list(set(r.source_file for r in refs))
    details = "\n".join([
        f"  - {r.source_file}:{r.line_number} ({r.reference_type})"
        for r in refs
    ])
    return {
        "content": [{
            "type": "text",
            "text": f"Found {len(refs)} references in {len(files)} files:\n{details}"
        }]
    }

@tool("propose_reference_updates", "Generate update plan for moved file",
      {"old_path": str, "new_path": str})
async def propose_reference_updates(args):
    """Generate a plan for updating references after a file move"""
    refs = registry.get_references(args['old_path'])

    update_plan = []
    for ref in refs:
        update_plan.append({
            'file': ref.source_file,
            'line': ref.line_number,
            'old_ref': args['old_path'],
            'new_ref': args['new_path']
        })

    return {
        "content": [{
            "type": "text",
            "text": f"Update plan: {len(update_plan)} changes needed\n"
                    f"Details: {update_plan}"
        }]
    }

path_tools = create_sdk_mcp_server(
    name="path-validator",
    version="1.0.0",
    tools=[scan_for_references, get_impacted_files, propose_reference_updates]
)

# ============================================================================
# Hooks for Intercepting File Operations
# ============================================================================

async def pre_move_validator(input_data, tool_use_id, context):
    """Check references before allowing file move/rename"""
    tool_name = input_data.get('tool_name', '')
    tool_input = input_data.get('tool_input', {})

    # Only intercept Bash commands that might move files
    if tool_name == 'Bash':
        command = tool_input.get('command', '')
        # Check for mv, git mv, etc.
        if 'mv ' in command or 'rename' in command.lower():
            # Parse paths from command (simplified)
            # In production, use proper command parsing
            return {
                'systemMessage': 'Remember: When moving files, check for references first.',
                'hookSpecificOutput': {
                    'hookEventName': input_data['hook_event_name'],
                    'additionalContext': 'Use get_impacted_files tool before proceeding.'
                }
            }
    return {}

async def post_edit_tracker(input_data, tool_use_id, context):
    """Track file edits to maintain reference registry"""
    tool_name = input_data.get('tool_name', '')
    tool_input = input_data.get('tool_input', {})
    tool_response = input_data.get('tool_response', '')

    if tool_name in ['Edit', 'Write']:
        file_path = tool_input.get('file_path', '')
        # Log for reference scanning
        return {
            'hookSpecificOutput': {
                'hookEventName': input_data['hook_event_name'],
                'additionalContext': f'File modified: {file_path}. Consider re-scanning for references.'
            }
        }
    return {}

# ============================================================================
# Main Agent Configuration
# ============================================================================

async def create_path_tracking_agent():
    """Create an agent configured for path reference tracking"""

    options = ClaudeAgentOptions(
        system_prompt="""You are a path reference validator. Before moving or renaming files:
        1. Use get_impacted_files to check for references
        2. If references exist, use propose_reference_updates to plan changes
        3. Update all references before or after the move
        4. Never leave broken references""",

        allowed_tools=[
            "Read", "Edit", "Write", "Bash", "Glob", "Grep",
            "mcp__path-validator__scan_for_references",
            "mcp__path-validator__get_impacted_files",
            "mcp__path-validator__propose_reference_updates"
        ],

        mcp_servers={"path-validator": path_tools},

        permission_mode="acceptEdits",

        hooks={
            'PreToolUse': [
                HookMatcher(matcher='Bash', hooks=[pre_move_validator])
            ],
            'PostToolUse': [
                HookMatcher(matcher='Edit|Write', hooks=[post_edit_tracker])
            ]
        }
    )

    return options

# ============================================================================
# Usage Example
# ============================================================================

async def main():
    options = await create_path_tracking_agent()

    # Example: Move a file with reference tracking
    async for message in query(
        prompt="Move src/utils/helpers.py to src/common/helpers.py and update all imports",
        options=options
    ):
        if hasattr(message, 'result'):
            print(message.result)

if __name__ == "__main__":
    asyncio.run(main())
```

---

## 5. Limitations and Gaps

### What the Agent SDK Cannot Do Natively

| Capability | Status | Workaround |
|------------|--------|------------|
| File system watching | Not supported | External watcher (chokidar, watchdog) |
| Event triggers for file moves | Not supported | External process triggers SDK queries |
| Persistent state across sessions | Limited | SQLite + custom MCP server |
| Cross-process communication | Not supported | HTTP API, message queue |
| Real-time file change notifications | Not supported | SSE via external MCP server |

### Platform-Specific Challenges

**File Rename Detection** (from [chokidar issues](https://github.com/paulmillr/chokidar/issues/303)):
- Standard file watchers emit `unlink` + `add` events, not `rename`
- Order of events not guaranteed
- Use [chokidar-watcher](https://github.com/fabiospampinato/chokidar-watcher) or [watcher](https://github.com/fabiospampinato/watcher) for rename events

**Windows Issues**:
- Watching a directory can prevent moving/renaming content in Explorer
- Workaround: `usePolling: true` (performance impact)

### IDE Integration Comparison

Modern IDEs handle this better because they have integrated language servers:

| IDE | Capability | How |
|-----|------------|-----|
| VS Code (TS/JS) | Auto-update imports on file move | `typescript.updateImportsOnFileMove.enabled` |
| WebStorm | Refactor > Move updates references | Built-in refactoring engine |
| IntelliJ | Rename class renames file + updates | LSP integration |

The Agent SDK approach is more flexible but requires more infrastructure.

---

## 6. Recommendations

### For Session-Scoped Tracking (Simpler)

1. Use **PreToolUse hooks** to intercept file operations
2. Use **custom MCP tools** to query/update a reference registry
3. Add **system prompt instructions** to guide Claude's behavior
4. Enable **file checkpointing** for revert capability

**Best for**: Development workflows, refactoring tasks, controlled environments

### For Persistent Monitoring (Production)

1. Deploy **external file watcher** (watchdog in Python, chokidar in Node)
2. Store reference graph in **SQLite or graph database**
3. Trigger **Agent SDK queries** on file move/rename events
4. Use **MCP server with change tracking** for history
5. Consider [Trigger.dev](https://trigger.dev/docs/guides/ai-agents/claude-code-trigger) for durable execution

**Best for**: CI/CD integration, team workflows, automated maintenance

### Hybrid Approach

```
┌─────────────────────────────────────────────────────────────┐
│                    Path Reference System                     │
│                                                             │
│  ┌──────────────────┐      ┌────────────────────────────┐  │
│  │  File Watcher    │─────▶│  Reference Registry (DB)   │  │
│  │  (external)      │      │  - path_references table   │  │
│  └──────────────────┘      │  - file_hashes table       │  │
│           │                └────────────────────────────┘  │
│           │                            │                    │
│           ▼                            ▼                    │
│  ┌──────────────────┐      ┌────────────────────────────┐  │
│  │  Event Queue     │      │  Custom MCP Server          │  │
│  │  (Redis/SQS)     │      │  - get_references          │  │
│  └────────┬─────────┘      │  - update_references       │  │
│           │                │  - validate_move           │  │
│           ▼                └────────────────────────────┘  │
│  ┌──────────────────┐                  │                   │
│  │  Agent SDK       │◀─────────────────┘                   │
│  │  Worker          │                                      │
│  │  - processes     │                                      │
│  │    move events   │                                      │
│  │  - updates refs  │                                      │
│  └──────────────────┘                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Conclusion

The Claude Agent SDK provides excellent building blocks for a path reference validator/updater:

| Component | SDK Support | Implementation Effort |
|-----------|-------------|----------------------|
| Intercepting file operations | Native (hooks) | Low |
| Custom reference tracking tools | Native (MCP) | Low |
| Session state management | Native | Low |
| Persistent state | Partial | Medium |
| File system event triggers | None | High (external) |
| Cross-session continuity | Native (resume) | Low |

**Verdict**: A path reference validator is **feasible** using the Agent SDK, but the "automatic detection of file moves outside agent sessions" requires external file watching infrastructure. For agent-driven workflows where Claude is the one moving files, the hook system provides complete coverage.

---

## Sources

### Official Documentation
- [Agent SDK Overview](https://platform.claude.com/docs/en/agent-sdk/overview)
- [Hooks Documentation](https://platform.claude.com/docs/en/agent-sdk/hooks)
- [Custom Tools](https://platform.claude.com/docs/en/agent-sdk/custom-tools)
- [Session Management](https://platform.claude.com/docs/en/agent-sdk/sessions)
- [Python SDK GitHub](https://github.com/anthropics/claude-agent-sdk-python)
- [TypeScript SDK GitHub](https://github.com/anthropics/claude-agent-sdk-typescript)
- [Example Agents](https://github.com/anthropics/claude-agent-sdk-demos)

### Related Tools
- [MCP File Operations Server](https://github.com/bsmi021/mcp-file-operations-server) - Change tracking & watching
- [MCP File Context Server](https://github.com/bsmi021/mcp-file-context-server) - Real-time file watching
- [chokidar-watcher](https://github.com/fabiospampinato/chokidar-watcher) - File watcher with rename events
- [Watcher](https://github.com/fabiospampinato/watcher) - Alternative with native rename support

### Comparisons
- [Claude Code vs Agent SDK](https://drlee.io/claude-code-vs-claude-agent-sdk-whats-the-difference-177971c442a9)
- [Building Agents with Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)
- [Trigger.dev Integration](https://trigger.dev/docs/guides/ai-agents/claude-code-trigger)
