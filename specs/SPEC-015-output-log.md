# SPEC-015: Output Log Panel

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: TUI

## 1. Overview

The Output Log Panel displays tool execution output (build, test, lint, git commands).

## 2. Layout

```
┌─── Build Output ───────────────────┐
│ $ cargo build --release            │
│    Compiling ria-coder v0.1.0      │
│    Compiling ratatui v0.26.0       │
│    Finished release [optimized]    │
│  target(s) in 12.4s                │
│                                    │
│ ╭────────────────────────────────╮ │
│ │ ✅ Build succeeded             │ │
│ ╰────────────────────────────────╯ │
└────────────────────────────────────┘
```

## 3. Output Types

| Type | Source | Color |
|------|--------|-------|
| **Command** | User command | Gray |
| **Stdout** | Tool output | White |
| **Stderr** | Error output | Yellow |
| **Success** | Pass confirmation | Green |
| **Failure** | Fail confirmation | Red |

## 4. Display Modes

| Mode | Description |
|------|-------------|
| **Live** | Streaming output as it arrives |
| **Scrollback** | Full history, searchable |
| **Filtered** | Only errors/warnings |

## 5. Interaction

| Key | Action |
|-----|--------|
| `Page Up/Down` | Scroll output |
| `/pattern` | Search in output |
| `e` | Enter error detail |
| `q` | Close panel |
| `c` | Copy to clipboard |

## 6. Output Parsing

### 6.1 Build Output

Parses compiler output for clickable errors:

```
error[E0308]: mismatched types
  --> src/main.rs:45:10
     ^^^^^ expected `Result<Tensor>`, found `Tensor`
```

File paths become clickable links.

### 6.2 Test Output

Parses test results:

```
running 47 tests
test auth::tests::test_login ... ok
test auth::tests::test_invalid ... FAILED
```

Failed tests highlighted in red.

### 6.3 Lint Output

Parses lint warnings:

```
warning: unused variable: `x`
  --> src/main.rs:12:9
```

Warning locations become clickable links.

## 7. Auto-Scroll

Output auto-scrolls during execution. Paused when user scrolls manually.

## 8. Output Buffer

| Setting | Value |
|---------|-------|
| **Max lines stored** | 10,000 |
| **Oldest lines** | Archived, accessible via history |
| **Memory per 1K lines** | <500 KB |

## 9. References

- [SPEC-010: TUI Overview](./SPEC-010-tui-overview.md)
- [SPEC-033: Build Tools](./SPEC-033-build-tools.md)
