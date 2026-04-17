# SPEC-010: TUI Overview

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: TUI

## 1. Overview

This specification defines the Terminal User Interface (TUI) architecture for Ria Coder.

## 2. Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Framework** | ratatui | TUI rendering |
| **Terminal I/O** | crossterm | Cross-terminal compatibility |
| **Input** | reedline | Command line editing |
| **Syntax Highlighting** | tree-sitter + syntect | Code highlighting |
| **File Watching** | notify | Auto-reload on changes |

## 3. Screen Layout

```
╭──────────────────── Ria Coder v1.0 ─────────────────────╮
│  📁 ~/project  │  🤖 RIA-8B  │  🧠 Ready               │
├──────────────────────────┬──────────────────────────────┤
│  Chat Panel              │  File Preview Panel          │
│  (40% width)             │  (35% width)                 │
│                          │                              │
│  Conversation history    │  Current file with           │
│  with agent              │  syntax highlighting         │
│                          │                              │
│                          ├──────────────────────────────┤
│                          │  Diff Preview Panel          │
│                          │  (35% width)                 │
│                          │                              │
│                          │  Pending changes as          │
│                          │  unified diff                │
├──────────────────────────┴──────────────────────────────┤
│  Agent Status Bar                                       │
│  📊 Tokens: 1,247/s  │  🧠 Mem: 4.2GB  │  ⚡ Changes: 3 │
├─────────────────────────────────────────────────────────┤
│  💬 > Type command...                                   │
├─────────────────────────────────────────────────────────┤
│  F1:Help  F2:Files  F3:Git  F4:Build  F10:Quit        │
╰─────────────────────────────────────────────────────────╯
```

## 4. Panel Specifications

### 4.1 Chat Panel

| Property | Value |
|----------|-------|
| **Width** | 40% of screen |
| **Height** | Full height minus bars |
| **Scroll** | Mouse wheel, Page Up/Down |
| **Content** | User messages, agent responses, status |

### 4.2 File Preview Panel

| Property | Value |
|----------|-------|
| **Width** | 35% of screen |
| **Height** | 50% of right side |
| **Features** | Syntax highlighting, line numbers, scroll |
| **Navigation** | Vim keys (j/k), search (/) |

### 4.3 Diff Preview Panel

| Property | Value |
|----------|-------|
| **Width** | 35% of screen |
| **Height** | 50% of right side |
| **Features** | Unified diff, color-coded additions/removals |
| **Navigation** | h/j/k/l, next/previous hunk |

### 4.4 Agent Status Bar

| Property | Value |
|----------|-------|
| **Width** | 100% |
| **Height** | 1 row |
| **Content** | Token speed, memory, file count, changes |

### 4.5 Command Bar

| Property | Value |
|----------|-------|
| **Width** | 100% |
| **Height** | 1 row |
| **Features** | Auto-complete, history, mode indicators |

### 4.6 Help Bar

| Property | Value |
|----------|-------|
| **Width** | 100% |
| **Height** | 1 row |
| **Content** | Function key bindings |

## 5. Screen Modes

| Mode | Layout | Trigger |
|------|--------|---------|
| **Default** | Chat + File + Diff | Normal operation |
| **Full Chat** | Chat 100% | F8 or `Ctrl+W` then `C` |
| **Full File** | File 100% | F8 or `Ctrl+W` then `F` |
| **Full Diff** | Diff 100% | F8 or `Ctrl+W` then `D` |
| **Files Browser** | File tree 100% | F2 |
| **Git Status** | Git output 100% | F3 |
| **Help** | Help text 100% | F1 |

## 6. Responsive Behavior

| Terminal Size | Behavior |
|--------------|----------|
| **≥ 120×40** | Full layout |
| **80-119×30-39** | Simplified layout (hide diff panel) |
| **< 80×30** | Chat-only mode with warning |

## 7. Rendering Performance

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Frame rate** | 60 fps | ~16ms per frame |
| **Scroll latency** | <16ms | No visible tearing |
| **Input latency** | <8ms | Instant key response |
| **Memory (UI)** | <200 MB | RSS measurement |

## 8. Accessibility

| Feature | Support |
|---------|---------|
| **Screen readers** | Basic text output compatibility |
| **High contrast** | Theme support |
| **Reduced motion** | No animations option |
| **Font scaling** | Terminal-controlled |

## 9. References

- [SPEC-011: Chat Panel](./SPEC-011-chat-panel.md)
- [SPEC-012: File Preview](./SPEC-012-file-preview.md)
- [SPEC-013: Agent Status](./SPEC-013-agent-status.md)
- [SPEC-014: Command Bar](./SPEC-014-command-bar.md)
- [SPEC-016: Key Bindings](./SPEC-016-key-bindings.md)
