# Evals, benchmarks and building products

Sources 22-24. Read 2026-12-20; full-text pass over the earlier excerpt-only sources done afterwards. No `[unverified]` claims remain.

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
- 2,294 tasks from 12 Python repos: ~93k PRs scraped, 11,407 after attribute filtering, 2,294 after execution filtering (install, fail-to-pass; roughly half of candidates die there). Input is issue plus repo; output is a patch; scored by running tests. Resolved = all FAIL_TO_PASS and PASS_TO_PASS tests pass; unappliable patches score 0 (after an automatic repair attempt). Tests are hidden from the model.
- Gold patches average 1.7 files, 3 functions, 32.8 lines in repos averaging 438K lines (median task: one function, ~15 lines, 1 fail-to-pass and 51 pass-to-pass tests). Issues average 195 words. Mostly bug fixes (tags: 442 bug, 167 feature). Repos are uneven: django 850 tasks, sympy 386, flask 11.
- 2023 BM25-RAG baselines: Claude 2 1.96% (1.87 at 27k, 1.22 at 50k context; recall rises with context but score falls), Claude 3 Opus 3.79%, GPT-4-turbo 1.31%, ChatGPT-3.5 0.17%. Oracle files: Claude 2 4.8%, SWE-Llama 13b 3.97%; collapsing non-edited code to the edited lines +-15 raised Claude 2 to 5.9% (Opus 9.4%).
- Other findings: asking for whole files instead of patches halves Claude 2 (2.2% vs 4.8%); model patches are about half the size of gold and rarely touch more than one file; of applied-but-unresolved patches 60-70% are no-ops, the rest regress existing tests; models write primitive code ignoring repo helpers. Authors saw no resolve-rate difference before/after 2023 and read that as evidence against memorisation (later critiques dispute this). Limits stated: Python only; tests alone do not guarantee quality.
- Lite: 300 self-contained bug fixes (11 repos). Dev split 225 tasks; SWE-bench-train 19k tasks from 37 other repos, SWE-Llama 7b/13b (LoRA).

SWE-agent:
- LM agents need an agent-computer interface (ACI), not a human UI. Principles: simple actions, compact actions, informative but concise feedback, guardrails against error propagation.
- Concrete ACI: search returns at most 50 hits or asks for a narrower query; 100-line file viewer with line numbers; an edit command that re-shows the file and rejects syntactically invalid edits via a linter; only the last 5 observations kept in full; explicit message when a command prints nothing.
- GPT-4 Turbo: 12.47% on full SWE-bench (prior best 3.8%), 18.0% on Lite; Claude 3 Opus 10.46% / 13.0%. Shell-only agent 11.0% on Lite. HumanEvalFix 87.7% Python (text says 88.3). Cost per instance: RAG $0.13-0.25, shell-only $1.46, SWE-agent $1.59 full / $1.67 Lite ($2.59 Opus). Pass@6 on Lite about 33% vs 18% at k=1. Config chosen by a sweep on 37 dev tasks: temperature 0.0, 100-line window, last 5 observations.
- Lint guardrail is flake8 restricted to syntax and undefined-name codes; the rejection message shows error, the would-be file and the original file, and all three parts mattered. Drawback: it forces edit ordering (cannot remove a parameter before its uses).
- Ablations on Lite: no edit tool 10.3; edit without lint 15.0; iterative next/prev search 12.0 (worse than no search tool, 15.7); 30-line viewer 14.3, whole-file viewer 12.7; full history 15.0 vs last-5 18.0.
- Behaviour: trajectories open with reproduce (create) or localise (find_file/search_dir), then loop edit-and-run. 51.7% of runs have at least one failed (linted) edit; any edit eventually succeeds 90.5% of the time, but only 57.2% after one failure. Successful runs are quick and cheap (median $1.21, 12 steps; mean 14.7 turns) vs failures (mean $2.52, 21 steps); 93% of resolved runs finish under budget, so raising budgets probably will not help. Failure taxonomy of unresolved Lite runs (GPT-4o labelling, 87% agreement with authors): incorrect implementation 39.9%, failed edit recovery 23.4%, overly specific 12.1%, failed to find edit location 12.9%.

