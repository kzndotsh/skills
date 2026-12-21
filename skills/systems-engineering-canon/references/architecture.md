# Architecture and simplicity: Shopify, WhatsApp, Zerodha, 37signals

Sources 8-11. Read 2026-12-20; gaps closed by full reads 2026-12-20. `[unverified]` marks claims not seen in a fetched source.

## Contents
- 8. Shopify's modular monolith
- 9. WhatsApp: ~50 engineers, ~900M users
- 10. Zerodha's boring stack and Choose Boring Technology
- 11. 37signals leaving the cloud
- Before importing a lesson
- Not read

## 8. Shopify's modular monolith

Sources: "Deconstructing the Monolith" (Kirsten Westeinde, 21 Feb 2019); "Under Deconstruction: The State of Shopify's Monolith" (Philip Mueller, 16 Sep 2020); https://github.com/Shopify/packwerk; "A Packwerk Retrospective" (Gannon McGibbon, 7 Feb 2024); "How we prepare Shopify for BFCM (2025)" (20 Nov 2025) and the 2 Dec 2025 BFCM press release. The first three and the BFCM prep post read in full. All on https://shopify.engineering/.

- By 2016 the Rails monolith was fragile (a tax change silently altered shipping rates), slow to test and hard to learn. Over 1,000 developers (2019); 2.8M lines of Ruby and 500k commits (2020, hundreds of developers by then, code under development since 2006).
- Rejected microservices: many pipelines, no guaranteed data access, network latency and failures, painful cross-service refactors. Chose a **modular monolith**: one deployable, strictly enforced domain boundaries.
- Componentisation (early 2017, after a developer survey; code name "Break-Core-Up-Into-Multiple-Pieces"): about 6,000 classes hand-labelled by domain in a spreadsheet, then moved in one script-generated pull request (GitHub lost file history; `git log --follow` still works).
- A CI tool, Wedge, built a call graph from Ruby tracepoints and scored each component on cross-boundary calls, associations and inheritance (cross-component associations always violate). Payoff: swapping a legacy tax engine. By 2020 they judged it noisy (unclear caller component) and slow (over an hour on the instrumented suite).
- Fowler's Design Stamina Hypothesis: little architecture early; invest when velocity drops.
- 2020 state: 37 components, Packwerk on about a third. Lessons: it's largely a people problem (Fogg model: prompt, motivation, ability); rigid interface patterns made developers "redefine their problem to fit the solution". Found the dependency graph dense (each component depended on over half the others) with cycles. Two ways to partition: draw lines through the monolith (Shopify's choice, DDD-guided; clear ownership, weak boundaries) or spin off clean small units (clean examples, but a leftover ball of mud). Also: make class-level design (SOLID) good before components, prefer functional over informational cohesion, and only split services deliberately (storefront rendering read-only and high-throughput; credit-card vaulting for sensitive data). Public interfaces without a simple dependency graph are "just an added layer of indirection". Fixes: layers (platform, supporting, frontend), dependency inversion via pub/sub, shrinking the central `Shop` model. Proposed metric: change locality (components touched per PR). An Architecture Guild of about 400 people.
- Rails Engines became the unit; Sorbet replaced a home-grown contract library; exceptions auto-route to component owners.
- Packwerk (2020): static analysis of constant references only (less ambiguous than call graphs, runs in minutes so it gates pull requests); a todo file of known violations lets you block new ones (a ratchet).
- 2024 retrospective: privacy checks were removed in v3.0 because they turned Packwerk into an API-design tool and distracted from the dependency graph. Blind spots: files loaded outside Zeitwerk, initializers, routes and anything not referenced by constant, so a zero-violation package can still fail to boot. Isolating the base "Platform Essentials" package (zero violations, zero dependencies, boots and tests alone in CI) took months and leaned on inversion of control that sometimes hurt readability; it also exposed a Packwerk bug that nobody had hit because no one had cleared a whole todo file. Domain-named components didn't match how code runs, so components became groupings of functional packages and "running code" became the real progress metric. Shopify discussed dropping Packwerk but kept it to hold the line at the base layer.
- Scale: BFCM 2024 peaks of 284M edge requests/min and 80M app-server requests/min (57.3 PB, 10.5T queries, 1.17T writes). BFCM 2025 (press release): $14.6B GMV, 2.2T edge requests, 90 PB, 14.8T DB queries, 1.75T writes, peaks of 489M requests/min at the edge, 117M+ on app servers, 31.8M API/min. Prep ran March to October: five scale tests on production from three GCP regions at night coordinated with the CDN and YouTube, at 146M requests/min and 80k+ checkouts/min by test four and a 200M/min p99 run, with regional failover drills and Toxiproxy fault injection; they found Kafka partition, memory and timeout limits. Note this is a platform with a large dedicated reliability programme.

