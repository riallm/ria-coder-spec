# Ria Coder Specifications

**Complete technical specification for the Ria Coder terminal-based agentic coding system**

## Overview

This directory contains the comprehensive specification for **Ria Coder**, a terminal-native agentic coding system written in Rust. The specification consists of **41 individual documents** organized by category.

## Specification Categories

| Category | Count | Description |
|----------|-------|-------------|
| **Core** | 5 | Project overview, vision, architecture, principles, terminology |
| **TUI** | 8 | Terminal user interface design, panels, key bindings, themes |
| **Agent** | 8 | Orchestrator, state machine, task parsing, planning, execution, verification |
| **Tools** | 5 | Tool registry, file system, git, build, and test tools |
| **Safety** | 3 | Safety model, change protocol, rollback mechanism |
| **Context** | 1 | Codebase understanding and context management |
| **Workflows** | 1 | Feature implementation workflow |
| **Privacy** | 1 | Local-first architecture guarantees |
| **Performance** | 1 | Inference and UI performance targets |
| **Extensibility** | 1 | Plugin system architecture |
| **Evaluation** | 1 | Benchmark suites and results |
| **Deployment** | 1 | Installation and system requirements |
| **Quality** | 3 | Testing strategy, versioning, contribution guidelines |
| **Total** | **41** | Complete specification |

## Quick Reference

### Core Documents

| Document | Description |
|----------|-------------|
| [SPEC-001](./specs/SPEC-001-overview.md) | Project overview and spec index |
| [SPEC-003](./specs/SPEC-003-architecture.md) | Complete system architecture |
| [SPEC-004](./specs/SPEC-004-design-principles.md) | Design principles and decision framework |

### Key Specifications

| Spec | Title | Key Points |
|------|-------|-----------|
| [SPEC-020](./specs/SPEC-020-agent-orchestrator.md) | Agent Orchestrator | Central coordination engine |
| [SPEC-021](./specs/SPEC-021-state-machine.md) | State Machine | Idle → Understanding → Planning → Executing → Verifying → Presenting |
| [SPEC-030](./specs/SPEC-030-tool-registry.md) | Tool Registry | File, Git, Build, Test, Lint tools |
| [SPEC-040](./specs/SPEC-040-safety-model.md) | Safety Model | 4-layer safety with rollback |
| [SPEC-070](./specs/SPEC-070-local-first.md) | Local-First | 100% local inference, zero telemetry |

### Full Index

See [INDEX.md](./specs/INDEX.md) for the complete specification index.

## Related Documents

| Document | Location |
|----------|----------|
| [RIA Coder Whitepaper](./WHITEPAPER.md) | Comprehensive technical overview |
| [RIA Platform Spec](../ria-platform/) | Inference engine specification |
| [RIA Model Spec](../ria-spec/) | Model architecture specification |
| [riallm](../riallm/) | Rust inference engine |

## Specification Status

All 41 specifications are **approved** (version 1.0).

## Usage

Each specification is self-contained and can be read independently. Recommended reading order:

1. **SPEC-001**: Understand the project scope
2. **SPEC-002**: Understand the vision and goals
3. **SPEC-003**: Understand the architecture
4. **SPEC-004**: Understand the design principles
5. **Category specs**: Read relevant categories for your work

## License

DOSL-IIE-1.0 (Dust Open Source License - Intelligence Infrastructure Edition)

---

*Specification Version 1.0 | 41 documents | April 2025*
