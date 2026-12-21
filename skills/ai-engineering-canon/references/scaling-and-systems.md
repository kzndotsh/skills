# Scaling, training and serving systems

Sources 7-12. Read 2026-12-20. `[unverified]` marks background knowledge not checked against the source.

## Contents
- 7. GPT-3
- 8. Scaling laws: Kaplan and Chinchilla
- 9. nanoGPT, llm.c, nanochat
- 10. Stanford CS336
- 11. FlashAttention (1, 2, 3)
- 12. vLLM and PagedAttention
- Suggested order
- Not read

## 7. GPT-3: Language Models are Few-Shot Learners

- https://arxiv.org/abs/2005.14165 (May 2020, NeurIPS 2020). OpenAI. 1.5-2 h; read sections 1, 2, 3.1, 4, 5.
- Eight models, 125M to 175B (96 layers, d_model 12,288, 96 heads). All trained on exactly 300B tokens; context 2,048. Batch 0.5M tokens and LR 6e-4 at 125M, up to 3.2M tokens at 175B.
- Data mix: filtered Common Crawl 410B tokens at 60% weight (0.44 epochs); WebText2 22% (2.9 epochs); Books1 8%; Books2 8%; Wikipedia 3% (3.4 epochs). Quality sources are upsampled.
- Compute: 175B took about 3,640 petaflop/s-days.
- Defines zero-, one- and few-shot (K of 10-100) with no gradient updates. In-context learning gets steeper with size.
- Results (175B): TriviaQA 64.3 / 68.0 / 71.2 (zero/one/few); 2-digit addition 100%, 5-digit 9-10%.
- Starts the practice of measuring contamination and reporting clean subsets.
- Misreadings: weights do not change at inference; the paper itself asks whether few-shot "learns" or "recognizes". 300B tokens at 175B is about 1.7 tokens/param, heavily undertrained by Chinchilla standards.
- Its hyperparameter table (LR 6e-4, weight decay 0.1, batch 0.5M) is still the default for small GPT runs; llm.c copies it.

## 8. Scaling laws: Kaplan (2020) and Chinchilla (2022)

- Kaplan: https://arxiv.org/abs/2001.08361 (OpenAI). Chinchilla: https://arxiv.org/abs/2203.15556 (DeepMind, NeurIPS 2022). About 2 h each.

Kaplan:
- Loss is a power law in non-embedding params N, data D and compute C over six-plus orders of magnitude: L(N) ∝ N^-0.076, L(D) ∝ D^-0.095, L(C) ∝ C^-0.050.
- C ≈ 6·N·D: about 6 FLOPs per parameter per token (2 forward, 4 backward).
- Shape (depth, width, heads) matters little at fixed N.
- Allocation: N ∝ C^0.73, D ∝ C^0.27. Compute-optimal training "stops significantly short of convergence".
- Setup: fixed 2.5e5 steps, one cosine schedule, models up to 1.5B non-embedding params.

Chinchilla:
- Over 400 models (70M to 16B params, 5B to 400B+ tokens). Three methods agree: N ∝ C^0.50, D ∝ C^0.50 (0.49/0.51, 0.46/0.54). Double the model, double the tokens.
- Table 3: 1B params needs 20.2B tokens (source of "20 tokens per parameter"); 10B → 205B; 67B → 1.5T; 175B → 3.7T.
- Chinchilla 70B on 1.4T tokens, at Gopher's compute (280B on 300B), beats Gopher, GPT-3 and MT-NLG 530B; MMLU 67.6% 5-shot, +7.6 over Gopher.

Why Kaplan was off:
- At 10× compute Kaplan implies 5.5× model and 1.8× tokens; Chinchilla finds about 3.2× each.
- Kaplan used one cosine schedule over a fixed horizon and read intermediate losses from runs that had not finished decaying, which overstated loss for short runs and favoured big-model, few-token training. Matching the LR decay to the token budget fixes this.
- Most Kaplan runs were under 100M params; the frontier curves slightly at larger scale.
- Head-to-head at 1e21 FLOPs: Chinchilla's 2.8B beat Kaplan's predicted 4.7B.
- Later reconciliation work attributes much of the gap to counting non-embedding params at small scale `[unverified]`.

Use:
- Budget: 7B on 1.4T tokens ≈ 6 × 7e9 × 1.4e12 ≈ 5.9e22 FLOPs. Divide by peak × MFU (40-60%).
- Match LR decay horizon to the token budget. Fit your own curve on small runs first (CS336 A3 does this).

Misreadings:
- "20 tokens per parameter for every model." It is the training-compute optimum only. Serving cost scales with N, so heavily served models are trained far past it (hundreds to thousands of tokens/param `[unverified]`).
- Neither paper models data quality, repetition past about 4 epochs, MoE or post-training. Loss is not benchmark accuracy.

## 9. nanoGPT, llm.c, nanochat