Checklist: reorganise by domain and assign owners first; measure violations, then enforce; keep the dependency graph acyclic and layered; ratchet rather than demand zero; extract a service only for a distinct workload shape.

Non-transfer: Shopify had thousands of engineers and platform teams spending years on this. "Monoliths scale" isn't free.

## 9. WhatsApp: ~50 engineers, ~900M users

Sources: Cade Metz, "Why WhatsApp Only Needs 50 Engineers for Its 900M Users" (Wired, 15 Sep 2015); Rick Reed's Erlang Factory slides, 30 Mar 2012 ("Scaling to Millions of Simultaneous Connections") and 7 Mar 2014 ("That's Billion with a B"), read from the PDFs (2012 deck mostly in extracted highlights; 2014 deck in two long extracts; chart images not read); HighScalability write-ups earlier.

- 35 engineers and 450M+ users at the $19B Facebook acquisition (2014); about 50 engineers and 900M users by Sept 2015.
- Reed (2014): about 10 Erlang engineers did all server development and ops; most others built clients. He says the "40 million users per engineer" figure is "not quite fair" because a separate team ran network and datacentre.
- Stack: Erlang on BEAM (with custom patches), FreeBSD, started from ejabberd and rewritten off XMPP; Mnesia; messages stored only until delivered.
- Connections per server (2012 deck): about 200K at first, initial bottlenecks around 425K, 1M after the first round of fixes ("fruit was hanging pretty low"), 2M a month later, a 2.8M unintentional peak in Feb (571k packets/s, over 200k distributed msgs/s); standard box dual hex-core Westmere, 100 GB RAM, SSD, FreeBSD 8.3, OTP R14B03; over 85% CPU across 24 logical CPUs. Reed: 200K to 2M were all contention fixes, most needing BEAM patches, some app changes (partition workload, small mnesia clusters). Method: 1-second stats, hardware counters, a lock-counting BEAM build, message-queue length as the main health alarm, mirrored production traffic, hot-loaded fixes. Synthetic load was judged of limited value for user-facing systems; tee'd and diverted production load was used instead.
- 2014 deck: 465M monthly users; 19B messages in and 40B out per day; 147M concurrent connections; 230K peak logins/s; 342K msgs/s in, 712K out; about 550 servers (about 150 chat servers at about 1M phones each, about 250 media servers; 2x10-core Ivy Bridge, 64-512 GB, over 11,000 cores); FreeBSD 9.2, Erlang R16B01 plus patches. Team: about 10 on Erlang, development and ops. Themes: decouple, parallelise (partitions of 2-32, mostly async_dirty mnesia, small mnesia "islands" of two nodes), optimise, patch, measure; meta-clustering to cap cluster size; alert when a process queue backlog exceeds about 500k; strive to remove back pressure. An honest failure: the 22 Feb outage (router glitch, mass node reconnect, unstable pg2 state) needed a full stop and restart, the first in years. Open challenges: media database scaling and cluster control at scale.
- Code pushed most days and hot-loaded without restarts `[unverified: not in the slides]`. Spare capacity for spikes (a football match added 35% at daily peak) `[unverified: not in the slides]`; the slides do list world events, server and network failures and bad pushes as the tests of the system.
- Culture: almost no meetings, Erlang learned in week one, solve "just the problems that needed to be solved". Product minimalism: no ads, no games, phone number as identity, no server-side history.

Takeaways: a runtime that fits the problem, few product surfaces, measuring the real bottleneck, scaling up before out.

Non-transfer: store-and-forward messaging with little state is a very favourable workload. "50" excludes client breadth, support and the infrastructure underneath. Facebook later rewrote its own Erlang chat because Erlang was hard to integrate and staff for. 2014 hardware specifics are obsolete.

## 10. Zerodha's boring stack and Choose Boring Technology

