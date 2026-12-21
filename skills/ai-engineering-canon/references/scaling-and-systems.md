# Scaling, training and serving systems

Sources 7-12. Read 2026-12-20; full-read pass 2026-12-20. `[unverified]` marks background knowledge not checked against the source.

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
- Setup: fixed 2.5e5 steps, batch 2^19 tokens, 3,000-step warmup, one cosine schedule, models up to 1.5B non-embedding params (the setup details are confirmed by Porian et al.'s reproduction).
- Appendix A/B: naive L(C) exponent 0.057, compute-efficient (C_min, batch at critical size) 0.050; B_crit ∝ C_min^0.24; steps barely grow (S_min ∝ C^0.03); fitted L(N,D) combines both. Compute-efficient training stops at a fixed ~10% (α_N/α_S) above the converged loss. Discussion: "big models may be more important than big data"; extrapolated intersection of the N and D laws at C* hints the laws break down far beyond current scale.

Chinchilla:
- Over 400 models (70M to 16B params, 5B to 400B+ tokens). Three methods agree: N ∝ C^0.50, D ∝ C^0.50 (0.49/0.51, 0.46/0.54). Double the model, double the tokens.
- Table 3: 1B params needs 20.2B tokens (source of "20 tokens per parameter"); 10B → 205B; 67B → 1.5T; 175B → 3.7T.
- Chinchilla 70B on 1.4T tokens, at Gopher's compute (280B on 300B), beats Gopher, GPT-3 and MT-NLG 530B; MMLU 67.6% 5-shot, +7.6 over Gopher.

Why Kaplan was off:
- At 10× compute Kaplan implies 5.5× model and 1.8× tokens; Chinchilla finds about 3.2× each.
- Chinchilla's own diagnosis: Kaplan used one cosine schedule over a fixed horizon and read intermediate losses from runs that had not finished decaying, which overstated loss for short runs and favoured big-model, few-token training. Chinchilla App. B: a cosine cycle more than ~25% longer than the actual step count visibly hurts; they use a 10× LR decay matched to the budget. Porian et al. (below) find decay is only a minor factor.
- Most Kaplan runs were under 100M params; the frontier curves slightly at larger scale.
- Head-to-head at 1e21 FLOPs: Chinchilla's 2.8B beat Kaplan's predicted 4.7B.
- Porian et al., NeurIPS 2024 (https://arxiv.org/abs/2406.19146): reproduce Kaplan (OpenWebText2, RefinedWeb) and find three causes: last-layer (head) FLOPs left out of compute (undercount about 10% at large to about 90% at small models), warmup too long for small models (they set warmup tokens to N), and unscaled optimizer tuning (batch size, LR, AdamW β2). Fitted exponent a for N ∝ C^a goes 0.88 (Kaplan) to about 0.70, 0.60, then about 0.52 with tuning, matching Chinchilla's 0.5. Counter to Chinchilla's hypothesis, careful LR decay is not essential (constant LR works with tuning).
- Pearce and Song (https://arxiv.org/abs/2406.12907): explain it by Kaplan's use of non-embedding parameters and compute at small scale versus Chinchilla's total parameters; Porian's abstract-level summary lists the same factors plus warmup. Both agree the two laws are compatible once corrected.

Use:
- Budget: 7B on 1.4T tokens ≈ 6 × 7e9 × 1.4e12 ≈ 5.9e22 FLOPs. Divide by peak × MFU (40-60%).
- Match LR decay horizon to the token budget. Fit your own curve on small runs first (CS336 A3 does this).

Misreadings:
- "20 tokens per parameter for every model." It is the training-compute optimum only. Serving cost scales with N, so heavily served models are trained far past it (hundreds to thousands of tokens/param `[unverified]`).
- Chinchilla itself notes limits: only Chinchilla vs Gopher at large scale, all runs under one epoch, and concavity in log N_opt at high compute suggests it may still overestimate the optimal size. Its data (App. A, MassiveText): MassiveWeb 45%, Books 30%, C4 10%, News 10%, GitHub 4%, Wikipedia 1% (3.4 epochs) over 1.4T tokens.
- Neither paper models data quality, repetition past about 4 epochs, MoE or post-training. Loss is not benchmark accuracy.

## 9. nanoGPT, llm.c, nanochat

- https://github.com/karpathy/nanoGPT, https://github.com/karpathy/llm.c (discussion #481, May 2024), https://github.com/karpathy/nanochat.
- nanoGPT README: "Update Nov 2025": deprecated, use nanochat. About 300-line train.py and model.py. GPT-2 124M on OpenWebText in about 4 days on 8×A100 40GB, val loss about 2.85. Shakespeare char model trains in about 3 minutes on one A100.
- llm.c: GPT-2/3 pretraining in C/CUDA with a PyTorch reference. #481 (read in full including replies): GPT-2 124M in about 90 min on one 8×A100 80GB SXM node at about $14/h, about $20; 10B FineWeb tokens (18,865 steps, batch 524,288); up to about 60% MFU (about 49% on a 40GB PCIe A100); HellaSwag 29.9 vs GPT-2 124M's 29.4 and GPT-3 Small's 33.7 (trained on 300B tokens); final train loss about 3.29. FLOPs check: 6 × 124e6 × 10e9 = 7.4e18. 350M on about 31.5B tokens took 14 h at 820 ms/step (about $200); 1558M est. about 1 week, $2.5K. Hyperparameters follow the GPT-3 paper (LR 6e-4, 700-step warmup, cosine to 0, weight decay 0.1 on 2D weights only), gradient clipping 1.0, no dropout, ZeRO-1, GeLU recompute (`-r 1`) to trade speed for batch size. Code about 3,500 LOC in train_gpt2.cu.
- #481 replies: 8×H100 about 40 min (about 2.1× the A100 node, 3.9M tok/s); 1× RTX 4080 Super 44 h; a reproduction on rented GPUs cost $27 (1×A100 40GB, 15 h) to $163 (A10G, 48 h) and $45 (8×A100 40GB, 2 h), so "$20" depends on the node. Sampling is hacky (no KV cache), no chat finetuning, bf16 only at that time (fp8 "coming"), C/CUDA only (no AMD or Apple), not bitwise deterministic. Maintenance: a 2025 reply reports CUDA 13 compile errors (cudaMemAdvise) needing a patch. Karpathy on why GPT-2: Llama 3 is GPT-2 plus a different MLP nonlinearity and RoPE; GPT-3 only doubled context to 2,048.
- nanochat (2026): one-node pipeline (tokenizer, pretrain, finetune, eval, inference, chat UI). GPT-2-level capability in about 2 h on 8×H100 for about $48; a single `--depth` dial sets other hyperparameters. "Time to GPT-2" fell from 3.04 h (Jan 2026) to 1.65 h (Mar 2026). Original GPT-2 cost about $43,000 in 2019.
- Use: start hands-on with nanochat; keep nanoGPT and llm.c as readable references. Watch MFU, grad norm, val loss and a smooth benchmark such as HellaSwag.
- Misreadings: llm.c focuses on pretraining (its README also shows fine-tuning GPT-2 on Shakespeare); the fast path is CUDA, with a CPU fp32 reference. "$20 GPT-2" is the 124M model, not the 1.5B or a chat model.

## 10. Stanford CS336: Language Modeling from Scratch

- https://cs336.stanford.edu/ (Spring 2026; earlier at stanford-cs336.github.io). Hashimoto and Liang. GitHub org stanford-cs336: `lectures` (Spring 2026; executable `lecture_XX.py` traces built with Percy Liang's edtrace, plus `lecture_XX.pdf` for the rest), `assignment1-basics`, `assignment2-systems`, `assignment5-alignment`, `spring2024-lectures`, `spring2025-lectures`. 100+ h with assignments; about 20 h for lectures.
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
- FA-2 (read in full): FA-1 reached only 25-40% of peak. Fixes: fewer non-matmul FLOPs (A100: 19.5 TFLOPs/s non-matmul vs 312 matmul, so each non-matmul FLOP costs 16×; keep O unscaled and store only logsumexp), parallelism across sequence length for a single head, and splitting Q (not K/V) across warps to avoid shared-memory "split-K" reductions. Causal masking skips fully masked blocks (1.7-1.8×). Result: 1.7-3.0× FA-1, up to 230 TFLOPs/s (73%) forward+backward, backward up to 63%, up to 10× standard attention, 225 TFLOPs/s (72% MFU) end-to-end on GPT 1.3B/2.7B (1.3× FA-1, 2.8× no-flash). Native MQA/GQA. Unmodified on H100 about 335 TFLOPs/s. Backward needs 5 matmuls vs 2 forward, so FLOPs are counted 2.5× forward.
- FA-3 (Hopper): FA-2 gets only about 35% of H100 peak (GEMMs 80-90%). Techniques: warp-specialised producer/consumer with TMA, overlapped GEMM and softmax (ablation 570-582 to 661 TFLOPs/s), FP8 with block quantisation plus incoherent processing (random orthogonal/Hadamard rotation of Q and K to spread outliers). 1.5-2.0× FA-2 forward (1.5-1.75× backward), up to 740 TFLOPs/s FP16 (75%), about 1.2 PFLOPs/s FP8, FP8 error 2.6× lower than baseline FP8; 3-16× standard attention; beats cuDNN for sequences of 1k and up.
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
- Results (App. section 6; the paper has no separate appendix, it ends with references): sustains 1.7-2.7× higher request rates than Orca (Oracle) and 2.7-8× than Orca (Max) on ShareGPT at similar latency; up to 22× vs FasterTransformer; headline 2-4× over 2023 baselines. For OPT-13B it batches 2.2× (Oracle) to 4.3× (Max) more requests. Chatbot trace: 2× request rate. Gains shrink when compute-bound (e.g. OPT-175B on short Alpaca sequences).
- Ablations: block size 16 default (16-128 best on ShareGPT; large blocks hurt short sequences); recompute beats swap at small blocks, comparable at 16-64. Sharing savings: parallel sampling 6.1-30.5%, beam search 37.6-66.3%. Implementation about 8.5K lines of Python plus 2K of C++/CUDA; custom kernels fuse block write, block read plus attention, and block copy. The paper warns paging does not help compute-bound or static-shape workloads.
- Use: capacity-plan with weights + KV + activations. Use a paged-KV engine, not a naive generate loop; enable prefix caching for shared system prompts; cap context to the workload.
- Misreadings: "2-4×" is vs 2023 systems. It does not make each token faster; it lets you batch more.
- Stale: later engine features are not in the paper. Checked in docs.vllm.ai (features pages dated Oct-Dec 2026): chunked prefill, automatic prefix caching, speculative decoding, LoRA, CUDA graphs, KV-cache offloading to CPU (OffloadingConnector) and disaggregated prefill (marked experimental; connectors Nixl, Mooncake, LMCache; it tunes TTFT and tail inter-token latency and "DOES NOT improve throughput"). KV quantisation and SGLang RadixAttention not checked `[unverified]`. Read current vLLM docs before quoting internals.

## Suggested order

GPT-3 → Kaplan → Chinchilla (with Kaplan open) → nanochat → llm.c #481 → FlashAttention → vLLM, with CS336 as the spine.

## Not read

- CS336 slide decks and handouts: only the GitHub org and `lectures` README (build instructions) were reachable; the PDFs and executable traces were not read.
- FA-1 body and FA-3 sections 3.1-3.2 and appendices were skimmed from abstracts and the parts quoted above; FA-2 read through section 4.2 (end-to-end tables not read).
- Kaplan read only through Appendices A-B (summary tables and compute-frontier derivation); Chinchilla appendices A-B and the discussion, not the later methods appendices; Pearce and Song read via search highlights only.
- GPT-3 and nanochat not re-read in this pass.
