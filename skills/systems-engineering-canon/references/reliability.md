# Reliability: chaos engineering, SRE error budgets, Cloudflare postmortems

Sources 1-3. Read 2026-12-20; gaps re-read in full 2026-12-20.

## Contents
- 1. Netflix: Simian Army, Chaos Monkey, Principles of Chaos
- 2. Google SRE: risk, SLOs, error budgets
- 3. Cloudflare postmortems
- How the three fit together
- Not read (short list at end)

## 1. Netflix: Simian Army, Chaos Monkey, Principles of Chaos

- "The Netflix Simian Army" (Izrailevsky, Tseitlin, 19 Jul 2011): https://netflixtechblog.com/the-netflix-simian-army-16e57fbab116
- "Chaos Monkey Released Into The Wild" (Bennett, Tseitlin, 30 Jul 2012; original http://techblog.netflix.com/2012/07/chaos-monkey-released-into-wild.html no longer serves the post; read the quoted text via a repost, greenm3.com, which stops after the Simian Army list).
- Later Netflix posts, read in full: "FIT: Failure Injection Testing" (Andrus, Gopalani, Schmaus, 23 Oct 2014, https://netflixtechblog.com/fit-failure-injection-testing-35d8e2a9bb2); "Chaos Engineering Upgraded" (Chaos Kong, 25 Sep 2015, https://netflixtechblog.com/chaos-engineering-upgraded-878d341f15fa); "ChAP: Chaos Automation Platform" (26 Jul 2017, https://netflixtechblog.com/chap-chaos-automation-platform-53e6d528371f).
- https://github.com/Netflix/chaosmonkey README; https://principlesofchaos.org/ (last updated Mar 2019).

Core ideas:
- Redundancy you never exercise is a guess. Test that you actually survive "once in a blue moon" failures, like checking the spare tyre is inflated.
- Chaos Monkey randomly terminates production instances during business hours with engineers watching, so a 3 a.m. Sunday failure goes unnoticed.
- Simian Army (2011): Latency Monkey (injects delay; huge delay simulates a dead dependency), Conformity Monkey (kills instances that break best practice), Doctor Monkey (removes unhealthy instances), Janitor Monkey (deletes unused resources), Security Monkey (bad security groups, expiring certs), 10-18 Monkey (localisation config), Chaos Gorilla (loss of a whole availability zone). Chaos Kong (region) is confirmed not in the 2011 post; it appears in 2015.
- 2012 release: Chaos Monkey seeks out Auto Scaling Groups and terminates instances per group; the schedule is configurable, default non-holiday weekdays 9am-3pm so engineers are alert; the post says the design can work with other clouds or groupings. Per the README: one random instance per group; probability 1.0 = one kill per group per day, 0.2 ≈ one a week. Over 65,000 instances terminated in its first year. Opt-out at Netflix, opt-in for others.
- Today: requires Spinnaker; works on AWS, GCE and Kubernetes.
- Principles of Chaos: define steady state as a measurable output (throughput, errors, latency percentiles); hypothesise it holds in control and experiment groups; inject real-world events (crashes, disk loss, network cuts, traffic spikes); try to disprove. Run in production, automate, minimise blast radius.
- Chaos Kong (Sep 2015): simulates loss of a whole AWS region (footnote: it only simulates; AWS cannot switch off a region). Netflix credits regular exercises for sidestepping the 20 Sep 2015 DynamoDB US-EAST-1 failure with only a brief blip. Judged by the aggregate play-start metric staying smooth while traffic evacuates one region. Later: region failover took about 50 minutes, Project Nimble (2018) got it to 8.
- FIT (2014): built because Latency Monkey hit every caller, wanted or not ("has bitten our developers"). Zuul decorates matching requests with a failure context; injection points sit in Hystrix, Ribbon, EVCache and Astyanax. Scope widens deliberately: one test account or device, then a small percent of production, then dial to 100%. Scenarios = sets of injection points; "critical services" scenario = minimum set needed to stream. Device automation runs it continuously.
- ChAP (2017) fixes FIT's weakness: FIT effects are diluted in whole-system metrics, so experiments had to be big. ChAP clones control and experiment clusters of one service, routes a small slice of traffic to each, and compares KPIs only for those users. Example: 0.5% of users on a 200-instance service = one instance each. "Concentrated" experiments (100% of the slice's calls to a dependency fail) expose thread-pool exhaustion, costly fallbacks, logging lock contention and retry storms that "diffuse" experiments absorb as headroom. A circuit breaker aborts when an error budget is exceeded; runs continuously via Spinnaker. Found mistuned retries, CPU-heavy fallbacks, circuit-breaker/load-balancer interactions.
- Example experiment (2015): steady state = video starts per second; hypothesis no impact when Subscriber's cache is slow; add 30 ms latency to 20% then 50% of traffic; at 50% it did deviate, leading to a smaller upstream thread pool.
- Targets: bad fallbacks, retry storms from poor timeouts, downstream overload, cascades from single points of failure.

Checklist:
- One steady-state metric, a control group, an abort condition, a named watcher.
- Prerequisites: auto-replacing groups, health-checked load balancers, no hand-patched machines.
- Start with one instance in a redundant group during staffed hours; widen only once boring.
- Log every injection so an outage can be tied to it; keep a per-service probability dial.

Misreadings: chaos engineering is not random breakage; it needs a hypothesis and contained blast radius. Chaos Monkey only tests single-instance loss; FIT and ChAP cover service-level faults, Chaos Kong regions. Whole-system metrics hide small effects, hence ChAP.

## 2. Google SRE: risk, SLOs, error budgets

- SRE book ch. 3 "Embracing Risk" and ch. 4 "Service Level Objectives": https://sre.google/sre-book/embracing-risk/, https://sre.google/sre-book/service-level-objectives/
- Workbook ch. 5 "Alerting on SLOs" (Thurgood et al., https://sre.google/workbook/alerting-on-slos/), read in full
- Workbook "Implementing SLOs" and Appendix B "Example Error Budget Policy" (Thurgood, 2018): https://sre.google/workbook/implementing-slos/, https://sre.google/workbook/error-budget-policy/

Core ideas:
- 100% is the wrong target. Users on a 99% reliable phone can't tell 99.99% from 99.999%. Each extra nine can cost 100× the last, in machines and in features not built. Be reliable enough and no more.
- SLI = a measure; SLO = a target for it; SLA = a contract with consequences ("if there is no explicit consequence, it's almost certainly an SLO").
- 99.99% a year = 52.56 minutes of downtime. For global services Google measures request success rate: 2.5M requests/day at 99.99% allows 250 errors.
- Error budget = 1 − SLO. Product sets the SLO, a neutral monitor measures it, remaining budget gates releases. Developers become self-policing. Only works if SRE can really stop launches.
- Workbook: SLI = good events / total events. 99.9% over 3M requests in four weeks = 3,000 errors of budget; a 1,500-error outage spends half. Separate the SLI specification (what users care about) from its implementation (logs, load balancer, probes, client telemetry). Five or fewer SLI types; several latency grades (e.g. 90% < 100 ms, 99% < 400 ms). Request services: availability, latency, quality. Pipelines: freshness, correctness, coverage. Storage: durability.
- SLO wording (ch. 4): state the measurement and validity ("99% of Get RPCs < 100 ms"); several targets for the shape of the curve (90% < 1 ms, 99% < 10 ms, 99.9% < 100 ms); separate objectives for throughput vs latency clients; "an error budget is just an SLO for meeting other SLOs"; control loop = measure SLIs, compare to SLO, decide, act. Standardise SLI templates (aggregation interval, region, frequency, which requests, where measured, time to last byte).
- "Agreements in practice" (ch. 4 end): business and legal pick SLA consequences; SRE advises on how hard the SLOs inside are to meet; be conservative in what you advertise, since a broad constituency makes an SLA hard to change. Footnote: people who say "SLA violation" almost always mean a missed SLO; a real one "might trigger a court case".
- Choosing SLOs: don't copy current performance; keep it simple; as few as possible; start loose and tighten; percentiles not means; internal SLO tighter than the published one.
- Don't overachieve: global Chubby was so reliable that teams took hard dependencies, so SRE now stages planned outages in quarters with no real failure.
- Example policy: over budget for four weeks → halt all changes except P0 and security fixes. Must work on reliability if your bug or process caused it; may keep shipping if the cause was a company-wide network issue, another team, or out-of-scope traffic like load tests. One incident over 20% of the four-week budget → postmortem with at least one P0 action. Escalate disagreements to the CTO. "Changes ... roughly 70% of our outages."
- Cost framing: going from 99.9% to 99.99% on $1M revenue is worth $900; ISP background error rates (0.01-1%) put a floor under useful nines.

Checklist:
- One service, its users and critical journeys; 2-5 SLIs as ratios from data you already have.
- First SLO below 100% and below what you barely hit; fix the window (28 days or a quarter).
- An owner empowered to trade velocity for reliability; a one-page budget policy saying what happens at 0%, what is excluded, who escalates; revisit yearly.
- Alert on budget burn rather than every symptom. Workbook ch. 5 walks six rules by precision, recall, detection time, reset time. Burn rate 1 = budget gone exactly at window end (99.9%/30 d: 0.1% errors); 10 = 3 days; 1,000 = 43 min. Rejected: error rate over a short window (low precision, up to 144 pointless alerts a day), long window (36 h reset), `for:` duration (a 100% outage waits an hour; 5-minute 100% spikes every 10 minutes never fire though they burn 35%). Recommended: multiwindow, multi-burn-rate, short window = 1/12 of long. For 99.9%: page at 14.4x over 1 h and 5 min (2% budget), page at 6x over 6 h and 30 min (5%), ticket at 1x over 3 d and 6 h (10%). Needs alert suppression so one event doesn't fire three.
- Low traffic: 10 req/h with one failure = 1,000x burn. Options: synthetic traffic, merge services sharing a failure domain, client retries with backoff and jitter, lower SLO or longer window. Extremes: 90% SLO can never trip a 2%-in-1 h page; 99.999% is gone in 26 s, so defend it with canaries (1% rollout = 43 min). Avoid per-service tuning; bucket request classes (e.g. CRITICAL 99.99%, HIGH_FAST 99.9%, LOW 99%, NO_SLO).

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
- Worst outage since 2019; core CDN 5xx, plus Turnstile, Workers KV, Access and dashboard login. Failing from 11:20 (impact 11:28); main fix 14:30; all clear 17:06.
- A ClickHouse permissions change exposed extra table metadata; a query on `system.columns` lacked a database filter, so the generated feature file doubled. The module preallocates for 200 features (normal about 60); the Rust proxy hit the limit and panicked on an `unwrap`. The old proxy instead gave every request a bot score of zero.
- The file regenerated every five minutes from a partly updated cluster, so good and bad files alternated and the team suspected a DDoS; the external status page failing at the same time added to the confusion.
- Fixes: treat internally generated config like untrusted input, more global kill switches, stop crash reporting from exhausting resources, review failure modes of every proxy module.

**Later incidents** (all read in full):
- 5 Dec 2025 (Knecht; https://blog.cloudflare.com/5-december-2025-outage/): 08:47 to 09:12, about 25 minutes, about 28% of HTTP traffic (customers on the old FL1 proxy with the Managed Ruleset; not China). Trigger: widening the WAF body buffer 128 KB to 1 MB for the React Server Components CVE-2025-55182 (gradual rollout), then a second change disabling an internal WAF test tool via the global config system (no gradual rollout, propagates in seconds). The killswitch had never been applied to an `execute` rule; skipped evaluation left `rule_result.execute` nil: `attempt to index field 'execute' (a nil value)`. Bug "existed undetected for many years"; FL2 (Rust) was unaffected. Post admits the Nov fixes were not yet deployed and froze all network changes.
- 22 Jan 2026 (Herdes, Strickx; https://blog.cloudflare.com/route-leak-incident-january-22-2026/): IPv6 only, 20:25 to 20:50 UTC (25 min). A change removing Bogota (BOG04) prefix lists from Miami policy left a term `from route-type internal ... accept`, which in JunOS matches iBGP routes too, so peer and provider routes were re-exported (RFC 7908 type 3/4 leaks; e.g. Meta's prefixes sent to Lumen). Congested Miami-Atlanta backbone; about 12 Gbps of non-customer traffic discarded at peak. Similar to a 2020 incident. Fixes: BGP-community guards rejecting peer/provider routes on export, policy evaluation in CI/CD for empty or erroneous terms, RFC 9234 roles/OTC, ASPA.
- 20 Feb 2026 (Tuber, Trumic; https://blog.cloudflare.com/cloudflare-outage-february-20-2026/): 17:48 to 23:03, 6 h 7 min total. A cleanup sub-task queried `/v1/prefixes?pending_delete` with no value; the server tests `!= ""`, so it returned all BYOIP prefixes and the task started deleting them and their service bindings. 1,100 of 6,500 prefixes on the sampled peer (25% of the 4,306 BYOIP prefixes) withdrawn 17:56 to 18:46. Code merged 5 Feb, deployed 20 Feb. Staging mock data and tests covered the customer journey, not the task runner acting alone. Recovery slow because three states (withdrawn only; some bindings removed; all bindings removed) needed different fixes, the worst a global config push; no operational-state snapshots yet. Fixes: typed API schema, snapshots deployed health-mediated, circuit breaker on fast or broad withdrawals. Came from automating a manual task under Fail Small.
- 18 Nov 2025 detail (re-read in full): network began failing 11:20, bad change 11:05, impact from 11:28; the old FL proxy did not 5xx but gave every request bot score zero (false positives for bot-blocking rules); Workers KV and Access bypassed to old proxy 13:05; main fix 14:30 (stop generation, insert known-good file, restart proxy); dashboard login hit a retry backlog until about 15:30; debug and observability systems burned CPU on error enrichment, adding latency.
- Dec 2026 RPKI post (Herdes, de Kock, 18 Dec 2026; https://blog.cloudflare.com/bgp-during-rpki-outage/; read to about 60%): not a Cloudflare outage. On 18 Nov 2026 RIPE NCC published a trust anchor certificate visible about 15 minutes before its validity start; relying parties without RFC 10097 (Routinator) lost RIPE-covered validation. Lessons: RPKI-ROV must fail open (accept Valid and NotFound), deploy diverse validators, don't put RPKI state in transitive BGP communities (RFC 10102). Same theme: a root object with no failed-fetch rule.

**"Code Orange: Fail Small"** (plan 19 Dec 2025 https://blog.cloudflare.com/fail-small-resilience-plan/; completion 1 May 2026 https://blog.cloudflare.com/code-orange-fail-small-complete/; both read in full). Plan: 3 workstreams (controlled config rollouts; failure-mode review of every traffic-handling interface; break-glass and circular dependencies). Diagnosis: software ships through Health Mediated Deployment (employees, then increasing percent starting with free users, auto-revert) but config via Quicksilver reaches 90% of servers in seconds. Targets by end of Q1 2026: all production config under HMD. Completion: "Snapstone" bundles config into packages with progressive rollout, health monitoring, rollback; "fail stale" (last known good), else fail open or closed by case; Workers runtime segmented by customer cohort, free first; backup authorisation for 18 key services; 200+ person drill 7 Apr 2026; a mandatory "Codex" of RFC-derived rules enforced by AI code review (e.g. no `.unwrap()` outside tests; "validate that upstream dependencies are in an expected state"); more SLOs, a global changelog, and status updates at fixed 30 or 60 minute intervals. They say it finished the work "that would have avoided" the Nov and Dec 2025 outages, not that incidents are over; Feb 2026 shows new automation can still bypass the gates.

Recurring patterns:
1. Config is code: most triggers were config, data or policy changes that skipped release gates. Instant global propagation is both feature and blast radius.
2. Gates existed but were skipped or too coarse.
3. Latent bugs in rarely used paths: unchecked size limits, never-used kill-switch paths, missing filters, empty values read as "all", over-broad policy terms.
4. Crashing on bad internal input instead of keeping last known good.
5. Slow diagnosis: "is it an attack?" in 2019 and Nov 2025 (status page failure was a coincidence).
6. Circular dependencies: internal tools, dashboard and break-glass ran on the broken system.
7. Recovery side effects: retry storms, reverts colliding.

How they write them: published within hours to days, by named senior authors, UTC timelines and impact tables, an explicit "not an attack", code and diffs, a numbered contributing-factor list, dated remediations, a plain apology. They blame systems and processes, not people; none of the posts read (2019-2026) uses the word "blameless"; the Fail Small completion post says every team was asked "what could have been done better".

Checklist:
- Same canary, health-gated, auto-rollback path for config, flags and generated data as for code; a rate-limited, rehearsed emergency path.
- Validate shape and size of internally generated files; fail stale.
- Kill switch per module; test the kill switch for every rule type.
- Performance tests for rules and regexes; linear-time regex engines for untrusted or fast-changing patterns.
- Fast rollback (minutes, not two builds); commit-confirm for network config.
- Drill break-glass with primary auth down; keep the status page off your own stack.

Misreadings: "a regex caused it" (eleven factors did); "Rust would have prevented Nov 2025" (the panic was an `unwrap` on bad input; validation and rollout are the lesson, though Rust did avoid the Dec 2025 bug; Cloudflare itself says strong typing would have prevented that one).

## How the three fit together

Define an SLO and budget (SRE) → prove the redundancy it assumes (chaos) → contain the blast radius of change, including config (Cloudflare) → learn in public with fast, factual postmortems. All three say most big outages are change-induced.

## Not read

- Netflix 2012 original post: URL no longer serves it; only the quoted opening, Chaos Monkey section and Simian Army list (via repost) were seen. The README details (probability dial, opt-in) come from the GitHub README.
- SRE Workbook "Implementing SLOs" and Appendix B were not re-read (figures above are from the first pass).
- Cloudflare RPKI post (Dec 2026): about the first 60% read; the remainder is analysis of Valid-prefix churn.
- SRE book ch. 4 first ~14,000 characters (SLI definitions) not re-fetched; the remainder, including "Agreements in practice", was read.
