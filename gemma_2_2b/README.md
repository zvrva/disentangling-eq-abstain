# Gemma-2-2B-it

| Field | Value |
|---|---|
| Developer | Google |
| Release | July 2024 |
| Parameters | ~2.6B (marketed as 2B) |
| Type | Instruction-tuned, decoder-only LLM |
| Context | 8,192 tokens |
| Hugging Face | [google/gemma-2-2b-it](https://huggingface.co/google/gemma-2-2b-it) |

## Features

- Compact Gemma 2 model; trained using knowledge distillation
- Alternating local and global attention; attention/logit soft-capping
- Hugging Face download requires accepting Google's license terms
- Used as a pairwise judge with four verdicts: `A`, `B`, `Equivalent`, `Abstain`
