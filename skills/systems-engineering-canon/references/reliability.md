# Reliability: chaos engineering, SRE error budgets, Cloudflare postmortems

Sources 1-3. Read 2026-12-20. `[unverified]` marks claims not seen in a fetched source.

## Contents
- 1. Netflix: Simian Army, Chaos Monkey, Principles of Chaos
- 2. Google SRE: risk, SLOs, error budgets
- 3. Cloudflare postmortems
- How the three fit together
- Not read

## 1. Netflix: Simian Army, Chaos Monkey, Principles of Chaos

- "The Netflix Simian Army" (Izrailevsky, Tseitlin, 19 Jul 2011): https://netflixtechblog.com/the-netflix-simian-army-16e57fbab116
- "Chaos Monkey Released Into The Wild" (Bennett, Tseitlin, 30 Jul 2012; read via reposts, original URL did not load).
- https://github.com/Netflix/chaosmonkey README; https://principlesofchaos.org/ (last updated Mar 2019).

Core ideas:
- Redundancy you never exercise is a guess. Test that you actually survive "once in a blue moon" failures, like checking the spare tyre is inflated.
- Chaos Monkey randomly terminates production instances during business hours with engineers watching, so a 3 a.m. Sunday failure goes unnoticed.
- Simian Army (2011): Latency Monkey (injects delay; huge delay simulates a dead dependency), Conformity Monkey (kills instances that break best practice), Doctor Monkey (removes unhealthy instances), Janitor Monkey (deletes unused resources), Security Monkey (bad security groups, expiring certs), 10-18 Monkey (localisation config), Chaos Gorilla (loss of a whole availability zone). Chaos Kong (region) is not in the post `[unverified]`.
- 2012 release: one random instance per auto-scaling group; default weekdays 9am-3pm; probability 1.0 = one kill per group per day, 0.2 ≈ one a week. Over 65,000 instances terminated in its first year. Opt-out at Netflix, opt-in for others.
- Today: requires Spinnaker; works on AWS, GCE and Kubernetes.
- Principles of Chaos: define steady state as a measurable output (throughput, errors, latency percentiles); hypothesise it holds in control and experiment groups; inject real-world events (crashes, disk loss, network cuts, traffic spikes); try to disprove. Run in production, automate, minimise blast radius.
- Targets: bad fallbacks, retry storms from poor timeouts, downstream overload, cascades from single points of failure.

Checklist:
- One steady-state metric, a control group, an abort condition, a named watcher.
- Prerequisites: auto-replacing groups, health-checked load balancers, no hand-patched machines.
- Start with one instance in a redundant group during staffed hours; widen only once boring.
- Log every injection so an outage can be tied to it; keep a per-service probability dial.

Misreadings: chaos engineering is not random breakage; it needs a hypothesis and contained blast radius. Chaos Monkey only tests single-instance loss. ChAP and FIT were not in the fetched sources `[unverified]`.

## 2. Google SRE: risk, SLOs, error budgets

- SRE book ch. 3 "Embracing Risk" and ch. 4 "Service Level Objectives": https://sre.google/sre-book/embracing-risk/, https://sre.google/sre-book/service-level-objectives/
- Workbook "Implementing SLOs" and Appendix B "Example Error Budget Policy" (Thurgood, 2018): https://sre.google/workbook/implementing-slos/, https://sre.google/workbook/error-budget-policy/

