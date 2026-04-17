# SPEC-026: LLM Interface

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Agent

## 1. Overview

The LLM Interface abstracts model interaction for the agent.

## 2. Interface

```rust
pub trait LLMEngine: Send + Sync {
    async fn generate(&self, prompt: &str, config: &GenConfig) -> Result<String>;
    async fn generate_stream(&self, prompt: &str, config: &GenConfig) -> Result<TokenStream>;
    async fn embed(&self, text: &str) -> Result<Vec<f32>>;
    fn model_info(&self) -> ModelInfo;
}
```

## 3. Generation Configuration

```rust
pub struct GenConfig {
    pub max_tokens: usize,
    pub temperature: f64,
    pub top_p: f64,
    pub stop_sequences: Vec<String>,
    pub system_prompt: Option<String>,
}
```

## 4. Default Configurations

| Use Case | Temperature | Top-p | Max Tokens |
|----------|------------|-------|-----------|
| **Code generation** | 0.2 | 0.95 | 2048 |
| **Explanation** | 0.7 | 0.95 | 1024 |
| **Planning** | 0.3 | 0.95 | 512 |
| **Analysis** | 0.1 | 0.95 | 2048 |

## 5. Prompt Templates

### 5.1 Code Generation

```
You are a coding assistant in a terminal environment.

<system_info>
Project: {project_name}
Language: {language}
Files in context: {file_count}
</system_info>

<relevant_files>
{file_contents}
</relevant_files>

<task>
{task_description}
</task>

Generate the code changes needed. Use diff format.
```

### 5.2 Analysis

```
Analyze the following code and identify issues:

<code>
{code_content}
</code>

Report:
1. Bugs
2. Security issues
3. Performance concerns
4. Style issues
```

## 6. Response Parsing

| Response Type | Parser |
|--------------|--------|
| **Code blocks** | Extract fenced code (```) |
| **Diffs** | Parse unified diff format |
| **File paths** | Extract path patterns |
| **Lists** | Parse markdown lists |

## 7. Token Management

| Metric | RIA-8B | RIA-64B |
|--------|--------|---------|
| **Context window** | 128K | 256K |
| **Max output** | 8K | 16K |
| **Speed (GPU)** | 35 tok/s | 12 tok/s |
| **Speed (CPU)** | 8 tok/s | 3 tok/s |

## 8. Error Handling

| Error | Handling |
|-------|----------|
| **OOM** | Reduce context, retry |
| **Timeout** | Reduce max_tokens, retry |
| **Invalid output** | Re-prompt with format example |
| **Model error** | Retry with backoff |

## 9. References

- [SPEC-020: Agent Orchestrator](./SPEC-020-agent-orchestrator.md)
- [SPEC-071: Model Loading](./SPEC-071-model-loading.md)
