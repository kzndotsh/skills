# Study paths

Routes through the 24 sources by goal. Times are rough. Numbers refer to the source table in `SKILL.md`.

## Contents
- Full path
- App builder (agents and products)
- Model trainer
- Inference and serving
- One weekend
- What the list misses

## Full path (about 3-4 months part-time)

1. Intuition: 3Blue1Brown (2), then Alammar (4).
2. Paper and code: Vaswani (3); Zero to Hero (1), with lecture 7 beside the paper and lecture 8 on tokenization.
3. Framing: Bitter Lesson (5); Sutskever highlights (6): ResNet, Bahdanau, Scaling Laws.
4. Scale: GPT-3 (7), Kaplan then Chinchilla (8). Do the 6ND arithmetic yourself.
5. Hands-on training: nanochat, then llm.c #481 (9). CS336 (10) as the spine if you have 100+ hours.
6. Systems: FlashAttention (11), vLLM (12).
7. Post-training: InstructGPT (14), LoRA plus LoRA Without Regret (13), DPO (15), DeepSeek-R1 (16).
8. Agents: Weng (17), ReAct (18), Building Effective Agents (19), Context Engineering (20), MCP changelog then spec (21).
9. Evals and products: SWE-agent then SWE-bench and its critiques (22), Hamel (23), Yan and Huyen (24).

## App builder (2-3 weeks)

Building Effective Agents (19) → Context Engineering (20) → Hamel's three posts (23) → SWE-agent for ACI design (22) → Yan (24a) → MCP (21) → Huyen ch. 3-7 (24b) → InstructGPT and DPO abstracts for vocabulary (14, 15). Add 3Blue1Brown ch. 5-7 (2) for intuition about context limits.

## Model trainer (2-3 months)

Zero to Hero (1) → Vaswani (3) → GPT-3, Kaplan, Chinchilla (7, 8) → nanochat and llm.c (9) → CS336 with all assignments (10) → LoRA Without Regret, DPO, R1 (13, 15, 16).

## Inference and serving (2-3 weeks)

3Blue1Brown ch. 5-6 (2) → Vaswani section 3 and Table 1 (3) → FlashAttention (11) → vLLM (12) → CS336 lectures on GPUs, kernels and inference (10) → Huyen ch. 9 (24b). Then current engine docs, since the papers predate most production features.

## One weekend

Sat: 3Blue1Brown ch. 5-7, Alammar, Bitter Lesson, Building Effective Agents, Context Engineering.
Sun: Chinchilla section 1-3, Hamel's evals post and field guide, InstructGPT section 1-3, DPO section 4, R1 section 2.

## What the list misses

Retrieval and embeddings in depth (only Yan and Huyen cover them), safety and red-teaming, multimodal models and mixture-of-experts in depth (CS336 touches both), quantisation, long-context methods, data curation beyond CS336 A4, and anything on cost and latency budgeting for products beyond Huyen ch. 9.