Validity and contamination (full texts read):
- SWE-bench Verified (OpenAI, Aug 2024, updated Feb 2025): 93 Python developers annotated 1,699 random tasks, 3 annotators each, keeping the worst label. 38.3% underspecified, 61.1% tests that may reject valid fixes, 68.3% dropped (admittedly overzealous); 500 kept, 196 easy (<15 min) and 45 hard (>1 h); Docker harness. Third issue class: flaky environments. GPT-4o 33.2% (best scaffold, Agentless) vs 16% on the original. The post already warns of contamination, and notes GPT-4 on Lite ranges from 2.7% to 28.3% by scaffold.
- SWE-bench+ (2410.06992): manual audit of 251 SWE-agent+GPT-4 passes: 32.7% had the solution in the issue or comments, 31.1% passed on weak tests (incorrect, incomplete or wrong-place fixes); 94% of issues predate model cutoffs; filtering drops 12.47% to 3.97%, fresh post-cutoff issues give 0.55%. One agent, one model, small manual study.
- Wang et al. 2503.15223: on Verified, running all repo tests rather than only the PR's test files removes 7.8% of plausible patches; differential testing finds 29.6% behave differently from gold (28.6% of those certainly wrong); resolve rates inflated about 6 points (6.2 in v1, 6.4 in v2).
- "The SWE-Bench Illusion" (2506.12286): file-path guessing from issue text alone, 10 OpenAI and Anthropic models: 60-76% on Verified, 57-71% on full-set tasks outside Verified, 50-68% on fresh issues from the same repos, under 53% on pandas/PyTorch and other benchmarks; holds when issues name no file (73% of Verified). Function reproduction: 35% consecutive 5-gram match on Verified vs 18% elsewhere. Authors admit confounds (RefactorBench issues are tiny); it is differential evidence, not proof. 2512.10218 repeats the localisation test with Claude (3x better on Verified than BeetleBox/SWE-rebench, 6x at finding edited files); only abstract and intro read.
- OpenAI, Feb 2026: Verified progress slowed (74.9% to 80.9% in six months). Audit of 138 tasks o3 failed in 64 runs (a 27.6% subset), each reviewed by 6+ engineers: 59.4% materially flawed (35.5% narrow tests, 18.8% wide tests, 5.1% other). Red-teaming with GPT-5 probing GPT-5.2-Chat, Claude Opus 4.5 and Gemini 3 Flash recovered gold patches or verbatim task text; GPT-5.2's reasoning cited Django release notes. Stopped reporting Verified; reports SWE-bench Pro public split, where contamination was rarer and no model reproduced a full gold patch. Recommends canary strings and private authoring (GDPVal).
- SWE-Bench Pro (Scale AI, 2509.16941): 1,865 tasks, 41 repos, Python/Go/JS/TS; public 731 (11 GPL repos), held-out 858 (12 repos), commercial 276 (18 startup repos, results only). Gold patches average 107.4 lines over 4.1 files (161 of Verified's 500 are 1-2 line edits). Humans add requirements and interface specs; without them GPT-5 falls 25.9% to 8.4% (50-turn, $2 cap). Public pass@1 under SWE-agent: Sonnet 4.5 43.6, Sonnet 4 42.7, GPT-5 41.8; commercial best 17.8 (Opus 4.1). Contamination resistance rests on licences and privacy, not on proof.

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
- LLM judge (Critique Shadowing, seven steps): one principal domain expert; dataset across features × scenarios × personas, with only inputs synthesised and grounded in real data; binary pass/fail with a written critique detailed enough to be a few-shot example; no 1-5 scales; fix obvious errors before building any judge; iterate the judge prompt until it agrees with the expert (Honeycomb: over 90% in three rounds; critiques raised agreement 15-20% in his experience).
- Sizing: about 30 examples to find failure modes and write the rubric, until no new modes appear; about 100 per failure mode to validate a judge (under 60 gives intervals too wide). Validate as a classifier: train/dev/test split (10-20 / 40-45 / 40-45%), dev and test never in the prompt, test run once; report true positive and true negative rates, not agreement or the precision and recall of earlier text (a judge that always says Pass scores 95% when 5% fail).
- Judge practice: strongest affordable model; hand-tune prompts (little luck with DSPy; mentions Yan's AlignEval); prefers not to fine-tune judges; rerun alignment after model changes; specialised judges or code assertions only after error analysis. Judges fail when the product is overscoped or no real expert is used. He frames the judge as a trick to make teams look at data, and skips it when looking at data is cheap.
- Field guide: error analysis is the highest-ROI activity. Read traces, write open notes, cluster into a failure taxonomy, count, fix the top few (one client's date handling went 33% → 95%; three issues were 60%+ of failures). Let domain experts edit prompts. Criteria drift (Shankar et al.): you learn the criteria by seeing outputs, so evals stay living. Scale human review gradually; sample where alignment is weakest. Roadmaps should count experiments, not features: Bischof's capability funnel (valid query, executes, relevant, matches intent, optimal), time-boxed feasibility gates, sharing failures; Copilot's early offline eval ran existing repo unit tests at scale.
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
- Feedback section: explicit vs implicit signals (Copilot accept/edit/ignore, Midjourney variations/upscales); the conclusion adds data flywheel, cascade (decompose tasks) and monitoring (an anecdote: an LLM support bot lost 12x more in an A/B test), plus reader additions (security, RBAC, consistent output format). Chat is called costly UX: more effort raises expectations.
- Stale: 2023 model and embedding picks; no agents, MCP, provider prompt caching or structured outputs. The eval and UX parts age best.

## 24b. Chip Huyen, AI Engineering

- O'Reilly, 2025, about 150,000 words; https://github.com/chiphuyen/aie-book (README, all ten chapter summaries, resources list sections for ch. 1-4 read). Tool-agnostic, not a tutorial.
- Chapters: 1 building on foundation models (and whether to); 2 model internals, scaling, post-training, sampling; 3 evaluation methods (perplexity, functional correctness, AI-as-judge, comparative); 4 evaluating systems (model selection, host vs API, building a pipeline); 5 prompt engineering and prompt-attack defences; 6 RAG and agents (RAG is an agent with a retriever tool); 7 fine-tuning (when vs RAG, PEFT, LoRA, quantised training, merging); 8 dataset engineering (quality, coverage, synthetic data and its verification); 9 inference optimisation (TTFT, TPOT, quantisation, KV cache, batching, prompt caching); 10 architecture and user feedback.
- Claims: evaluation is the hardest part and the biggest blocker to adoption. AI-judge scores depend on judge model and prompt and are not comparable across judges or over time. Public benchmarks screen out bad models but won't pick yours, and are likely contaminated: build a private leaderboard. BM25 is a strong baseline. Small high-quality data can beat large noisy data. Verifying synthetic data is harder than generating it. Evaluation is judged against exact methods (functional correctness) and should combine AI, exact and human checks. Ch. 9: most impactful techniques are quantisation, tensor and replica parallelism and attention optimisation; most app developers just use API-level optimisations. Ch. 10: add components only for need (each adds failure modes), invest in observability, and AI engineering is moving closer to product because feedback and UX are the data flywheel. Resources list for ch. 3-4 points to Yan's task-specific evals, Hamel's post, Zheng et al. MT-Bench, and "Stop Uploading Test Data in Plain Text" (contamination).
- Use: read ch. 3-4 with Hamel, ch. 6 with sources 19-20, ch. 9 if you self-host.

## Eval checklist

1. Write scoped assertions per feature; run in CI; chart pass rate.
2. Sample 50-100 real or synthetic traces; annotate freely; cluster; fix the top three.
3. One domain expert gives binary labels with critiques; align any judge to them on a held-out test split; report true positive and true negative rates.
4. Control judge biases: swap order, match length, use a different model family.
5. Build private, execution-checked tasks from your own history before trusting public scores.

## Not read

- SWE-bench appendix F tail (the last qualitative case-study tables) and SWE-agent appendix from section B.4 on (prompts, per-trajectory case studies); SWE-agent sections 1-4 were read earlier from the HTML.
- Wang 2503.15223 and 2512.10218: first pages and abstracts only. SWE-bench+ read to its patterns section.
- Yan's "matching patterns to problems" addendum: no such section appears in the page text after the feedback section (it ends with the conclusion and references), so it may be on another page or removed.
- Huyen: book chapter text itself (paywalled), the TOC and study-notes pages (book-toc.md 404; study notes not opened), resources for ch. 5-10, prompt examples and case studies.
