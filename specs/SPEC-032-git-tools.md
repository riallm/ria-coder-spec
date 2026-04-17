# SPEC-032: Git Tools

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Tools

## 1. Overview

Git Tools provide version control capabilities to the agent.

## 2. Tools

| Tool | Description | Arguments |
|------|-------------|----------|
| **git_status** | Working tree status | - |
| **git_diff** | Unstaged changes | path |
| **git_diff_staged** | Staged changes | - |
| **git_add** | Stage files | paths |
| **git_commit** | Commit changes | message |
| **git_stash** | Stash changes | message |
| **git_stash_pop** | Restore stashed changes | - |
| **git_log** | Commit history | count |
| **git_branch** | List/create branches | name |
| **git_checkout** | Switch branch | name |

## 3. Integration Method

| Method | Library | Benefits |
|--------|---------|----------|
| **Primary** | gix (pure Rust git) | No external deps, fast |
| **Fallback** | libgit2 | Full git compatibility |
| **Last resort** | git CLI | Maximum compatibility |

## 4. Safety

| Operation | Safety |
|-----------|--------|
| **Commit** | Auto-generated descriptive message |
| **Stash** | Auto-stash before agent changes |
| **Branch** | Never delete branches |
| **Force** | Blocked unless explicitly requested |

## 5. Auto-Commit

When user accepts changes:

```
git add {changed_files}
git commit -m "ai: {task_description}"
```

## 6. References

- [SPEC-030: Tool Registry](./SPEC-030-tool-registry.md)
- [SPEC-042: Rollback Mechanism](./SPEC-042-rollback-mechanism.md)