Core ideas:
- 100% is the wrong target. Users on a 99% reliable phone can't tell 99.99% from 99.999%. Each extra nine can cost 100× the last, in machines and in features not built. Be reliable enough and no more.
- SLI = a measure; SLO = a target for it; SLA = a contract with consequences ("if there is no explicit consequence, it's almost certainly an SLO").
- 99.99% a year = 52.56 minutes of downtime. For global services Google measures request success rate: 2.5M requests/day at 99.99% allows 250 errors.
- Error budget = 1 − SLO. Product sets the SLO, a neutral monitor measures it, remaining budget gates releases. Developers become self-policing. Only works if SRE can really stop launches.
- Workbook: SLI = good events / total events. 99.9% over 3M requests in four weeks = 3,000 errors of budget; a 1,500-error outage spends half. Separate the SLI specification (what users care about) from its implementation (logs, load balancer, probes, client telemetry). Five or fewer SLI types; several latency grades (e.g. 90% < 100 ms, 99% < 400 ms). Request services: availability, latency, quality. Pipelines: freshness, correctness, coverage. Storage: durability.
- Choosing SLOs: don't copy current performance; keep it simple; as few as possible; start loose and tighten; percentiles not means; internal SLO tighter than the published one.
- Don't overachieve: global Chubby was so reliable that teams took hard dependencies, so SRE now stages planned outages in quarters with no real failure.
- Example policy: over budget for four weeks → halt all changes except P0 and security fixes. Must work on reliability if your bug or process caused it; may keep shipping if the cause was a company-wide network issue, another team, or out-of-scope traffic like load tests. One incident over 20% of the four-week budget → postmortem with at least one P0 action. Escalate disagreements to the CTO. "Changes ... roughly 70% of our outages."
- Cost framing: going from 99.9% to 99.99% on $1M revenue is worth $900; ISP background error rates (0.01-1%) put a floor under useful nines.

Checklist:
- One service, its users and critical journeys; 2-5 SLIs as ratios from data you already have.
- First SLO below 100% and below what you barely hit; fix the window (28 days or a quarter).
- An owner empowered to trade velocity for reliability; a one-page budget policy saying what happens at 0%, what is excluded, who escalates; revisit yearly.
- Alert on budget burn rather than every symptom (burn-rate alerting is in a Workbook chapter not read `[unverified]`).

Misreadings: SLO is not SLA; more nines is not better; an error budget is not licence to be careless and the policy says it is not punishment; averages hide tails; a freeze only works if leadership honours it.

## 3. Cloudflare postmortems

All on https://blog.cloudflare.com/. Times UTC.

**2 Jul 2019, WAF regex** (John Graham-Cumming): https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/
- 502s globally for about 27 minutes; about 80% of traffic lost. First global outage in six years.
- A new WAF rule's regex (`.*(?:.*=.*)`) backtracked catastrophically and pinned every CPU. The Lua WAF used PCRE with no runaway protection.
- 13:42 auto-deployed; 13:45 first page; 14:07 global WAF kill; 14:09 recovered; 14:52 re-enabled after testing.
- Eleven contributing factors, including: a CPU safeguard removed by mistake in a refactor; tests didn't measure CPU; WAF rules skipped staged rollout (DOG, PIG, Canary PoPs) to respond fast to threats, via Quicksilver (global push, p99 2.29 s); rollback needed two full builds; internal tools and dashboard sat behind the broken edge; some SREs' credentials had expired.
- Fixes: restore CPU protection, profile every rule, move to RE2 or Rust regex, staged WAF rollouts with an emergency path, take the dashboard off the edge, automate the status page.
- "Getting to a single root cause, while satisfying, may obscure the reality."

**21 Jun 2022, BGP policy** (Strickx, Hartman): https://blog.cloudflare.com/cloudflare-outage-on-june-21-2022/
- 19 data centres on the new Multi-Colo PoP design: 4% of the network, 50% of requests. 06:27 to 07:42.
- Reordered terms put `REJECT-THE-REST` before the site-local advertise terms, withdrawing prefixes. Load balancing then sent full load to small clusters.
- The change had dry runs, review and a staged rollout, but steps weren't small enough and the critical sites came last. Reverts trampled each other.
- Fixes: site-type-specific procedures, policy design where order can't silently break, automated commit-confirm rollback.

