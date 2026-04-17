# SPEC-027: Context Manager

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Agent

## 1. Overview

The Context Manager maintains the agent's working memory of codebase information.

## 2. Context Budget

| Component | Budget (tokens) | Percentage |
|-----------|----------------|-----------|
| **System prompt** | 1,000 | 0.8% |
| **Conversation** | 8,000 | 6.3% |
| **File contents** | 80,000 | 62.5% |
| **Symbol index** | 20,000 | 15.6% |
| **Reserved** | 19,000 | 14.8% |
| **Total** | 128,000 | 100% |

## 3. Context Components

```rust
pub struct AgentContext {
    pub system_prompt: String,
    pub conversation: Vec<Message>,
    pub files: HashMap<PathBuf, FileContext>,
    pub symbols: SymbolIndex,
    pub project_info: ProjectInfo,
    pub budget: ContextBudget,
}
```

## 4. File Context

```rust
pub struct FileContext {
    pub content: String,
    pub language: String,
    pub symbols: Vec<SymbolInfo>,
    pub imports: Vec<String>,
    pub relevance: f32,
    pub last_accessed: DateTime,
}
```

## 5. Context Eviction

When budget is exceeded:

| Priority | Action |
|----------|--------|
| **Lowest relevance** | Remove file from context |
| **Oldest accessed** | Compress conversation history |
| **Least used symbols** | Remove from symbol index |

## 6. File Relevance Scoring

| Factor | Weight | Description |
|--------|--------|-------------|
| **Directly mentioned** | 1.0 | User mentioned file |
| **Imported by target** | 0.8 | Import dependency |
| **Same module** | 0.6 | Module proximity |
| **Similar symbols** | 0.4 | Symbol similarity |
| **Recently edited** | 0.3 | Recency bonus |

## 7. Project Information

```rust
pub struct ProjectInfo {
    pub root: PathBuf,
    pub language: String,
    pub structure: DirectoryTree,
    pub dependencies: Vec<Dependency>,
    pub build_system: BuildSystem,
    pub test_framework: TestFramework,
}
```

## 8. Context Persistence

Context is persisted between sessions:

```
~/.ria-coder/
├── contexts/
│   └── {project_hash}.json  # Cached context
└── indexes/
    └── {project_hash}.json  # Symbol index
```

## 9. References

- [SPEC-020: Agent Orchestrator](./SPEC-020-agent-orchestrator.md)
- [SPEC-050: Context Building](./SPEC-050-context-building.md)
