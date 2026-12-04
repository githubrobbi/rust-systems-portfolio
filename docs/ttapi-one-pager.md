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

- It began as the replacement for a Python workflow that took about two hours over roughly 1.3 million option contracts. The multithreaded Rust and Polars engine does that work in under a second.
- The whole data pipeline runs in 3 m 2 s from an empty cache and in 7.8 s from a warm one, on a laptop.
- End-of-day history is imported at 438,000 rows a second (27.6 million rows).
- Market data is collected with up to 100 requests in flight, held by a semaphore, with a circuit breaker for each endpoint.

---

## Measured

Numbers without a method are just marketing, so here is the method. Both runs below were made on 2025-11-13 on an Apple M1 Pro (8 cores, 16 GB RAM) and recorded on video: the first starts from an empty cache, the second follows it directly. The recordings are on the [demo page](demo/ttapi-demo-script.md).

| Stage | Empty cache | Warm cache | Ratio |
|---|---|---|---|
| Whole pipeline | 3 m 2 s | 7.8 s | 23x |
| Symbol data (507 symbols) | 52 s | 88 ms | 590x |
| End-of-day processing (29.2 million rows) | 2 m 26 s | 4 s | 36x |
| Core data | 16 s | 91 ms | 176x |

The warm-cache column measures the cache, not faster computation: a stage is skipped when its inputs have not changed. The empty-cache column is the one to compare with other tools.

Throughput in the empty-cache run:

| Operation | Scale | Throughput |
|---|---|---|
| Symbol collection | 22,348 symbols | 8,608 symbols/s |
| End-of-day import (MetaStock CSV) | 27.6 million rows | 438,000 rows/s |
| Parquet load | 2.69 GB | 690 MB/s |
| Statistical analysis | 29.2 million rows | 7.3 million rows/s |

Peak memory in that run was 2.4 GB.

---

## How it is built

### Workspace

The data pipeline shown here is five crates, each depending only on the ones below it:

1. `ttapi-core`: types, errors, configuration, time-to-live utilities
2. `ttapi-client`: HTTP client, OAuth2, circuit breakers, API wrappers
3. `ttapi-platform`: data processing, caching, business logic
4. `ttapi-polars`: the Polars code, kept in one crate so the rest does not recompile with it
5. `ttapi-onboarding`: the command-line program with its console grid

The workspace has grown since (eleven crates today); the layering rule is the same.

### Concurrency (Tokio)

- A semaphore bounds the requests in flight, so the collector stays inside the API's rate limits instead of discovering them.
- Shutdown is deterministic: tasks are cancelled through cancellation tokens and awaited.
- Quotes arrive over a WebSocket stream that reconnects by itself.

### Data processing (Polars)

- Columnar data and lazy queries: the query plan is built, optimized and executed once.
- Parquet files are memory-mapped, so loading does not copy through intermediate buffers.
- Every dataset is written twice, as Parquet for analytics and as CSV for reading by eye, on a background pool so that computation does not wait for the disk. Writes go to a temporary file and are renamed into place, so a crash leaves no half-written file.

### Caching

- Each dataset has a time to live, and a dataset is rebuilt when one it depends on has changed. Nothing is invalidated by hand.

### Resilience

- A circuit breaker for each endpoint, so a failing data source does not stall the others.
- Retries with exponential backoff and jitter.
- HTTP/2 GOAWAY is handled by refreshing the connection pool.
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
- Earlier, longer write-ups from November 2025: [performance benchmarks](performance-benchmarks.md), [architecture deep dive](architecture-deep-dive.md)

---

## Contact

**Robert Nio**, Senior Rust Engineer
[GitHub](https://github.com/githubrobbi) · [LinkedIn](https://www.linkedin.com/in/robert-nio-46029a/)

---

The TTAPI source code is private. This page contains no proprietary code.

Copyright © 2025-2026 SKY, LLC. All rights reserved.