**18 Nov 2025, Bot Management file** (Matthew Prince): https://blog.cloudflare.com/18-november-2025-outage/
- Worst outage since 2019; core CDN 5xx, plus Turnstile, Workers KV, Access and dashboard login. Main impact 11:28 to 14:30; all clear 17:06.
- A ClickHouse permissions change exposed extra table metadata; a query on `system.columns` lacked a database filter, so the generated feature file doubled. The module preallocates for 200 features (normal about 60); the Rust proxy hit the limit and panicked on an `unwrap`. The old proxy instead scored all traffic as bots.
- The file regenerated every five minutes from a partly updated cluster, so good and bad files alternated and the team suspected a DDoS; the external status page failing at the same time added to the confusion.
- Fixes: treat internally generated config like untrusted input, more global kill switches, stop crash reporting from exhausting resources, review failure modes of every proxy module.

**Later incidents** (search excerpts only):
- 5 Dec 2025: about 25 minutes, about 28% of HTTP traffic. A WAF change went out gradually, but a second change used the instant global config path; a kill switch had never been applied to an "execute" rule, exposing a years-old nil-index bug in the Lua proxy. The Rust proxy didn't have it.
- 22 Jan 2026: 25-minute IPv6 route leak from Miami; a router policy term matched internal routes and exported them.
- 20 Feb 2026: 6 h 7 min. A cleanup task sent `pending_delete` with no value, the API read it as "all", and about 1,100 of 4,306 customer IP prefixes were withdrawn. It came from automating a manual task during the Fail Small work.

**"Code Orange: Fail Small"** (19 Dec 2025; completion post 1 May 2026, first parts read): roll out all config like software with health-mediated deployment and auto-rollback; review failure modes of every traffic-handling system; remove circular dependencies from break-glass paths. Delivered: "Snapstone" config packages with progressive rollout; "fail stale" to last known good, else fail open or closed by case; free-tier cohorts first; backup authorisation for 18 key services; a 200-person break-glass drill on 7 Apr 2026.

Recurring patterns:
1. Config is code: most triggers were config, data or policy changes that skipped release gates. Instant global propagation is both feature and blast radius.
2. Gates existed but were skipped or too coarse.
3. Latent bugs in rarely used paths: unchecked size limits, never-used kill-switch paths, missing filters, empty values read as "all".
4. Crashing on bad internal input instead of keeping last known good.
5. Slow diagnosis: "is it an attack?" in 2019 and 2025.
6. Circular dependencies: internal tools, dashboard and break-glass ran on the broken system.
7. Recovery side effects: retry storms, reverts colliding.

How they write them: published within hours to days, by named senior authors, UTC timelines and impact tables, an explicit "not an attack", code and diffs, a numbered contributing-factor list, dated remediations, a plain apology. They blame systems and processes, not people; whether they call it "blameless" was not seen `[unverified]`.

Checklist:
- Same canary, health-gated, auto-rollback path for config, flags and generated data as for code; a rate-limited, rehearsed emergency path.
- Validate shape and size of internally generated files; fail stale.
- Kill switch per module; test the kill switch for every rule type.
- Performance tests for rules and regexes; linear-time regex engines for untrusted or fast-changing patterns.
- Fast rollback (minutes, not two builds); commit-confirm for network config.
- Drill break-glass with primary auth down; keep the status page off your own stack.

Misreadings: "a regex caused it" (eleven factors did); "Rust would have prevented Nov 2025" (the panic was an `unwrap` on bad input; validation and rollout are the lesson, though Rust did avoid the Dec 2025 bug).

## How the three fit together

Define an SLO and budget (SRE) → prove the redundancy it assumes (chaos) → contain the blast radius of change, including config (Cloudflare) → learn in public with fast, factual postmortems. All three say most big outages are change-induced.

## Not read

Netflix 2012 original page (reposts used); ChAP, FIT, Chaos Kong; SRE ch. 4 final section and Workbook alerting chapters; Cloudflare Dec 2025, Jan 2026 and Feb 2026 posts in full; Fail Small posts past the first part.
