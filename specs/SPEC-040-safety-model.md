# SPEC-040: Safety Model

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Safety

## 1. Overview

This specification defines the multi-layer safety model for agent operations.

## 2. Safety Layers

```
┌─────────────────────────────────────┐
│    Layer 4: User Approval           │
│    (Explicit confirmation)          │
├─────────────────────────────────────┤
│    Layer 3: Change Validation       │
│    (Syntax, type check, lint)       │
├─────────────────────────────────────┤
│    Layer 2: Test Verification       │
│    (Run test suite)                 │
├─────────────────────────────────────┤
│    Layer 1: Sandbox Execution       │
│    (Isolated changes, rollback)     │
├─────────────────────────────────────┤
│    Layer 0: Git Integration         │
│    (Auto-stash, restore)            │
└─────────────────────────────────────┘
```

## 3. Layer Details

### Layer 0: Git Integration
- Auto-stash before any changes
- Create temporary branch for work
- Restore point for rollback

### Layer 1: Sandbox Execution
- Changes applied in isolated state
- File system snapshot taken
- Instant rollback capability

### Layer 2: Test Verification
- Full test suite execution
- All tests must pass
- New tests for new code

### Layer 3: Change Validation
- Syntax validation
- Type checking
- Lint rules
- Format checking

### Layer 4: User Approval
- Diff presentation
- Explanation of changes
- Explicit accept/reject
- Optional edit before accept

## 4. Safety Configuration

```toml
[safety]
require_approval = true        # Always require user approval
auto_stash = true             # Auto-stash before changes
auto_backup = true            # Backup files before edit
max_files_per_change = 20     # Limit files in single change
max_lines_per_change = 500    # Limit lines in single change
dangerous_operations = "block" # block/warn/allow
```

## 5. Dangerous Operations

| Operation | Default | Override |
|-----------|---------|----------|
| **Delete file** | Block | `--force` |
| **Drop database** | Block | `--force --confirm` |
| **Force push** | Block | `--force` |
| **rm -rf** | Block | Never |
| **chmod 777** | Warn | `--acknowledge` |

## 6. References

- [SPEC-041: Change Protocol](./SPEC-041-change-protocol.md)
- [SPEC-042: Rollback Mechanism](./SPEC-042-rollback-mechanism.md)
