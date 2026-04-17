# SPEC-031: File System Tools

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Tools

## 1. Overview

File System Tools provide file I/O capabilities to the agent.

## 2. Tools

| Tool | Description | Arguments |
|------|-------------|----------|
| **file_read** | Read file contents | path, range |
| **file_write** | Write file contents | path, content |
| **file_edit** | Apply text edit | path, old_text, new_text |
| **file_create** | Create new file | path, content |
| **file_delete** | Delete file | path, force |
| **file_list** | List directory | path, pattern |

## 3. file_read

```rust
pub struct FileReadArgs {
    pub path: PathBuf,
    pub range: Option<LineRange>,
}

pub struct LineRange {
    pub start: usize,
    pub end: usize,  // inclusive
}
```

Output: File contents with line numbers.

## 4. file_edit

```rust
pub struct FileEditArgs {
    pub path: PathBuf,
    pub old_text: String,
    pub new_text: String,
    pub replace_all: bool,
}
```

Behavior:
1. Find old_text in file
2. Replace with new_text
3. If replace_all, replace all occurrences
4. Return diff of changes

## 5. Safety

| Operation | Safety Measure |
|-----------|---------------|
| **Write** | Backup original content |
| **Delete** | Move to trash, not permanent |
| **Edit** | Validate old_text exists |
| **Create** | Check file doesn't exist |

## 6. Performance

| Operation | Latency |
|-----------|---------|
| **Read (<1MB)** | <10ms |
| **Write (<1MB)** | <10ms |
| **Edit (<100 lines)** | <5ms |
| **List directory** | <5ms |

## 7. References

- [SPEC-030: Tool Registry](./SPEC-030-tool-registry.md)
