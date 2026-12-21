# Agents, context engineering and MCP

Sources 17-21. Read 2026-12-20. `[unverified]` marks background knowledge not checked against the source.

## Contents
- 17. Weng, LLM Powered Autonomous Agents
- 18. ReAct
- 19. Anthropic, Building Effective Agents
- 20. Anthropic, Effective Context Engineering for AI Agents
- 21. Model Context Protocol spec
- Suggested order
- Not read

## 17. Weng, LLM Powered Autonomous Agents

- https://lilianweng.github.io/posts/2023-06-23-agent/ (Jun 2023). 45-60 min.
- Agent = LLM + planning (decomposition, reflection) + memory (short and long term) + tool use.
- Planning: chain-of-thought, Tree of Thoughts, LLM+P (hand off to a classical PDDL planner). Reflection: ReAct, Reflexion (hallucination was the more common failure in AlfWorld), Chain of Hindsight.
- Memory: short-term is the context window; long-term is an external vector store with approximate nearest-neighbour search (HNSW, FAISS, ScaNN).
- Tools: MRKL routing, Toolformer, HuggingGPT, API-Bank.
- Generative Agents' memory retrieval is a weighted sum of normalised recency, importance and relevance scores: a reusable pattern.
- Challenges named: finite context, long-horizon planning and error recovery, unreliable natural-language interfaces.
- Use for vocabulary only. Predates native function calling, MCP, long context and reasoning models `[unverified]`.

## 18. ReAct

- https://arxiv.org/abs/2210.03629 (Yao et al., ICLR 2023). 1-1.5 h.
- Interleave Thought / Action / Observation, few-shot prompted on PaLM-540B with a Wikipedia API (search, lookup, finish).
- HotpotQA EM: CoT 29.4, ReAct 27.4, CoT-SC → ReAct 34.2, ReAct → CoT-SC 35.1. Fever: CoT 56.3, ReAct 60.9, best hybrid 64.6. ReAct alone loses to CoT on HotpotQA; the hybrid wins.
- Failure modes: CoT hallucinates (56% of its failures); ReAct fails by reasoning loops (47%) and uninformative searches (23%).
- ALFWorld 71% vs Act-only 45%; WebShop +10 points absolute.
- Fine-tuning on 3,000 trajectories makes ReAct the best method; PaLM-8B fine-tuned beats every PaLM-62B prompting method.
- Use: the loop behind modern agents. Cap steps, add fallbacks (switch to self-consistency when stuck), keep trajectories as training data.
- Misreadings: not a strict win over CoT; benchmarks were small. Text-format ReAct is replaced by native tool calling, and reasoning models think internally `[unverified]`.

## 19. Anthropic, Building Effective Agents

- https://www.anthropic.com/engineering/building-effective-agents (Dec 2024). The live page now carries a banner saying much of the tooling landscape has changed. 20-30 min.
- Workflows (predefined code paths) vs agents (the model directs its own process and tools).
- Start simple: one call with retrieval and in-context examples is often enough. Add complexity only when it measurably helps.
- Building block: the augmented LLM (retrieval, tools, memory).
- Five workflow patterns:
  - Prompt chaining: fixed subtasks with programmatic gates between steps.
  - Routing: classify, then send to a specialised prompt or a smaller or larger model.
  - Parallelization: sectioning (independent subtasks) or voting (same task N times).
  - Orchestrator-workers: subtasks decided at runtime, e.g. multi-file code changes.
  - Evaluator-optimizer: generate and critique in a loop when criteria are clear.
- Agents fit open-ended problems with unpredictable step counts. They need ground truth from the environment each step, human checkpoints, stopping conditions, sandboxes.
- Frameworks hide prompts and responses; start with raw APIs and understand any framework you adopt.
- Principles: simplicity, transparency (show the plan), a well-designed agent-computer interface (ACI).
- Tool advice: give tokens to think first; keep formats close to natural text (no line-count bookkeeping, no JSON-escaped code); write tool docs like a docstring for a junior developer, with examples and boundaries; poka-yoke arguments. On their SWE-bench agent they spent more time on tools than the prompt; requiring absolute paths removed a whole error class.
- Misreadings: it does not say agents are better by default, or that workflows are legacy.

## 20. Anthropic, Effective Context Engineering for AI Agents

- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents (Sep 2025). 25 min.
- Context engineering curates every token at inference (system prompt, tools, MCP, data, history), redone each turn. A superset of prompt engineering.
- Context rot: recall degrades as tokens grow, as a gradient, not a cliff. Aim for the smallest set of high-signal tokens.
- System prompt at the right altitude: neither brittle if-else rules nor vague guidance. Start minimal on the best model, add instructions from observed failures.
- Tools: token-efficient output, minimal overlap. "If a human engineer can't say which tool to use, the agent can't either." Few-shot: a few diverse canonical examples, not a list of edge cases.
- Just-in-time retrieval: hold identifiers (paths, queries, links), load via tools; metadata is signal; progressive disclosure. Claude Code is hybrid: CLAUDE.md up front, glob and grep for the rest.
- Long horizons:
  - Compaction: summarise near the limit and restart. Claude Code keeps decisions, open bugs, implementation details and the five most recent files. Tune the prompt on real traces, recall first.
  - Tool-result clearing: the lightest form.
  - Structured notes: a NOTES.md or todo list outside the window.
  - Subagents: clean windows, returning 1,000-2,000-token summaries.
- Pick compaction for long conversations, notes for milestone work, subagents for parallel research.
- Misreadings: it does not say never pre-retrieve. Bigger windows do not remove context pollution. It gives no rot threshold.

## 21. Model Context Protocol spec

- https://modelcontextprotocol.io/specification/2026-07-28/ (index at /llms.txt). Revisions: 2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25, 2026-07-28 (current as of 2026-12-20). Check for newer before answering.
- Roles: a host runs many clients, each 1:1 with a server over JSON-RPC. Servers should not see the whole conversation or other servers; the host enforces this, so restrict what it sends, including tool arguments.
- Server primitives: tools (model-controlled; `tools/list`, `tools/call`; input and output schemas; hosts SHOULD let a human deny calls), resources (application-controlled, URI-addressed), prompts (user-controlled templates). Client primitives: elicitation (form mode for structured data; URL mode for sensitive flows; credentials MUST NOT go through form mode), plus sampling and roots (now deprecated).
- Transports: stdio (local, credentials from env) and Streamable HTTP (one endpoint, each message a POST, response JSON or request-scoped SSE; validate Origin; bind localhost locally). HTTP+SSE is deprecated.
- Authorization (HTTP, optional): server is an OAuth 2.1 resource server publishing Protected Resource Metadata (RFC 9728); PKCE; RFC 8707 resource indicators; step-up scopes via `WWW-Authenticate`. Registration preference: Client ID Metadata Documents, then pre-registration; Dynamic Client Registration deprecated.

Changes by revision:
- 2025-06-18: JSON-RPC batching removed; structured tool output; elicitation; resource links; `MCP-Protocol-Version` header; servers as OAuth resource servers.
- 2025-11-25: URL-mode elicitation; tool calling inside sampling; Client ID Metadata Documents; experimental tasks; input validation errors returned as tool errors so models self-correct; JSON Schema 2020-12.
- 2026-07-28 (breaking): sessions, `Mcp-Session-Id` and the `initialize` handshake removed, so the protocol is stateless; each request carries version and capabilities; servers must implement the new `server/discover` (whether clients must call it first was not checked); Multi Round-Trip Requests replace server-initiated requests (server returns `resultType: "input_required"` with `inputRequests` and opaque `requestState`, client retries with `inputResponses`); tasks moved to an extension; `subscriptions/listen` replaces the GET stream; deterministic `tools/list` order (helps prompt caching); required `Mcp-Method` and `Mcp-Name` headers; SSE resumability removed.
- Deprecated in 2026-07-28 (12-month minimum window): roots, sampling, logging, HTTP+SSE, Dynamic Client Registration.

Use:
- New servers: Streamable HTTP, stateless, explicit server-minted handles for cross-call state, OAuth via resource metadata, least-privilege scopes.
- Don't build on sampling, roots or logging: pass paths as tool params, call model APIs directly, log to stderr or OpenTelemetry.
- Clients must handle both eras: older servers still use initialize and sessions.
- Unless the host filters or defers tools, every connected server's tool list lands in context, so tool bloat (source 20) applies.

Misreadings: MCP is not tools-only. It is no longer session-based. Human approval is a host SHOULD, not enforced on the wire. Most tutorials describe 2024-11-05 or 2025-03-26.

## Suggested order

Weng → ReAct → Building Effective Agents → Context Engineering → MCP changelog, then spec pages as reference.

## Not read

MCP resources, prompts, sampling, roots, stdio and security best-practices pages, and the tails of the authorization, tools and elicitation pages.