Sources: Kailash Nadh on https://zerodha.tech/ ("Scaling with common sense", 14 Jun 2020; "Being future ready with common sense", 28 Jul 2021; stack page) and https://nadh.in/blog/fomo-yamo/ (2022); Dan McKinley, https://mcfunley.com/choose-boring-technology (30 Mar 2015, read in full) and https://boringtechnology.club/ (first part). There is no post titled "Being boring"; "Scaling with common sense" is the closest.

- Tech team of 30 (2020) to 31 (2021) while users tripled to 6M+ and trades reached 12M+/day. Mostly full-stack, no product managers, products owned by 2-4 developer micro-teams.
- Stack: Go for hot paths (one "ticker" binary serves hundreds of thousands of WebSocket clients), Python/Django for back office, Vue, Flutter, self-managed Postgres (hundreds of billions of rows), Redis as the hot cache, ClickHouse, Kafka/NATS, HAProxy/Nginx, self-hosted FOSS for mail, VPN/SSO, CRM and accounting. Hybrid of exchange-connected racks and AWS. Kubernetes adopted late, to standardise deploys, "not to attain performance".
- Principles: "boring > cool"; the database is almost always the bottleneck; an RDBMS "works, almost always"; fewer services and fewer synchronous hops on hot paths; pick tools for concrete reasons, not imagined future scale. Modularity is "commonly, incorrectly, conflated with microservices".
- Stable internal API specs let them swap systems and even produced their public API (Kite Connect).
- Self-hosted SSO and VPN (2017) met 2018 regulator cybersecurity rules on day one and let 1,000+ staff go remote overnight in 2020.
- Not static: they rewrote Python to Go, Angular to Vue, mobile three times; a contract-note pipeline went from 8 hours to 1.5M PDFs in about 25 minutes.
- Nadh's questions before adopting anything: why, why not, what for.
- Later posts: logs moved from ELK to ClickHouse (2023: 28B lines on about 13 TB became 30B lines on about 2.5 TB); contract notes rebuilt (Feb 2024) from 8 hours to 1.5M+ PDFs in about 25 minutes on raw EC2 plus S3; the tech-stack page now also lists ScyllaDB, DuckDB, Nomad and VictoriaMetrics. "Being future ready" (2021) adds: concepts change slowly while implementations churn, internal APIs deserve public-API care, Flutter was adopted in 2018 as a calculated risk, and regulators' four-week deadlines made pragmatism necessary. Kite Connect (public API) was a side effect of cleaning vendor APIs. "Scaling with common sense" and the 2021 post were read in sections (first 16 KB of the 2021 post; most of the 2020 post via extracts).
- McKinley: each company gets about three **innovation tokens**. New tech has more unknown unknowns; "boring" means well-understood failure modes, not good. The combination matters: each added technology has a cost across the stack ("optimize globally"; best tool is the least-worst across many problems). Adding tech is a company-wide conversation: first ask how you'd solve it with nothing new, write down exactly what makes that too hard, and commit to migrating if the new tool replaces an old one. Etsy examples: a pointless Python middle layer cost years while p90 search latency was about two minutes; activity feeds on the shared PHP/MySQL/memcached/Gearman stack scaled 20x untouched. Not absolutist: Etsy used Solr because faceted search in raw PHP wasn't practical. Operations cost, not build cost, dominates.

Takeaways: spend innovation tokens only where the business differs. Default to Postgres, one language per tier, Redis, known proxies. Exhaust schema, indexes and query plans before adding a datastore. Write stable internal API contracts.

Non-transfer: Zerodha's workload is time-boxed (market hours, most writes at end of day), which makes vertical scaling and batch work cheap. Regulated, revenue-rich per user, and "30" sits in a ~1,200-person company. Nadh himself warns comparisons across organisations are meaningless.

## 11. 37signals leaving the cloud

Sources: DHH on https://world.hey.com/dhh/ ("Why we're leaving the cloud", 19 Oct 2022; "We stand to save $7m over five years", 21 Feb 2023; "Our cloud exit savings will now top ten million over five years", 17 Oct 2024; "The Big Cloud Exit FAQ", 19 Dec 2023; "We have left the cloud", 23 Jun 2023; "It's five grand a day to miss our S3 exit", 26 Mar 2025; all read in full); https://dev.37signals.com/moving-mountains-of-data-off-s3/ (8 Jan 2026, excerpts of the transcript); DHH LinkedIn posts of 15 Jul and 20-21 Oct 2025 (excerpts); critiques (highlights).

