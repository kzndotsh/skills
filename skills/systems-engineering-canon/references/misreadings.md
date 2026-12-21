# Common misreadings and what went stale

One line per claim. Check here before repeating a headline. Detail is in the per-topic files.

## Contents
- Misreadings
- Dated or changed

## Misreadings

| Common claim | What the source supports |
|---|---|
| Chaos engineering means breaking prod at random | It needs a steady-state metric, a hypothesis, a control group and a small blast radius. |
| Chaos Monkey tests resilience | It tests single-instance loss only; the other monkeys exist for the rest. |
| Aim for as many nines as possible | SRE argues for reliable enough and no more; each nine costs ~100× more. |
| SLO and SLA are the same | An SLA has contractual consequences. |
| An error budget lets you be careless | The policy funds reliability work; it is not a punishment or a licence. |
| A regex caused Cloudflare's 2019 outage | Eleven contributing factors, including a removed safeguard and skipped staging. |
| Rust would have prevented Nov 2025 | The panic was an `unwrap` on bad input; validation and staged config rollout are the lesson. |
| An idempotency key makes an endpoint idempotent | Only with atomic phases, recovery points and idempotent downstream calls. |
| Retry a 500 with a fresh key | Stripe v1 replays the cached 500; reconcile the outcome first. |
| Idempotency-Key is an HTTP standard | Still an IETF draft (-09, Nov 2026). |
| Stripe returns 422 for a reused key with different params | Stripe returns 400 `idempotency_error` (409 while the first request is in flight); 422 is the IETF draft's suggestion. |
| 37signals moved 10 PB out of S3 | About 10 PB stored but about 5 PB unique, copied in under 10 days; the AWS account was closed 20 Oct 2025. |
| Modern latency tables are measured | Bohsali's 2026 table cites nothing per row; cpus.me reuses some 2012 figures. Measure on your own hardware. |
| Stripe is "v1 forever", so nothing breaks | Date versions carry breaking changes; named majors twice a year since 2024. |
| ScyllaDB fixed Discord | Request coalescing and key-routed data services did much of the work; hot partitions remain. |
| Figma built a distributed SQL database | A thin router supporting a narrow SQL subset, no cross-shard transactions. |
| Shopify proves monoliths scale for free | Years of tooling, thousands of engineers, and Shopify later questioned Packwerk. |
| WhatsApp ran on 50 engineers | About 10 Erlang engineers ran the servers; network and datacentre staff were separate. |
| Boring tech means never changing | Zerodha rewrote major systems; boring means known failure modes. |
| The cloud is a scam | DHH endorses cloud for tiny or spiky workloads; savings were for a steady, mature business with existing ops staff. |
| The latency table is a spec | 2009 figures, unloaded; disk and network rows are obsolete. |

## Dated or changed

| Item | Status as of 2026-12-20 |
|---|---|
| Chaos Monkey | Now Spinnaker-coupled; the 2012 AWS/SimpleDB version is history. |
| SRE book examples | 2016-18 (Borgmon, Chubby); burn-rate alerting lives in the Workbook. |
| Cloudflare config pushes | "Fail Small" (completed May 2026) put config behind staged, health-mediated rollout. |
| Stripe versioning | Monthly non-breaking releases plus twice-yearly majors since 2024-09-30.acacia; current 2026-12-16.endive. |
| Stripe idempotency | v2 keys last 30 days and complete partial work; v1 keeps ≥24 h. |
| Discord, Figma | Posts from 2023-24; no later updates checked. |
| Packwerk | Privacy checks moved to `packwerk-extensions` in v3.0; role reduced at Shopify. |
| WhatsApp numbers | 2012-15; hardware and per-box limits obsolete. |
| 37signals | S3 exit in 2025; AWS egress waiver on exit changed the math. |
| Latency numbers | NVMe, 10-100 GbE and DDR5 replaced the 2009 storage and network rows. |
