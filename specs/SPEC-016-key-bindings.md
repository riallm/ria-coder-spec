# SPEC-016: Key Bindings

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: TUI

## 1. Overview

This specification defines all keyboard shortcuts in Ria Coder.

## 2. Global Bindings

| Key | Action | Context |
|-----|--------|---------|
| `F1` | Help | Any |
| `F2` | File browser | Any |
| `F3` | Git status | Any |
| `F4` | Build | Any |
| `F5` | Test | Any |
| `F6` | Accept changes | Review mode |
| `F7` | Reject changes | Review mode |
| `F8` | Toggle panel layout | Any |
| `F10` | Quit | Any |
| `Esc` | Cancel / Exit mode | Any |
| `Ctrl+C` | Force quit | Any |

## 3. Chat Mode Bindings

| Key | Action |
|-----|--------|
| `Enter` | Send message |
| `:` | Enter command mode |
| `/` | Enter slash command |
| `v` | Enter visual selection |
| `Tab` | Auto-complete |
| `↑` | Previous command |
| `↓` | Next command |
| `Ctrl+R` | Search history |
| `Ctrl+L` | Clear chat |

## 4. File Navigation (Vim-style)

| Key | Action |
|-----|--------|
| `j` | Down |
| `k` | Up |
| `h` | Left |
| `l` | Right |
| `gg` | Top of file |
| `G` | Bottom of file |
| `Ctrl+D` | Half page down |
| `Ctrl+U` | Half page up |
| `Ctrl+F` | Full page down |
| `Ctrl+B` | Full page up |
| `:{line}` | Go to line |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next search result |
| `N` | Previous search result |

## 5. Visual Selection Mode

| Key | Action |
|-----|--------|
| `v` | Start char selection |
| `V` | Start line selection |
| `Ctrl+V` | Start block selection |
| `y` | Copy selection |
| `e` | Explain selection |
| `r` | Refactor selection |
| `t` | Test selection |
| `f` | Fix selection |
| `Esc` | Exit visual mode |

## 6. Command Mode Bindings

| Key | Action |
|-----|--------|
| `Enter` | Execute command |
| `Tab` | Auto-complete |
| `↑` | Previous command |
| `↓` | Next command |
| `Esc` | Exit command mode |

## 7. File Browser Bindings

| Key | Action |
|-----|--------|
| `j/k` | Navigate files |
| `Enter` | Open file/directory |
| `Backspace` | Parent directory |
| `/` | Filter files |
| `.` | Show hidden files |
| `q` | Close browser |

## 8. Custom Key Bindings

Users can customize bindings in `~/.ria-coder/keybindings.toml`:

```toml
[keybindings]
"Ctrl+K" = "build"
"Ctrl+T" = "test"
"Ctrl+L" = "lint"
"Ctrl+G" = "git_status"
"F9" = "custom_command:deploy"
```

## 9. Vim Mode

Full vim compatibility when `vim_mode = true` in config:

```toml
[keybindings]
vim_mode = true
```

In vim mode:
- `:` opens command bar
- `j/k` navigate
- `i` enter insert mode (command bar)
- `Esc` exit insert mode
- All standard vim navigation works

## 10. Conflicts

| Conflict | Resolution |
|----------|-----------|
| **Terminal shortcuts** | Ria Coder bindings take priority |
| **tmux prefix** | Configurable, default Ctrl+B unaffected |
| **Screen prefix** | Ctrl+A unaffected |

## 11. References

- [SPEC-010: TUI Overview](./SPEC-010-tui-overview.md)
- [SPEC-014: Command Bar](./SPEC-014-command-bar.md)
