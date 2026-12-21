# Adaptation and post-training

Sources 13-16. Read 2026-12-20; full-text second pass the same day (LoRA incl. appendices, QLoRA incl. appendices, LoRA Without Regret, DeepSeek-R1 Nature article plus supplement). `[unverified]` marks background knowledge not checked against the source.

## Contents
- 13. LoRA, QLoRA, LoRA Without Regret
- 14. InstructGPT
- 15. DPO
- 16. DeepSeek-R1
- Choosing a method
- Not read

## 13. LoRA, QLoRA, LoRA Without Regret

- LoRA: https://arxiv.org/abs/2106.09685 (Hu et al., Microsoft, 2021; v2 Oct 2021 is the latest, adds better baselines, GLUE and latency study). QLoRA: 2305.14314 (Dettmers et al., 2023). LoRA Without Regret: https://thinkingmachines.ai/blog/lora/ (Schulman et al., Sep 2025).

LoRA:
- Freeze W0; learn ΔW = BA with rank r much smaller than the matrix. B starts at zero so ΔW = 0 at init; scaled by α/r.
- Merge W0 + (α/r)·BA at deploy: no added latency (adapters added 20-30% latency at batch 1).
- GPT-3 175B: up to 10,000× fewer trainable params, checkpoint 350 GB → 35 MB (r=4, Wq and Wv), training VRAM 1.2 TB → 350 GB.
- Matches or beats full fine-tuning: RoBERTa-large GLUE 89.0 with 0.8M params vs 88.9; GPT-3 MNLI-m 91.7 vs 89.5.
- Paper adapted only Wq and Wv "for simplicity" and left MLP, LayerNorm and biases to future work. r=1 was already competitive on GPT-3; r=64 gave no gain.
- Appendix and section 7 findings: at a fixed 18M budget on GPT-3, spreading rank over more matrices beat concentrating it (Wq+Wv at r=4: 73.7 WikiSQL / 91.3 MNLI; Wq alone at r=8: 70.4 / 91.0; all four at r=2: 73.7 / 91.7). Wq alone needs more rank than Wq+Wv. The optimum is not universal: on GPT-2 medium it was r=4-16, and the authors note a small r will not suit every task (e.g. a new language).
- Learned ΔW amplifies directions that W itself does not emphasise (about 21× at r=4) rather than repeating W's top directions.
- Low data: GPT-3 MNLI-100 examples, LoRA 63.8 vs full FT 60.2; MNLI-1k 85.6 vs 85.8. Prefix-tuning was far worse at small n. Full FT beats few-shot prompting by a wide margin (MNLI-m 89.5 vs 40.6).
- Latency and cost: adapters +20.7% / +30.3% at batch 1, seq 128 (GPT-2 medium, Table 1); up to over 30% in short-sequence online use. Training VRAM saving is "up to 2/3"; 25% training speedup on GPT-3. Stated limit: merged adapters make mixed-task batching awkward (keep unmerged for that).
- GPT-3 hparams: AdamW, 2 epochs, batch 128, LoRA LR 2e-4 (full FT 5e-6, i.e. LoRA about 40× higher there).

