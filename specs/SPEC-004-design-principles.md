# SPEC-004: Design Principles

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Core

## 1. Overview

This specification defines the core design principles that guide all Ria Coder development decisions.

## 2. Foundational Principles

### 2.1 Terminal-Native First

**Principle**: Meet terminal developers where they already work.

**Rationale**: 30-40% of professional developers work primarily in terminal environments. Forcing them into IDEs breaks workflow and reduces productivity.

**Requirements**:
- [x] Runs inside any terminal emulator
- [x] No GUI dependencies
- [x] Compatible with tmux/screen/zellij
- [x] Vim keybindings as default option

**Anti-patterns**:
- ❌ Requiring specific IDE or editor
- ❌ Opening browser windows for functionality
- ❌ Desktop notifications outside terminal

### 2.2 Local-Only Inference

**Principle**: No code, prompts, or data ever leave the user's machine.

**Rationale**: Developers work with proprietary code. Sending it to external APIs creates IP risk, compliance issues, and latency.

**Requirements**:
- [x] All inference via riallm on local hardware
- [x] Zero network requests for model inference
- [x] No telemetry or usage analytics
- [x] No crash reports sent externally

**Anti-patterns**:
- ❌ Cloud API fallback for "better results"
- ❌ Optional telemetry with opt-out
- ❌ Anonymous usage statistics

### 2.3 Agentic, Not Assistive

**Principle**: Ria Coder actively executes tasks, not just suggests changes.

**Rationale**: The value of AI coding is in reducing the developer's workload, not just accelerating their typing.

**Requirements**:
- [x] Autonomous multi-step task execution
- [x] File reading, editing, and creation
- [x] Build and test execution
- [x] Error analysis and self-correction

**Anti-patterns**:
- ❌ Only suggesting single-line completions
- ❌ Waiting for user to apply every change
- ❌ No understanding of build/test feedback

### 2.4 Safe by Default

**Principle**: Every change is reviewed before application; automatic rollback on failure.

**Rationale**: AI can make mistakes. The safety net must be stronger than the potential damage.

**Requirements**:
- [x] All file changes presented as diff before application
- [x] User must explicitly approve changes
- [x] Automatic git stash before modifications
- [x] Instant rollback capability

**Anti-patterns**:
- ❌ Auto-applying changes without review
- ❌ No backup before modifications
- ❌ Irreversible operations without confirmation

### 2.5 Context-Aware

**Principle**: Understand entire codebases, not just single files.

**Rationale**: Real coding tasks span multiple files. Understanding imports, dependencies, and project structure is essential.

**Requirements**:
- [x] Automatic relevant file identification
- [x] Symbol index across codebase
- [x] Dependency graph tracking
- [x] Project structure awareness

**Anti-patterns**:
- ❌ Only seeing the currently open file
- ❌ No understanding of imports/dependencies
- ❌ Ignoring project conventions

### 2.6 Rust-Native

**Principle**: Implemented entirely in Rust for safety, performance, and deployment simplicity.

**Rationale**: A single binary with zero runtime dependencies is the ideal deployment model for a developer tool.

**Requirements**:
- [x] 100% Rust codebase
- [x] No Python/Node dependencies
- [x] Single binary distribution
- [x] Memory safety guarantees

**Anti-patterns**:
- ❌ Bundling Python runtime
- ❌ Node.js dependencies
- ❌ Virtual environment requirements

## 3. Secondary Principles

### 3.1 Performance Matters

Fast startup (<2s), responsive UI (60fps), efficient inference (>10 tok/s).

### 3.2 Extensible

Plugin system, custom commands, theme customization.

### 3.3 Transparent

Open source, auditable, clear documentation.

### 3.4 Composable

Works alongside other terminal tools, doesn't replace them.

## 4. Decision Framework

When making architectural decisions, evaluate against principles:

```
Decision: Should we add feature X?

1. Terminal-Native: Does it work in a terminal?
2. Local-Only: Does it keep data local?
3. Agentic: Does it execute, not just suggest?
4. Safe: Is there review and rollback?
5. Context-Aware: Does it understand the codebase?
6. Rust-Native: Can it be implemented in Rust?

If any answer is "no", reconsider or find alternative.
```

## 5. References

- [SPEC-001: Overview](./SPEC-001-overview.md)
- [SPEC-002: Vision](./SPEC-002-vision-goals.md)
- [SPEC-003: Architecture](./SPEC-003-architecture.md)
