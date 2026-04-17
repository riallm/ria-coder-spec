# SPEC-017: Color Themes

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: TUI

## 1. Overview

This specification defines the color theme system for Ria Coder's TUI.

## 2. Built-in Themes

| Theme | Background | Primary | Accent | Purpose |
|-------|-----------|---------|--------|---------|
| **default** | Terminal default | Cyan | Green | Balanced |
| **dark** | #1e1e2e | #89b4fa | #a6e3a1 | Dark mode |
| **monokai** | #272822 | #f92672 | #a6e22e | Monokai palette |
| **gruvbox** | #282828 | #83a598 | #b8bb26 | Gruvbox dark |
| **nord** | #2e3440 | #88c0d0 | #a3be8c | Nord frost |
| **solarized** | #002b36 | #268bd2 | #859900 | Solarized dark |
| **light** | #ffffff | #0066cc | #009900 | Light mode |

## 3. Color Assignments

### 3.1 Semantic Colors

| Element | Color Variable |
|---------|---------------|
| **User message** | `user_message` |
| **Agent message** | `agent_message` |
| **Status text** | `status_text` |
| **Success** | `success` |
| **Error** | `error` |
| **Warning** | `warning` |
| **File path** | `file_path` |
| **Code added** | `code_added` |
| **Code removed** | `code_removed` |
| **Border** | `border` |
| **Background** | `background` |
| **Foreground** | `foreground` |

### 3.2 Default Theme Values

```toml
[colors]
user_message = "white"
agent_message = "cyan"
status_text = "yellow"
success = "green"
error = "red"
warning = "yellow"
file_path = "blue"
code_added = "green"
code_removed = "red"
border = "bright_black"
background = "reset"
foreground = "reset"
current_line = "bright_black"
line_number = "bright_black"
selection = "blue"
```

## 4. Custom Theme Configuration

```toml
# ~/.ria-coder/theme.toml
[theme]
name = "custom"

[theme.colors]
user_message = "#ff6b6b"
agent_message = "#4ecdc4"
success = "#95e474"
error = "#ff6b6b"
background = "#1a1a2e"
foreground = "#eee"
```

## 5. Terminal Color Support

| Terminal | 256 Color | True Color |
|----------|----------|-----------|
| **iTerm2** | ✅ | ✅ |
| **Alacritty** | ✅ | ✅ |
| **Kitty** | ✅ | ✅ |
| **WezTerm** | ✅ | ✅ |
| **Windows Terminal** | ✅ | ✅ |
| **GNOME Terminal** | ✅ | ✅ |
| **xterm** | ✅ | ⚠️ Limited |

## 6. Theme Switching

| Method | Command |
|--------|---------|
| **Config file** | Set in `~/.ria-coder/config.toml` |
| **Command line** | `ria coder --theme nord` |
| **In-app** | `:theme nord` |
| **Cycle** | `:theme next` / `:theme prev` |

## 7. Accessibility

| Setting | Description |
|---------|-------------|
| **High contrast** | Increases color differentiation |
| **Colorblind mode** | Adjusts red/green for protanopia |
| **Reduced brightness** | Lowers saturation |

## 8. Syntax Highlighting Themes

Code highlighting uses separate syntect themes:

```toml
[syntax]
theme = "base16-ocean.dark"  # Syntect theme name
```

## 9. References

- [SPEC-010: TUI Overview](./SPEC-010-tui-overview.md)
- [SPEC-092: Theme System](./SPEC-092-theme-system.md)
