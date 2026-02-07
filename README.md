# vhs-recording-skill

**VHS Demo Recording Skill for Claude Code**

Expert knowledge for creating reliable [VHS](https://github.com/charmbracelet/vhs) demo recordings, especially for TUI applications that interact with tmux. Encapsulates hard-won debugging knowledge into an actionable skill.

## Why This Exists

Creating VHS demo recordings for TUI apps sounds simple but is full of subtle pitfalls:

- Background processes corrupt the TUI's alternate screen buffer
- tmux sessions don't inherit PATH from the recording shell
- Non-atomic file writes cause race conditions and UI flicker
- macOS config paths differ from Linux (`~/Library/Application Support/` vs `~/.config/`)
- GIF verification tools only show one frame, hiding broken animations
- `set -euo pipefail` + output suppression = silent script death

This skill packages these lessons so you don't have to learn them the hard way.

## What It Covers

| Pitfall | Solution |
|---------|----------|
| Background stdout corrupts TUI | `exec >/dev/null 2>&1` in all background scripts |
| GIF appears blank in review | Extract frames with `ffmpeg` for multi-point inspection |
| Fake commands not found in tmux | `tmux set-option -g default-command` + `set-environment -g PATH` |
| State file race conditions | Atomic writes (tmp → rename) + defensive read guards |
| Wrong config path on macOS | Verify actual `dirs::config_dir()` path per OS |
| Scripts fail silently | `bash -x` with trace redirected to log file |
| Timing mismatches | Account for tmux startup, shell init, and TUI refresh intervals |

## Installation

### Option 1: One-command install

```bash
npx add-skill Ischca/vhs-recording-skill
```

### Option 2: Clone to skills directory

```bash
cd ~/.claude/skills
git clone https://github.com/Ischca/vhs-recording-skill.git vhs-recording
```

Or manually place `SKILL.md` in `~/.claude/skills/vhs-recording/`.

## Usage

```
/vhs-recording create my-demo       # Create a new .tape file with best practices
/vhs-recording debug my-demo.tape   # Diagnose why a recording is broken
/vhs-recording record my-demo.tape  # Record and verify the output
```

## Includes

- **8 documented pitfalls** with concrete solutions
- **VHS tape template** with theme, timing, and structure
- **10-point debug checklist** ordered by likelihood
- **Recording workflow** from clean state to verified output

## Requirements

- [VHS](https://github.com/charmbracelet/vhs) (`brew install vhs`)
- [ffmpeg](https://ffmpeg.org/) (for GIF verification)
- tmux

## License

MIT
