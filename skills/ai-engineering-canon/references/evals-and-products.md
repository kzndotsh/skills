# Evals, benchmarks and building products

Sources 22-24. Read 2026-12-20. `[unverified]` marks background knowledge not checked against the source.

## Contents
- 22. SWE-bench and SWE-agent
- 23. Hamel Husain on evals
- 24a. Eugene Yan, Patterns for Building LLM-based Systems and Products
- 24b. Chip Huyen, AI Engineering
- Eval checklist
- Not read

## 22. SWE-bench and SWE-agent

- SWE-bench: https://arxiv.org/abs/2310.06770 (Jimenez et al., ICLR 2024). SWE-agent: https://arxiv.org/abs/2405.15793 (Yang et al., NeurIPS 2024). 1.5-2 h.

SWE-bench:
- 2,294 tasks from 12 Python repos: merged PRs that resolve an issue, with at least one fail-to-pass test. Input is issue plus repo; output is a patch; scored by running tests.
- Gold patches average 1.7 files and 32.8 lines in repos averaging 438K lines.
- 2023 RAG baselines: Claude 2 resolved 1.96% (4.8% with oracle files). More retrieved context hurt.
- Lite: 300 self-contained bug fixes.

SWE-agent:
- LM agents need an agent-computer interface (ACI), not a human UI. Principles: simple actions, compact actions, informative but concise feedback, guardrails against error propagation.
- Concrete ACI: search returns at most 50 hits or asks for a narrower query; 100-line file viewer with line numbers; an edit command that re-shows the file and rejects syntactically invalid edits via a linter; only the last 5 observations kept in full; explicit message when a command prints nothing.
- GPT-4 Turbo: 12.47% on full SWE-bench (prior best 3.8%), 18.0% on Lite. Shell-only agent 11.0%.
- Ablations on Lite: no edit tool 10.3; edit without lint 15.0; iterative next/prev search 12.0 (worse than no search tool, 15.7); whole-file viewer 12.7; full history 15.0 vs last-5 18.0.

Validity (from search excerpts, not full papers):
- SWE-bench Verified (OpenAI, Aug 2024): annotators flagged 38.3% underspecified and 61.1% with tests that reject valid fixes; 500 verified tasks released.
- OpenAI, Feb 2026: stopped reporting Verified. 59.4% of hard audited tasks had flawed tests or specs; frontier models could reproduce gold patches (contamination). Recommends SWE-bench Pro (Scale AI, 1,865 tasks, 41 repos, held-out partitions).
- "The SWE-Bench Illusion": models name the buggy file from issue text alone up to 76% on Verified vs 53% elsewhere.

Use:
- Tool design is a first-class lever: bound outputs, validate edits, show state after each action.
- Quote any score with split, harness, scaffold, model and cost.
- Fail-to-pass plus regression tests from your own repo history is a recipe for private evals.

Misreadings: 12.47% is a 2024 ablation datapoint, not current capability; the ablation deltas are what lasts. It measures Python issue-to-patch on 12 repos, not software engineering in general.

## 23. Hamel Husain on evals

- https://hamel.dev/blog/posts/evals/ (Mar 2024), https://hamel.dev/blog/posts/llm-judge/ (Oct 2024, updated 2026), https://hamel.dev/blog/posts/field-guide/ (Mar 2025). 1.5 h.
- Failed AI products almost always lack a robust eval system. The loop is evaluate, debug with traces, change; most teams only change.
- Three levels:
  - L1 unit tests: fast assertions per feature and scenario, run on every change (e.g. regex that no UUID leaks). Generate inputs synthetically. 100% pass is not required.
  - L2 human and model review of logged traces on a cadence. Remove friction from looking at data with a custom viewer (under a day to build). Binary good/bad before scores.
  - L3 A/B tests after major changes.