QLoRA (arXiv v1 only, no revisions):
- Backprop through a frozen 4-bit NF4 base into BF16 LoRA adapters (dequantise to BF16 per matmul). Double quantization saves 0.373 bits/param (0.5 → 0.127; about 3 GB at 65B). Paged optimizers (CUDA unified memory) absorb gradient-checkpointing spikes. Fine-tuning 65B: >780 GB → <48 GB.
- Replication claims: NF4+DQ matches BF16 LoRA and full FT on RoBERTa-large GLUE, T5 (80M-11B) and LLaMA 7-65B MMLU (mean 53.1 vs 53.0); FP4 lags about 1 point. Mean Pile-CC perplexity: Int4 34.34, FP4 29.5-31.1, NF4+DQ 27.41. Authors admit they did not establish full-FT parity at 33B/65B.
- LoRA on all linear layers is what matches 16-bit; Wq/Wv-only does not. Rank r is unrelated to final quality once all layers are covered (r=64, α=16 used; LR 2e-4 for 7-13B, 1e-4 for 33-65B; constant schedule; dropout 0.05-0.1, and the paper contradicts itself on which model sizes get which; train on the response only gave +1.1 MMLU). Their full-FT baselines needed tuning too (LR 1e-6 to 5e-5, batch 8-128).
- Data: 9k OASST1 beat 450k FLAN v2 on chatbots; FLAN v2 won MMLU but lost chat. Dataset suitability beats size; MMLU and chat quality are only weakly related.
- Guanaco 65B 99.3% of ChatGPT is GPT-4-judged on 80 Vicuna prompts with CIs of about ±4.4%, order effects, and GPT-4 favouring itself (Elo 1348 vs 1176 from humans). Human vs GPT-4 sample-level agreement was κ=0.25; humans among themselves κ=0.42. The authors call chatbot benchmarks untrustworthy. Guanaco was SFT-only, no RLHF.

LoRA Without Regret:
- For SFT on small and medium datasets, LoRA matches full fine-tuning in sample efficiency and final loss. It falls behind only when data exceeds adapter capacity (pretraining-like volume).
- Apply to all layers, especially MLP and MoE. Attention-only underperforms even at matched parameter count. This overturns the original recipe.
- Best LR is about 10× the full-FT LR (fitted multiplier 9.8 over 14 Llama/Qwen models; about 15× for runs under roughly 100 steps), roughly independent of rank because of the 1/r scaling (α=32 throughout). Optimal LR for rank 1 is somewhat lower; it moves under 2× between rank 4 and 512.
- LoRA tolerates large batches worse than full FT; the gap does not shrink with rank (product-of-matrices dynamics). Both do best at smaller batches, so it may matter little in practice.
- Layers: attention-only underperforms MLP-only even at matched parameters (attn r=256, 0.25B, loses to MLP r=128, 0.24B); attention adds nothing on top of MLP. QLoRA found MLP+attn > MLP > attn; this post found MLP ≈ MLP+attn. Same for MoE (per-expert adapters, rank divided by active experts).
- Capacity: bits-counting is a rule of thumb. SFT loss is about 1 bit per token so datasets can exceed adapter capacity; 2 bits/parameter is the long-run storage limit (Allen-Zhu and Li). Capacity needs for realistic SFT are an open question.
- In their RL experiments (Llama-3.1-8B base on MATH and GSM8K, Qwen3-8B-base on DeepMath with 8k-token samples, answer-correctness reward, GRPO-like mean-centred advantages), LoRA matched full FT even at rank 1, with a wider range of good LRs. Both showed backtracking and self-verification and lengthening CoT. The argument: policy-gradient RL absorbs O(1) bit per episode, and this holds only for policy-gradient methods (model-based RL could absorb more). MATH example: about 320k bits needed vs about 3M parameters at rank 1. They estimate R1-Zero's 5.3M episodes fit in a low-rank adapter; this is a prediction, not a test.
- Costs slightly over two-thirds of full-FT FLOPs per pass (2N²+6NR vs 3N²; attention FLOPs omitted).
- Setup caveats: constant LR, no warmup; single epoch SFT on Tulu3 and OpenThoughts3; log-loss, not sampled evals, for SFT; Llama 3 and Qwen3 only.

Use: default fine-tune. All linear layers, r 16-64, LR about 10× full-FT, moderate batch, fixed α. Natural fit for multi-tenant serving (many adapters, one base). QLoRA when memory-bound.

## 14. InstructGPT

