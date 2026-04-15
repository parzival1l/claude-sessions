# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**ThreadHop** (formerly Claude Sessions) is a single-file Textual TUI for browsing, searching, and carrying context across Claude Code session transcripts. This is a **macOS fork** of the original Hyprland/Linux tool — it replaces window manager dependencies (`hyprctl`, `wtype`) with portable process detection (`ps`, `lsof`).

The project is expanding from a transcript viewer into a cross-session context manager with FTS search, project memory, session tagging, and a skill plugin for handoff generation. See `docs/DESIGN-DECISIONS.md` for the full architecture.

## Running

```bash
# Run directly (uv auto-installs textual dependency)
./claude-sessions

# With filters
./claude-sessions --project myproject --days 7
```

No build step. The script uses `uv run --script` with PEP 723 inline metadata. Only dependency: `textual>=0.89.0`.

## Architecture

**Single file**: `claude-sessions` (≈1,345 lines Python) — everything lives here.

### Key Classes

| Class | Role |
|-------|------|
| `ClaudeSessions(App)` | Main Textual app — layout, refresh loop, keybindings, session discovery |
| `TranscriptView(VerticalScroll)` | Parses JSONL, renders conversation as `UserMessage`/`AssistantMessage`/`ToolMessage` widgets |
| `SessionItem(ListItem)` | Renders one session row: status icon (◐ working / ● active / ○ inactive) + name + age |

### Data Flow

1. **Discovery**: `_gather_session_data()` runs in a background worker every 5s — scans `~/.claude/projects/**/*.jsonl`, reads first 100 lines for metadata
2. **Active detection**: `_get_active_claude_sessions()` runs `ps -eo pid,args`, finds `claude` processes, resolves CWD via `lsof -a -d cwd -p <pid>`, matches to session IDs
3. **Display**: `_update_session_list()` diffs old/new session lists — full rebuild on change, in-place spinner updates otherwise
4. **Transcript**: `load_transcript()` parses full JSONL, strips `<system-reminder>` tags, abbreviates tool calls, mounts message widgets

### Session State

- **is_active**: A `claude` process is running for this session (matched by session ID in args or CWD)
- **is_working**: Active + recently modified + has pending tool call or last message was from user

### Persistent Config

`~/.config/claude-sessions/config.json` stores theme, custom session names, session order, and last-viewed timestamps (for unread detection).

## Hook

`hooks/track-session-pid.sh` — Claude Code `SessionStart` hook that maps session IDs to terminal PIDs via `/proc` traversal. **Linux-only** (uses `/proc/<pid>/comm` and `/proc/<pid>/stat`); not used on macOS where process detection uses `ps`/`lsof` instead.

## Styling

Textual CSS is inline in `ClaudeSessions.CSS` string. Grid layout: 2-column (36-char session list + fill transcript), 2-row (content + reply input). Message types use colored left borders and background tints.

## macOS vs Linux Differences

- **No `wtype`**: Message sending uses `claude -p --resume <id>` subprocess instead of typing into terminal windows
- **No `hyprctl`**: Active session detection via `ps`/`lsof` process scanning, not window manager queries
- **No `/proc` for hook**: The PID-tracking hook relies on `/proc` (Linux); macOS active detection bypasses it entirely
