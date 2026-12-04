---
title: "TTAPI: how the numbers were measured"
description: "Method page for the TTAPI figures on this site: the two recorded runs of 2025-11-13, the step timings as the program printed them, how each quoted figure is derived and what the measurement does not show."
image: /assets/social/ttapi-card.png
---

# TTAPI: how the numbers were measured

**Author:** Robert Nio · **Updated:** 2026-12-04 · **Measured:** 2025-11-13

Every TTAPI performance figure on this site comes from two runs of the data pipeline made on 2025-11-13. This page says what was run, shows the timings the program printed, derives each quoted figure from them and lists what the measurement does not show.

---

## What was run

- **Program:** `tt`, the command-line program of the TTAPI workspace, as a release build of version 0.1.281.
- **Machine:** Apple M1 Pro, 8 cores, 16 GB RAM.
- **Work:** the whole data pipeline against the live data sources: session setup, core reference data, per-symbol data for a list of 507 symbols (the S&P 500 list in use that day), end-of-day history from 15,798 MetaStock CSV files complemented with rows from dxFeed, and a final set of quotes.
- **First run:** started with an empty cache.
- **Second run:** started 55 seconds after the first one had finished, with everything the first run had written still on disk.
- **Timing:** the program times each step itself and prints the duration at the end of the step's line. Those printed durations are the measurement. Nothing on this page was timed by hand or by an external tool.
- **Record:** both runs were recorded on video. The recordings are on the [demo page](demo/ttapi-demo-script.md).

---

## Result by phase

| Phase | First run (empty cache) | Second run (warm cache) |
|---|---|---|
| Session setup: HTTP client, OAuth2 token | 1.9 s | 2.0 s |
| Core data: accounts, symbol list, trading calendar | 6.3 s | 93 ms |
| Symbol data for 507 symbols | 25.2 s | 85 ms |
| End-of-day history, 29.25 million rows | 2 m 26.7 s | 4.0 s |
| Final quotes for 501 symbols | 1.7 s | 1.7 s |
| **Whole run, as printed by the program** | **3 m 2 s** | **7.86 s** |

The warm-cache column measures the cache and not faster computation. In the second run a step is skipped, or answered from a file on disk, when its inputs have not changed. The first-run column is the one to compare with other tools.

How the phase times are derived from the step timings below:

- In the first run the steps of the core-data phase run concurrently, and so do the steps of the symbol-data phase. The phase time is therefore the time of its longest step (6.274 s and 25.235 s). The timestamps that the program prints with each line agree with that.
- The end-of-day steps run one after the other and are added up (146.7 s). Clean-up and persisting finish in the same second and overlap, so they are counted once.
- In the second run the steps are added up.
- As a check, the phases add up to 181.7 s for the first run and 7.86 s for the second. The program printed 3 m 2 s and 7 s 857 ms.

---

## Step timings as printed

The program prints durations of a minute or more in whole seconds and shorter ones to the microsecond or finer. Values below one second are rounded here to a tenth of a millisecond.

### Core data

| Step | Items | First run | Second run |
|---|---|---|---|
| Accounts | | 1.797 s | 31.4 ms |
| Symbol list | 22,348 symbols | 2.596 s | 12.7 ms |
| Trading days | 76,109 days | 6.274 s | 31.4 ms |
| Holidays | 164 holidays | 1.190 s | 7.9 ms |
| Last trading days (computed) | 4,205 dates | 4.2 ms | 8.2 ms |
| Unified calendar (built) | 110,080 dates | 25.3 ms | 1.7 ms |
| Expiration series (computed) | 171,150 rows | 15.4 ms | cache check, 24 µs |

### Symbol data (507 symbols requested)

| Step | Symbols with data | Data points | First run | Second run |
|---|---|---|---|---|
| Market metrics | 503 | 5,953 | 2.666 s | 16.3 ms |
| Instrument data | 503 | 1,006 | 5.474 s | 16.3 ms |
| Stock quotes | 501 | 501 | 5.790 s | 16.3 ms |
| Dividends | 426 | 45,670 | 15.235 s | 16.3 ms |
| Earnings | 502 | 63,873 | 18.014 s | 3.7 ms |
| Option chains | 498 | 251,377 | 25.235 s | 16.2 ms |

