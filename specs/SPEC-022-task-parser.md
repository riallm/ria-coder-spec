# SPEC-022: Task Parser

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Agent

## 1. Overview

The Task Parser converts natural language user requests into structured task representations.

## 2. Task Structure

```rust
pub struct Task {
    pub intent: TaskIntent,
    pub targets: Vec<TargetSpec>,
    pub constraints: Vec<Constraint>,
    pub context_hints: Vec<String>,
}

pub enum TaskIntent {
    Explain,
    Modify { description: String },
    Create { path: String, description: String },
    Delete { path: String },
    Refactor { description: String },
    Debug { symptom: String },
    Test { target: String },
    Review { target: String },
    Document { target: String },
}
```

## 3. Intent Classification

| User Input | Detected Intent |
|-----------|----------------|
| "What does this do?" | Explain |
| "Add error handling" | Modify |
| "Create a new API endpoint" | Create |
| "Remove the unused module" | Delete |
| "Clean up this function" | Refactor |
| "Why is this test failing?" | Debug |
| "Write tests for auth" | Test |
| "Review this PR" | Review |
| "Add documentation" | Document |

## 4. Target Resolution

### 4.1 Explicit Targets

```
"Add validation to src/config.rs"
              ^^^^^^^^^^^^^^^^
              Explicit file path
```

### 4.2 Implicit Targets

```
"Add error handling to the main function"
                        ^^^^^^^^^^^^^^^
                        Implicit: search for function
```

### 4.3 Selection Targets

```
"Refactor this code"  (with visual selection)
         ^^^^^^^^^^^^
         Currently selected region
```

## 5. Constraint Extraction

| Constraint Type | Example | Detection |
|----------------|---------|----------|
| **Language** | "in Rust" | Keyword |
| **Style** | "following the existing pattern" | Inference |
| **Scope** | "without changing the API" | Keyword |
| **Tests** | "with tests" | Keyword |
| **Performance** | "efficiently" | Inference |

## 6. Context Hint Collection

```rust
pub struct ContextHint {
    pub source: HintSource,
    pub content: String,
    pub relevance: f32,  // 0.0 - 1.0
}

pub enum HintSource {
    SelectedCode,
    CurrentFile,
    ConversationHistory,
    ProjectStructure,
}
```

## 7. Ambiguity Resolution

When the request is ambiguous:

```
User: "Fix the error"

Agent: I found 3 potential issues:
  1. Unwrap panic in src/main.rs:45
  2. Type mismatch in src/config.rs:12
  3. Missing field in User struct

Which one would you like me to fix?
```

## 8. Validation

| Validation | Check |
|-----------|-------|
| **Intent detected** | Not Unknown |
| **Target resolved** | At least one target |
| **Target exists** | File/symbol found |
| **Constraints valid** | No contradictions |

## 9. References

- [SPEC-020: Agent Orchestrator](./SPEC-020-agent-orchestrator.md)
- [SPEC-023: Planning Engine](./SPEC-023-planning-engine.md)
