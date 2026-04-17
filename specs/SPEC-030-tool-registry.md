# SPEC-030: Tool Registry

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Tools

## 1. Overview

The Tool Registry manages all tools available to the agent.

## 2. Tool Interface

```rust
pub trait Tool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> &str;
    fn category(&self) -> ToolCategory;
    fn execute(&self, args: &ToolArgs) -> Result<ToolOutput>;
    fn is_available(&self) -> bool;
    fn parameters(&self) -> Vec<ToolParam>;
}
```

## 3. Tool Categories

| Category | Description |
|----------|-------------|
| **File System** | Read, write, edit, search files |
| **Version Control** | Git operations |
| **Build** | Compilation and build commands |
| **Test** | Test execution |
| **Analysis** | Linting, type checking |
| **Search** | Code search and navigation |

## 4. Registry Operations

```rust
pub struct ToolRegistry {
    tools: HashMap<String, Box<dyn Tool>>,
    categories: HashMap<ToolCategory, Vec<String>>,
}

impl ToolRegistry {
    pub fn register(&mut self, tool: Box<dyn Tool>);
    pub fn get(&self, name: &str) -> Option<&dyn Tool>;
    pub fn list(&self, category: Option<ToolCategory>) -> Vec<&dyn Tool>;
    pub fn execute(&self, name: &str, args: &ToolArgs) -> Result<ToolOutput>;
}
```

## 5. Tool Discovery

On startup, Ria Coder discovers available tools:

| Tool | Detection Method |
|------|-----------------|
| **cargo** | `which cargo` |
| **git** | `.git` directory exists |
| **python** | `which python3` |
| **make** | `Makefile` exists |
| **npm** | `package.json` exists |

## 6. Tool Arguments

```rust
pub struct ToolArgs {
    pub named: HashMap<String, String>,
    pub positional: Vec<String>,
    pub flags: HashSet<String>,
}
```

## 7. Tool Output

```rust
pub struct ToolOutput {
    pub exit_code: i32,
    pub stdout: String,
    pub stderr: String,
    pub duration: Duration,
}
```

## 8. Tool Configuration

```toml
[tools.cargo]
timeout_seconds = 120
max_output_lines = 1000

[tools.git]
timeout_seconds = 30
auto_commit = true
```

## 9. References

- [SPEC-024: Execution Engine](./SPEC-024-execution-engine.md)
- [SPEC-031: File System Tools](./SPEC-031-file-system-tools.md)
