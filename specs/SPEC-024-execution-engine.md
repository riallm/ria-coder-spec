# SPEC-024: Execution Engine

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Agent

## 1. Overview

The Execution Engine carries out plan steps using registered tools.

## 2. Execution Model

```rust
pub struct ExecutionEngine {
    tools: ToolRegistry,
    state: ExecutionState,
    history: Vec<ExecutionRecord>,
}

pub struct ExecutionState {
    pub current_step: usize,
    pub total_steps: usize,
    pub changes: ChangeSet,
    pub errors: Vec<ExecutionError>,
}
```

## 3. Step Execution

### 3.1 Process

```
For each step in plan:
    1. Check dependencies (all prior steps completed)
    2. Select appropriate tool
    3. Prepare tool arguments
    4. Execute tool
    5. Record result
    6. Update ChangeSet
    7. If error: attempt recovery or abort
```

### 3.2 Tool Selection

| PlanAction | Tool Used |
|-----------|----------|
| ReadFile | file_read |
| EditFile | file_edit |
| CreateFile | file_write |
| RunCommand | process_execute |
| Search | code_search |
| Analyze | code_analyze |

## 4. Change Tracking

```rust
pub struct ChangeSet {
    pub changes: Vec<FileChange>,
    pub backup: BackupInfo,
    pub timestamp: DateTime,
}

pub struct FileChange {
    pub path: PathBuf,
    pub original: String,
    pub modified: String,
    pub change_type: ChangeType,
}

pub enum ChangeType {
    Created,
    Modified,
    Deleted,
}
```

## 5. Error Handling

| Error Type | Recovery |
|-----------|----------|
| **File not found** | Search for similar files |
| **Edit conflict** | Re-read file, retry edit |
| **Command failure** | Analyze output, suggest fix |
| **Permission denied** | Notify user |
| **Tool unavailable** | Find alternative tool |

## 6. Progress Reporting

```rust
pub struct ProgressUpdate {
    pub current_step: usize,
    pub total_steps: usize,
    pub description: String,
    pub status: StepStatus,
}

pub enum StepStatus {
    Running,
    Completed,
    Failed { error: String },
    Skipped { reason: String },
}
```

## 7. Execution Limits

| Limit | Value | Action on Exceed |
|-------|-------|-----------------|
| **Max steps** | 50 | Abort plan |
| **Max files modified** | 20 | Abort plan |
| **Max execution time** | 300s | Abort, rollback |
| **Max memory** | 2GB | Clear caches |

## 8. Audit Trail

Every execution is logged:

```json
{
    "task": "Add error handling",
    "plan_steps": 7,
    "executed_steps": 7,
    "files_modified": 2,
    "tools_called": ["file_read", "file_edit", "file_write", "cargo_build", "cargo_test"],
    "duration_ms": 28450,
    "result": "success"
}
```

## 9. References

- [SPEC-023: Planning Engine](./SPEC-023-planning-engine.md)
- [SPEC-025: Verification Engine](./SPEC-025-verification-engine.md)
