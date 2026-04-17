# SPEC-003: System Architecture

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Core

## 1. Overview

Ria Coder is composed of four major subsystems arranged in a layered architecture:

```
┌──────────────────────────────────────────────────┐
│              Terminal User Interface              │
│  (ratatui + crossterm + tree-sitter + syntect)   │
├──────────────────────────────────────────────────┤
│              Agent Orchestrator                   │
│  (TaskParser → Planner → Executor → Verifier)    │
├──────────────────────────────────────────────────┤
│              Tool Integration Layer               │
│  (File I/O, Git, Build, Test, Lint, Search)      │
├──────────────────────────────────────────────────┤
│              RIA Inference Engine                 │
│  (ria-gguf + ria-core + riallm)                  │
└──────────────────────────────────────────────────┘
```

## 2. Component Responsibilities

### 2.1 Terminal User Interface

| Component | Purpose | Technology |
|-----------|---------|------------|
| **Chat Panel** | Conversation with agent | ratatui + crossterm |
| **File Preview** | Syntax-highlighted code view | tree-sitter + syntect |
| **Agent Status** | Real-time state visualization | ratatui widgets |
| **Command Bar** | Input and suggestions | reedline |
| **Output Log** | Tool execution output | ratatui scrollable |

### 2.2 Agent Orchestrator

```rust
pub struct AgentOrchestrator {
    state: AgentState,
    planner: TaskPlanner,
    executor: ExecutionEngine,
    verifier: VerificationEngine,
    tools: ToolRegistry,
    llm: Box<dyn LLMEngine>,
    context: ContextManager,
}
```

**Responsibilities**:
- Parse user requests into structured tasks
- Generate execution plans
- Coordinate tool execution
- Verify results
- Present outcomes to user

### 2.3 Tool Integration Layer

| Tool Category | Implementation | Detection |
|--------------|---------------|----------|
| **File I/O** | Native Rust fs | Always available |
| **Git** | libgit2 or gix | .git directory |
| **Build** | Process execution | Build file detection |
| **Test** | Process execution | Test file detection |
| **Lint** | Process execution | Config file detection |
| **Search** | Native Rust (ignore crate) | Always available |

### 2.4 RIA Inference Engine

| Component | Purpose | Crate |
|-----------|---------|-------|
| **GGUF Parser** | Load model files | ria-gguf |
| **Model Architecture** | Transformer inference | ria-core |
| **Memory Optimization** | Layer-by-layer loading | riallm |
| **Generation** | Token sampling | ria-core |

## 3. Data Flow

```
User Input (Terminal)
    ↓
Chat Panel → Agent Orchestrator
    ↓
Task Parser → Structured Task
    ↓
Planner → Execution Plan
    ↓
Executor → Tool Calls
    ↓
LLM Engine (riallm) → Token Generation
    ↓
Tool Execution → File/Git/Build/Test Changes
    ↓
Verifier → Validation
    ↓
ChangeSet → User Review
    ↓
Accept → Apply / Reject → Rollback
```

## 4. State Management

### 4.1 Agent States

```rust
pub enum AgentState {
    Idle,
    Understanding { request: String },
    Planning { task: Task },
    Executing { plan: Plan, step: usize },
    Verifying { changes: ChangeSet },
    Presenting { result: Result },
    Error { error: AgentError },
}
```

### 4.2 State Transitions

```
Idle → Understanding → Planning → Executing → Verifying → Presenting → Idle
  ↑        ↓              ↓           ↓            ↓           ↓
  └─── Error ←───── Revision ←─── Failed ←──── Failed ←─── Revision
```

## 5. Concurrency Model

```
Main Thread: UI rendering (60fps)
    │
    ├─── Agent Thread: Task orchestration
    │       │
    │       ├─── LLM Thread: Token generation
    │       │
    │       └─── Tool Thread: Command execution
    │
    └─── File Watcher: Auto-reload on changes
```

## 6. Error Handling

| Error Type | Handling | User Impact |
|-----------|----------|-------------|
| **LLM Error** | Retry with backoff | Brief delay |
| **Tool Error** | Report to agent | Agent adjusts plan |
| **File Error** | Rollback changes | Changes reverted |
| **UI Error** | Graceful degradation | Reduced functionality |
| **OOM Error** | Clear caches, retry | Temporary slowdown |

## 7. Memory Management

| Component | Typical Usage | Peak Usage |
|-----------|--------------|-----------|
| **UI** | 80 MB | 200 MB |
| **Agent State** | 10 MB | 50 MB |
| **Tool Buffers** | 20 MB | 100 MB |
| **Model (RIA-8B)** | 4.9 GB | 6 GB |
| **Total** | ~5 GB | ~6.4 GB |

## 8. Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| **Linux** | ✅ Primary | Ubuntu 20.04+, Fedora 36+ |
| **macOS** | ✅ Supported | macOS 13+, Apple Silicon native |
| **Windows** | ✅ Supported | Windows 11, Windows Terminal |
| **BSD** | 🧪 Experimental | FreeBSD 14+ |

## 9. Binary Distribution

```
ria-coder/
├── bin/
│   └── ria              # Single binary (all subcommands)
├── lib/
│   └── models/          # Optional bundled models
└── share/
    └── ria-coder/
        └── themes/      # Default themes
```

Binary size: ~15 MB (excluding models)

## 10. References

- [SPEC-001: Overview](./SPEC-001-overview.md)
- [SPEC-002: Vision](./SPEC-002-vision-goals.md)
- [SPEC-010: TUI Overview](./SPEC-010-tui-overview.md)
- [SPEC-020: Agent Orchestrator](./SPEC-020-agent-orchestrator.md)
