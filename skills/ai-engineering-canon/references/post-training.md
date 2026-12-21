# Adaptation and post-training

Sources 13-16. Read 2026-12-20. `[unverified]` marks background knowledge not checked against the source.

## Contents
- 13. LoRA, QLoRA, LoRA Without Regret
- 14. InstructGPT
- 15. DPO
- 16. DeepSeek-R1
- Choosing a method
- Not read

## 13. LoRA, QLoRA, LoRA Without Regret

- LoRA: https://arxiv.org/abs/2106.09685 (Hu et al., Microsoft, 2021). QLoRA: 2305.14314 (Dettmers et al., 2023). LoRA Without Regret: https://thinkingmachines.ai/blog/lora/ (Schulman et al., Sep 2025).

LoRA:
- Freeze W0; learn ΔW = BA with rank r much smaller than the matrix. B starts at zero so ΔW = 0 at init; scaled by α/r.
- Merge W0 + (α/r)·BA at deploy: no added latency (adapters added 20-30% latency at batch 1).
- GPT-3 175B: up to 10,000× fewer trainable params, checkpoint 350 GB → 35 MB (r=4, Wq and Wv), training VRAM 1.2 TB → 350 GB.
- Matches or beats full fine-tuning: RoBERTa-large GLUE 89.0 with 0.8M params vs 88.9; GPT-3 MNLI-m 91.7 vs 89.5.
- Paper adapted only Wq and Wv "for simplicity". r=1 was already competitive on GPT-3; r=64 gave no gain.

QLoRA: backprop through a frozen 4-bit (NF4) base into LoRA adapters, with double quantization and paged optimizers. 65B on one 48 GB GPU at 16-bit fine-tuning quality. Guanaco's "99.3% of ChatGPT" is a GPT-4-judged Vicuna score; the authors themselves call chatbot benchmarks untrustworthy.

LoRA Without Regret:
- For SFT on small and medium datasets, LoRA matches full fine-tuning in sample efficiency and final loss. It falls behind only when data exceeds adapter capacity (pretraining-like volume).
- Apply to all layers, especially MLP and MoE. Attention-only underperforms even at matched parameter count. This overturns the original recipe.
- Best LR is about 10× the full-FT LR (about 15× for runs under 100 steps), roughly independent of rank.
- LoRA tolerates large batches worse than full FT.
- In their RL experiments (8B models, math rewards), LoRA matched full FT even at rank 1. The authors' intuition: policy-gradient RL absorbs about one bit per episode.
- Costs about two-thirds of full-FT FLOPs per pass.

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

- https://arxiv.org/abs/2305.18290 (Rafailov et al., Stanford, NeurIPS 2023). 1.5-2 h.
- The KL-regularised RLHF objective has a closed-form optimum, so reward can be written as r = β·log(π/π_ref) + β·log Z, and Z cancels in Bradley-Terry.
- Loss: −log σ(β·log(π(y_w)/π_ref(y_w)) − β·log(π(y_l)/π_ref(y_l))). A classification loss on an implicit reward; about 10 lines of PyTorch.
- The gradient weights each pair by how wrong the implicit ranking is; without that weight the model degenerates.
- No sampling during training, no separate RM, no value function. β (about 0.1) is the main knob.
- Results: best reward-KL frontier on IMDb; TL;DR GPT-4 win rate about 61% vs PPO's best 57%, more robust to temperature; on Anthropic HH, comparable to best-of-128.
- Authors' limits: tested only up to 6B; over-optimisation and out-of-distribution behaviour unstudied; GPT-4 win rates depend on the judge prompt.
- Use: cheap default for static preference pairs. SFT first, then DPO with the SFT model as reference. Needs reference log-probs.
- Misreadings: it has an implicit reward model. "Beats PPO" was shown at 6B or less on three tasks. It gives no exploration, so it does not replace RL on checkable tasks.
- Later variants (IPO, KTO, SimPO, online DPO) address length bias and likelihood displacement `[unverified]`.

## 16. DeepSeek-R1

- https://arxiv.org/abs/2501.12948 (Jan 2025; Nature version 17 Sep 2025). 3-4 h with appendices.
- GRPO: sample G outputs per question; advantage = (r − mean) / std within the group; PPO-style clipped objective plus KL to a reference. No value model.
- R1-Zero: RL straight on DeepSeek-V3-Base with only rule-based accuracy and format rewards (neural reward models avoided for reward hacking). AIME 2024 pass@1 rose from 15.6% to 77.9%; responses grow longer; reflection ("aha moment") emerges. Readability and language mixing were poor.
- RL settings: LR 3e-6, KL 0.001, 16 samples per question, max length 32,768, 32 questions per step.
- R1 pipeline: cold-start long-CoT SFT (thousands of samples) → reasoning RL with a language-consistency reward → that checkpoint generates rejection-sampled data (about 600k reasoning + 200k other), and SFT restarts from DeepSeek-V3-Base on it → second RL stage with preference rewards only late, to limit reward hacking.
- R1: AIME 2024 79.8, MATH-500 97.3, GPQA Diamond 71.5, LiveCodeBench 65.9, Codeforces 2029, MMLU 90.8.
- Distillation: SFT of small models on about 800k R1 samples. Distill-Qwen-32B AIME 72.6; direct RL on Qwen2.5-32B reached only 47.0. Distilling from a strong teacher beats RL on a small model.
- Didn't work: RL on small bases (7B dense, 16B MoE); process reward models (hard to define, hackable); MCTS.
- Authors' limits: needs reliable verifiers; LLM-judge rewards generalise poorly to open writing; weak on software-engineering RL because evaluation is slow; few-shot prompting hurts.
- Use: RL with verifiable rewards for math, code and logic; build the verifier first; needs a strong base. SFT for open-ended behaviour and readability. Watch length, language consistency, reward hacking.
- Misreadings: R1-Zero still relies on pretraining and hand-written rules; final R1 uses SFT. The "$6M" figure is the V3 base, not R1 `[unverified]`. Emergence was on checkable tasks.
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

QLoRA beyond the abstract; LoRA appendices; R1 training-cost figures and Nature body; DPO final arXiv version.