- https://arxiv.org/abs/2203.02155 (Ouyang et al., OpenAI, NeurIPS 2022). 2-3 h.
- Pipeline: SFT on demonstrations → reward model on ranked outputs → PPO against the RM with per-token KL penalty to the SFT model.
- Small data: about 40 contractors; SFT about 13k prompts, RM about 33k, PPO about 31k.
- 1.3B InstructGPT preferred to 175B GPT-3. 175B InstructGPT preferred 85 ± 3% of the time over GPT-3, 71 ± 4% over few-shot GPT-3.
- Closed-domain hallucination 21% vs 41%. About 25% fewer toxic outputs when asked to be respectful. No bias improvement.
- Alignment tax on SQuAD, DROP, HellaSwag and translation under plain PPO. PPO-ptx (mix in pretraining log-likelihood) mostly removes it; raising KL alone did worse.
- One 6B RM served every policy size. 175B PPO-ptx cost about 60 PF-days vs 3,640 for pretraining.
- On real API prompts it beats models tuned on FLAN and T0 (73.4% vs 26.8%): public NLP sets are poor proxies for usage.
- Use: preference data on your real prompt distribution beats generic instruction data. Keep a KL anchor, watch for capability regressions, mix in replay data.
- Misreadings: "1.3B beats 175B" is a labeler preference result on their prompts, not benchmark capability. "Aligned" means aligned to labeler preferences, as the authors say.

## 15. DPO

- https://arxiv.org/abs/2305.18290 (Rafailov et al., Stanford, NeurIPS 2023). 1.5-2 h. Versions: v1 29 May 2023, v2 13 Dec 2023, v3 29 Jul 2024 (latest). v3 header and v2 text were read; a line-by-line diff between versions was not done, so cite v3 and do not assume figures differ.
- The KL-regularised RLHF objective has a closed-form optimum, so reward can be written as r = β·log(π/π_ref) + β·log Z, and Z cancels in Bradley-Terry.
- Loss: −log σ(β·log(π(y_w)/π_ref(y_w)) − β·log(π(y_l)/π_ref(y_l))). A classification loss on an implicit reward; about 10 lines of PyTorch.
- The gradient weights each pair by how wrong the implicit ranking is; without that weight the model degenerates.
- No sampling during training, no separate RM, no value function. β (about 0.1) is the main knob.
- Results: best reward-KL frontier on IMDb; TL;DR GPT-4 win rate about 61% vs PPO's best 57%, more robust to temperature; on Anthropic HH, comparable to best-of-128.
- Authors' limits: tested only up to 6B; over-optimisation and out-of-distribution behaviour unstudied; GPT-4 win rates depend on the judge prompt.
- Use: cheap default for static preference pairs. SFT first, then DPO with the SFT model as reference. Needs reference log-probs.
- Misreadings: it has an implicit reward model. "Beats PPO" was shown at 6B or less on three tasks. It gives no exploration, so it does not replace RL on checkable tasks.
- Later variants (IPO, KTO, SimPO, online DPO) address length bias and likelihood displacement `[unverified]` (not in this paper; background only).

## 16. DeepSeek-R1

