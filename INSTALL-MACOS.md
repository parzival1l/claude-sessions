# Claude Sessions - macOS Installation Guide

This guide covers installing Claude Sessions on macOS. The original tool was built for Hyprland (Linux), so some features have limited functionality on macOS.

## Requirements

- macOS
- Python 3.11+ with [uv](https://github.com/astral-sh/uv)
- `jq` (for the hook script)

```bash
# Install uv if you don't have it
brew install uv

# Install jq if you don't have it
brew install jq
```

## Installation

### Step 1: Add `~/bin` to your PATH

Add the following to your `~/.zshrc` (if not already there):

```bash
export PATH="$HOME/bin:$PATH"
```

Then reload your shell:

```bash
source ~/.zshrc
```

### Step 2: Copy the main script

```bash
mkdir -p ~/bin
cp claude-sessions ~/bin/
chmod +x ~/bin/claude-sessions
```

### Step 3: Install the session tracking hook

```bash
mkdir -p ~/.claude/hooks
cp hooks/track-session-pid.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/track-session-pid.sh
```

### Step 4: Configure Claude to use the hook

Add the following to your `~/.claude/settings.json` under `"hooks"`. If you already have a `"SessionStart"` entry, add the new hook object to the existing array:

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

**Example** — merging with an existing `SessionStart` hook:

```json
"SessionStart": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "~/.claude/hooks/track-session-pid.sh"
      }
    ]
  },
  {
    "matcher": "",
    "hooks": [
      {
        "type": "command",
        "command": "/path/to/your/existing-hook.sh"
      }
    ]
  }
]
```

## Usage

```bash
claude-sessions
```

## macOS Feature Compatibility

| Feature | Status | Notes |
|---|---|---|
| View transcripts | Works | Full conversation history for any session |
| Session overview | Works | All sessions listed (defaults to "All" mode) |
| Working indicator | Works | Animated spinner when Claude is processing |
| Unread markers | Works | Highlights sessions with new activity |
| Custom names | Works | Press `n` to rename sessions |
| Theme support | Works | Press `t`/`T` to cycle themes |
| Navigate sessions | Works | `j`/`k` to move up/down |
| Send messages | No | Requires `wtype` (Wayland-only) |
| Go to session window | No | Requires `hyprctl` (Hyprland-only) |
| Active session detection | Partial | Window matching unavailable; shows all sessions instead |

## Keybindings

| Key | Action | macOS |
|---|---|---|
| `j/k` | Navigate sessions | Works |
| `Enter` | Focus reply input | Works (sending won't reach the terminal) |
| `Escape` | Cancel reply | Works |
| `n` | Rename session | Works |
| `a` | Toggle all/active sessions | Works |
| `t/T` | Cycle themes | Works |
| `r` | Refresh session list | Works |
| `PgUp/PgDn` | Scroll transcript | Works |
| `q` | Quit | Works |
| `g` | Go to session window | No (requires Hyprland) |
| `Ctrl+E` | Edit reply in $EDITOR | Works |

## Troubleshooting

### `command not found: claude-sessions`

Make sure `~/bin` is in your PATH:

```bash
echo $PATH | tr ':' '\n' | grep bin
```

If `~/bin` is missing, add it to `~/.zshrc` and run `source ~/.zshrc`.

### No sessions showing up

- Ensure you have active or recent Claude Code sessions
- Sessions are stored in `~/.claude/projects/` — verify this directory exists and contains `.jsonl` files
- Press `a` to toggle between All/Active mode

### TUI crashes or doesn't render

- Ensure you have Python 3.11+: `python3 --version`
- Ensure `uv` is installed: `uv --version`
- Try running directly: `uv run --script ~/bin/claude-sessions`
