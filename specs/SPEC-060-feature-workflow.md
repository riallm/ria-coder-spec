# SPEC-060: Feature Workflow

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Workflows

## 1. Overview

This specification defines the workflow for implementing new features.

## 2. Workflow Steps

```
1. Understand Request
2. Analyze Codebase
3. Design Implementation
4. Plan Changes
5. Present Plan
6. Execute Changes
7. Build + Test
8. Present Results
9. Iterate (if needed)
10. Commit
```

## 3. Example: Add Health Endpoint

```
User: Add a /health endpoint to the API

Step 1: Analyze
  🔍 Reading src/api/routes.rs...
  🔍 Reading src/api/mod.rs...
  🔍 Reading src/api/server.rs...

Step 2: Plan
  📋 Plan:
    1. Add health_handler function to routes.rs
    2. Register GET /health in router
    3. Add health check test
    4. Build and test

Step 3: Execute
  ✏️  Editing src/api/routes.rs (+12 lines)
  ✏️  Editing src/api/server.rs (+2 lines)
  ✏️  Creating tests/health_test.rs (+25 lines)

Step 4: Verify
  🧪 Building... ✅
  🧪 Testing... ✅ 48/48 pass

Step 5: Present
  ✅ Feature complete:
    • Added GET /health endpoint
    • Returns {"status": "healthy"}
    • All tests pass
  
  Review changes? (y/n)
```

## 4. Multi-File Features

For features spanning many files:

```
Changes across 5 files:
  • src/auth/mod.rs (new module)
  • src/auth/handler.rs (handler logic)
  • src/auth/middleware.rs (auth middleware)
  • src/api/server.rs (register middleware)
  • tests/auth_test.rs (test suite)

Total: +234 lines
```

## 5. References

- [SPEC-020: Agent Orchestrator](./SPEC-020-agent-orchestrator.md)
- [SPEC-061: Bug Fix Workflow](./SPEC-061-bug-fix-workflow.md)
