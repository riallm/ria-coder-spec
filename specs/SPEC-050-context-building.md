# SPEC-050: Context Building

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Context

## 1. Overview

This specification defines how the agent builds understanding of the codebase.

## 2. Context Building Pipeline

```
Project Root
    ↓
Directory Scan
    ↓
Language Detection → File Indexing
    ↓
Symbol Extraction → Dependency Analysis
    ↓
Context Graph ← Relevance Scoring
```

## 3. Information Sources

| Source | Content | Update Frequency |
|--------|---------|-----------------|
| **File tree** | Project structure | On change |
| **File contents** | Source code | On access |
| **Symbol index** | Functions, types, structs | On change |
| **Import graph** | File dependencies | On change |
| **Git history** | Recent changes | On request |
| **Config files** | Build, test, lint settings | On startup |

## 4. Context Budget Management

| Priority | Content | Max Tokens |
|----------|---------|-----------|
| **Critical** | Target files | 40,000 |
| **High** | Import dependencies | 20,000 |
| **Medium** | Related files | 20,000 |
| **Low** | Project overview | 10,000 |
| **Background** | Symbol index | 20,000 |

## 5. Smart File Selection

Given a task, the agent identifies relevant files:

```
Task: "Add authentication to the API"

Selection method:
1. Keyword matching: "auth", "login", "session"
2. Import analysis: files imported by api module
3. Symbol search: files with User, Session types
4. Heuristic: files in api/, auth/ directories

Selected files:
  • src/api/routes.rs (route definitions)
  • src/api/middleware.rs (existing middleware)
  • src/auth/mod.rs (auth module)
  • src/config.rs (configuration)
```

## 6. Context Compression

For files too large for full inclusion:

| Compression | Method |
|------------|--------|
| **Summary** | Generate file summary |
| **Symbols only** | List functions, types |
| **Relevant sections** | Include only related functions |
| **Abbreviated** | First/last 50 lines + middle |

## 7. References

- [SPEC-027: Context Manager](./SPEC-027-context-manager.md)
- [SPEC-051: Symbol Index](./SPEC-051-symbol-index.md)
