# ThreadHop

> **ThreadHop** — cross-session context manager for Claude Code (support for Codex will be added soon)
>
> Forked from [claude-sessions](https://github.com/thomasrice/claude-sessions) by [Thomas Rice](https://www.thomasrice.com/).
> Renamed as the scope and code expanded from transcript viewing to cross-session search,
> project memory, and context handoff.

A TUI for browsing, searching, and carrying context across your Claude Code sessions.

![ThreadHop](assets/demo.png)

- **Cross-session search** — find any message across all your sessions, per-keystroke instant
- **Context carry** — select messages from one session, paste or export into another
- **Project memory** — append-only ledger of decisions, TODOs, and ADRs that persists across sessions
- **Session management** — status tags (in progress / in review / done), archiving, manual reorder
- **Handoff generation** — compress a bloated session into a brief for starting fresh
- **Multi-project** — works across independent directories, each with their own `CLAUDE.md`
- **Lightweight** — single Python file, no dependencies beyond Textual
- **Non-invasive** — doesn't launch or manage sessions, just observes and interacts

## Origin

> **macOS Port** by [@parzival1l](https://github.com/parzival1l)
> Original by [Thomas Rice](https://www.thomasrice.com/) — built for [Omarchy](https://omarchy.org) / Hyprland (Linux).
>
> ### Changes from the original fork
> - **macOS compatibility** — replaced `hyprctl`/`wtype` (Hyprland-only) with process-based session detection that works on macOS and Linux
> - **Active session detection** — scans running `claude` processes to determine which sessions are active, instead of relying on Hyprland window matching
> - **System-reminder stripping** — filters out `<system-reminder>` tags from transcript display for cleaner reading
> - **Improved transcript view** — full scrollable conversation with distinct `User`, `Assistant`, and `Tool` message widgets
> - **Session title support** — displays session titles from JSONL data, falling back to project path
> - **Day-scale age display** — shows `Xd` for sessions older than 24 hours
> - **Increased session limit** — raised `MAX_SESSIONS` from 20 to 50

## Author

- Original: [Thomas Rice](https://www.thomasrice.com/) ([@thomasrice_au](https://x.com/thomasrice_au))
- Fork & macOS port: [@parzival1l](https://github.com/parzival1l)

## Features

### Current (v1)
- **View transcripts** — read the full conversation history for any session
- **Send messages** — reply to sessions directly via `claude -p --resume`
- **Session overview** — see all active sessions with status indicators
- **Working indicator** — animated spinner shows when Claude is processing
- **Unread markers** — highlights sessions with new activity since you last viewed
- **Custom names** — label sessions for easy identification
- **Theme support** — cycle through Textual's built-in themes

### Planned
- **Message selection & copy** — select individual or ranges of messages, copy with source labels
- **Real-time search** — FTS5-powered per-keystroke search across all sessions
- **Session tags** — in progress / in review / done / archived (conductor-style)
- **Sidebar resize** — adjustable session list width
- **Temp file export** — export selected messages to `/tmp/threadhop/` for cross-session reference
- **Bookmarks** — pin important messages for later retrieval
- **Project memory ledger** — append-only record of decisions, TODOs, ADRs
- **Handoff skill** — `/threadhop:handoff <session_id>` generates compressed context via sub-agent

See [docs/DESIGN-DECISIONS.md](docs/DESIGN-DECISIONS.md) for the full architecture and implementation plan.

## Requirements

- macOS or Linux
- Python 3.11+ with [uv](https://github.com/astral-sh/uv)

## Installation

1. **Copy the main script** to somewhere in your PATH:

```bash
cp claude-sessions ~/bin/threadhop
chmod +x ~/bin/threadhop
```

2. **(Optional, Linux only)** Install the session tracking hook for PID-based matching:

```bash
mkdir -p ~/.claude/hooks
cp hooks/track-session-pid.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/track-session-pid.sh
```

Then add to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/track-session-pid.sh"
          }
        ]
      }
    ]
  }
}
```

On macOS, active session detection uses `ps`/`lsof` instead — no hook needed.

## Usage

```bash
threadhop
threadhop --project myproject --days 7
```

### Keybindings

| Key | Action |
|-----|--------|
| `j/k` | Navigate sessions |
| `Enter` | Focus reply input / Send message |
| `Alt+Enter` | Insert newline in reply |
| `Escape` | Cancel reply |
| `g` | Copy session ID to clipboard |
| `n` | Rename session |
| `t/T` | Cycle themes forward/backward |
| `r` | Refresh session list |
| `h/l` | Focus session list / transcript |
| `J/K` | Move session up/down (reorder) |
| `PgUp/PgDn` | Scroll transcript |
| `Home/End` | Jump to top/bottom of transcript |
| `q` | Quit |

## How It Works

Claude Code stores session transcripts as JSONL files in `~/.claude/projects/`. ThreadHop:

1. Scans for all session transcript files across projects
2. Finds running Claude processes via `ps`, resolves working directories via `lsof`
3. Matches sessions to active processes by session ID or CWD
4. Displays transcripts and allows sending messages via `claude -p --resume`

## Configuration

Settings are currently stored in `~/.config/claude-sessions/config.json` (will migrate to `~/.config/threadhop/` with SQLite in Phase 1):

- Theme preference
- Custom session names
- Session ordering
- Last viewed timestamps (for unread detection)

## Documentation

- [Design Decisions & Implementation Plan](docs/DESIGN-DECISIONS.md) — ADRs, schema, TODO list, skill plugin architecture
- [General Learnings](docs/general-learnings.md) — cross-session context patterns, applicable beyond this repo

## License

MIT
