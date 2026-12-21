# APIs and data: idempotency, versioning, Discord, Figma

Sources 4-7. Read 2026-12-20; gaps closed by full reads 2026-12-20. `[unverified]` marks claims not seen in a fetched source.

## Contents
- 4. Stripe idempotency keys
- 5. Stripe API versioning
- 6. Discord: Cassandra to ScyllaDB
- 7. Figma: vertical partitioning and horizontal Postgres sharding
- Not read

## 4. Stripe idempotency keys

Sources: Brandur Leach, "Using Atomic Transactions to Power an Idempotent API" (6 Sep 2017, https://brandur.org/http-transactions, read in full); "Designing robust and predictable APIs with idempotency" (22 Feb 2017, https://stripe.com/blog/idempotency); "Implementing Stripe-like Idempotency Keys in Postgres" (27 Oct 2017, https://brandur.org/idempotency-keys, code at github.com/brandur/rocket-rides-atomic); Stripe docs (https://docs.stripe.com/api/idempotent_requests, /error-low-level, /api-v2-overview, all read in full); IETF draft-ietf-httpapi-idempotency-key-header-09 (21 Nov 2026, read in full).

Why:
- Between two machines a call can fail to connect (safe to retry), fail midway (work in limbo) or succeed with the response lost (client can't tell). The client sends a unique `Idempotency-Key` per logical operation so the server can tell a retry from a new request.
- Clients retry with exponential backoff plus random jitter to avoid thundering herds.

Brandur's atomic-transactions post (the companion to the guide below):
- **1:1 model**: for an idempotent endpoint, one HTTP request maps to one DB transaction that commits or aborts everything. Make endpoints idempotent by shaping verbs (e.g. `PUT /users/:email` returns 201 first time, 200 after) and pushing network calls into background jobs. Non-idempotent endpoints (payment gateways, provisioning) need the multi-phase key design in the guide below.
- Use `SERIALIZABLE` and retry the whole transaction on serialization failure inside the request; still add a `UNIQUE` constraint as defence in depth.
- **Transactionally staged job drain**: insert jobs into a `staged_jobs` table inside the transaction; an enqueuer moves them to the real queue in batches and deletes them in its own transaction. Rolled-back work never enqueues. Delivery is at-least-once, so jobs must be idempotent. A DB-backed queue (Que) is possible but bloat is a risk in Postgres.

Implementation (Brandur's Postgres guide):
- If an endpoint only touches your own ACID database, one transaction is enough. Keys matter when you make **foreign mutations** (Stripe, email, DNS, Kafka). After the first one you can't roll back.
- **Atomic phases**: local changes grouped in one transaction between foreign calls. Upserting the key is its own phase; each foreign call is its own phase.
- **Recovery point**: a label of the last completed phase, committed in the same transaction. Example: `started` → `ride_created` → `charge_created` → `finished`. A retry resumes after the last committed point; a `finished` key returns the stored response.
- Table `idempotency_keys`: id, created_at, idempotency_key (≤100 chars), last_run_at, locked_at, request_method, request_path, request_params (JSONB), response_code, response_body, recovery_point, user_id. Unique on (user_id, idempotency_key).
- Concurrency: insert or lock the key in a SERIALIZABLE transaction. Existing key with different params → 409; locked more recently than the lock timeout → 409 "in progress"; otherwise lock and continue.
- Pass the downstream provider **your own derived key** (from your row id), not the client's.
- Emails and jobs go into a `staged_jobs` table inside the phase's transaction and are enqueued after commit.
- Background processes: a completer that finishes abandoned requests, and a reaper that deletes old keys (about 72 h so a Friday bad deploy can be fixed Monday).
- Errors: definitive ones (card declined → 402) store a response and finish; indeterminate ones unlock the key so the client can retry.

Stripe API behaviour:
- v1: every POST accepts a key (up to 255 chars; V4 UUID recommended; no sensitive data); GET and DELETE don't need one. Keys are kept at least 24 hours; reuse after removal runs as a new request. Docs say to limit retries of an unresolved operation to the first 24 hours, then reconcile (retrieve the object, Dashboard, webhooks) rather than retry with any key. Params and endpoint are compared with the original and a mismatch errors: **HTTP 400, error type `idempotency_error`** ("Keys for idempotent requests can only be used with the same parameters..."), seen in stripe-php test fixtures and issues, not stated in the docs prose. A concurrent in-flight request with the same key gets **409** (docs status table: conflict "potentially due to using the same idempotent key"; older code `idempotency_key_in_use`). Don't rotate the key on a mismatch: that turns a caught duplicate into a second operation.
- The result is saved only once execution begins. Validation failures, 409 conflicts, auth errors and rate limits aren't cached. After execution begins even a 500 is cached and replayed, marked `Idempotent-Replayed: true`. Don't mint a new key after a 500; reconcile first (retrieve the object, use webhooks, store a local ID in `metadata`).
- `Stripe-Should-Retry` header tells SDKs whether to retry.
- v2 (`/v2` namespace, JSON in and out, `Stripe-Version` header required): all POST and DELETE accept keys. A replay is same key + same API + same account or sandbox + within 30 days. A successful first request is not re-executed and gets an updated response; a failed or partly failed one is re-executed to completion; if replay can no longer succeed an error explains why. Stripe generates a UUID if you send no key. Stripe-Should-Retry values: `true` retry with backoff, `false` don't, absent use status code.
- v1 caches 4xx and 5xx results once execution began (a cached 400 replays the same 400); incident reconciliation can create objects after a cached 500, so match webhook objects to local records via `metadata`.

IETF draft -09 (Standards Track target, expires 25 May 2027, still not an RFC): header is a Structured Field String (RFC 9651), e.g. `Idempotency-Key: "8e03978e-..."`; UUID or random value recommended; key MUST NOT be reused with a different payload. Server SHOULD: missing key on an operation that requires it → 400; same key with a different payload → **422**; retry while original in flight → **409**; completed duplicate → respond consistently with the completed request. Fingerprinting the payload is optional (MAY); a server without one can't detect a mismatch and treats it as a duplicate. Expiry policy SHOULD be documented. Security: low-entropy keys let attackers read other clients' cached results, so look up by a composite of the client key plus client-specific attributes and validate key format. -09 relaxed documentation from MUST to SHOULD. Stripe (400 mismatch) and Brandur's code (409) differ from the draft's 422, so implementations differ.

Misreadings: a key alone doesn't make an endpoint idempotent; you need atomic phases and idempotent downstream calls. Replaying a cached 500 is intended in v1. Keys are short-term dedupe, not an audit log.

## 5. Stripe API versioning

Sources: Brandur Leach, "APIs as infrastructure: future-proofing Stripe with versioning" (5 Aug 2017, https://stripe.com/blog/api-versioning); docs https://docs.stripe.com/api/versioning and https://docs.stripe.com/upgrades.

2017 design:
- Breaking means removing or renaming fields or changing types; adding endpoints or fields is safe.
- A major `/v2` bump makes upgrades as painful as re-integrating. Stripe kept `/v1` and used **rolling date versions** (e.g. `2017-05-24`), each with a few breaking changes; almost 100 in six years.
- **Pinning**: an account is pinned to the newest version on its first request; a `Stripe-Version` header overrides per request.
- **Version change modules**: each breaking change is a class with a description, a transformation and the resources it touches. Responses are rendered at the newest version and then walked **backwards** through each module to the caller's version. Core code only knows the latest shape.
- Changes with side effects beyond response shape are avoided.
- Modules generate the changelog and tailor docs to the reader's pinned version. An API review process limits new breaking changes.

2024+ model (docs read in full 2026-12-20):
- Since `2024-09-30.acacia`: monthly releases with no breaking changes; twice a year a named major release carries breaking changes. Names run alphabetically: acacia, basil (2025-03-31), clover (2025-09-30), dahlia (2026-03-25), endive (2026-09-30) `[unverified: dates not in the pages fetched]`. Current per docs: `2026-12-16.endive`; the changelog shows monthly tags within a major (2026-10-28, 2026-11-18, 2026-12-16 `.endive`) listing non-breaking changes, while the next major's breaking changes appear first under `.preview` tags (e.g. `2026-12-16.preview` marks items Breaking).
- Pin the version in code, not the account default. SDKs pin to the version current at their release (ruby v9+, python v6+, php v11+, node v12+; Java, Go and .NET are fixed to their release's version and Stripe advises against overriding). Test a new version per-request with `Stripe-Version` before upgrading.
- Webhooks use the account default unless set on the endpoint. Stripe recommends thin events (compact notification, then fetch the object; the payload and destination stay stable across upgrades, the fetched object follows your SDK's version) and gives a shadow-mode migration: run a thin destination beside the snapshot one, log without acting, then switch.
- Treat enums as open: always have a default branch.

Use: if you publish an API, use date versions, pin on first use, a per-request override, backwards transformation modules and a generated changelog. As a consumer, pin, test against the next version, tolerate unknown enum values.

## 6. Discord: Cassandra to ScyllaDB

Sources: "How Discord Stores Billions of Messages" (Vishnevskiy, 13 Jan 2017); "How Discord Stores Trillions of Messages" (Bo Ingram, 6 Mar 2023), both on https://discord.com/blog/.

2017:
- MongoDB outgrew RAM at about 100M messages; traffic grew to 120M+ messages/day.
- Cassandra model: partition (channel_id, bucket), clustered by Snowflake message_id; about 10-day buckets keep partitions under 100 MB.
- Gotchas: upserts let edit and delete race into corrupt rows; writing nulls creates tombstones (write only non-null columns); a channel with millions of deletes caused 10 s GC pauses; tombstone grace cut from 10 to 2 days.
- 12 nodes, replication factor 3, four backend engineers.

2023:
- 177 Cassandra nodes by 2022, with high toil: unpredictable latency, GC tuning, maintenance.
- Hot partitions: a big server's channel gets heavy concurrent reads, quorum spreads the latency to everything on those nodes, compaction falls behind.
- **Data services** in Rust between the API and the database: about one gRPC endpoint per query, no business logic. **Request coalescing**: the first request runs the query; identical concurrent requests subscribe to its result. **Consistent-hash routing** by channel ID sends identical requests to the same instance so they coalesce.
- Migration: dual-write new data. The Spark migrator was estimated at 3 months; a Rust migrator written in an afternoon on the data-service library (token ranges, SQLite checkpoints) did it in 9 days at up to 3.2M messages/s. The last 0.0001% stalled on uncompacted tombstones until that range was compacted. Validated by mirroring a small share of reads to both and comparing. Cutover May 2022.
- Results: 177 Cassandra nodes → 72 ScyllaDB nodes (9 TB vs about 4 TB per node). p99 historical fetch 40-125 ms → 15 ms; p99 insert 5-70 ms → 5 ms. Handled the 2022 World Cup final.

After 2023 (found in blog index and posts, read as excerpts for the last item):
- Search (Vicki Niu, 24 Apr 2025): Elasticsearch moved from two 200+-node clusters to a "cell" of many smaller clusters on Kubernetes (ECK); the Redis indexing queue (it dropped messages when backed up) became Pub/Sub; DM messages sharded by `user_id` (cross-DM search) while guilds stay by `guild_id`; giant guilds ("BFGs", Lucene ~2B-doc limit) get dedicated multi-shard indices. Now 40 clusters; median query 500 ms to under 100 ms, p99 1 s to under 500 ms; double the indexing throughput.
- Operations (Peter French, 8 May 2026): a 7-person persistence team runs dozens of ScyllaDB clusters and hundreds of nodes (plus Postgres and Elasticsearch). They built a Scylla Control Plane to replace ad-hoc scripts; **shadow clusters** (short-lived replica receiving production reads and writes) de-risk OS, hardware and Scylla upgrades; a 36-hour operation now takes under 2 hours. No post since 2023 revisits the message-store schema or the 177 to 72 node figures.
- Outage post (29 Apr 2026): says ScyllaDB has historically limited recovery in large-load incidents `[excerpt only]`.

Use: limit concurrency per hot key (coalescing and sticky routing) before or alongside swapping databases. Keep data services thin so they're reusable. Migrate with dual writes, resumable checkpoints, sampled dual reads and a reversible cutover. Avoid null writes and delete-heavy patterns in LSM stores.

Misreadings: ScyllaDB alone didn't fix it; hot partitions remain and coalescing did much of the work. 177 → 72 isn't a like-for-like ratio since disks per node also grew.

## 7. Figma: vertical partitioning and horizontal Postgres sharding

Sources: "How Figma scaled to multiple databases" (Tim Liang, 4 Apr 2023); "How Figma's databases team lived to tell the scale" (Sammy Steele, 14 Mar 2024), both on https://www.figma.com/blog/.

Vertical partitioning (2020-2022):
- One RDS Postgres at about 65% peak CPU, traffic growing about 3× a year. Short-term: biggest instance, read replicas, PgBouncer, new databases for new features.
- Rejected NoSQL, Vitess and NewSQL (rewrites, risk, being first at that scale) and self-hosting (skills).
- Chose tables to move by load (average active sessions sampled every 10 ms) and isolation (few cross-table joins or transactions), checked with runtime validators.
- Procedure (<1 min impact, automated, reversible): split PgBouncer first, logically replicate (drop indexes during the copy, rebuild after), pause connections, compare LSNs, promote, set up reverse replication for rollback. Each run caused about 30 s of partial impact (about 2% of requests dropped); the last moved 50 tables.

Horizontal sharding (2023-2024):
- The fleet grew about 100× since 2020. Multi-TB tables threatened vacuum and transaction-ID wraparound; top write tables would exceed RDS IOPS limits.
- Rejected CockroachDB, TiDB, Spanner, Vitess and NoSQL for migration risk, lost Postgres expertise and only months of runway.
- **No atomic cross-shard transactions**, no cross-shard foreign keys, unique indexes only if they include the shard key.
- **Colos**: groups of tables sharing a shard key (UserID, FileID, OrgID); joins and transactions work within one key value.
- Shard keys are **hashed** to avoid hotspots from sequential IDs; range scans on the key become inefficient.
- **Logical before physical**: the app first runs against Postgres views per logical shard over the unsharded database, rolled out by feature flag with rollback in seconds (under 10% overhead). Physical splitting comes later.
- **DBProxy** (Go) between the app and PgBouncer: parser, logical planner, physical planner; single-shard queries pass through; queries without a shard key scatter-gather, which costs like an unsharded query, so they're limited.
- Shadow planning on live traffic picked shard keys covering about 90% of queries; only point and range queries and same-colo joins are supported.
- About 9 months to shard the first table, shipped Sept 2023 with about 10 s of partial availability. They plan to re-evaluate NewSQL later.

After 2024:
- "PGKeeper" (4 May 2026, https://www.figma.com/blog/pgkeeper-building-the-bouncer-we-needed-for-postgres/, read in full): a Go gRPC service between DBProxy and Postgres replacing PgBouncer (single-threaded, no prioritisation, no backpressure or CoDel, weak connection-churn protection). Pooling stays out of DBProxy because each instance's pool is about 100 connections against hundreds of stateless DBProxy replicas. Per request: admission control by metadata (traffic tier, user type), managed pool, execute. PGCat rejected (would need a fork). Tested at 3x peak QPS with sub-millisecond overhead; rolled out replicas first (DBProxy hedges replica reads), then primaries, with an automatic flip-back to PgBouncer. Result: database SLO above 99.99% and over 20 incidents prevented in Q4 2025. Limits: expensive queries (mitigated by CI "Guardrails"), skewed load, small pools.
- No later post revisits the horizontal-sharding numbers; the 2024 post says NewSQL will be re-evaluated.

Use: measure your runway (CPU, IOPS, table size, vacuum). Escalate in order: bigger box, replicas and pooler, vertical split, horizontal shard. Make the app shard-ready before moving data. Support only the SQL your traffic needs.

Misreadings: Figma didn't build a distributed SQL database; it built a thin router with a narrow SQL subset. NewSQL was rejected on timeline and expertise, not quality.

## Not read

Stripe changelog beyond the first page (only Endive entries seen) and the older changelog history; Brandur's 2017 idempotency-keys post and Stripe's 2017 blog were read earlier, not re-read. Discord's 2026 outage post (excerpt only). No Discord or Figma post after 2024 about message-store or sharding internals was found beyond those listed. The "Brandur's code uses 409 for a mismatch" detail comes from the earlier read of rocket-rides-atomic and was not re-checked.
