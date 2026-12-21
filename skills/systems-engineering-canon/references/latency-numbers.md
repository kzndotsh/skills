# Latency numbers every programmer should know

Source 12. Read 2026-12-20; primary sources opened directly in a second pass.

## Contents
- Provenance
- The 2009 table
- What changed
- How to use it
- Misreadings
- Not read

## Provenance

- Jeff Dean, "Designs, Lessons and Advice from Building Large Distributed Systems", LADIS 2009 keynote (https://www.cs.cornell.edu/projects/ladis2009/talks/dean-keynote-ladis2009.pdf), slide "Numbers Everyone Should Know". Opened directly and read to the end of the "Back of the Envelope" slides (first ~12,000 characters; later MapReduce/BigTable slides not needed). Table confirmed exactly as below.
- Peter Norvig's "Teach Yourself Programming in Ten Years" (https://norvig.com/21-days.html, copyright 2001-2014), "Answers" section, read in full: a shorter, earlier list, "approximate timing on a typical PC": instruction 1 ns, L1 0.5 ns, branch mispredict 5 ns, L2 7 ns, mutex 25 ns, main memory 100 ns, send 2K over 1 Gbps 20,000 ns, 1 MB from memory 250,000 ns, disk seek 8 ms (Dean: 10 ms), 1 MB from disk 20 ms, US-Europe-US packet 150 ms. No Zippy, no datacenter round trip. Colin Scott says Norvig's numbers date from 2002; cpus.me says the page's table was later replaced with Dean's figures, but the page I fetched still shows the older table.
- Jonas Bonér's gist (https://gist.github.com/jboner/2841832, about 2012) added SSD rows.
- Colin Scott's interactive version by year, 1990-2020 (https://colin-scott.github.io/personal_website/research/interactive_latency.html), source read: starts from Norvig's 2002 numbers and applies assumed growth rates (clock stops at 3 GHz after 2005; DRAM latency flat at 100 ns after 2000; SSD random read falls to a floor of 16 us after 2014; datacenter RTT fixed 500 us; WAN RTT fixed 150 ms; seek halves every 10 years; NIC bandwidth doubles every 2 years). It is a model, not measurements.
- Omar Bohsali, "Latency Numbers You Should Know in 2026" (22 May 2026, https://omarish.com/latency-numbers-you-should-know), read in full: a hand-rounded table with no per-row citations (see below).
- cpus.me "Latency numbers" (https://cpus.me/misc/latency/, updated 17 Oct 2026), read in full: 23 numbered sources per row.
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

Other facts on Dean's slides: one server DRAM 16 GB, 100 ns, 20 GB/s, disk 2 TB, 10 ms, 200 MB/s; local rack (80 servers) DRAM 1 TB, 300 µs, 100 MB/s; cluster (30+ racks) DRAM 30 TB, 500 µs, 10 MB/s, disk 12 ms. Reliability: 10,000 servers with 30-year MTBF still lose one a day; 1-5% of disks die a year; a first-year cluster sees about 1,000 machine failures, about 20 rack failures, about 1 PDU failure. Zippy 300 MB/s encode, 600 MB/s decode, 2-4x ratio.

## Recent figures: what the two 2026 pages actually cite

- Bohsali's table (L1 1 ns, L2 3 ns, L3 15 ns, DDR5 80 ns, NVMe random read 15 µs, 1 MB from memory 20 µs, 1 MB from NVMe 150 µs, datacenter TCP RTT 300 µs, HDD seek 5 ms, 1 MB from HDD 15 ms, US East-West RTT 65 ms, US West-Europe RTT 130 ms, PCIe 200 ns, 100 GbE/InfiniBand ping-pong 1.5 µs) states "order-of-magnitude intuition, not benchmark specs" and cites nothing per row. Treat it as an opinionated rounding, not a measurement. Its 15 µs NVMe figure sits below vendor queue-depth-1 specs (60-80 µs).
- cpus.me is the better-sourced list: L1 about 1 ns (4 cycles, Zen 5 and Lion Cove) and L2 2-4 ns, L3 8-25 ns, main memory 70-130 ns (Chips and Cheese: just over 70 ns Ryzen 9 9950X DDR5-6000, over 128 ns Ryzen AI 9 HX 370), NVMe 4 KiB QD1 read 20-75 µs (Micron 7500 70 µs typical, 80 p99; Seagate Nytro 5350H 75 µs), SATA SSD 100-200 µs, HDD 1 MiB sequential 4 ms, HDD random 8 KiB 10 ms, fibre 4.9 µs per km one way (204,000 km/s; real Internet paths median 2.1x great-circle). Many throughput rows come from Simon Eskildsen's napkin-math, re-measured 8 Mar 2026 on GCP c4-standard-48-lssd. It keeps the 2012 figures where it has nothing better: same-datacentre RTT 500 µs and California-Netherlands 150 ms are labelled "the 2012 figure". Same-zone and same-region RTT 250 µs come from napkin-math (a measurement, but of one cloud). Its LLM-latency rows are labelled unsourced.
- Cross-region RTTs (napkin-math): US East-West 60 ms, EU West-US East 80 ms, EU West-Singapore 160 ms.

## What changed

| Row | 2009 | Recent figure | Source |
|---|---|---|---|
| L1 / L2 / L3 | 0.5 / 7 ns / none | about 0.7 / 2.5 / 8 ns (Zen 5) | Erick Guan 2024 |
| Main memory | 100 ns | about 70-130 ns (unchanged) | cpus.me 2026 (Chips and Cheese) |
| 1 MB sequential from memory | 250 µs | about 10 µs | Guan 2024, Google PDF |
| SSD 4 KB random read | none (disk seek 10 ms) | about 60-80 µs at queue depth 1 on enterprise NVMe (Micron 9400 69 µs, Seagate Nytro 75 µs, Phison X200 60-65 µs; cpus.me: Micron 7500 70 µs). Some lists say 15-20 µs (Bohsali 15 µs; Colin Scott model floor 16 µs); those are optimistic. | vendor datasheets |
| 1 MB sequential from NVMe | none | about 100 µs | Guan 2024 |
| 1 MB sequential from HDD | 20 ms | about 5-6 ms | Google PDF, Guan |
| Send 2 KB | 20 µs at 1 Gbps | about 1.6 µs at 10 Gbps | Google PDF |
| Same-datacenter round trip | 500 µs | estimates 250-500 µs (Bohsali 300, cpus.me 250 from napkin-math, or "the 2012 figure"); no independent primary measurement found | various |
| Cross-region in a cloud | none | about 2 ms within an AWS region (Guan 2024); US East-West 60-65 ms | Guan 2024, cpus.me, Bohsali |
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
- Attribution: Dean's 2009 slide is the famous one, but Norvig published an earlier version (seek 8 ms, 2002-era); the gist credits "Originally by Peter Norvig".
- Don't cite Bohsali's table as a measurement; cite cpus.me rows with their underlying sources.

## Not read

- Dean's PDF: slides after the "Typical" MapReduce slide (about 12,000 characters read of a longer deck) are irrelevant to latency and were not read.
- Colin Scott's page: read the page source (model code), not rendered output; no per-row citations beyond those in the code comments.
- Guan 2024, the Google SRE rule-of-thumb PDF and the napkin-math repository were not opened; their figures here are second-hand via cpus.me and the earlier pass.
