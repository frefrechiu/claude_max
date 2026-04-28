# claude_max

Windows right-click context menu shortcuts for [Claude Code](https://docs.claude.com/en/docs/claude-code/overview). Adds a **Claude Code** submenu when you right-click on a folder, in folder background, or on a drive root — so you can launch Claude Code in any directory with one click, in whichever mode you want.

## Variants

| Entry | What it runs |
|---|---|
| Open (effort max + skip perms) | `claude --dangerously-skip-permissions "/effort max"` |
| Open (fast + skip perms) | `claude --dangerously-skip-permissions "/fast"` |
| Open (skip perms only) | `claude --dangerously-skip-permissions` |
| Open (default) | `claude` |
| Continue last session | `claude -c --dangerously-skip-permissions` |
| Resume (pick session) | `claude -r --dangerously-skip-permissions` |

The trailing slash command (`/effort max`, `/fast`) is sent as the first message — Claude Code processes it as a slash command on startup.

## Install

1. Download [`install_claude_max.reg`](install_claude_max.reg)
2. Double-click → confirm the registry prompt
3. Right-click any folder → **Claude Code** → pick a variant

> On Windows 11, you may need to click **Show more options** (or hold `Shift` while right-clicking) to see the entry.

## Uninstall

Double-click [`uninstall_claude_max.reg`](uninstall_claude_max.reg). Removes both the new submenu and an older single-entry version if you'd previously installed one.

## Requirements

- Windows 10 / 11
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) installed and on `PATH`
  ```
  npm i -g @anthropic-ai/claude-code
  ```
  Verify with `where claude` in cmd. If the menu fires and the window flashes shut, `claude` isn't on PATH.

## Notes

- All entries are written under `HKEY_CURRENT_USER` — **no admin rights needed**, and no effect on other users on the machine.
- `--dangerously-skip-permissions` skips per-tool confirmation prompts. Convenience at the cost of the safety net — use deliberately.
- Customise it: open the `.reg` in a text editor and change the commands or `MUIVerb` labels to whatever you want.

## License

MIT — do whatever you want with it.
