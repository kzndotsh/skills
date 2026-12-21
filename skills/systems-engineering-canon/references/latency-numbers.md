# Latency numbers every programmer should know

Source 12. Read 2026-12-20. `[unverified]` marks claims not seen in a fetched source.

## Contents
- Provenance
- The 2009 table
- What changed
- How to use it
- Misreadings
- Not read

## Provenance

- Jeff Dean, "Designs, Lessons and Advice from Building Large Distributed Systems", LADIS 2009 keynote (https://www.cs.cornell.edu/projects/ladis2009/talks/dean-keynote-ladis2009.pdf), slide "Numbers Everyone Should Know". Confirmed through a PDF excerpt and four reposts.
- Peter Norvig's "Teach Yourself Programming in Ten Years" (https://norvig.com/21-days.html) had an earlier, 2002-era version.
- Jonas Bonér's gist (https://gist.github.com/jboner/2841832, about 2012) added SSD rows.
- Colin Scott's interactive version by year, 1990-2020 (https://colin-scott.github.io/personal_website/research/interactive_latency.html), extrapolates with growth models.
- Google SRE "rule of thumb latency numbers" PDF on sre.google mixes eras; its small rows match Colin Scott's 2020 model.

## The 2009 table

| Operation | Time |
|---|---|
| L1 cache reference | 0.5 ns |
| Branch mispredict | 5 ns |
| L2 cache reference | 7 ns |
| Mutex lock/unlock | 25 ns |
| Main memory reference | 100 ns |
| Compress 1 KB with Zippy | 3 µs |
| Send 2 KB over 1 Gbps network | 20 µs |
| Read 1 MB sequentially from memory | 250 µs |
| Round trip within same datacenter | 500 µs |
| Disk seek | 10 ms |
| Read 1 MB sequentially from disk | 20 ms |
| Packet CA → Netherlands → CA | 150 ms |

Dean's worked example: a page of 30 image thumbnails. Read serially from disk: 30 seeks × 10 ms + 30 × 256 KB / 30 MB/s ≈ 560 ms. In parallel: about 18 ms per image, "really more like 30-60 ms" with variance. "Important skill: ability to estimate performance of a system design without actually having to build it."

The 2012 gist added: read 4 KB randomly from SSD 150 µs; read 1 MB sequentially from SSD 1 ms; send 1 KB over 1 Gbps 10 µs.

## What changed

| Row | 2009 | Recent figure | Source |
|---|---|---|---|
| L1 / L2 / L3 | 0.5 / 7 ns / none | about 0.7 / 2.5 / 8 ns (Zen 5) | Erick Guan 2024 |
| Main memory | 100 ns | about 70-130 ns (unchanged) | cpus.me 2026 |
| 1 MB sequential from memory | 250 µs | about 10 µs | Guan 2024, Google PDF |
| SSD 4 KB random read | none (disk seek 10 ms) | about 60-80 µs at queue depth 1 on enterprise NVMe (Micron 9400 69 µs, Seagate Nytro 75 µs, Phison X200 60-65 µs). Some lists say 16-20 µs; those are optimistic. | vendor datasheets |
| 1 MB sequential from NVMe | none | about 100 µs | Guan 2024 |
| 1 MB sequential from HDD | 20 ms | about 5-6 ms | Google PDF, Guan |
| Send 2 KB | 20 µs at 1 Gbps | about 1.6 µs at 10 Gbps | Google PDF |
| Same-datacenter round trip | 500 µs | estimates range 100-500 µs; no primary measurement found | various |
| Cross-region in a cloud | none | about 2 ms within an AWS region | Guan 2024 |
| CA → NL → CA | 150 ms | 150 ms (speed of light) | all lists |
| Mutex | 25 ns | about 17 ns | Google PDF |

Summary: caches and bandwidth improved a lot, memory latency barely moved, disks were replaced by NVMe (about 1,000× faster than a seek, still about 1,000× slower than DRAM), and WAN latency is fixed by physics. Colin Scott's exponential model overshoots for metrics that plateaued.

## How to use it

- Estimate before building: count round trips, seeks and cache misses, multiply by unit cost, reject designs off by 10×.
- Fan-out: 30 serial in-datacenter round trips at 0.5 ms is 15 ms before any work; cross-region at 150 ms it is 4.5 s.
- Per connection: about 2,000 sequential round trips a second within a datacenter; Europe to US only 6-7 (Google PDF).
- Check SLO feasibility: a 100 ms p99 with three cross-continent hops is impossible.
- Measure your own hardware; use the table for ratios. Look at p99, not typical.

## Misreadings

- The figures are unloaded: no queueing, contention or tail latency.
- They aren't current or exact; the SSD and network rows are artefacts of their year.
- Attribution: Dean's 2009 slide is the famous one, but Norvig published an earlier version.

## Not read

Dean's PDF opened directly; Norvig's answers table; Omar Bohsali's 2026 latency post and cpus.me's primary citations (seen through summaries only).