- https://arxiv.org/abs/2501.12948 (Jan 2025 v1; the arXiv page now carries the revised Nature version, with an appendix B.4.4 cost table). Nature: 17 Sep 2025, vol 645, pp 633-638, https://www.nature.com/articles/s41586-025-09422-z, open access, supplement with sections 1-6. 3-4 h with appendices. Benchmark figures below are from the v1 text; the Nature Table 2 was not extracted.
- GRPO: sample G outputs per question; advantage = (r − mean) / std within the group; PPO-style clipped objective plus KL to a reference. No value model.
- R1-Zero: RL straight on DeepSeek-V3-Base with only rule-based accuracy and format rewards (neural reward models avoided for reward hacking). AIME 2024 pass@1 rose from 15.6% to 77.9%; responses grow longer; reflection ("aha moment") emerges. Readability and language mixing were poor.
- R1-Zero RL settings (Nature Methods): LR 3e-6, KL 0.001, temperature 1, 16 samples per question, 32 questions per step (batch 512), max length 32,768 until step 8.2k then 65,536 (a visible jump in score and length at that step), 10,400 steps = 1.6 epochs, reference model replaced every 400 steps. Format and accuracy rewards weighted equally; cons@16 on AIME 2024 was 86.7%.
- First RL stage clip ratio ε=10 (the authors stress that a low value truncates gradients and a high one destabilises); language-consistency reward = share of target-language words in the CoT, which cost a little accuracy. Second stage: temperature 0.7, 1,700 steps, preference rewards only in the last 400 (66k helpfulness pairs from V3 judgements, 106k safety prompts, pointwise).
- R1 pipeline: cold-start long-CoT SFT (thousands of samples) → reasoning RL with a language-consistency reward → that checkpoint generates rejection-sampled data (about 600k reasoning + 200k other), and SFT restarts from DeepSeek-V3-Base on it → second RL stage with preference rewards only late, to limit reward hacking.
- R1: AIME 2024 79.8, MATH-500 97.3, GPQA Diamond 71.5, LiveCodeBench 65.9, Codeforces 2029, MMLU 90.8.
- Distillation: SFT of small models on about 800k R1 samples. Distill-Qwen-32B AIME 72.6; direct RL on Qwen2.5-32B reached only 47.0. Distilling from a strong teacher beats RL on a small model.
- Didn't work: RL on small bases (7B dense, 16B MoE); process reward models (hard to define, hackable); MCTS.
- Authors' limits: needs reliable verifiers; LLM-judge rewards generalise poorly to open writing; weak on software-engineering RL because evaluation is slow; few-shot prompting hurts.
- Use: RL with verifiable rewards for math, code and logic; build the verifier first; needs a strong base. SFT for open-ended behaviour and readability. Watch length, language consistency, reward hacking.
- Cost (Supplementary Table 4, also arXiv appendix Table 7): 64×8 H800 at an assumed $2 per GPU-hour. R1-Zero 101K GPU-hours ($202K, about 198 h), SFT data creation 5K ($10K), R1 41K ($82K, about 80 h; the text says "about 4 days" which does not match 80 h), total 147K GPU-hours, $294K. This excludes the DeepSeek-V3-Base run (V3 report: 2.788M H800 hours, about $5.6M for the official run only, excluding research and ablations; seen via a secondary summary, V3 report not read) and A100 experiments on a 30B model.
- Nature-version additions: R1 cannot use tools or search and has weak structured output; token efficiency (overthinking on easy queries); language mixing outside Chinese and English; few-shot prompting hurts; little SWE gain over V3; for tasks with no reliable reward they used human-annotated SFT plus only hundreds of RL steps. Safety is rated "moderate", comparable to GPT-4o (2024-05-13); open weights are fine-tunable away from safeguards. Final R1 gains over Dev3 were mostly AlpacaEval 2.0 (+25%) and Arena-Hard (+17%), not reasoning; the Dev1 cold-start model lost AIME versus R1-Zero. The failed PRM and MCTS attempts are from the v1 text; they are not in the Nature main text.
- Misreadings: R1-Zero still relies on pretraining and hand-written rules; final R1 uses SFT. The "$6M" figure is the V3 base run; R1's own RL was about $294K more at stated rental rates, and neither counts research, ablations or hardware. Emergence was on checkable tasks.
- Stale: GRPO normalisation has been critiqued and modified; AIME 2024 and older LiveCodeBench windows are saturated `[unverified]`.

## Choosing a method

| Situation | Method |
|---|---|
| Behaviour, format or style; small dataset | SFT with LoRA (all layers) |
| Memory-bound | QLoRA |
| Static human or AI preference pairs | SFT, then DPO |
| Learned reward from rankings, on-policy | PPO with KL anchor and replay mix (InstructGPT) |
| Checkable answers (math, code, tests) | RL with verifiable rewards (GRPO); LoRA at low rank (rank 1 matched full FT in the tested math RL) |
| Small reasoning model | Distil traces from a strong teacher, then optionally RL |
| New knowledge at scale | Not LoRA SFT; continued pretraining or retrieval |

## Not read

DPO v1/v2/v3 line-by-line differences (only the version list and v2 text were seen). DeepSeek-V3 technical report (the $5.6M figure is second-hand). Nature supplementary sections beyond the cost table (distillation tables, safety report) and the Nature Table 2 numbers. LoRA Without Regret plots (text and captions only). Everything else in sources 13-16 was read in full.
