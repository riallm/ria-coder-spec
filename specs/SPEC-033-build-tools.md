# SPEC-033: Build Tools

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Tools

## 1. Overview

Build Tools compile the project after agent modifications.

## 2. Supported Build Systems

| System | Detection | Command |
|--------|----------|---------|
| **Cargo** | Cargo.toml | `cargo build` |
| **Make** | Makefile | `make` |
| **Go** | go.mod | `go build ./...` |
| **npm** | package.json | `npm run build` |
| **CMake** | CMakeLists.txt | `cmake --build .` |

## 3. Build Tool

```rust
pub struct BuildTool {
    system: BuildSystem,
    timeout: Duration,
    max_output_lines: usize,
}
```

## 4. Build Output Parsing

```rust
pub struct BuildResult {
    pub success: bool,
    pub duration: Duration,
    pub errors: Vec<BuildError>,
    pub warnings: Vec<BuildWarning>,
}

pub struct BuildError {
    pub file: PathBuf,
    pub line: usize,
    pub column: usize,
    pub message: String,
}
```

## 5. Auto-Fix Integration

Build errors are fed back to the agent for automatic fixing:

```
Build failed: 3 errors
  • src/main.rs:45 - type mismatch
  • src/config.rs:12 - missing field
  • src/auth.rs:78 - undefined reference

Agent analyzes errors and attempts fixes...
```

## 6. References

- [SPEC-030: Tool Registry](./SPEC-030-tool-registry.md)
