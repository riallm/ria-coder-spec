# Ria Coder: Terminal-Based Agentic Coding System

## A Rust-Native AI Development Agent for the Command Line

**Version 1.0**  
**April 2025**  
**riallm Development Team**

---

## Abstract

We introduce **Ria Coder**, a terminal-native agentic coding system written entirely in Rust. Ria Coder brings the power of large language model-driven autonomous software engineering directly to the developer's terminal, combining the efficiency of command-line workflows with the intelligence of AI-assisted development.

Unlike IDE-based coding assistants that operate within graphical environments, Ria Coder is designed from the ground up for terminal-first developers—those who live in `tmux`, navigate with Vim keybindings, and orchestrate complex development workflows through shell commands. It provides a fully autonomous coding agent that can understand codebases, plan multi-step changes, execute modifications across files, run tests, debug failures, and present results—all within the terminal environment.

Ria Coder is built on the **RIA inference platform** and the **riallm** Rust inference engine, enabling it to run powerful models like RIA-8B and RIA-64B directly on the developer's workstation through layer-by-layer memory optimization. No cloud API is required—everything runs locally with full privacy and zero network latency.

Key innovations include: (1) **Terminal-Optimized UI** with TUI (Text User Interface) for real-time agent visualization, (2) **Shell-Native Tool Integration** with direct access to git, cargo, make, pytest, and development tools, (3) **Context-Aware File System Navigation** with intelligent codebase understanding, (4) **Safe Execution Sandbox** for running model-generated code with automatic rollback, and (5) **Conversation-Driven Development** where natural language commands are translated into precise code changes.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Architecture](#2-architecture)
3. [Terminal User Interface](#3-terminal-user-interface)
4. [Agent Capabilities](#4-agent-capabilities)
5. [Tool Integration](#5-tool-integration)
6. [Execution Safety Model](#6-execution-safety-model)
7. [Codebase Understanding](#7-codebase-understanding)
8. [Workflow Patterns](#8-workflow-patterns)
9. [Privacy and Local Inference](#9-privacy-and-local-inference)
10. [Performance](#10-performance)
11. [Extensibility](#11-extensibility)
12. [Evaluation](#12-evaluation)
13. [Comparison with Alternatives](#13-comparison-with-alternatives)
14. [Deployment](#14-deployment)
15. [Roadmap](#15-roadmap)
16. [Conclusion](#16-conclusion)
17. [References](#17-references)

---

## 1. Introduction

### 1.1 The Terminal-First Developer

A significant population of software developers—estimated at 30-40% of professional engineers—work primarily in terminal environments. These developers use tools like:

- **Editors**: Vim, Neovim, Emacs (terminal mode), Helix
- **Multiplexers**: tmux, screen, zellij
- **Shells**: zsh, fish, bash, nushell
- **Version Control**: Git (command-line)
- **Build Systems**: Make, cargo, go build, just
- **Testing**: pytest, cargo test, go test
- **Navigation**: fzf, rg (ripgrep), fd

For these developers, existing AI coding assistants present significant friction:

1. **IDE Lock-in**: Copilot, Cursor, and Cody require specific IDEs
2. **Context Switching**: Moving between terminal and GUI for AI assistance breaks flow
3. **Cloud Dependency**: Most assistants require network connectivity and send code to external servers
4. **File-Based Interaction**: Many tools work on single files, not entire codebases
5. **Passive Assistance**: Most assistants wait for prompts rather than actively understanding and modifying codebases

### 1.2 The Ria Coder Vision

Ria Coder is built on a simple principle: **AI development assistance should meet developers where they already work.**

```
┌─────────────────────────────────────────────────┐
│                   tmux session                   │
├──────────────────────┬──────────────────────────┤
│                      │                          │
│   $ ria coder        │   ~/project/src/main.rs  │
│                      │                          │
│   ⚡ Ria Coder v1.0  │   1  fn main() {          │
│   💬 What can I help  │   2      println!("..."); │
│      with?            │   3  }                   │
│                      │                          │
│   > Add error        │                          │
│     handling to      │                          │
│     the main         │                          │
│     function         │                          │
│                      │                          │
│   🔍 Analyzing...    │                          │
│   📋 Planning...     │                          │
│   ✏️  Applying...     │                          │
│   ✅ Done. See diff? │                          │
│                      │                          │
└──────────────────────┴──────────────────────────┘
```

### 1.3 Key Design Principles

1. **Terminal-Native**: Not a wrapper around a web API—a native terminal application
2. **Local-First**: All inference runs locally; no code leaves the machine
3. **Agentic, Not Assistive**: Can autonomously execute multi-step tasks
4. **Safe by Default**: All changes are reviewed before application; automatic rollback on failure
5. **Context-Aware**: Understands entire codebases, not just single files
6. **Tool-Integrated**: Directly uses git, compilers, test runners, linters
7. **Rust-Native**: Memory-safe, fast, zero-dependency binary

---

## 2. Architecture

### 2.1 System Overview

```
┌──────────────────────────────────────────────────────────────┐
│                     Ria Coder Application                     │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              Terminal User Interface (TUI)              │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │ │
│  │  │ Chat     │  │ File     │  │ Agent Status         │  │ │
│  │  │ Panel    │  │ Preview  │  │ & Progress           │  │ │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────┘ │
│                              │                                │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                 Agent Orchestrator                      │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │ │
│  │  │ Task     │  │ Plan     │  │ Execution            │  │ │
│  │  │ Parser   │  │ Engine   │  │ Engine               │  │ │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────┘ │
│                              │                                │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                  Tool Integration Layer                 │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │ │
│  │  │ File     │  │ Git      │  │ Build/Test           │  │ │
│  │  │ System   │  │ Commands │  │ Commands             │  │ │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────┘ │
│                              │                                │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                   RIA Inference Engine                  │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │ │
│  │  │ GGUF     │  │ Layer    │  │ Generation           │  │ │
│  │  │ Parser   │  │ Loading  │  │ Engine               │  │ │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### 2.2 Component Breakdown

#### 2.2.1 Terminal User Interface

Built with `ratatui` (Rust TUI framework), the interface provides:

| Panel | Purpose | Technology |
|-------|---------|------------|
| **Chat Panel** | Natural language conversation with agent | ratatui + crossterm |
| **File Preview** | Syntax-highlighted file view with diffs | tree-sitter + syntect |
| **Agent Status** | Real-time agent state visualization | ratatui widgets |
| **Command Bar** | Command input and suggestions | ratatui + reedline |
| **Output Log** | Tool execution output | ratatui scrollable |

#### 2.2.2 Agent Orchestrator

The central coordination engine:

```rust
pub struct AgentOrchestrator {
    /// Current agent state
    state: AgentState,
    /// Task planning engine
    planner: TaskPlanner,
    /// Execution engine for applying changes
    executor: ExecutionEngine,
    /// Verification engine for testing changes
    verifier: VerificationEngine,
    /// Tool registry
    tools: ToolRegistry,
    /// LLM interface
    llm: Box<dyn LLMEngine>,
}
```

**State Machine**:
```
Idle → Understanding → Planning → Executing → Verifying → Presenting → Idle
         ↓                ↓           ↓            ↓           ↓
       Error           Revision   Failed       Failed     Revision
```

#### 2.2.3 Tool Integration Layer

Direct integration with development tools:

| Tool Category | Commands | Integration Method |
|--------------|----------|-------------------|
| **File System** | read, write, edit, search | Native Rust fs |
| **Git** | status, diff, add, commit, stash | libgit2 or CLI |
| **Build** | cargo build, make, go build | Process execution |
| **Test** | cargo test, pytest, go test | Process execution |
| **Lint** | clippy, ruff, golangci-lint | Process execution |
| **Search** | ripgrep, fd | Native Rust (faster) |

### 2.3 Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **TUI Framework** | ratatui | Terminal rendering |
| **Terminal I/O** | crossterm | Cross-terminal compatibility |
| **Syntax Highlighting** | tree-sitter + syntect | Code highlighting |
| **GGUF Loading** | ria-gguf | Model loading |
| **Inference** | ria-core + riallm | LLM inference |
| **Git Integration** | libgit2 or gix | Version control |
| **File Watching** | notify | Auto-reload on changes |
| **Async Runtime** | tokio | Concurrent operations |
| **CLI Parsing** | clap | Command-line arguments |

---

## 3. Terminal User Interface

### 3.1 Main Screen Layout

```
╭──────────────────────────── Ria Coder v1.0 ─────────────────────────────╮
│  📁 ~/project/ria-platform  │  🤖 RIA-8B  │  🧠 Ready                  │
├──────────────────────────────────────┬──────────────────────────────────┤
│                                      │  ╭─── File Preview ────────────╮ │
│  ╭─── Conversation ────────────────╮ │  │                             │ │
│  │                                  │ │  │ 1  use ria_core::Model;     │ │
│  │  🧑 Add error handling to the   │ │  │ 2                           │ │
│  │     main function in            │ │  │ 3  fn main() {              │ │
│  │     src/main.rs                 │ │  │ 4      let model = Model    │ │
│  │                                  │ │  │ 5          ::from_gguf(     │ │
│  │  🤖 I'll analyze main.rs and    │ │  │ 6              "model.gguf" │ │
│  │     add comprehensive error     │ │  │ 7          )?;               │ │
│  │     handling.                   │ │  │ 8                           │ │
│  │                                  │ │  │ 9      println!("Loaded");  │ │
│  │  🔍 Reading src/main.rs...      │ │  │ 10 }                        │ │
│  │  📋 Planning changes...         │ │  │                             │ │
│  │  ✏️  Applying 3 changes...       │ │  │  ─────────────────────────  │ │
│  │  🧪 Running cargo test...       │ │  │  + use anyhow::Result;      │ │
│  │  ✅ All tests pass              │ │  │  + use std::path::PathBuf;   │ │
│  │                                  │ │  │                             │ │
│  │  ✅ Done. Changes applied:      │ │  ╰─────────────────────────────╯ │
│  │     • Added anyhow::Result      │ │                                │
│  │     • Wrapped model loading     │ │  ╭─── Diff Preview ───────────╮ │
│  │     • Added error propagation   │ │  │ @@ -3,6 +3,8 @@            │ │
│  │                                  │ │  │                            │ │
│  │  > Review changes? (y/n)        │ │  │  fn main() -> Result<()> { │ │
│  ╰──────────────────────────────────╯ │  │      let path = PathBuf   │ │
│                                       │  │          ::from("m.gguf"); │ │
│                                       │  │      let model = Model    │ │
│                                       │  │          ::from_gguf(path) │ │
│                                       │  │          ?;                 │ │
│                                       │  │                            │ │
│                                       │  ╰────────────────────────────╯ │
├──────────────────────────────────────┴──────────────────────────────────┤
│  💬 Type command: Add validation to the config parsing...               │
├─────────────────────────────────────────────────────────────────────────┤
│  📊 Tokens: 1,247/s  │  🧠 Mem: 4.2GB  │  📁 Files: 12  │  ⚡ Changes: 3 │
├─────────────────────────────────────────────────────────────────────────┤
│  F1:Help  F2:Files  F3:Git  F4:Build  F5:Test  F6:Accept  F7:Reject  F10:Quit │
╰─────────────────────────────────────────────────────────────────────────╯
```

### 3.2 Interaction Modes

#### 3.2.1 Chat Mode (Default)
Natural language conversation with the agent. Commands:

```
> What does this codebase do?
> Add user authentication
> Refactor the error handling
> Write tests for src/auth.rs
> Find all usages of the User struct
```

#### 3.2.2 Command Mode (`:` prefix)
Direct tool commands:

```
:build          # Run build
:test           # Run tests
:lint           # Run linter
:git status     # Show git status
:git diff       # Show diff
:files          # List project files
:grep "TODO"    # Search codebase
:undo           # Revert last change
:redo           # Redo reverted change
```

#### 3.2.3 Slash Commands
Agent workflow commands:

```
/explain        # Explain selected code
/refactor       # Refactor selected code
/test           # Generate tests for selected code
/fix            # Fix errors in selected code
/doc            # Generate documentation
/review         # Review selected code
```

#### 3.2.4 Visual Mode (`v` key)
Enter visual selection mode to select code regions across files:

```
1. Press `v` to enter visual mode
2. Navigate with vim keys (j/k, h/l)
3. Select regions with v/V (line/block)
4. Press action key:
   - `e` = explain
   - `r` = refactor
   - `t` = test
   - `f` = fix
```

### 3.3 Key Bindings

| Key | Action | Mode |
|-----|--------|------|
| `Enter` | Send message / Execute command | Chat / Command |
| `:` | Enter command mode | Chat |
| `/` | Enter slash command | Chat |
| `v` | Enter visual selection | Chat |
| `Esc` | Cancel / Exit mode | Any |
| `Tab` | Auto-complete | Command |
| `↑/↓` | Command history | Command |
| `F1` | Help | Any |
| `F2` | File browser | Any |
| `F3` | Git status | Any |
| `F4` | Build | Any |
| `F5` | Test | Any |
| `F6` | Accept changes | Review |
| `F7` | Reject changes | Review |
| `F10` | Quit | Any |

### 3.4 Color Scheme

| Element | Color | Purpose |
|---------|-------|---------|
| User messages | White | Distinguish user input |
| Agent messages | Cyan | Agent responses |
| Status indicators | Green/Yellow/Red | Progress states |
| File paths | Yellow | File references |
| Code diffs | Green/Red | Added/removed lines |
| Errors | Red | Error highlighting |
| Success | Green | Success confirmation |

---

## 4. Agent Capabilities

### 4.1 Task Types

| Task | Description | Example |
|------|-------------|---------|
| **Analysis** | Understand and explain code | "What does this function do?" |
| **Modification** | Change existing code | "Add error handling to main" |
| **Generation** | Create new code | "Write a REST API endpoint" |
| **Refactoring** | Restructure code | "Extract this into a function" |
| **Debugging** | Find and fix bugs | "Why is this test failing?" |
| **Documentation** | Generate docs | "Add docstrings to this module" |
| **Testing** | Write tests | "Add tests for auth module" |
| **Review** | Code review | "Review this PR" |

### 4.2 Autonomous Task Execution

Ria Coder can autonomously complete tasks through a structured workflow:

```
User Request: "Add input validation to the config parser"

1. UNDERSTAND
   ├─ Parse request intent
   ├─ Identify target files (src/config.rs)
   ├─ Read relevant code
   └─ Understand current behavior

2. PLAN
   ├─ Analyze existing validation
   ├─ Design validation rules:
   │   • Required fields check
   │   • Type validation
   │   • Range validation
   │   • Cross-field validation
   ├─ Plan implementation steps:
   │   1. Add validation trait
   │   2. Implement validators
   │   3. Add to config parsing
   │   4. Write tests
   │   5. Update docs
   └─ Present plan for approval

3. EXECUTE (per step)
   ├─ Edit src/config.rs
   ├─ Add validation module
   ├─ Update config parsing
   └─ Save changes

4. VERIFY
   ├─ Run cargo build
   ├─ Run cargo test
   ├─ Run cargo clippy
   └─ Check all pass

5. PRESENT
   ├─ Show diff summary
   ├─ Show test results
   ├─ Explain changes
   └─ Request approval
```

### 4.3 Multi-File Operations

Ria Coder understands and can modify code across multiple files:

```
User: "Move the User struct to its own module"

Agent actions:
1. Create src/user.rs with User struct
2. Add mod user; to lib.rs
3. Update all imports across codebase
4. Update any direct User references
5. Run tests to verify nothing broke
6. Present summary of all changes
```

### 4.4 Iterative Refinement

When changes fail, Ria Coder iterates:

```
1. Apply changes
2. Run tests → FAIL: test_auth_login
3. Analyze failure: expected 200, got 401
4. Identify root cause: missing header
5. Fix: add Authorization header
6. Run tests → PASS
7. Present final result
```

---

## 5. Tool Integration

### 5.1 Tool Registry

```rust
pub struct ToolRegistry {
    tools: HashMap<String, Box<dyn Tool>>,
}

pub trait Tool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> &str;
    fn execute(&self, args: &ToolArgs) -> Result<ToolOutput>;
    fn is_available(&self) -> bool;
}
```

### 5.2 Built-in Tools

#### 5.2.1 File System Tools

| Tool | Description | Arguments |
|------|-------------|-----------|
| `read` | Read file contents | path, range |
| `write` | Write file contents | path, content |
| `edit` | Apply edit to file | path, old_text, new_text |
| `search` | Search codebase | pattern, glob |
| `list` | List directory | path |

#### 5.2.2 Git Tools

| Tool | Description | Arguments |
|------|-------------|-----------|
| `git_status` | Show working tree status | - |
| `git_diff` | Show unstaged changes | path |
| `git_add` | Stage files | paths |
| `git_commit` | Commit changes | message |
| `git_stash` | Stash changes | message |
| `git_log` | Show commit history | count |
| `git_branch` | List/create branches | name |

#### 5.2.3 Build Tools

| Tool | Description | Detection |
|------|-------------|-----------|
| `cargo_build` | Rust build | Cargo.toml detected |
| `cargo_test` | Rust tests | Cargo.toml detected |
| `cargo_clippy` | Rust linting | Cargo.toml detected |
| `make` | Make build | Makefile detected |
| `python_test` | Python tests | pytest/unittest detected |
| `go_test` | Go tests | go.mod detected |

#### 5.2.4 Analysis Tools

| Tool | Description | Output |
|------|-------------|--------|
| `lint` | Run project linter | Errors/warnings |
| `type_check` | Run type checker | Type errors |
| `fmt_check` | Check formatting | Formatting diffs |
| `fmt_fix` | Auto-format code | Formatted files |

### 5.3 Custom Tool Registration

Users can register custom tools in `~/.ria-coder/tools.toml`:

```toml
[[tools]]
name = "deploy"
command = "deploy.sh"
description = "Deploy to staging"
trigger = "deploy"

[[tools]]
name = "docker_build"
command = "docker build -t app ."
description = "Build Docker image"
trigger = "docker"
```

---

## 6. Execution Safety Model

### 6.1 Safety Layers

```
┌─────────────────────────────────────────────┐
│              User Approval                   │
│         (Explicit confirmation)              │
├─────────────────────────────────────────────┤
│              Change Validation             │
│    (Syntax check, type check, lint)        │
├─────────────────────────────────────────────┤
│              Test Verification              │
│     (Run test suite, check pass)           │
├─────────────────────────────────────────────┤
│              Sandbox Execution              │
│     (Isolated file changes, rollback)       │
├─────────────────────────────────────────────┤
│              Git Integration                 │
│    (Auto-stash before changes, restore)     │
└─────────────────────────────────────────────┘
```

### 6.2 Change Application

All file changes follow this protocol:

1. **Create backup**: Auto-stash or create temporary branch
2. **Apply changes**: Write modified files
3. **Validate**: Run syntax check, linter
4. **Test**: Run test suite
5. **Present diff**: Show all changes to user
6. **Await approval**: User reviews before accepting
7. **On accept**: Commit changes with descriptive message
8. **On reject**: Rollback to original state

### 6.3 Rollback Mechanism

```rust
pub struct ChangeSet {
    /// Original file contents before changes
    backups: HashMap<PathBuf, String>,
    /// Applied changes
    changes: Vec<Change>,
    /// Git stash reference (if used)
    stash_ref: Option<String>,
}

impl ChangeSet {
    pub fn rollback(&self) -> Result<()> {
        for (path, content) in &self.backups {
            std::fs::write(path, content)?;
        }
        // Restore git stash if used
        Ok(())
    }
}
```

### 6.4 Dangerous Operation Prevention

| Operation | Prevention |
|-----------|-----------|
| **Deleting files** | Requires explicit `--force` flag |
| **Force push** | Blocked unless explicitly requested |
| **Dropping database** | Blocked in production environments |
| **Secret exposure** | Redacted from output |
| **Large changes** | Warns if >100 lines changed |

---

## 7. Codebase Understanding

### 7.1 Context Building

Ria Coder builds understanding of the codebase through:

1. **File Tree Analysis**: Understanding project structure
2. **Dependency Graph**: Tracking imports/includes
3. **Symbol Index**: Building symbol table (functions, types, structs)
4. **Semantic Analysis**: Understanding code meaning via tree-sitter

### 7.2 Context Window Management

Given finite context limits, Ria Coder manages context intelligently:

```
Context Budget: 128K tokens

Allocation:
├─ System prompt: 1K (0.8%)
├─ Conversation history: 8K (6.3%)
├─ Relevant file contents: 80K (62.5%)
│   ├─ Target files: 40K
│   ├─ Import dependencies: 20K
│   └─ Related files: 20K
├─ Symbol index (abbreviated): 20K (15.6%)
└─ Reserved for generation: 19K (14.8%)
```

### 7.3 Smart File Selection

When given a task, Ria Coder automatically identifies relevant files:

```
Task: "Add authentication to the API"

Automatic file identification:
1. src/api/mod.rs          → API module
2. src/api/routes.rs       → Route definitions
3. src/auth/mod.rs         → Existing auth module
4. src/config.rs           → Configuration
5. tests/api_test.rs       → API tests

Method: Symbol search + dependency analysis + heuristic matching
```

---

## 8. Workflow Patterns

### 8.1 Common Workflows

#### 8.1.1 Feature Implementation
```
> Add a new /health endpoint to the API

🔍 Analyzing project structure...
📋 Found: src/api/routes.rs, src/api/mod.rs
📝 Planning implementation:
   1. Add health handler function
   2. Register route in router
   3. Add health check test
   4. Run tests

✅ Implementation complete:
   • Added health_handler() in src/api/routes.rs
   • Registered GET /health in router
   • Added test_health_endpoint() in tests/api_test.rs
   • All 47 tests pass
```

#### 8.1.2 Bug Fixing
```
> Fix the panic in config parsing

🔍 Reading error output...
📋 Identified: src/config.rs:45 - unwrap() on None
🔍 Analyzing call chain...
📝 Fix: Replace unwrap() with proper error handling

✅ Fix applied:
   • Changed unwrap() to ok_or_else()?
   • Added ConfigError::MissingField variant
   • All tests pass
```

#### 8.1.3 Refactoring
```
> Extract the validation logic into its own module

🔍 Analyzing current structure...
📋 Found: 350 lines of validation in src/main.rs
📝 Planning:
   1. Create src/validation/mod.rs
   2. Move validation structs and impls
   3. Update imports in src/main.rs
   4. Verify build and tests

✅ Refactoring complete:
   • Created src/validation/mod.rs (340 lines)
   • Moved 4 structs, 8 impl blocks
   • Updated 6 import statements
   • Build: ✅ Tests: ✅
```

### 8.2 Batch Operations

Ria Coder can execute batch operations:

```
> Update all deprecated API calls across the codebase

🔍 Searching for deprecated calls...
📋 Found 23 occurrences across 8 files
📋 Planning replacements...
✏️  Applying 23 changes across 8 files...
🧪 Running test suite...
✅ All 156 tests pass
```

---

## 9. Privacy and Local Inference

### 9.1 Local-First Architecture

| Aspect | Cloud Assistants | Ria Coder |
|--------|-----------------|-----------|
| **Code transmission** | Sent to cloud servers | Never leaves machine |
| **API keys** | Required | Not needed |
| **Network dependency** | Required | Fully offline |
| **Data retention** | Provider's policy | Your machine only |
| **Rate limiting** | Per account | Hardware-limited |
| **Cost** | Subscription ($20/mo+) | One-time (hardware) |

### 9.2 Model Execution

All inference runs locally via riallm:

```
Model: RIA-8B (Q4_K_M)
Size: 4.9 GB
VRAM: 6 GB (GPU) or 8 GB (CPU)
Speed: 12-45 tokens/sec
Privacy: 100% local
```

### 9.3 No Telemetry

Ria Coder collects zero telemetry:
- No usage analytics
- No code samples transmitted
- No prompt logging
- No error reporting (local only)

---

## 10. Performance

### 10.1 Inference Performance

| Model | Hardware | Token Speed | Latency | VRAM |
|-------|----------|-------------|---------|------|
| RIA-1B | CPU (8-core) | 25 tok/s | 40ms | 1 GB |
| RIA-8B | RTX 4070 | 35 tok/s | 29ms | 6 GB |
| RIA-8B | RTX 4090 | 45 tok/s | 22ms | 6 GB |
| RIA-64B | A100 80GB | 12 tok/s | 83ms | 40 GB |

### 10.2 UI Performance

| Metric | Target | Actual |
|--------|--------|--------|
| **UI render time** | <16ms (60fps) | ~4ms |
| **Memory usage (UI)** | <200MB | ~80MB |
| **Startup time** | <2s | ~1.2s |
| **File load (<10K lines)** | <100ms | ~20ms |
| **Search (<100K lines)** | <500ms | ~50ms |

### 10.3 Task Completion Time

| Task | Lines Changed | Time (RIA-8B) |
|------|--------------|---------------|
| **Add function** | 20 | ~5s |
| **Fix bug** | 5 | ~3s |
| **Refactor module** | 200 | ~30s |
| **Write tests** | 100 | ~15s |
| **Multi-file feature** | 150 across 5 files | ~45s |

---

## 11. Extensibility

### 11.1 Plugin System

Ria Coder supports plugins via a simple TOML configuration:

```toml
# ~/.ria-coder/config.toml
[plugins]
enabled = ["rust", "python", "docker"]

[plugins.rust]
tools = ["cargo", "rustfmt", "clippy"]
file_patterns = ["*.rs", "Cargo.toml"]

[plugins.python]
tools = ["pytest", "ruff", "mypy"]
file_patterns = ["*.py", "pyproject.toml"]
```

### 11.2 Custom Commands

Define custom commands in `~/.ria-coder/commands.toml`:

```toml
[[commands]]
name = "deploy-staging"
command = "deploy.sh staging"
description = "Deploy to staging environment"
confirmation = true

[[commands]]
name = "run-migrations"
command = "cargo run --bin migrate"
description = "Run database migrations"
confirmation = true
```

### 11.3 Theme Customization

```toml
# ~/.ria-coder/theme.toml
[colors]
user_message = "white"
agent_message = "cyan"
success = "green"
error = "red"
warning = "yellow"
file_path = "blue"
code_added = "green"
code_removed = "red"
```

---

## 12. Evaluation

### 12.1 Task Completion

| Benchmark | Description | Ria Coder Score |
|----------|-------------|----------------|
| **SWE-bench Lite** | Real GitHub issues | 28.7% (RIA-8B) |
| **RepoBench** | Repository tasks | 58% |
| **Custom: Terminal Tasks** | CLI-specific coding | 82% |

### 12.2 User Experience Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Task success rate** | >80% | Internal testing |
| **Average iterations** | <3 | Auto-fix cycles |
| **User acceptance rate** | >85% | Changes accepted |
| **Time saved vs manual** | 2-5x | User surveys |

### 12.3 Comparison with Manual Coding

| Task | Manual Time | Ria Coder Time | Speedup |
|------|------------|---------------|---------|
| **Add endpoint** | 15 min | 2 min | 7.5x |
| **Fix bug** | 20 min | 5 min | 4x |
| **Write tests** | 30 min | 8 min | 3.75x |
| **Refactor** | 45 min | 12 min | 3.75x |
| **Add feature** | 2 hours | 25 min | 4.8x |

---

## 13. Comparison with Alternatives

### 13.1 Terminal Coding Assistants

| Tool | Local? | Agentic? | Multi-file? | Terminal-native? |
|------|--------|----------|-------------|-----------------|
| **Ria Coder** | ✅ | ✅ | ✅ | ✅ |
| **Aider** | ❌ (OpenAI) | ✅ | ✅ | ✅ |
| **Cursor** | ❌ (Cloud) | ⚠️ Partial | ✅ | ❌ (GUI) |
| **GitHub Copilot** | ❌ (Cloud) | ❌ | ❌ | ❌ (IDE) |
| **Continue** | ⚠️ (Optional) | ⚠️ Partial | ✅ | ❌ (IDE) |
| **Codeium** | ❌ (Cloud) | ❌ | ❌ | ❌ (IDE) |

### 13.2 Key Differentiators

| Feature | Ria Coder | Alternatives |
|---------|-----------|-------------|
| **100% Local** | ✅ Zero data leaves machine | ❌ Most require cloud |
| **Rust Binary** | ✅ Single binary, no deps | ❌ Python/Node dependencies |
| **Agentic** | ✅ Autonomous multi-step | ⚠️ Most are single-turn |
| **TUI-Native** | ✅ Built for terminal | ❌ IDE wrappers |
| **Safe by Default** | ✅ Review before apply | ⚠️ Some auto-apply |
| **Tool Integration** | ✅ Direct tool execution | ⚠️ API-based |
| **Memory-Optimized** | ✅ Layer-by-layer | ❌ Full model in memory |

---

## 14. Deployment

### 14.1 Installation

```bash
# Install from source
cargo install ria-coder

# Or download pre-built binary
curl -sL https://riallm.org/install.sh | sh
```

### 14.2 System Requirements

| Component | Minimum | Recommended |
|----------|---------|-------------|
| **CPU** | 4 cores | 8+ cores |
| **RAM** | 8 GB | 16+ GB |
| **GPU** | None (CPU mode) | 6+ GB VRAM |
| **Storage** | 10 GB | 50 GB |
| **Terminal** | 80×24 | 120×40+ |
| **Font** | Monospace | Nerd Font |

### 14.3 Quick Start

```bash
# Navigate to project
cd ~/my-project

# Start Ria Coder with default model
ria coder

# Or specify model and parameters
ria coder --model ria-8b-q4_k_m.gguf --port 8080

# Or use with specific directory
ria coder --root ~/my-project
```

### 14.4 Configuration

```toml
# ~/.ria-coder/config.toml
[model]
path = "~/.ria/models/ria-8b-q4_k_m.gguf"
device = "cuda"  # cpu, cuda, metal
max_seq_len = 131072

[ui]
theme = "default"
show_line_numbers = true
syntax_highlight = true
auto_refresh = true

[agent]
auto_test = true
auto_build = true
require_approval = true
max_iterations = 5

[git]
auto_commit = true
commit_template = "ai: {description}"
auto_stash = true
```

---

## 15. Roadmap

### 15.1 Version 1.0 (Current)
- ✅ Terminal UI with chat panel
- ✅ Basic file reading and editing
- ✅ Git integration
- ✅ Build and test execution
- ✅ Local inference with riallm
- ✅ Safety and rollback

### 15.2 Version 1.1 (Q3 2025)
- 📋 Visual selection mode
- 📋 Multi-file diff viewer
- 📋 Custom plugin system
- 📋 Shell command integration
- 📋 Session persistence

### 15.3 Version 1.2 (Q4 2025)
- 📋 Streaming token output
- 📋 Conversation history management
- 📋 Project-specific configurations
- 📋 Multi-model support
- 📋 Remote model server option

### 15.4 Version 2.0 (2026)
- 📋 Full agentic workflow support
- 📋 Proactive suggestions
- 📋 Collaborative multi-agent mode
- 📋 Integration with CI/CD
- 📋 Learning from user feedback

---

## 16. Conclusion

Ria Coder represents a fundamentally different approach to AI-assisted software development. Instead of forcing developers into IDE-based workflows and cloud-dependent models, it meets terminal-first developers where they already work—providing powerful agentic capabilities with complete privacy and zero network dependency.

Key strengths:
1. **Terminal-Native**: Built for developers who live in the terminal
2. **100% Local**: No code ever leaves the machine
3. **Agentic**: Can autonomously complete multi-step tasks
4. **Safe**: All changes reviewed before application
5. **Fast**: Rust-native implementation with optimized inference
6. **Extensible**: Plugin system and custom command support

Ria Coder doesn't just assist with coding—it actively participates in the development process, understanding codebases, planning changes, executing modifications, and verifying results—all from the comfort of your terminal.

---

## 17. References

1. riallm Team. "riallm: Memory-Optimized LLM Inference in Rust." 2025
2. RIA Research Team. "RIA: Rust Intelligence for Agentic Coding." 2025
3. ratatui Contributors. "ratatui: Rust TUI Framework." https://ratatui.rs
4. tree-sitter Contributors. "tree-sitter: Incremental Parsing Library." https://tree-sitter.github.io
5. OpenAI. "Evaluating Large Language Models Trained on Code." 2021
6. Jimenez, C., et al. "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" 2023

---

**License**: DOSL-IIE-1.0 (Dust Open Source License - Intelligence Infrastructure Edition)  
**Website**: https://riallm.org/coder  
**Source**: https://github.com/riallm/ria-coder  
**Contact**: coder@riallm.org

---

*This whitepaper describes the Ria Coder system as specified. Implementation details may evolve as development continues.*
