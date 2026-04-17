# SPEC-020: Agent Orchestrator

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Agent

## 1. Overview

The Agent Orchestrator coordinates all agent components: task parsing, planning, execution, verification, and LLM interaction.

## 2. Architecture

```rust
pub struct AgentOrchestrator {
    state: AgentState,
    planner: TaskPlanner,
    executor: ExecutionEngine,
    verifier: VerificationEngine,
    tools: ToolRegistry,
    llm: Box<dyn LLMEngine>,
    context: ContextManager,
    history: ConversationHistory,
}
```

## 3. Responsibilities

| Responsibility | Component | Description |
|---------------|-----------|-------------|
| **Input processing** | TaskParser | Convert user text to structured task |
| **Planning** | TaskPlanner | Generate ordered execution steps |
| **Execution** | ExecutionEngine | Run steps using tools |
| **Verification** | VerificationEngine | Validate results |
| **LLM interaction** | LLMEngine | Generate text and code |
| **Context management** | ContextManager | Manage working memory |
| **State tracking** | AgentState | Track current state |
| **History** | ConversationHistory | Store conversation |

## 4. Main Loop

```rust
impl AgentOrchestrator {
    pub async fn process_request(&mut self, input: &str) -> Result<AgentOutput> {
        // 1. Parse request
        let task = self.planner.parse(input)?;
        
        // 2. Build context
        let context = self.context.build_for_task(&task)?;
        
        // 3. Generate plan
        let plan = self.planner.generate(&task, &context)?;
        
        // 4. Execute plan
        let changes = self.executor.execute(&plan)?;
        
        // 5. Verify results
        let verification = self.verifier.verify(&changes)?;
        
        // 6. Present to user
        Ok(AgentOutput { changes, verification })
    }
}
```

## 5. Configuration

```toml
[agent]
max_iterations = 5          # Max self-correction cycles
require_approval = true     # Always review changes
auto_test = true           # Run tests after changes
auto_build = true          # Build after changes
timeout_seconds = 300      # Max task execution time
max_context_files = 20     # Max files in context
```

## 6. Error Recovery

| Error | Recovery Strategy |
|-------|------------------|
| **LLM timeout** | Retry with backoff (3 attempts) |
| **Tool failure** | Report to agent, adjust plan |
| **Build failure** | Analyze errors, attempt fix |
| **Test failure** | Analyze failures, attempt fix |
| **File conflict** | Notify user, offer merge |
| **OOM** | Clear context caches, retry |

## 7. Metrics

| Metric | Description |
|--------|------------|
| **Tasks completed** | Total successful tasks |
| **Average iterations** | Mean self-correction cycles |
| **Acceptance rate** | % of changes accepted |
| **Average time** | Mean task completion time |
| **Error rate** | % of tasks that fail |

## 8. References

- [SPEC-003: Architecture](./SPEC-003-architecture.md)
- [SPEC-021: State Machine](./SPEC-021-state-machine.md)
- [SPEC-022: Task Parser](./SPEC-022-task-parser.md)
