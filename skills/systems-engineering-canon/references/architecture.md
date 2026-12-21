# Architecture and simplicity: Shopify, WhatsApp, Zerodha, 37signals

Sources 8-11. Read 2026-12-20. `[unverified]` marks claims not seen in a fetched source.

## Contents
- 8. Shopify's modular monolith
- 9. WhatsApp: ~50 engineers, ~900M users
- 10. Zerodha's boring stack and Choose Boring Technology
- 11. 37signals leaving the cloud
- Before importing a lesson
- Not read

## 8. Shopify's modular monolith

Sources: "Deconstructing the Monolith" (Kirsten Westeinde, 21 Feb 2019); "Under Deconstruction: The State of Shopify's Monolith" (Philip Mueller, 16 Sep 2020); https://github.com/Shopify/packwerk; "A Packwerk Retrospective" (Gannon McGibbon, 7 Feb 2024, highlights only). All on https://shopify.engineering/.

- By 2016 the Rails monolith was fragile (a tax change silently altered shipping rates), slow to test and hard to learn. Over 1,000 developers (2019); 2.8M lines of Ruby and 500k commits (2020).
- Rejected microservices: many pipelines, no guaranteed data access, network latency and failures, painful cross-service refactors. Chose a **modular monolith**: one deployable, strictly enforced domain boundaries.
- Componentisation (from 2017): about 6,000 classes hand-labelled by domain in a spreadsheet, then moved in one script-generated pull request (GitHub lost file history; `git log --follow` still works).
- A CI tool built a call graph from Ruby tracepoints and scored each component on cross-boundary calls, associations and inheritance. Payoff: swapping a legacy tax engine.
- Fowler's Design Stamina Hypothesis: little architecture early; invest when velocity drops.
- 2020 lessons: it's largely a people problem; rigid interface patterns made developers "redefine their problem to fit the solution". Public interfaces without a simple dependency graph are "just an added layer of indirection". Fixes: layers (platform, supporting, frontend), dependency inversion via pub/sub, shrinking the central `Shop` model. Proposed metric: change locality (components touched per PR). An Architecture Guild of about 400 people.
- Rails Engines became the unit; Sorbet replaced a home-grown contract library; exceptions auto-route to component owners.
- Packwerk (2020): static analysis of constant references; avoids false positives and accepts false negatives; a todo file of known violations lets you block new ones (a ratchet).
- 2024 retrospective: privacy checks left the core gem in v3.0 (now `packwerk-extensions`); Shopify discussed dropping Packwerk; domain folders didn't match how code runs, so "can this package boot and test alone" became the real metric; isolating even a zero-dependency base package took months.
- Scale (Shopify posts, highlights): BFCM 2024 peaks of 284M edge requests/min, 80M app-server requests/min. The storefront renderer was split out because its workload is read-heavy and globally distributable.

Checklist: reorganise by domain and assign owners first; measure violations, then enforce; keep the dependency graph acyclic and layered; ratchet rather than demand zero; extract a service only for a distinct workload shape.

Non-transfer: Shopify had thousands of engineers and platform teams spending years on this. "Monoliths scale" isn't free.

## 9. WhatsApp: ~50 engineers, ~900M users

Sources: Cade Metz, "Why WhatsApp Only Needs 50 Engineers for Its 900M Users" (Wired, 15 Sep 2015); HighScalability write-ups of Rick Reed's 2012 and 2014 Erlang Factory talks (partly read; slides and transcript as excerpts).

- 35 engineers and 450M+ users at the $19B Facebook acquisition (2014); about 50 engineers and 900M users by Sept 2015.
- Reed (2014): about 10 Erlang engineers did all server development and ops; most others built clients. He says the "40 million users per engineer" figure is "not quite fair" because a separate team ran network and datacentre.
- Stack: Erlang on BEAM (with custom patches), FreeBSD, started from ejabberd and rewritten off XMPP; Mnesia; messages stored only until delivered.
- Connections per server: 200K at first, a lock-contention wall at about 425K, over 1M after fixes, 2M in 2012, a 2.8M peak. Method: 1-second stats, hardware counters, a lock-counting BEAM build, message-queue length as the main health alarm, mirrored production traffic, hot-loaded fixes. Synthetic load was judged of little use at that scale.
- 2014: about 465M monthly users; 19B messages in and 40B out per day; 147M peak concurrent connections; about 550 servers and 11,000+ cores; deliberately only about 1M connections per chat server for headroom.
- Code pushed most days and hot-loaded without restarts. Spare capacity for spikes (a football match added 35% at daily peak).
- Culture: almost no meetings, Erlang learned in week one, solve "just the problems that needed to be solved". Product minimalism: no ads, no games, phone number as identity, no server-side history.

Takeaways: a runtime that fits the problem, few product surfaces, measuring the real bottleneck, scaling up before out.

Non-transfer: store-and-forward messaging with little state is a very favourable workload. "50" excludes client breadth, support and the infrastructure underneath. Facebook later rewrote its own Erlang chat because Erlang was hard to integrate and staff for. 2014 hardware specifics are obsolete.

## 10. Zerodha's boring stack and Choose Boring Technology

Sources: Kailash Nadh on https://zerodha.tech/ ("Scaling with common sense", 14 Jun 2020; "Being future ready with common sense", 28 Jul 2021; stack page) and https://nadh.in/blog/fomo-yamo/ (2022); Dan McKinley, https://boringtechnology.club/ (first part read). There is no post titled "Being boring"; "Scaling with common sense" is the closest.

