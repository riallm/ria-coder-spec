# SPEC-013: Agent Status Panel

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: TUI

## 1. Overview

The Agent Status Panel displays real-time information about the agent's current state and progress.

## 2. Status Bar Layout

```
📊 Tokens: 1,247/s  │  🧠 Mem: 4.2GB  │  📁 Files: 12  │  ⚡ Changes: 3  │  🔄 Planning...
```

## 3. Status Indicators

| Indicator | Icon | Description |
|-----------|------|-------------|
| **Token Speed** | 📊 | Current generation speed |
| **Memory Usage** | 🧠 | Model memory consumption |
| **Files Analyzed** | 📁 | Number of files in context |
| **Pending Changes** | ⚡ | Number of file modifications |
| **Current State** | 🔄 | Agent state description |

## 4. Agent States

| State | Display | Color |
|-------|---------|-------|
| **Idle** | `🧠 Ready` | Green |
| **Understanding** | `🔍 Analyzing...` | Yellow |
| **Planning** | `📋 Planning...` | Yellow |
| **Executing** | `✏️  Applying ({N}/{Total})` | Blue |
| **Verifying** | `🧪 Testing...` | Blue |
| **Presenting** | `✅ Review changes?` | Green |
| **Error** | `❌ Error: {message}` | Red |

## 5. Progress Indicators

### 5.1 Task Progress

```
✏️  Applying changes [████████░░░░░░░░] 5/12 files (42%)
```

### 5.2 Test Progress

```
🧪 Running tests [████████████████] 47/47 pass (100%)
```

### 5.3 Generation Progress

```
🤖 Generating [████░░░░░░░░░░░░] 124 tokens (~2s remaining)
```

## 6. Performance Metrics

### 6.1 Token Speed

| Speed | Interpretation |
|-------|---------------|
| **> 30 tok/s** | Excellent (GPU) |
| **15-30 tok/s** | Good (GPU/CPU) |
| **5-15 tok/s** | Acceptable (CPU) |
| **< 5 tok/s** | Slow (consider smaller model) |

### 6.2 Memory Usage

| Usage | Interpretation |
|-------|---------------|
| **< 2 GB** | Small model (RIA-1B) |
| **2-8 GB** | Mid model (RIA-8B) |
| **8-40 GB** | Large model (RIA-64B) |
| **> 40 GB** | Very large (RIA-128B) |

## 7. Update Frequency

| Metric | Update Rate |
|--------|-------------|
| **Token speed** | Every 100ms |
| **Memory** | Every 1s |
| **File count** | On change |
| **Changes count** | On change |
| **State text** | On state transition |
| **Progress bar** | Every 200ms |

## 8. Error Display

```
❌ Build failed: 3 errors, 2 warnings
   Press 'e' for details
```

## 9. References

- [SPEC-010: TUI Overview](./SPEC-010-tui-overview.md)
- [SPEC-021: State Machine](./SPEC-021-state-machine.md)
