# SPEC-025: Verification Engine

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Agent

## 1. Overview

The Verification Engine validates execution results before presenting to the user.

## 2. Verification Steps

```
1. Syntax check
2. Build verification
3. Test execution
4. Lint check
5. Format check
6. Summary generation
```

## 3. Verification Results

```rust
pub struct VerificationResult {
    pub syntax_check: SyntaxResult,
    pub build_result: BuildResult,
    pub test_result: TestResult,
    pub lint_result: LintResult,
    pub overall: VerificationStatus,
}

pub enum VerificationStatus {
    Pass,
    Warning { messages: Vec<String> },
    Fail { errors: Vec<String> },
}
```

## 4. Build Verification

| Check | Tool | Pass Criteria |
|-------|------|--------------|
| **Compilation** | cargo build | Exit code 0 |
| **No warnings** | cargo build 2>&1 | Zero warnings |
| **Type check** | cargo check | Exit code 0 |

## 5. Test Verification

| Check | Tool | Pass Criteria |
|-------|------|--------------|
| **Unit tests** | cargo test | All pass |
| **Integration** | cargo test --test | All pass |
| **Doc tests** | cargo test --doc | All pass |

## 6. Lint Verification

| Check | Tool | Pass Criteria |
|-------|------|--------------|
| **Clippy** | cargo clippy | No errors |
| **Format** | cargo fmt --check | No diffs |

## 7. Auto-Fix Capability

| Issue | Auto-Fix Available |
|-------|-------------------|
| **Formatting** | ✅ Yes (cargo fmt) |
| **Simple clippy** | ⚠️ Sometimes (cargo clippy --fix) |
| **Type errors** | ❌ No |
| **Test failures** | ⚠️ Sometimes |
| **Import errors** | ✅ Yes |

## 8. Verification Summary

```
🧪 Verification Results:
  ✅ Syntax: Valid
  ✅ Build: Success (2.3s)
  ✅ Tests: 47/47 pass (1.1s)
  ⚠️ Lint: 2 warnings
  ✅ Format: Clean

⚠️ Warnings:
  • unused variable: `x` (src/main.rs:12)
  • unnecessary clone (src/config.rs:45)

✅ Overall: Changes are valid
```

## 9. References

- [SPEC-024: Execution Engine](./SPEC-024-execution-engine.md)
- [SPEC-034: Test Tools](./SPEC-034-test-tools.md)
