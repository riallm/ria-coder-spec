# SPEC-042: Rollback Mechanism

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Safety

## 1. Overview

This specification defines the rollback mechanism for reverting agent changes.

## 2. Backup Strategy

```rust
pub struct BackupInfo {
    pub method: BackupMethod,
    pub reference: String,  // git stash ref or file path
    pub timestamp: DateTime,
    pub files: Vec<PathBuf>,
}

pub enum BackupMethod {
    GitStash,       // git stash push
    TempBranch,     // temporary git branch
    FileBackup,    // copy to temp directory
}
```

## 3. Rollback Process

```
1. Identify changes to rollback
2. Select backup method
3. Execute rollback
4. Verify restored state
5. Clean up backup
```

## 4. Rollback Commands

| Command | Scope | Action |
|---------|-------|--------|
| `:undo` | Last change | Revert most recent change |
| `:redo` | Last undone | Re-apply most recent undone |
| `:reset` | All changes | Reset to session start |
| `:reset {sha}` | To commit | Reset to specific commit |

## 5. Safety Guarantees

| Guarantee | Implementation |
|-----------|---------------|
| **No data loss** | Original files preserved until explicit cleanup |
| **Atomic rollback** | All-or-nothing; no partial rollbacks |
| **Verification** | Post-rollback state validated |
| **Chain support** | Multiple undos/redos in sequence |

## 6. Rollback History

```
Session History:
  1. ✅ Add error handling   (accepted)
  2. ✅ Update config parser  (accepted)
  3. ❌ Refactor auth module (rejected - rolled back)
  4. ✅ Add input validation  (accepted)

Current position: 4
Undo: Revert #4
Reset: Revert to position 0
```

## 7. Cleanup

Backups are cleaned:
- On session exit: Prompt to keep or clean
- After 24 hours: Auto-clean orphaned backups
- On disk space pressure: Clean oldest first

## 8. References

- [SPEC-040: Safety Model](./SPEC-040-safety-model.md)
- [SPEC-041: Change Protocol](./SPEC-041-change-protocol.md)
