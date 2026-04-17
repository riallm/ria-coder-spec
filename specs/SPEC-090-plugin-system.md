# SPEC-090: Plugin System

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Extensibility

## 1. Overview

This specification defines the plugin system for extending Ria Coder capabilities.

## 2. Plugin Architecture

```rust
pub trait Plugin: Send + Sync {
    fn name(&self) -> &str;
    fn version(&self) -> &str;
    fn description(&self) -> &str;
    fn register_tools(&self, registry: &mut ToolRegistry);
    fn register_commands(&self, commands: &mut CommandRegistry);
    fn on_startup(&self, ctx: &PluginContext) -> Result<()>;
    fn on_shutdown(&self, ctx: &PluginContext);
}
```

## 3. Plugin Configuration

```toml
# ~/.ria-coder/plugins.toml
[plugins]
enabled = ["rust", "python", "docker"]

[plugins.rust]
version = "1.0.0"
tools = ["cargo", "clippy", "rustfmt"]
file_patterns = ["*.rs", "Cargo.toml"]

[plugins.python]
version = "1.0.0"
tools = ["pytest", "ruff", "mypy"]
file_patterns = ["*.py", "pyproject.toml"]
```

## 4. Built-in Plugins

| Plugin | Tools | Languages |
|--------|-------|----------|
| **rust** | cargo, clippy, rustfmt | Rust |
| **python** | pytest, ruff, mypy | Python |
| **go** | go build, go test, golangci-lint | Go |
| **typescript** | tsc, jest, eslint | TypeScript, JavaScript |
| **docker** | docker build, docker run | Dockerfile |

## 5. Custom Plugins

Plugins are compiled as dynamic libraries:

```rust
// my_plugin.rs
#[plugin_export]
fn init() -> Box<dyn Plugin> {
    Box::new(MyPlugin::new())
}
```

```bash
# Compile plugin
cargo build --release --lib
# Install plugin
ria plugin install ./target/release/libmy_plugin.so
```

## 6. Plugin Security

| Restriction | Implementation |
|------------|---------------|
| **Sandboxed** | Plugins run in isolated context |
| **No network** | Plugins cannot make network requests |
| **File access** | Limited to project directory |
| **Approval** | User must enable each plugin |

## 7. Plugin Distribution

```
Plugin Registry:
  registry.ria-coder.org/plugins/
    ├── rust-plugin-1.0.0.so
    ├── python-plugin-1.0.0.so
    └── community/
        └── custom-plugin-0.1.0.so
```

## 8. References

- [SPEC-091: Custom Commands](./SPEC-091-custom-commands.md)
- [SPEC-092: Theme System](./SPEC-092-theme-system.md)
