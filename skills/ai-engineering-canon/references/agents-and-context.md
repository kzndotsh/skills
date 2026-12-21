# Agents, context engineering and MCP

Sources 17-21. Read 2026-12-20; second full-text pass the same day for Weng, Generative Agents (sections 1-4.3), the BEA banner and the MCP 2026-07-28 spec pages. `[unverified]` marks background knowledge not checked against the source.

## Contents
- 17. Weng, LLM Powered Autonomous Agents
- 18. ReAct
- 19. Anthropic, Building Effective Agents
- 20. Anthropic, Effective Context Engineering for AI Agents
- 21. Model Context Protocol spec
- Suggested order
- Not read

## 17. Weng, LLM Powered Autonomous Agents

- https://lilianweng.github.io/posts/2023-06-23-agent/ (Jun 2023, no later update note; page says 31 min). 45-60 min with the cited papers.
- Agent = LLM + planning (decomposition, reflection) + memory (short and long term) + tool use.
- Planning: chain-of-thought, Tree of Thoughts, LLM+P (hand off to a classical PDDL planner). Reflection: ReAct, Reflexion (hallucination, defined as repeated identical actions with the same observation, was more common than inefficient planning in AlfWorld; up to three stored reflections), Chain of Hindsight, Algorithm Distillation.
- Memory: short-term is the context window; long-term is an external vector store with approximate nearest-neighbour search (HNSW, FAISS, ScaNN).
- Tools: MRKL routing, Toolformer and TALM, HuggingGPT (plan, select model, execute, respond), API-Bank, ChatGPT plugins and OpenAI function calling. ChemCrow: LLM-judged scores rated GPT-4 and the tool agent about equal while expert humans strongly preferred the agent, so LLM self-evaluation misses domain errors.
- Generative Agents retrieval (checked in Park et al., arXiv 2304.03442 section 4.1; Weng only lists the three terms): score = recency + importance + relevance, each min-max scaled to [0,1], all weights 1. Recency is exponential decay 0.995 per game hour since last access; importance is an LLM 1-10 poignancy rating given at creation; relevance is embedding cosine similarity to the query. Reflections fire when summed importance of recent events passes 150 (about 2-3 a day). 25 agents in Smallville. Reusable pattern.
- Challenges named: finite context, long-horizon planning and error recovery, unreliable natural-language interfaces.
- Use for vocabulary only. The post already names function calling and plugins, but predates MCP, long-context models and reasoning models, and its challenges (agent demos are mostly output parsing) have shifted. The Challenges section: finite context, long-term planning and error recovery, unreliable natural-language interfaces.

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

- https://www.anthropic.com/engineering/building-effective-agents (Dec 2024). Published 19 Dec 2024. The live page carries a note that much of the tooling landscape has changed since then and points to Claude Managed Agents; its framework list now names the Claude Agent SDK and AWS Strands alongside Rivet and Vellum. 20-30 min.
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
- Server primitives and who controls them:
  - Tools: model-controlled. `tools/list`, `tools/call`; `inputSchema` (JSON Schema 2020-12 by default), optional `outputSchema` plus `structuredContent` (also echo it as text for old clients). Names 1-128 chars of `A-Za-z0-9_-.`; aggregators SHOULD disambiguate collisions themselves (e.g. a server prefix). Tool annotations are untrusted unless the server is trusted. Two error kinds: JSON-RPC errors for unknown tool or malformed request, and `isError: true` results for execution and validation failures, which clients SHOULD show the model so it can retry. Hosts SHOULD keep a human able to deny calls; servers MUST validate inputs, rate limit and sanitise output.
  - Resources: application-controlled, URI-addressed (`resources/list`, `read`, templates, annotations audience/priority). Not found is `-32602` (accept legacy `-32002`); an empty `contents` array for a missing resource is forbidden. Use `https://` URIs only if the client can fetch them itself. Servers MUST validate URIs and block path traversal.
  - Prompts: user-controlled templates (`prompts/list`, `prompts/get`), typically slash commands.
  - All three lists MUST NOT vary per connection or as a side effect of other calls, but MAY vary with the authorization on the request. Lists are cacheable (`ttlMs`, `cacheScope`); servers SHOULD keep `tools/list` order deterministic so client caches and LLM prompt caches hit. Changes arrive only on a `subscriptions/listen` stream the client opened.
