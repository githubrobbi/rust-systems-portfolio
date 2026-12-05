---
title: "TTAPI: options analytics and market data in Rust"
description: "Public overview of TTAPI, a private multi-crate Rust workspace for options analytics and market data: how it is built, what was measured and how."
image: /assets/social/ttapi-card.png
---

# TTAPI: options analytics and market data in Rust

**Author:** Robert Nio · **Updated:** 2026-12-04

TTAPI is the Rust workspace that my own trading firm, SKY, LLC, runs on. It collects market data, builds the datasets and computes the options analytics. The code is private; this page is the public overview of how it is built, what was measured and how it was measured.

---

## In short

- Its multithreaded analytics engine began in 2022 as my rewrite of a Python and pandas run that took about two hours over more than a million option prices. With a better algorithm and Polars the Rust version took about five minutes at first and under a second after refinement. That comparison comes from my own use and was not recorded; everything under "Measured" was.
- The whole data pipeline runs in 3 m 2 s from an empty cache and in 7.86 s from a warm one, on a laptop.
- End-of-day history is imported at about 439,000 rows a second (27.7 million rows).
- Market data is collected with a bounded number of requests in flight, held by a semaphore, and failures are counted for each endpoint by its own circuit breaker.

---

## Measured

Numbers without a method are just marketing, so here is the method. Both runs below were made on 2025-11-13 on an Apple M1 Pro (8 cores, 16 GB RAM) and recorded on video: the first starts from an empty cache, the second follows it 55 seconds later. The program times each step itself and prints the duration; those printed durations are the measurement. The [method page](performance-benchmarks.md) lists every step and derives each figure here, and the recordings are on the [demo page](demo/ttapi-demo-script.md).

| Phase | Empty cache | Warm cache |
|---|---|---|
| Session setup | 1.9 s | 2.0 s |
| Core data: accounts, symbol list, trading calendar | 6.3 s | 93 ms |
| Symbol data for 507 symbols | 25.2 s | 85 ms |
| End-of-day history, 29.25 million rows | 2 m 26.7 s | 4.0 s |
| Final quotes | 1.7 s | 1.7 s |
| **Whole run, as printed by the program** | **3 m 2 s** | **7.86 s** |

The warm-cache column measures the cache, not faster computation: a step is skipped, or answered from a file on disk, when its inputs have not changed. The whole run is 23 times shorter from a warm cache, and that is a statement about the caching design. The empty-cache column is the one to compare with other tools.

Throughput in the empty-cache run:

| Operation | Scale | Throughput |
|---|---|---|
| End-of-day import (MetaStock CSV) | 27.7 million rows in 63 s | about 439,000 rows/s |
| Snapshot load (Parquet) | 2.69 GB in 3.7 s | 718 MB/s |
| Symbol list download | 22,348 symbols in 2.6 s | 8,608 symbols/s |

The symbol list is a download from the broker API, so its rate says more about the API and the network than about local code. Each run was made once, against live data sources, on one machine; memory and CPU use were not recorded.

---

## How it is built

### Workspace

The data pipeline shown here runs through four library crates and the command-line program. A crate uses the ones listed before it and never one listed after it:

1. `ttapi-polars`: a thin re-export of Polars, so that the Polars version and its feature list are set in one place
2. `ttapi-core`: types, the error type, configuration, time-to-live rules, cancellation
3. `ttapi-client`: the HTTP client with OAuth2, request limiting, retries and circuit breakers
4. `ttapi-platform`: data collection, processing, caching and streaming
5. `tt`: the command-line program with its console grid

The workspace has eleven crates today, among them `ttapi-onboarding`, a separate onboarding utility that takes no part in the pipeline. The layering rule is the same throughout.

### Concurrency (Tokio)

- A semaphore bounds the requests in flight, so the collector stays inside the API's rate limits instead of discovering them.
- Shutdown is deterministic: tasks are cancelled through cancellation tokens and awaited.
- Quotes arrive over a WebSocket stream that reconnects by itself.

### Data processing (Polars)

- Columnar data and lazy queries: the query plan is built, optimized and executed once.
- Every dataset is written twice, as Parquet for analytics and as CSV for reading by eye, in the background so that computation does not wait for the disk. Writes go to a temporary file and are renamed into place, so a crash leaves no half-written file.

### Caching

- Each dataset has a time to live, and a dataset is rebuilt when one it depends on has changed. Nothing is invalidated by hand.

### Resilience

- A circuit breaker for each endpoint counts that endpoint's failures separately from the others.
- Retries with exponential backoff and jitter.
- A request cut off by an HTTP/2 GOAWAY is sent again.
- A run continues when part of the data is missing.

### Data sources

1. Broker REST API: market data, symbols, accounts, option chains
2. dxFeed WebSocket: streaming quotes
3. MetaStock CSV: end-of-day history

---

## Quality gates

- Clippy's pedantic, nursery and cargo lint groups are set to deny for the whole workspace; `unwrap`, `expect` and `panic` are denied outside tests.
- Errors are typed (`thiserror`), and public functions return `Result` instead of panicking.
- Tests run under `cargo nextest`: unit tests, integration tests of the circuit breakers, property tests (`proptest`) and snapshot tests of data transformations.
- Benchmarks (Criterion and Divan) come before optimization, not after.
- Structured logging with `tracing`: errors on the terminal, the full trace in a file.

---

## More

- [Demo recordings](demo/ttapi-demo-script.md): the two runs measured above
- [Panic-Free Rust APIs](posts/panic-free-rust-apis.md)
- [Bench-First Rust Development](posts/bench-first-rust-development.md)
- [How the numbers were measured](performance-benchmarks.md): every step timing and each derivation
- [Architecture](architecture-deep-dive.md): the mechanisms in more detail

---

## Contact

**Robert Nio**, Senior Rust Engineer
[GitHub](https://github.com/githubrobbi) · [LinkedIn](https://www.linkedin.com/in/robert-nio-46029a/)

---

The TTAPI source code is private. This page contains no proprietary code.

Copyright © 2025-2026 SKY, LLC. All rights reserved.
