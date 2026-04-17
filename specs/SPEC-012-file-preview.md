# SPEC-012: File Preview Panel

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: TUI

## 1. Overview

The File Preview Panel displays syntax-highlighted source code with line numbers.

## 2. Layout

```
┌─── src/main.rs ────────────────────┐
│  1  use anyhow::Result;            │
│  2  use ria_core::Model;           │
│  3                                 │
│  4  fn main() -> Result<()> {      │
│  5      let path = PathBuf::       │
│  6          ::from("model.gguf");  │
│  7      let model = Model          │
│  8          ::from_gguf(path)?;    │
│  9                                 │
│ 10      println!("Loaded");        │
│ 11      Ok(())                     │
│ 12  }                              │
└────────────────────────────────────┘
```

## 3. Features

| Feature | Description |
|---------|-------------|
| **Syntax Highlighting** | Language-aware via tree-sitter |
| **Line Numbers** | Right-aligned, zero-padded |
| **File Path** | Displayed in header |
| **Current Line** | Highlighted background |
| **Scrollbar** | Indicates position in file |

## 4. Supported Languages

| Language | Detection | Highlighting |
|----------|----------|--------------|
| **Rust** | .rs | ✅ Full |
| **Python** | .py | ✅ Full |
| **Go** | .go | ✅ Full |
| **TypeScript** | .ts, .tsx | ✅ Full |
| **JavaScript** | .js | ✅ Full |
| **C/C++** | .c, .h, .cpp | ✅ Full |
| **Java** | .java | ✅ Full |
| **Shell** | .sh, .bash | ✅ Full |
| **TOML** | .toml | ✅ Full |
| **JSON** | .json | ✅ Full |
| **YAML** | .yml, .yaml | ✅ Full |
| **Markdown** | .md | ✅ Full |

## 5. Navigation

| Key | Action |
|-----|--------|
| `j` / `↓` | Down one line |
| `k` / `↑` | Up one line |
| `Ctrl+D` | Half page down |
| `Ctrl+U` | Half page up |
| `gg` | Go to top |
| `G` | Go to bottom |
| `:{line}` | Go to line number |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next search result |
| `N` | Previous search result |

## 6. File Switching

| Key | Action |
|-----|--------|
| `F2` | Open file browser |
| `gf` | Go to file under cursor |
| `:e {path}` | Open specific file |
| `:bn` | Next buffer |
| `:bp` | Previous buffer |

## 7. Highlighting Configuration

```toml
# ~/.ria-coder/syntax.toml
[highlighting]
theme = "base16-ocean.dark"
show_line_numbers = true
line_number_width = 4
current_line_highlight = true
```

## 8. Performance

| Metric | Target |
|--------|--------|
| **File load (<10K lines)** | <100ms |
| **File load (<100K lines)** | <500ms |
| **Scroll latency** | <4ms |
| **Syntax parse time** | <20ms |
| **Memory per 1K lines** | <1 MB |

## 9. Large File Handling

| File Size | Behavior |
|-----------|----------|
| **< 10K lines** | Full load and highlight |
| **10K-100K lines** | Load with lazy highlighting |
| **> 100K lines** | Warning + visible portion only |

## 10. References

- [SPEC-010: TUI Overview](./SPEC-010-tui-overview.md)
- [SPEC-013: Agent Status](./SPEC-013-agent-status.md)
