# Common misreadings and what went stale

One line per claim. Check here before repeating a headline from the list. Detail is in the per-topic files.

## Contents
- Misreadings
- Superseded or dated

## Misreadings

| Common claim | What the source supports |
|---|---|
| The Transformer invented attention | Bahdanau (2014) did; Vaswani removed recurrence. |
| GPT models are the Vaswani architecture | GPT is decoder-only; the paper is encoder-decoder. |
| The Bitter Lesson says domain knowledge is useless | It says methods that scale with compute win long-term; it is about research bets. |
| Sutskever's list is a published list of 30 | Never published or confirmed; the circulating list has 27 items (aman.ai shows 26), and add-on sections are not his. |
| GPT-3 learns at inference | Weights don't change; the paper asks if it learns or recognises. |
| Train every model at 20 tokens per parameter | That is the training-compute optimum; served models are trained much longer. |
| Kaplan said bigger models always win | It gave a compute-optimal allocation, later corrected by Chinchilla. |
| FlashAttention makes attention linear | Memory is O(N); compute stays O(N²). |
| vLLM is 2-4× faster | Throughput at equal latency vs 2023 baselines; gains come from bigger batches; the paged kernel itself is 20-26% slower. |
| LoRA on Wq, Wv at r=8 is the recipe | Overturned: all layers, LR about 10× full FT. |
| LoRA always equals full fine-tuning | Only when data fits adapter capacity. |
| QLoRA reaches 99.3% of ChatGPT | A GPT-4-judged Vicuna score. |
| 1.3B InstructGPT beats 175B GPT-3 | Labeler preference on their prompts, not capability. |
| DPO has no reward model | It has an implicit one. |
| DPO beats PPO | Shown at 6B or less on three tasks. |
| R1-Zero used no human input | Pretraining plus hand-written reward rules; final R1 uses SFT. |
| R1 cost $6M | That figure is for the V3 base. R1's own stages cost about $294K (147K H800 GPU-hours) per the Nature supplement. |
| SWE-bench Verified at 70-80% means most real issues are solved | Many tests reject valid fixes or accept wrong ones, and tasks are contaminated; SWE-bench Pro tops out near 44% public and 18% commercial. |
| Kaplan and Chinchilla differ because of LR decay | Chinchilla's own guess. Porian et al. 2024 trace it to uncounted last-layer FLOPs, warmup and optimizer tuning. |
| QLoRA matches full fine-tuning | Matches 16-bit LoRA with adapters on all linear layers; parity with full fine-tuning was not shown at 33B or 65B. |
| LoRA Without Regret shows R1-Zero fits in LoRA | A prediction from its capacity argument, not a run. |
| ReAct beats chain-of-thought | Loses on HotpotQA alone (27.4 vs 29.4); the hybrid wins. |
| Agents beat workflows | Anthropic recommends the simplest thing, workflows for known steps. |
| Bigger context windows fix context problems | Context rot persists at any size. |
| MCP is just tools | Resources, prompts and elicitation are first-class. |
| MCP has sessions and an initialize handshake | Removed in 2026-07-28. |
| SWE-bench measures software engineering | Python issue-to-patch on 12 repos, with known test flaws. |
| Evals means an LLM judge | Mostly assertions and reading traces; judges come last and need alignment. |
| Semantic caching is a safe default | Similar queries can need different answers; cache by ID. |

## Superseded or dated

| Item | Status as of 2026-12-20 |
|---|---|
| nanoGPT | Deprecated by its author (Nov 2025); use nanochat. |
| llm.c "$20 GPT-2" | 2024 pretraining-only run (124M, about 90 min, $20); nanochat is the newer end-to-end pipeline (GPT-2 level in about 2 h, $48). |
| Building Effective Agents tooling | Page banner says the tooling landscape changed; patterns still hold. |
| Illustrated Transformer | Author points to newer material for MQA and RoPE. |
| Sinusoidal positions, post-norm, ReLU FFN | Replaced in modern LLMs by RoPE, pre-norm, gated MLPs `[unverified]` except RoPE. |
| Kaplan allocation exponents | Replaced by Chinchilla's 0.5/0.5. |
| PPO plus learned RM as the default | DPO-family for preferences, RL with verifiable rewards for checkable tasks `[unverified]` for adoption. |
| Text-format ReAct prompting | Native tool calling and reasoning models `[unverified]`. |
| MCP 2024-11-05 / 2025-03-26 tutorials | HTTP+SSE, initialize and sampling are removed or deprecated. |
| SWE-bench original, Lite, Verified | Verified dropped by OpenAI (Feb 2026) for contamination; SWE-bench Pro recommended. |
| Hamel's 2024 evals post | Extended by his judge guide and 2025 field guide. |
| Yan's model and tool picks | 2023 snapshot. |
| AIME 2024, older LiveCodeBench windows | Saturated by later models `[unverified]`. |
