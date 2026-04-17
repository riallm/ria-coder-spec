# SPEC-120: Testing Strategy

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Quality

## 1. Overview

This specification defines the testing strategy for Ria Coder.

## 2. Test Pyramid

```
         ┌─────────────┐
         │   E2E       │  50 tests
         ├─────────────┤
         │ Integration │  200 tests
         ├─────────────┤
         │   Unit      │  1000 tests
         └─────────────┘
```

## 3. Unit Tests

| Component | Coverage Target | Current |
|-----------|---------------|---------|
| **GGUF Parser** | 90% | 85% |
| **Agent Core** | 85% | 80% |
| **Tool Registry** | 90% | 88% |
| **TUI Components** | 70% | 65% |
| **Safety Model** | 95% | 92% |

## 4. Integration Tests

| Test Suite | Description | Count |
|-----------|-------------|-------|
| **File operations** | Read, write, edit, delete | 25 |
| **Git operations** | Status, diff, add, commit | 20 |
| **Build+Test** | Build, run tests, lint | 15 |
| **Agent workflow** | Full task execution | 30 |
| **Safety** | Rollback, approval | 20 |

## 5. E2E Tests

| Scenario | Description |
|----------|-------------|
| **Add function** | Request → Plan → Execute → Verify |
| **Fix bug** | Analyze → Fix → Test → Commit |
| **Refactor** | Analyze → Plan → Execute → Verify |
| **Multi-file** | Cross-file changes |
| **Error handling** | Failed build → Auto-fix |

## 6. Running Tests

```bash
# All tests
cargo test

# Unit tests only
cargo test --lib

# Integration tests
cargo test --test '*'

# E2E tests
cargo test --test e2e -- --ignored

# With coverage
cargo tarpaulin --out Html
```

## 7. Test Data

Test fixtures stored in `tests/fixtures/`:

```
tests/fixtures/
├── rust_project/       # Sample Rust project
├── python_project/     # Sample Python project
├── go_project/         # Sample Go project
└── gguf_models/        # Small test models
```

## 8. References

- [SPEC-121: Versioning](./SPEC-121-versioning.md)
- [SPEC-122: Compatibility](./SPEC-122-compatibility.md)