- Thesis: renting computers is "mostly a bad deal for medium-sized companies with stable growth". Cloud fits the extremes: tiny apps, or wildly irregular load (HEY got 300,000 signups in 3 weeks against 30,000 forecast for 6 months).
- 2022 spend $3.2M: just under $1M on about 8 PB of S3, about $2.3M on the rest.
- Plan: about $600k of Dell hardware, existing colo racks at about $60k/month, 5-year amortisation; about $840k/yr against $2.3M; "$7M over five years" with the same ops team.
- Bought: Dell R7625 servers (192 threads each, dual 48-core EPYC), about 4,000 vCPUs, 7,680 GB RAM, 384 TB NVMe; ordered at $600k, "about half a million" per the June 2023 post, about $700k in the end per Oct 2024. "20 servers" is `[unverified]`. Stack: KVM, Docker, Kamal; a white-glove colo provider (Deft) racks hardware and ops staff rarely visit. Two sites (Chicago, Ashburn); the colo provider racks hardware. They had rented colo space since 2010.
- Tooling: after a "blind alley" with enterprise Kubernetes, they wrote MRSK, renamed Kamal (VMs plus Docker, zero-downtime deploys). Migration took six months, done June 2023; RDS replaced by MySQL 8.
- Results: hardware paid back during 2023; 2024 spend about $1.3M (S3 only) down from $3.2M; June 2023 napkin math was at least $1.5M/year saved. Cloud peaked at $3.7M in 2021 (DHH, Oct 2025). Other conversions: RDS to MySQL 8, OpenSearch to Elasticsearch.
- S3 exit (2025): S3 was about $1.5M/year under a four-year contract from 2021 ending 30 Jun 2025 ("five grand a day" to miss). About 10 PB stored in total, but about 5 PB unique (about 5 billion objects, hundreds of buckets; the rest was cross-region duplication), moved to 18 PB of Pure Storage across two sites (about $1.5M hardware plus under $1M support over five years). Egress was free under AWS's leaving programme (DHH: a 60-day window; the engineer: negotiated 90 days; $250k waived is a press figure, not DHH's). The plan was at least 3 weeks on 40 Gbit; the actual copy took under 10 days with no downtime, using a shared link of up to 100 Gbit (they briefly disturbed other traffic above about 80 Gbit). Projected savings over $10M in five years (a projection). Pure's S3-compatible API avoided Ceph or MinIO.
- Completed: on 20 Oct 2025 37signals deleted its AWS account at a company meetup (DHH, LinkedIn). He says all-in costs are now a bit over $1M/year, 2026 is the first year with no cloud spend, and they "squandered well over ten million dollars" between 2018 and 2023 plus a few million waiting out the S3 commit. No later savings update was found.
- FAQ: same ops team; the cloud bill had already been optimised (it was once twice as large); redundancy as before; servers assumed to last 5 years, 7-8 seen.

Checklist: compare owned hardware against committed cloud pricing for steady baselines; keep spiky work elastic; containerise and drop managed-service lock-in first; read contract end dates; use colo with remote hands.

Counter-arguments: savings are bill-to-bill with no hardware refresh, no value placed on elasticity, and people costs held at zero because racks and a senior ops team already existed. One critic estimates the exit raised their server count only about 10%. About 60 staff, a mature Rails monolith and predictable growth. DHH himself endorses cloud for early-stage and irregular load. The AWS account closure is confirmed (20 Oct 2025).

## Before importing a lesson

Ask:
1. How big is the team, and how senior?
2. Is the workload steady or spiky? Narrow or rich?
3. Is there regulation or a fixed time window?
4. Do you already have the ops skills or facilities the case assumed?
5. Is this a success story told years later? (All four are.)

Common thread: spend complexity only where pain is measured. Boundaries beat services. Small teams come from narrow scope, senior generalists and owning the stack.

## Not read

Post-2015 WhatsApp engineering headcount: no reliable source found. Chart images and the later slides of Reed's decks (graph data only). Zerodha's 2020 "Scaling with common sense" and the second half of the 2021 post were read in extracts, not end to end. The 37signals S3-exit transcript, DHH's 2022-23 hardware and savings posts (other than the FAQ and "left the cloud") and the LinkedIn posts were read as excerpts. Rick Reed's talk videos and Shopify posts after 2025 were not read.
