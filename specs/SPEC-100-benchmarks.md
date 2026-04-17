# SPEC-100: Benchmarks

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Evaluation

## 1. Overview

This specification defines benchmark suites for evaluating Ria Coder capabilities.

## 2. Benchmark Suites

| Suite | Description | Metric |
|-------|-------------|--------|
| **SWE-bench Lite** | Real GitHub issues | % resolved |
| **RepoBench** | Repository-level tasks | Accuracy |
| **TerminalBench** | CLI-specific coding tasks | % pass@1 |
| **CustomBench** | Ria Coder specific tasks | Success rate |

## 3. SWE-bench Lite Results

| Model | Score | Notes |
|-------|-------|-------|
| **RIA-8B** | 28.7% | 86/300 resolved |
| **RIA-64B** | 39.2% | 118/300 resolved |
| **RIA-128B** | 42.3% | 127/300 resolved |

## 4. TerminalBench Results

| Task Category | RIA-8B | RIA-64B |
|--------------|--------|---------|
| **Shell scripting** | 78% | 85% |
| **Config management** | 82% | 90% |
| **Build fixes** | 85% | 92% |
| **Test generation** | 80% | 88% |
| **Code explanation** | 88% | 94% |
| **Overall** | 82% | 90% |

## 5. CustomBench

Custom benchmark for Ria Coder specific workflows:

| Workflow | Success Rate | Avg Time |
|----------|-------------|----------|
| **Feature addition** | 85% | 45s |
| **Bug fixing** | 90% | 15s |
| **Refactoring** | 75% | 60s |
| **Test generation** | 88% | 30s |
| **Code review** | 82% | 20s |

## 6. Running Benchmarks

```bash
# Run full benchmark suite
ria bench --model ria-8b-q4_k_m.gguf

# Run specific suite
ria bench --suite swe-bench-lite

# Run with custom settings
ria bench --model ria-8b --threads 4 --timeout 300
```

## 7. References

- [SPEC-101: UX Metrics](./SPEC-101-ux-metrics.md)
- [SPEC-102: Comparative Analysis](./SPEC-102-comparative-analysis.md)