- Client primitives: elicitation (form mode: flat object of strings, numbers, booleans, enums, multi-select arrays only; URL mode: out-of-band, for secrets and third-party OAuth; three outcomes accept, decline, cancel; servers MUST NOT request passwords, keys or tokens in form mode, and URL-mode URLs MUST NOT carry PII or be pre-authenticated; clients MUST show the full URL, get consent, not prefetch, and open it where the client and model cannot see the content; the server MUST confirm the user completing the flow is the user who was asked, to stop a phishing account takeover). Sampling (server asks the client's model for a completion, may include a scoped `tools` array; human in the loop SHOULD; `includeContext` thisServer/allServers deprecated) and roots (`file://` directories; informational guidance, not access control). Sampling and roots are deprecated.
- All server-to-client interaction is now a Multi Round-Trip Request: a result of type `input_required` carries `inputRequests` (elicitation, sampling or roots) plus opaque `requestState`; the client retries the same call with a new JSON-RPC id, `inputResponses` and the state. Servers MUST NOT send their own JSON-RPC requests on stdout or on an SSE stream.
- Transports: protocol semantics are identical on each.
  - stdio: client launches a subprocess; newline-delimited JSON-RPC with no embedded newlines; nothing but MCP messages on stdout; logs to stderr (not an error signal); cancel with `notifications/cancelled`; shutdown by closing stdin, then SIGTERM, then SIGKILL; client SHOULD restart a crashed server and retry, since calls are stateless.
  - Streamable HTTP: one endpoint; every message is its own POST with `Accept: application/json, text/event-stream`; notifications get 202; each request is answered by a JSON object or a request-scoped SSE stream (send `X-Accel-Buffering: no`); closing the stream cancels the request; no GET stream, no `Last-Event-ID` resumption, no `Mcp-Session-Id`. Required headers `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` for tools/call, resources/read, prompts/get (Base64 sentinel `=?base64?...?=` when not header-safe); servers reject header/body mismatches with 400 and `-32020 HeaderMismatch`, unsupported versions with 400 `UnsupportedProtocolVersionError`, unknown methods with 404 and `-32601`. A tool parameter annotated `x-mcp-header` is mirrored to `Mcp-Param-<name>` so gateways can route on it (primitives only; never mark secrets). Validate `Origin` (403), bind to localhost locally, authenticate.
  - HTTP+SSE (2024-11-05) is deprecated; older servers answer GET/DELETE and sessions differently, so a 2026-only server SHOULD return 405 to GET and DELETE and ignore `Mcp-Session-Id`. Custom transports must keep the JSON-RPC and per-request metadata model; byte-stream ones should reuse stdio framing.
- Authorization (HTTP only; optional): stdio SHOULD NOT use it and takes credentials from the environment. Server = OAuth 2.1 resource server publishing Protected Resource Metadata (RFC 9728, MUST); client discovers the authorization server through it and must support both RFC 8414 and OIDC discovery. Client registration order: Client ID Metadata Documents (SHOULD), pre-registration, Dynamic Client Registration (deprecated, MAY). Clients use PKCE, send the RFC 8707 `resource` parameter in both the authorization and token requests, record the issuer and validate `iss` (RFC 9207) before redeeming a code. Tokens go in `Authorization: Bearer` on every request, never in the query string; servers MUST check audience and MUST NOT accept or forward tokens issued for anything else. 401 for missing or invalid tokens, 403 `insufficient_scope` with a `scope` challenge for step-up; clients re-authorise with the union of old and new scopes and retry only a few times. Servers should put all scopes for the operation in one challenge and start with a minimal scope set (do not publish every scope in `scopes_supported`).
- Security best practices page (attacks): confused deputy in OAuth proxies (per-client consent before the third-party redirect, exact `redirect_uri` match, state set only after consent, `__Host-` cookies); token passthrough (forbidden); SSRF in OAuth discovery (HTTPS, block private, loopback and link-local ranges including 169.254.169.254, validate each redirect hop, egress proxy, pin DNS; authorization servers fetching Client ID Metadata Documents have the same exposure); state handle hijacking (holding a handle is not authentication; mint unguessable handles and bind them server-side to the verified user); local server compromise (show the exact command before one-click install, sandbox, prefer stdio or a socket with a token); malicious authorization URLs (allow only http/https, never open URLs through a shell); stdio proxy escalation; mix-up attacks (PKCE alone does not stop them); localhost redirect impersonation; scope minimisation.

Changes by revision:
- 2025-06-18: JSON-RPC batching removed; structured tool output; elicitation; resource links; `MCP-Protocol-Version` header; servers as OAuth resource servers.
- 2025-11-25: URL-mode elicitation; tool calling inside sampling; Client ID Metadata Documents; experimental tasks; input validation errors returned as tool errors so models self-correct; JSON Schema 2020-12.
- 2026-07-28 (breaking): sessions, `Mcp-Session-Id` and the `initialize` handshake removed, so the protocol is stateless; each request carries version and capabilities; servers must implement the new `server/discover` (clients SHOULD probe it before anything else, even modern-only ones, and fall back to `initialize` on a non-modern error or timeout; do not key the fallback to one error code); Multi Round-Trip Requests (SEP-2322) replace server-initiated requests (server returns `resultType: "input_required"` with `inputRequests` and opaque `requestState`, client retries with `inputResponses`); tasks moved to an extension; `subscriptions/listen` replaces the GET stream; deterministic `tools/list` order (helps prompt caching); required `Mcp-Method` and `Mcp-Name` headers; SSE resumability removed.
- Deprecated in 2026-07-28 (12-month minimum window): roots, sampling, logging, HTTP+SSE, Dynamic Client Registration.

Use:
- New servers: Streamable HTTP, stateless, explicit server-minted handles for cross-call state, OAuth via resource metadata, least-privilege scopes.
- Don't build on sampling, roots or logging: pass paths as tool params, call model APIs directly, log to stderr or OpenTelemetry.
- Clients must handle both eras: older servers still use initialize and sessions. Stateful tools (carts, browser contexts) use explicit handles that the model carries forward; state the handle's lifetime in the creating tool's description and return an expiry error the model can recover from.
- Unless the host filters or defers tools, every connected server's tool list lands in context, so tool bloat (source 20) applies.

Misreadings: MCP is not tools-only. It is no longer session-based. Human approval is a host SHOULD, not enforced on the wire. Roots are not a sandbox. `x-mcp-header` and tool annotations are hints, not trust. Elicitation is not the way to authorise the client to the server (that is the authorization spec). Most tutorials describe 2024-11-05 or 2025-03-26.

## Suggested order

Weng → ReAct → Building Effective Agents → Context Engineering → MCP changelog, then spec pages as reference.

## Not read

Only the 2026-07-28 revision was read in full (resources, prompts, tools, sampling to its tool-loop example, roots, stdio, Streamable HTTP to its backward-compatibility section, security best practices, authorization, elicitation). Not read: the tail of the sampling page and of the Streamable HTTP legacy-compatibility notes, the Versioning compatibility matrix, the linked Authorization subpages (discovery, registration, security considerations) and the older revisions' pages. Spec claims about earlier revisions come from the changelog only.