- LLM judge (Critique Shadowing): one principal domain expert; dataset across features × scenarios × personas, with only inputs synthesised and grounded in real data; binary pass/fail with a written critique; no 1-5 scales; iterate the judge prompt until it agrees with the expert; report precision and recall, since raw agreement misleads on imbalanced classes.
- Field guide: error analysis is the highest-ROI activity. Read traces, write open notes, cluster into a failure taxonomy, count, fix the top few (one client's date handling went 33% → 95%; three issues were 60%+ of failures). Let domain experts edit prompts. Criteria drift: you learn the criteria by seeing outputs, so evals stay living.
- Misreadings: evals are not mainly an LLM judge; most advice is assertions and reading traces. Binary labels are an on-ramp. The 2024 post is partly superseded by his later guides.

## 24a. Eugene Yan, Patterns for Building LLM-based Systems and Products

- https://eugeneyan.com/writing/llm-patterns/ (Jul 2023). 1.5-2 h.
- Seven patterns: evals, RAG, fine-tuning, caching, guardrails, defensive UX, user feedback.
- Evals: benchmark scores depend on implementation (MMLU differs across original, HELM and EleutherAI harnesses). BLEU and ROUGE track human judgement poorly on open tasks. Build task-specific evals.
- LLM judges: GPT-4 agreed with humans 85% vs 81% human-human (Vicuna eval). Biases: position (swap order, require consistency), verbosity (match lengths), self-preference (GPT-4 +10%, Claude-v1 +25%; use a different judge). Prefer pairwise against a reference.
- RAG: hybrid BM25 plus embeddings beats either; embeddings miss names, acronyms and IDs. Retrieval quality drives answer quality (DPR 65.2% vs BM25 42.9% top-5).
- Caching: semantic-similarity caching is risky ("Mission Impossible 2" vs "3"); cache by item ID or constrained input.
- Guardrails: structural, syntactic (schema, SQL validity), semantic (consistency checks such as SelfCheckGPT), safety, input checks.
- Defensive UX: set expectations, easy dismissal, citations, familiar UI. Log explicit and implicit feedback from day one.
- Stale: 2023 model and embedding picks; no agents, MCP, provider prompt caching or structured outputs. The eval and UX parts age best.

## 24b. Chip Huyen, AI Engineering

- O'Reilly, 2025, about 150,000 words; https://github.com/chiphuyen/aie-book (chapter summaries read). Tool-agnostic, not a tutorial.
- Chapters: 1 building on foundation models (and whether to); 2 model internals, scaling, post-training, sampling; 3 evaluation methods (perplexity, functional correctness, AI-as-judge, comparative); 4 evaluating systems (model selection, host vs API, building a pipeline); 5 prompt engineering and prompt-attack defences; 6 RAG and agents (RAG is an agent with a retriever tool); 7 fine-tuning (when vs RAG, PEFT, LoRA, quantised training, merging); 8 dataset engineering (quality, coverage, synthetic data and its verification); 9 inference optimisation (TTFT, TPOT, quantisation, KV cache, batching, prompt caching); 10 architecture and user feedback.
- Claims: evaluation is the hardest part and the biggest blocker to adoption. AI-judge scores depend on judge model and prompt and are not comparable across judges or over time. Public benchmarks screen out bad models but won't pick yours, and are likely contaminated: build a private leaderboard. BM25 is a strong baseline. Small high-quality data can beat large noisy data. Verifying synthetic data is harder than generating it.
- Use: read ch. 3-4 with Hamel, ch. 6 with sources 19-20, ch. 9 if you self-host.

## Eval checklist

1. Write scoped assertions per feature; run in CI; chart pass rate.
2. Sample 50-100 real or synthetic traces; annotate freely; cluster; fix the top three.
3. One domain expert gives binary labels with critiques; align any judge to them; report precision and recall.
4. Control judge biases: swap order, match length, use a different model family.
5. Build private, execution-checked tasks from your own history before trusting public scores.

## Not read

SWE-bench and SWE-agent appendices; critique papers in full (excerpts only); the end of Hamel's judge and field guides; Yan's last feedback section; Huyen chapter text beyond summaries.
