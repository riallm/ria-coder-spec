# SPEC-011: Chat Panel

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: TUI

## 1. Overview

The Chat Panel displays the conversation history between the user and the agent.

## 2. Layout

```
┌───────────────────────────────────┐
│  🧑 Add error handling to main.rs │  ← User message (white)
│                                   │
│  🤖 I'll analyze main.rs and     │  ← Agent message (cyan)
│     add comprehensive error       │
│     handling.                     │
│                                   │
│  🔍 Reading src/main.rs...       │  ← Status (yellow)
│  📋 Planning changes...          │
│  ✏️  Applying 3 changes...        │
│  🧪 Running cargo test...        │
│  ✅ All tests pass               │  ← Success (green)
│                                   │
│  ✅ Done. Review changes? (y/n)  │  ← Prompt (bold cyan)
└───────────────────────────────────┘
```

## 3. Message Types

| Type | Icon | Color | Purpose |
|------|------|-------|---------|
| **User** | 🧑 | White | User requests and input |
| **Agent** | 🤖 | Cyan | Agent responses and explanations |
| **Status** | 🔍📋✏️🧪 | Yellow | Progress indicators |
| **Success** | ✅ | Green | Completion confirmation |
| **Error** | ❌ | Red | Error messages |
| **Warning** | ⚠️ | Yellow | Warning messages |
| **Prompt** | > | Bold Cyan | Input prompt |

## 4. Message Formatting

### 4.1 User Messages

```
🧑 {user_input}
```

Multi-line input preserved with indentation.

### 4.2 Agent Messages

Agent messages support formatted text:

```
🤖 {explanation}

Changes applied to:
  • src/main.rs (+3 lines)
  • src/error.rs (new file)
  • tests/main_test.rs (+15 lines)
```

### 4.3 Status Messages

```
{icon} {status_text}
```

Progress updates during task execution.

## 5. Scrolling Behavior

| Action | Behavior |
|--------|----------|
| **Page Down** | Scroll down one screen |
| **Page Up** | Scroll up one screen |
| **End** | Jump to bottom |
| **Home** | Jump to top |
| **Mouse wheel** | Scroll by 3 lines |

## 6. Auto-Scroll

The panel auto-scrolls to the bottom when:
- New agent message arrives
- Status updates during execution
- User sends a message

Auto-scroll is paused when user manually scrolls.

## 7. Message Truncation

| Setting | Value |
|---------|-------|
| **Max messages displayed** | 100 |
| **Oldest messages** | Archived in memory, accessible via scroll-back buffer |
| **Truncation indicator** | `... ({N} older messages)` |

## 8. Interaction

### 8.1 Selecting Text

| Action | Result |
|--------|--------|
| **Visual mode (`v`)** | Enter selection mode |
| **y** | Copy selected text to clipboard |
| **/** | Search in chat history |

### 8.2 Following Links

| Pattern | Action |
|---------|--------|
| `src/main.rs:45` | Open file at line |
| `Error: ...` | Jump to error location |
| `test passed` | Show test details |

## 9. Rendering

### 9.1 Text Wrapping

| Property | Value |
|----------|-------|
| **Wrap mode** | Word boundary |
| **Indent** | 2 spaces for continuation |
| **Max line length** | Panel width |

### 9.2 Code Blocks

```
Code within messages is rendered with:
  - Monospace font
  - Syntax highlighting (if language detected)
  - Slight background shade
```

## 10. Performance

| Metric | Target |
|--------|--------|
| **Message render time** | <8ms |
| **Scroll latency** | <4ms |
| **Memory per message** | <1 KB |

## 11. References

- [SPEC-010: TUI Overview](./SPEC-010-tui-overview.md)
- [SPEC-014: Command Bar](./SPEC-014-command-bar.md)
