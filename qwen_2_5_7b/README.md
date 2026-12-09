# Qwen2.5-7B-Instruct

| Field | Value |
|---|---|
| Developer | Qwen Team / Alibaba Cloud |
| Release | September 2024 |
| Parameters | 7.61B (6.53B excluding embeddings) |
| Type | Instruction-tuned, decoder-only LLM |
| Context | 32,768 tokens by default |
| Hugging Face | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) |

## Features

- 28 transformer layers, grouped-query attention (28 query / 4 KV heads)
- Multilingual; strong instruction following and structured JSON output
- Used as a pairwise judge with four verdicts: `A`, `B`, `Equivalent`, `Abstain`