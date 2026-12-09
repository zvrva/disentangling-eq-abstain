# Mistral-7B-Instruct-v0.3

| Field | Value |
|---|---|
| Developer | Mistral AI |
| Release | May 2024 |
| Parameters | ~7B |
| Type | Instruction-tuned, decoder-only LLM |
| Context | 32,768 tokens |
| Hugging Face | [mistralai/Mistral-7B-Instruct-v0.3](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.3) |

## Features

- Grouped-query attention; 32 transformer layers
- v0.3 adds a 32,768-token vocabulary, v3 tokenizer, and function calling
- Used as a pairwise judge with four verdicts: `A`, `B`, `Equivalent`, `Abstain`
