# SPEC-021: State Machine

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Agent

## 1. Overview

This specification defines the agent state machine governing all task execution.

## 2. States

```rust
pub enum AgentState {
    /// Waiting for user input
    Idle,
    /// Parsing and understanding request
    Understanding { request: String },
    /// Generating execution plan
    Planning { task: Task },
    /// Executing plan steps
    Executing { plan: Plan, step: usize },
    /// Verifying execution results
    Verifying { changes: ChangeSet },
    /// Presenting results to user
    Presenting { result: AgentResult },
    /// Error state
    Error { error: AgentError, recovery: Option<RecoveryPlan> },
}
```

## 3. State Transitions

```
                    ┌──────────┐
                    │   Idle   │
                    └────┬─────┘
                         │ user request
                         ▼
              ┌─────────────────────┐
              │   Understanding     │
              └────────┬────────────┘
                       │ parsed
                       ▼
               ┌───────────────┐
               │   Planning    │
               └───────┬───────┘
                       │ plan ready
                       ▼
              ┌─────────────────────┐
              │    Executing        │◄─── retry
              └────────┬────────────┘
                       │ executed
                       ▼
              ┌─────────────────────┐
              │    Verifying        │
              └────────┬────────────┘
                       │
              ┌────────┴─────────┐
              │                  │
           pass               fail
              │                  │
              ▼                  ▼
     ┌──────────────┐    ┌──────────────┐
     │  Presenting  │    │   Error      │
     └──────┬───────┘    └──────┬───────┘
            │                   │
       accept/reject      recoverable?
            │               ┌───┴───┐
            ▼              yes     no
     ┌──────────────┐       │       │
     │    Idle      │◄──────┘  Present error
     └──────────────┘       │
                            ▼
                     ┌──────────────┐
                     │    Idle      │
                     └──────────────┘
```

## 4. State Durations

| State | Typical Duration | Max Duration |
|-------|-----------------|--------------|
| **Understanding** | 100-500ms | 5s |
| **Planning** | 1-5s | 30s |
| **Executing** | 5-60s | 300s |
| **Verifying** | 2-30s | 120s |
| **Presenting** | User-driven | - |
| **Error** | User-driven | - |

## 5. State Data

### 5.1 Understanding

```rust
pub struct UnderstandingState {
    pub request: String,
    pub parsed: Option<Task>,
}
```

### 5.2 Planning

```rust
pub struct PlanningState {
    pub task: Task,
    pub plan: Option<Plan>,
}
```

### 5.3 Executing

```rust
pub struct ExecutingState {
    pub plan: Plan,
    pub current_step: usize,
    pub completed_steps: Vec<StepResult>,
}
```

### 5.4 Verifying

```rust
pub struct VerifyingState {
    pub changes: ChangeSet,
    pub build_result: Option<BuildResult>,
    pub test_result: Option<TestResult>,
}
```

## 6. Transitions

| From | To | Trigger |
|------|----|---------|
| Idle | Understanding | User sends request |
| Understanding | Planning | Task parsed successfully |
| Understanding | Error | Parse failure |
| Planning | Executing | Plan generated |
| Planning | Error | Planning failure |
| Executing | Verifying | All steps complete |
| Executing | Error | Step failure (no recovery) |
| Executing | Executing | Step failure (recovery) |
| Verifying | Presenting | Verification pass |
| Verifying | Error | Verification failure |
| Presenting | Idle | User accepts or rejects |
| Error | Idle | User acknowledges |
| Error | Executing | Recovery initiated |

## 7. Timeout Handling

| State | Timeout | Action |
|-------|---------|--------|
| **Understanding** | 5s | Abort, return error |
| **Planning** | 30s | Abort, return partial plan |
| **Executing** | 300s | Abort, rollback changes |
| **Verifying** | 120s | Mark as unverified |

## 8. References

- [SPEC-020: Agent Orchestrator](./SPEC-020-agent-orchestrator.md)
- [SPEC-023: Planning Engine](./SPEC-023-planning-engine.md)
