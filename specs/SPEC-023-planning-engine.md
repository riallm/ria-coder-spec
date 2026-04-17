# SPEC-023: Planning Engine

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Agent

## 1. Overview

The Planning Engine generates ordered execution plans from structured tasks.

## 2. Plan Structure

```rust
pub struct Plan {
    pub task: Task,
    pub steps: Vec<PlanStep>,
    pub estimated_duration: Duration,
    pub risk_level: RiskLevel,
}

pub struct PlanStep {
    pub description: String,
    pub action: PlanAction,
    pub target: TargetSpec,
    pub depends_on: Vec<usize>,  // Step indices
}

pub enum PlanAction {
    ReadFile { path: String },
    EditFile { path: String, edit: EditSpec },
    CreateFile { path: String, content: String },
    RunCommand { command: String, args: Vec<String> },
    Search { pattern: String },
    Analyze { target: String },
}
```

## 3. Plan Generation

### 3.1 Input

```
Task {
    intent: Modify { description: "Add error handling" },
    targets: [File("src/main.rs")],
    constraints: [KeepApiStable],
}
```

### 3.2 Output

```
Plan {
    steps: [
        ReadFile("src/main.rs"),
        Analyze("error patterns in main.rs"),
        EditFile("src/main.rs", wrap_in_result),
        CreateFile("src/error.rs", error_types),
        EditFile("src/main.rs", update_imports),
        RunCommand("cargo", ["build"]),
        RunCommand("cargo", ["test"]),
    ],
    estimated_duration: Duration::from_secs(30),
    risk_level: Low,
}
```

## 4. Plan Validation

| Check | Description |
|-------|-------------|
| **Step dependencies** | No circular dependencies |
| **Target existence** | All targets are valid |
| **Action feasibility** | Tools available for actions |
| **Constraint compliance** | Plan respects constraints |
| **Safety** | No destructive operations without backup |

## 5. Risk Assessment

| Level | Criteria | User Action |
|-------|----------|-------------|
| **Low** | Single file, <20 lines, build+test pass | Auto-apply |
| **Medium** | Multi-file, <100 lines | Review required |
| **High** | Multi-file, >100 lines, or destructive | Explicit approval |
| **Critical** | Deletes files, drops data, force push | Double confirmation |

## 6. Plan Presentation

```
📋 Plan: Add error handling to main.rs

Step 1: Read src/main.rs
Step 2: Analyze current error patterns
Step 3: Edit src/main.rs (wrap in Result)
Step 4: Create src/error.rs (error types)
Step 5: Edit src/main.rs (update imports)
Step 6: Build project
Step 7: Run tests

⏱ Estimated: ~30 seconds
⚠️ Risk: Low (2 files, ~15 lines changed)

Proceed? (y/n/edit)
```

## 7. Plan Adaptation

During execution, plans can be adapted:

| Trigger | Adaptation |
|---------|-----------|
| **Step fails** | Retry with modified approach |
| **New file needed** | Insert CreateFile step |
| **Unexpected state** | Add Analyze step |
| **Build fails** | Insert fix step |
| **Test fails** | Insert debug+fix steps |

## 8. Max Plan Size

| Parameter | Limit |
|-----------|-------|
| **Max steps** | 50 |
| **Max files modified** | 20 |
| **Max files created** | 10 |
| **Max lines changed** | 500 |
| **Max execution time** | 300 seconds |

## 9. References

- [SPEC-022: Task Parser](./SPEC-022-task-parser.md)
- [SPEC-024: Execution Engine](./SPEC-024-execution-engine.md)
