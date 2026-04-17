# SPEC-014: Command Bar

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: TUI

## 1. Overview

The Command Bar is the primary input area for user commands and natural language requests.

## 2. Layout

```
┌─────────────────────────────────────────────────────────┐
│  💬 > Add error handling to the main function           │
│       ^^^ cursor                                        │
└─────────────────────────────────────────────────────────┘
```

## 3. Input Modes

| Mode | Prefix | Description |
|------|--------|-------------|
| **Natural Language** | None | Regular conversation |
| **Command** | `:` | Direct tool execution |
| **Slash Command** | `/` | Agent workflow commands |
| **Search** | `/` (in file panel) | File content search |

## 4. Natural Language Mode

Free-form text for agent requests:

```
> Add input validation to the config parser
> Why is this test failing?
> Explain the authentication flow
> Refactor the error handling
```

## 5. Command Mode (`:` prefix)

Direct tool commands:

| Command | Description |
|---------|-------------|
| `:build` | Run project build |
| `:test` | Run test suite |
| `:lint` | Run linter |
| `:git status` | Show git status |
| `:git diff` | Show unstaged changes |
| `:files` | List project files |
| `:grep "pattern"` | Search codebase |
| `:undo` | Revert last change |
| `:redo` | Redo reverted change |
| `:clear` | Clear chat history |
| `:quit` | Exit Ria Coder |

## 6. Slash Commands

Agent workflow commands:

| Command | Description |
|---------|-------------|
| `/explain` | Explain selected code |
| `/refactor` | Refactor selected code |
| `/test` | Generate tests for selection |
| `/fix` | Fix errors in selection |
| `/doc` | Generate documentation |
| `/review` | Review selected code |

## 7. Auto-Completion

| Context | Completions |
|---------|-------------|
| **Command mode** | Available commands |
| **File paths** | File system entries |
| **Git refs** | Branches, tags |
| **Slash commands** | Available /commands |

### 7.1 Completion Display

```
💬 > :git 
     git status    git diff    git add    git commit    git log
     ^^^^^^^^^^ highlighted (first match)
```

## 8. Command History

| Key | Action |
|-----|--------|
| `↑` | Previous command |
| `↓` | Next command |
| `Ctrl+R` | Reverse search history |

History is persisted across sessions in `~/.ria-coder/history.json`.

## 9. Input Editing

| Key | Action |
|-----|--------|
| `Ctrl+A` | Beginning of line |
| `Ctrl+E` | End of line |
| `Ctrl+U` | Delete to beginning |
| `Ctrl+K` | Delete to end |
| `Ctrl+W` | Delete previous word |
| `Ctrl+Left` | Previous word |
| `Ctrl+Right` | Next word |

## 10. Visual Indicators

| Indicator | Meaning |
|-----------|---------|
| `💬 >` | Natural language mode |
| `🔧 :` | Command mode |
| `⚡ /` | Slash command mode |
| `🔍 /` | Search mode (in file panel) |

## 11. Multi-line Input

Press `Alt+Enter` for new line in multi-line mode:

```
💬 > Write a function that:
     1. Reads a config file
     2. Validates all required fields
     3. Returns a Config struct or error
     [Alt+Enter to send]
```

## 12. References

- [SPEC-010: TUI Overview](./SPEC-010-tui-overview.md)
- [SPEC-016: Key Bindings](./SPEC-016-key-bindings.md)
