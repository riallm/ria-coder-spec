# SPEC-034: Test Tools

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Tools

## 1. Overview

Test Tools execute and analyze test suites.

## 2. Supported Frameworks

| Language | Framework | Detection |
|----------|----------|----------|
| **Rust** | cargo test | Cargo.toml |
| **Python** | pytest | pytest in dev deps |
| **Python** | unittest | test*.py files |
| **Go** | go test | _test.go files |
| **TypeScript** | jest | jest.config.js |
| **JavaScript** | vitest | vitest.config.ts |

## 3. Test Execution

```rust
pub struct TestTool {
    framework: TestFramework,
    timeout: Duration,
    parallel: bool,
}

pub struct TestResult {
    pub total: usize,
    pub passed: usize,
    pub failed: usize,
    pub skipped: usize,
    pub duration: Duration,
    pub failures: Vec<TestFailure>,
}
```

## 4. Test Failure Analysis

```rust
pub struct TestFailure {
    pub name: String,
    pub file: PathBuf,
    pub line: usize,
    pub expected: String,
    pub actual: String,
    pub message: String,
}
```

Failures are fed back to the agent for automatic fixing.

## 5. Test Generation

The agent can generate tests:

```
> Write tests for the auth module

📋 Analyzing auth module...
📋 Identifying test cases:
  • test_login_success
  • test_login_invalid_password
  • test_login_missing_username
  • test_token_expiry
  • test_token_refresh

✏️  Generating tests/auth_test.rs...
🧪 Running tests...
✅ 5/5 tests pass
```

## 6. References

- [SPEC-030: Tool Registry](./SPEC-030-tool-registry.md)
- [SPEC-025: Verification Engine](./SPEC-025-verification-engine.md)