Together these are 368,380 data points. When the API returns nothing for a symbol, the step counts it as missing, prints the share and goes on.

### End-of-day history

| Step | Items | First run | Second run |
|---|---|---|---|
| Scan MetaStock CSV files | 15,798 files | 179.5 ms | skipped |
| Import MetaStock data | 9,149 symbols, 27,671,139 rows | 1 m 3 s | skipped |
| Complement from dxFeed | 9,149 symbols, 1,710,842 rows | 1 m 3 s | skipped |
| Clean-up | 130,143 rows removed | 16.740 s | skipped |
| Persist the snapshot | 9,158 symbols, 29,251,838 rows | 16.736 s | skipped |
| Load the snapshot | 2.69 GB | 3.746 s | 3.978 s |

The row counts are consistent: 27,671,139 + 1,710,842 − 130,143 = 29,251,838.

---

## Derived figures

Each figure quoted elsewhere on this site is one of the lines above divided by its duration.

| Figure | Derivation | Result |
|---|---|---|
| Whole run, first against second | 182 s / 7.857 s | 23x |
| End-of-day phase, first against second | 146.7 s / 3.978 s | 37x |
| MetaStock CSV import | 27,671,139 rows / 63 s | about 439,000 rows/s |
| Symbol list download | 22,348 symbols / 2.596 s | 8,608 symbols/s |
| Snapshot load, first run | 2.69 GB / 3.746 s | 718 MB/s, 7.8 million rows/s |
| Snapshot load, second run | 2.69 GB / 3.978 s | 676 MB/s, 7.4 million rows/s |

Notes on these:

- The import duration is printed as "1 m 3 s", so the rate is good to about two percent. The figure of 438,000 rows per second that appears elsewhere divides the rounded 27.6 million rows by the same 63 seconds.
- The symbol list is a download from the broker API. Its rate says more about the API and the network than about local code.
- 2.69 GB is the size the program prints for the loaded snapshot. The two load times differ by six percent between the runs, which is a first indication of the run-to-run spread.

---

## How to read these numbers

1. **The second run measures the cache.** 23x is the ratio between doing the work and finding it already done. It is a statement about the caching design, not about the speed of the computation.
2. **What the cache cannot skip sets the floor of the second run.** Session setup with the OAuth2 token (2.0 s), loading the 2.69 GB snapshot (4.0 s) and the final quotes, which are fetched in both runs (1.7 s), make up 7.7 of the 7.86 seconds.
3. **In the first run, about 80 percent of the time is end-of-day history** (146.7 of 182 seconds). Of that, the MetaStock import is local work on CPU and disk. The dxFeed complement takes the same 63 seconds and is network work.
4. **Core data and symbol data are bound by the network.** Their first-run times measure the broker API under a bounded number of concurrent requests as much as they measure the client.
5. **The 16 ms steps of the second run** are reads of cached datasets from disk.

---

## Limits of the measurement

- **One run each.** There is no repetition and so no variance. The six percent difference between the two snapshot loads is the only hint at the spread.
- **Live sources.** The first run depends on a broker API, on dxFeed and on the network connection of that evening. It cannot be repeated to the second.
- **One machine.** No other hardware or operating system was measured.
- **Wall-clock time and counts only.** The program's output does not record memory or CPU use, so this page gives no figures for them.
- **Not a comparison.** No other tool or language was run on the same work. Estimates of how long another implementation would take are not measurements and are not given here.
- **One build.** The figures describe version 0.1.281 as built on 2025-11-13. The workspace has changed since.
- **Not reproducible by a reader.** The code is private and the data sources need accounts and licences. The recordings are the evidence that is public.

---

## More

- [TTAPI one-pager](ttapi-one-pager.md)
- [Architecture](architecture-deep-dive.md): the mechanisms behind these timings
- [Demo recordings](demo/ttapi-demo-script.md): the two runs on video
- [Bench-First Rust Development](posts/bench-first-rust-development.md): the practice behind this page

---

## Contact

**Robert Nio**, Senior Rust Engineer
[GitHub](https://github.com/githubrobbi) · [LinkedIn](https://www.linkedin.com/in/robert-nio-46029a/)

---

The TTAPI source code is private. This page contains no proprietary code.

Copyright © 2025-2026 SKY, LLC. All rights reserved.
