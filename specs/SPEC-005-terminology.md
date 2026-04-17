# SPEC-005: Terminology

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Core

## 1. Overview

This specification defines all terms used in Ria Coder documentation and specifications.

## 2. Core Terms

### Ria Coder System

| Term | Definition |
|------|-----------|
| **Ria Coder** | Terminal-based agentic coding system |
| **Agent** | Autonomous coding assistant within Ria Coder |
| **ria** | Rust Intelligence for Agentic Coding (model family) |
| **riallm** | Rust inference engine for RIA models |
| **RIA** | The model family (RIA-1B, RIA-8B, RIA-64B, RIA-128B) |
| **GGUF** | GPT-Generated Unified Format (model file format) |

### UI Terms

| Term | Definition |
|------|-----------|
| **TUI** | Terminal User Interface |
| **Chat Panel** | Conversation area with the agent |
| **File Preview** | Syntax-highlighted code display |
| **Agent Status** | Real-time agent state display |
| **Command Bar** | Text input area for commands |
| **Output Log** | Tool execution output display |
| **Diff View** | Before/after code comparison display |

### Agent Terms

| Term | Definition |
|------|-----------|
| **Task** | User request parsed by agent |
| **Plan** | Ordered steps to complete task |
| **Step** | Single action in execution plan |
| **ChangeSet** | Collection of file modifications |
| **Tool** | Executable capability (git, build, test) |
| **Context** | Codebase information in agent's working memory |
| **Rollback** | Reverting changes to original state |

### Safety Terms

| Term | Definition |
|------|-----------|
| **Review** | User examination of proposed changes |
| **Approval** | Explicit user consent to apply changes |
| **Rejection** | User refusal of proposed changes |
| **Stash** | Git temporary storage of changes |
| **Backup** | Copy of original file contents |

## 3. Acronyms

| Acronym | Expansion |
|---------|----------|
| **TUI** | Terminal User Interface |
| **LLM** | Large Language Model |
| **GGUF** | GPT-Generated Unified Format |
| **API** | Application Programming Interface |
| **CLI** | Command Line Interface |
| **VCS** | Version Control System |
| **IDE** | Integrated Development Environment |
| **CI/CD** | Continuous Integration/Deployment |

## 4. Symbols and Notation

### Status Indicators

| Symbol | Meaning |
|--------|---------|
| 🔍 | Analyzing |
| 📋 | Planning |
| ✏️ | Applying changes |
| 🧪 | Testing |
| ✅ | Success |
| ❌ | Failed |
| ⚠️ | Warning |
| 💬 | Chat/input |
| 📁 | Project/files |
| 🤖 | Agent |
| 🧠 | Model/state |
| 🧑 | User |

### File Notation

| Notation | Meaning |
|----------|---------|
| `src/main.rs` | File path |
| `fn main()` | Function reference |
| `User` | Type/struct reference |
| `+ line` | Added line in diff |
| `- line` | Removed line in diff |

## 5. Version Terminology

| Term | Definition |
|------|-----------|
| **v1.0** | Major version - initial release |
| **v1.1** | Minor version - new features |
| **v1.0.1** | Patch version - bug fixes |
| **RC** | Release Candidate |
| **Beta** | Feature-complete, testing |
| **Alpha** | Incomplete, experimental |

## 6. References

- [SPEC-001: Overview](./SPEC-001-overview.md)
- [WHITEPAPER.md](../WHITEPAPER.md)
