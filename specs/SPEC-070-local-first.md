# SPEC-070: Local-First Architecture

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Privacy

## 1. Overview

This specification defines the local-first architecture ensuring zero data transmission.

## 2. Network Policy

```
Allowed Network Access:
  ✅ Model download (initial setup only, from trusted source)
  ✅ Plugin installation (user-initiated)
  ❌ Inference (never)
  ❌ Telemetry (never)
  ❌ Analytics (never)
  ❌ Crash reports (never)
  ❌ Usage statistics (never)
```

## 3. Inference Architecture

```
All inference happens locally:

User Request → Ria Coder → riallm → RIA Model (local GGUF)
                                    ↓
                              Response (local)
                                    ↓
                              Display in TUI
```

No network requests during inference.

## 4. Model Storage

```
~/.ria-coder/models/
├── ria-1b-q4_k_m.gguf      # 0.6 GB
├── ria-8b-q4_k_m.gguf      # 4.9 GB
├── ria-64b-q4_k_m.gguf     # 37 GB
└── checksums.sha256         # Integrity verification
```

## 5. Data Locality

| Data Type | Storage Location | Encryption |
|-----------|-----------------|-----------|
| **Models** | ~/.ria-coder/models/ | OS-level |
| **Config** | ~/.ria-coder/config.toml | OS-level |
| **History** | ~/.ria-coder/history.json | OS-level |
| **Context** | ~/.ria-coder/contexts/ | OS-level |
| **Session** | In memory only | N/A |

## 6. Privacy Guarantees

| Guarantee | Implementation |
|-----------|---------------|
| **No code transmission** | No network sockets for inference |
| **No prompt logging** | Prompts stay in memory |
| **No telemetry** | No analytics code compiled in |
| **No crash reporting** | Errors logged locally only |
| **No usage tracking** | No counters or metrics sent externally |

## 7. Audit Verification

The codebase is designed for easy auditing:

```bash
# Verify no network calls in inference path
grep -r "reqwest\|hyper\|tokio::net" crates/core/
# Should return nothing

# Verify no telemetry code
grep -r "telemetry\|analytics\|track" crates/
# Should return nothing
```

## 8. References

- [SPEC-004: Design Principles](./SPEC-004-design-principles.md)
- [SPEC-071: Model Loading](./SPEC-071-model-loading.md)