- Tech team of 30 (2020) to 31 (2021) while users tripled to 6M+ and trades reached 12M+/day. Mostly full-stack, no product managers, products owned by 2-4 developer micro-teams.
- Stack: Go for hot paths (one "ticker" binary serves hundreds of thousands of WebSocket clients), Python/Django for back office, Vue, Flutter, self-managed Postgres (hundreds of billions of rows), Redis as the hot cache, ClickHouse, Kafka/NATS, HAProxy/Nginx, self-hosted FOSS for mail, VPN/SSO, CRM and accounting. Hybrid of exchange-connected racks and AWS. Kubernetes adopted late, to standardise deploys, "not to attain performance".
- Principles: "boring > cool"; the database is almost always the bottleneck; an RDBMS "works, almost always"; fewer services and fewer synchronous hops on hot paths; pick tools for concrete reasons, not imagined future scale. Modularity is "commonly, incorrectly, conflated with microservices".
- Stable internal API specs let them swap systems and even produced their public API (Kite Connect).
- Self-hosted SSO and VPN (2017) met 2018 regulator cybersecurity rules on day one and let 1,000+ staff go remote overnight in 2020.
- Not static: they rewrote Python to Go, Angular to Vue, mobile three times; a contract-note pipeline went from 8 hours to 1.5M PDFs in about 25 minutes.
- Nadh's questions before adopting anything: why, why not, what for.
- McKinley: each company gets about three **innovation tokens**. New tech has more unknown unknowns; "boring" means well-understood failure modes, not good. The combination matters: each added technology has a cost across the stack.

Takeaways: spend innovation tokens only where the business differs. Default to Postgres, one language per tier, Redis, known proxies. Exhaust schema, indexes and query plans before adding a datastore. Write stable internal API contracts.

Non-transfer: Zerodha's workload is time-boxed (market hours, most writes at end of day), which makes vertical scaling and batch work cheap. Regulated, revenue-rich per user, and "30" sits in a ~1,200-person company. Nadh himself warns comparisons across organisations are meaningless.

## 11. 37signals leaving the cloud

Sources: DHH on https://world.hey.com/dhh/ ("Why we're leaving the cloud", 19 Oct 2022; "We stand to save $7m over five years", 21 Feb 2023; "Our cloud exit savings will now top ten million over five years", 17 Oct 2024; S3 exit posts 2025, partly highlights); https://dev.37signals.com/ posts (highlights); critiques (highlights).

- Thesis: renting computers is "mostly a bad deal for medium-sized companies with stable growth". Cloud fits the extremes: tiny apps, or wildly irregular load (HEY got 300,000 signups in 3 weeks against 30,000 forecast for 6 months).
- 2022 spend $3.2M: just under $1M on about 8 PB of S3, about $2.3M on the rest.
- Plan: about $600k of Dell hardware, existing colo racks at about $60k/month, 5-year amortisation; about $840k/yr against $2.3M; "$7M over five years" with the same ops team.
- Bought: 20 Dell R7625 servers (dual 48-core EPYC), about 4,000 vCPUs, 7,680 GB RAM, 384 TB NVMe, about $700k total. Two sites (Chicago, Ashburn); the colo provider racks hardware. They had rented colo space since 2010.
- Tooling: after a "blind alley" with enterprise Kubernetes, they wrote MRSK, renamed Kamal (VMs plus Docker, zero-downtime deploys). Migration took six months, done June 2023; RDS replaced by MySQL 8.
- Results: hardware paid back during 2023; 2024 spend about $1.3M (S3 only) down from $3.2M.
- S3 exit (2025): about 10 PB moved to 18 PB of Pure Storage across two sites (about $1.5M of hardware); AWS waived about $250k of egress under its leaving-AWS policy; copied over a 40 Gbit link in about 3 weeks. Projected total savings over $10M in five years.
- FAQ: same ops team; the cloud bill had already been optimised (it was once twice as large); redundancy as before; servers assumed to last 5 years, 7-8 seen.

Checklist: compare owned hardware against committed cloud pricing for steady baselines; keep spiky work elastic; containerise and drop managed-service lock-in first; read contract end dates; use colo with remote hands.

Counter-arguments: savings are bill-to-bill with no hardware refresh, no value placed on elasticity, and people costs held at zero because racks and a senior ops team already existed. One critic estimates the exit raised their server count only about 10%. About 60 staff, a mature Rails monolith and predictable growth. DHH himself endorses cloud for early-stage and irregular load. Whether the AWS account was fully closed after mid-2025 wasn't confirmed `[unverified]`.

## Before importing a lesson

Ask:
1. How big is the team, and how senior?
2. Is the workload steady or spiky? Narrow or rich?
3. Is there regulation or a fixed time window?
4. Do you already have the ops skills or facilities the case assumed?
5. Is this a success story told years later? (All four are.)

Common thread: spend complexity only where pain is measured. Boundaries beat services. Small teams come from narrow scope, senior generalists and owning the stack.

## Not read

Shopify 2020 post tail, Packwerk retrospective and BFCM 2025 in full; Reed's slides in full; mcfunley.com essay; DHH FAQ and hardware posts in full; post-2015 WhatsApp headcount; post-mid-2025 37signals savings.
