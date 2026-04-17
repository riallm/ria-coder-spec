# SPEC-001: Project Overview

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Core

## 1. Purpose

This specification defines **Ria Coder**, a terminal-native agentic coding system written in Rust that brings autonomous software development capabilities directly to the command-line environment.

## 2. Scope

This specification covers:
- Terminal User Interface (TUI) design and behavior
- Agent orchestration and task execution
- Tool integration (git, build, test, lint, file I/O)
- Execution safety model and rollback
- Codebase understanding and context management
- Local-first inference via riallm/RIA platform
- Extensibility (plugins, custom commands, themes)

## 3. Key Definitions

| Term | Definition |
|------|-----------|
| **Ria Coder** | Terminal-based agentic coding system |
| **Agent** | Autonomous coding assistant that plans and executes tasks |
| **TUI** | Terminal User Interface (text-based GUI) |
| **Tool** | Executable capability (git, build, test, file operations) |
| **ChangeSet** | Collection of file modifications with rollback support |
| **ria** | Rust Intelligence for Agentic Coding (model family) |
| **riallm** | Rust inference engine for loading RIA models |

## 4. System Overview

```
┌─────────────────────────────────────────────┐
│              Terminal User Interface        │
│  Chat Panel │ File Preview │ Agent Status   │
├─────────────────────────────────────────────┤
│              Agent Orchestrator             │
│  Task Parser → Planner → Executor → Verify  │
├─────────────────────────────────────────────┤
│              Tool Integration Layer         │
│  File I/O │ Git │ Build │ Test │ Lint       │
├─────────────────────────────────────────────┤
│              RIA Inference Engine           │
│  GGUF Parser → riallm → Generation Engine   │
└─────────────────────────────────────────────┘
```

## 5. Design Principles

1. **Terminal-Native**: Built for terminal-first developers
2. **Local-First**: All inference runs locally; zero data transmission
3. **Agentic**: Autonomous multi-step task execution
4. **Safe by Default**: All changes reviewed before application
5. **Context-Aware**: Understands entire codebases
6. **Rust-Native**: Memory-safe, fast, single binary

## 6. Related Documents

| Document | Location |
|----------|----------|
| Ria Coder Whitepaper | ../WHITEPAPER.md |
| RIA Platform Spec | ../ria-platform/ |
| riallm Spec | ../riallm/ |
| RIA Model Spec | ../ria-spec/ |

## 7. Specification Index

| ID | Title | Category |
|----|-------|----------|
| SPEC-001 | Project Overview | Core |
| SPEC-002 | Vision and Goals | Core |
| SPEC-003 | System Architecture | Core |
| SPEC-004 | Design Principles | Core |
| SPEC-005 | Terminology | Core |
| SPEC-010 | TUI Overview | TUI |
| SPEC-011 | Chat Panel | TUI |
| SPEC-012 | File Preview Panel | TUI |
| SPEC-013 | Agent Status Panel | TUI |
| SPEC-014 | Command Bar | TUI |
| SPEC-015 | Output Log Panel | TUI |
| SPEC-016 | Key Bindings | TUI |
| SPEC-017 | Color Themes | TUI |
| SPEC-020 | Agent Orchestrator | Agent |
| SPEC-021 | State Machine | Agent |
| SPEC-022 | Task Parser | Agent |
| SPEC-023 | Planning Engine | Agent |
| SPEC-024 | Execution Engine | Agent |
| SPEC-025 | Verification Engine | Agent |
| SPEC-026 | LLM Interface | Agent |
| SPEC-027 | Context Manager | Agent |
| SPEC-030 | Tool Registry | Tools |
| SPEC-031 | File System Tools | Tools |
| SPEC-032 | Git Tools | Tools |
| SPEC-033 | Build Tools | Tools |
| SPEC-034 | Test Tools | Tools |
| SPEC-035 | Lint Tools | Tools |
| SPEC-036 | Search Tools | Tools |
| SPEC-037 | Custom Tools | Tools |
| SPEC-040 | Safety Model | Safety |
| SPEC-041 | Change Protocol | Safety |
| SPEC-042 | Rollback Mechanism | Safety |
| SPEC-043 | Dangerous Operations | Safety |
| SPEC-044 | Approval Workflow | Safety |
| SPEC-050 | Context Building | Context |
| SPEC-051 | Symbol Index | Context |
| SPEC-052 | Dependency Analysis | Context |
| SPEC-053 | Smart File Selection | Context |
| SPEC-060 | Feature Workflow | Workflows |
| SPEC-061 | Bug Fix Workflow | Workflows |
| SPEC-062 | Refactor Workflow | Workflows |
| SPEC-063 | Batch Operations | Workflows |
| SPEC-070 | Local-First Architecture | Privacy |
| SPEC-071 | Model Loading | Privacy |
| SPEC-072 | No Telemetry | Privacy |
| SPEC-080 | Inference Performance | Performance |
| SPEC-081 | UI Performance | Performance |
| SPEC-082 | Task Metrics | Performance |
| SPEC-090 | Plugin System | Extensibility |
| SPEC-091 | Custom Commands | Extensibility |
| SPEC-092 | Theme System | Extensibility |
| SPEC-093 | Configuration | Extensibility |
| SPEC-100 | Benchmarks | Evaluation |
| SPEC-101 | UX Metrics | Evaluation |
| SPEC-102 | Comparative Analysis | Evaluation |
| SPEC-110 | Installation | Deployment |
| SPEC-111 | Requirements | Deployment |
| SPEC-112 | Quick Start | Deployment |
| SPEC-120 | Testing Strategy | Quality |
| SPEC-121 | Versioning | Quality |
| SPEC-122 | Compatibility | Quality |
| SPEC-123 | Contributing | Quality |
