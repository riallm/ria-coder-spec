# SPEC-041: Change Protocol

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Safety

## 1. Overview

This specification defines the protocol for applying changes to the codebase.

## 2. Change Lifecycle

```
Created → Validated → Tested → Presented → Approved → Applied → Committed
    ↓         ↓          ↓           ↓          ↓
  Error   Invalid    Failed     Rejected   Rejected
    ↓         ↓          ↓           ↓          ↓
  Retry   Revise     Debug      Revise     Rollback
```

## 3. Change Creation

```rust
pub struct Change {
    pub id: ChangeId,
    pub description: String,
    pub files: Vec<FileChange>,
    pub created_at: DateTime,
    pub status: ChangeStatus,
}
```

## 4. Validation Steps

| Step | Check | Tool |
|------|-------|------|
| **Syntax** | Valid syntax | Parser |
| **Types** | Type consistency | Type checker |
| **Imports** | All imports resolve | Resolver |
| **Lint** | No lint errors | Linter |
| **Format** | Proper formatting | Formatter |

## 5. Presentation Format

```
📝 Proposed Changes (3 files, +45/-12 lines)

┌─ src/main.rs ──────────────────────┐
│ @@ -3,6 +3,8 @@                    │
│                                    │
│  use anyhow::Result;               │
│ +use ria_core::Model;              │
│ +use std::path::PathBuf;           │
│                                    │
│  fn main() -> Result<()> {         │
│      let model = Model::           │
│          from_gguf("model.gguf")   │
│ @@ -10,7 +12,9 @@                  │
│ -    let result = dangerous();     │
│ +    let result = safe_operation()  │
│ +        .map_err(|e|              │
│ +            anyhow!("Error: {}", e))?; │
└────────────────────────────────────┘

✅ Build: Pass  ✅ Tests: 47/47  ⚠️ Lint: 0 errors

Accept changes? (y/n/edit)
```

## 6. Approval Options

| Option | Action |
|--------|--------|
| **y** | Accept and commit |
| **n** | Reject and rollback |
| **edit** | Open editor for manual edits |
| **partial** | Accept some files, reject others |

## 7. Commit Format

```
ai: {task_description}

Changes:
- {change_summary_1}
- {change_summary_2}

Files modified: {file_count}
Lines changed: +{added}/-{removed}
```

## 8. References

- [SPEC-040: Safety Model](./SPEC-040-safety-model.md)
- [SPEC-042: Rollback Mechanism](./SPEC-042-rollback-mechanism.md)