- https://github.com/karpathy/nanoGPT, https://github.com/karpathy/llm.c (discussion #481, May 2024), https://github.com/karpathy/nanochat.
- nanoGPT README: "Update Nov 2025": deprecated, use nanochat. About 300-line train.py and model.py. GPT-2 124M on OpenWebText in about 4 days on 8×A100 40GB, val loss about 2.85. Shakespeare char model trains in about 3 minutes on one A100.
- llm.c: GPT-2/3 pretraining in C/CUDA with a PyTorch reference. #481: GPT-2 124M in about 90 min on 8×A100 80GB for about $20; 10B FineWeb tokens; batch 524,288; about 60% MFU; HellaSwag 29.9 vs GPT-2's 29.4. FLOPs check: 6 × 124e6 × 10e9 = 7.4e18. 350M on 31.5B tokens took 14 h (about $200).
- nanochat (2026): one-node pipeline (tokenizer, pretrain, finetune, eval, inference, chat UI). GPT-2-level capability in about 2 h on 8×H100 for about $48; a single `--depth` dial sets other hyperparameters. "Time to GPT-2" fell from 3.04 h (Jan 2026) to 1.65 h (Mar 2026). Original GPT-2 cost about $43,000 in 2019.
- Use: start hands-on with nanochat; keep nanoGPT and llm.c as readable references. Watch MFU, grad norm, val loss and a smooth benchmark such as HellaSwag.
- Misreadings: llm.c focuses on pretraining (its README also shows fine-tuning GPT-2 on Shakespeare); the fast path is CUDA, with a CPU fp32 reference. "$20 GPT-2" is the 124M model, not the 1.5B or a chat model.

## 10. Stanford CS336: Language Modeling from Scratch

- https://cs336.stanford.edu/ (Spring 2026; earlier at stanford-cs336.github.io). Hashimoto and Liang. 100+ h with assignments; about 20 h for lectures.
- Spring 2026 lectures: tokenization; PyTorch and resource accounting (FLOPs, memory, arithmetic intensity); architectures and hyperparameters; attention alternatives and MoE; GPUs and TPUs; kernels and Triton; parallelism (2); scaling laws (2); inference; evaluation; data (2); SFT and RLHF; RLVR; alignment and multimodality; guests.
- Assignments: A1 tokenizer, Transformer, optimizer, train a small LM; A2 profiling, your own Triton FlashAttention-2, distributed training; A3 fit a scaling law through a training API; A4 Common Crawl to filtered, deduplicated data; A5 SFT and RL on math, optional DPO.
- Self-study compute listed at about $5-7.50/h for a B200 (Mar 2026). Debug on CPU first.
- Most reusable for deployers: resource accounting, GPUs, kernels, parallelism, scaling laws, inference.
- Caveat: training-centric, no agents. Check the year; materials change.

## 11. FlashAttention (1, 2, 3)

- FA-1: https://arxiv.org/abs/2205.14135 (Dao et al., May 2022). FA-2: 2307.08691 (2023). FA-3: 2407.08608 (2024).
- Attention is memory-bound: the N×N score and probability matrices round-trip through HBM. A100 HBM 1.5-2 TB/s vs on-chip SRAM about 19 TB/s.
- Fix: tiling plus online softmax (running max and sum), fused into one kernel. Exact, not approximate. Backward recomputes scores on chip: more FLOPs (75.2 vs 66.6 GFLOPs) but far less HBM traffic (4.4 vs 40.3 GB), 7.3 ms vs 41.7 ms.
- Extra memory O(N). Up to 7.6× faster attention; GPT-2 small training 2.7 days vs 9.5 (HuggingFace). Enabled first better-than-chance Path-X (16K) results.
- FA-2: about 2× FA-1, 50-73% of A100 peak. FA-3 (Hopper): 1.5-2× FA-2, up to 740 TFLOPs/s FP16, about 1.2 PFLOPs/s FP8.
- Use: you get it through PyTorch SDPA, cuDNN or your serving engine. The lesson is IO-awareness: count memory traffic, fuse kernels.
- Misreadings: it does not reduce O(N²) compute. It helps training and prefill most; decode is bound by KV-cache bandwidth (flash-decoding is separate work `[unverified]`).
- Stale: A100 and H100 numbers; Blackwell kernels exist `[unverified]`.

## 12. vLLM and PagedAttention

- https://arxiv.org/abs/2309.06180 (Kwon et al., SOSP 2023). 1.5 h.
- Throughput is bounded by KV-cache memory. 13B on a 40GB A100: about 65% weights, about 30% KV cache.
- KV per token = 2 × layers × n_kv_heads × head_dim × bytes (hidden replaces n_kv_heads × head_dim for plain multi-head attention): OPT-13B FP16 = 2 × 40 × 5120 × 2 = 800 KB; a 2,048-token request is up to 1.6 GB.
- Prior systems reserved contiguous max-length chunks: only 20.4-38.2% of KV memory held real tokens.
- PagedAttention: fixed blocks (default 16 tokens) mapped by a per-request block table, allocated on demand. Waste limited to each sequence's last block. Kernel is 20-26% slower than FasterTransformer's, outweighed by bigger batches.
- Copy-on-write sharing: beam search saves 37.6-66.3% memory; shared prefixes give 1.67× (1-shot) to 3.58× (5-shot) throughput over Orca.
- Results: 2-4× throughput at similar latency vs 2023 baselines; up to 22× vs FasterTransformer on ShareGPT. Gains shrink when compute-bound.
- Use: capacity-plan with weights + KV + activations. Use a paged-KV engine, not a naive generate loop; enable prefix caching for shared system prompts; cap context to the workload.
- Misreadings: "2-4×" is vs 2023 systems. It does not make each token faster; it lets you batch more.
- Stale: later engine features (chunked prefill, automatic prefix caching, speculative decoding, KV quantisation, disaggregated prefill/decode, SGLang RadixAttention) are not in the paper `[unverified]`. Read current vLLM docs before quoting internals.

## Suggested order

GPT-3 → Kaplan → Chinchilla (with Kaplan open) → nanochat → llm.c #481 → FlashAttention → vLLM, with CS336 as the spine.

## Not read

llm.c #481 reply tail; FA-2 and FA-3 past the introductions; vLLM appendix; CS336 slides and handouts; Kaplan and Chinchilla appendices beyond key sections.
