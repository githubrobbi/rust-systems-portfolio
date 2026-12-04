---
title: "TTAPI: architecture"
description: "How the TTAPI workspace is put together: crate layering, the path of the data, concurrency, Polars, caching, resilience and the quality gates."
image: /assets/social/ttapi-card.png
---

# TTAPI: architecture

**Author:** Robert Nio · **Updated:** 2026-12-04

This page goes one level deeper than the [one-pager](ttapi-one-pager.md): which crate does what, how a run moves the data, and which mechanisms keep the program inside the API's limits and running when a source fails. The code is private, so the page describes it and contains no source. The statements about the code were checked against the repository on the date above. The timings are on the [method page](performance-benchmarks.md).

---

## What the system does

TTAPI collects market data, builds datasets from it and computes options analytics on them. The data comes from three sources:

1. A broker REST API: market data, symbols, accounts, option chains
2. dxFeed over WebSocket: streaming quotes
3. MetaStock CSV files: end-of-day history

Datasets are stored as Parquet files, each with a CSV copy.

---

## Workspace

The workspace has eleven crates today. The data pipeline described here runs through four library crates and the command-line binary:

1. `ttapi-polars`: a thin re-export of Polars. The Polars version and its feature list are set in this one manifest and every other crate imports Polars through it, so an upgrade happens in one place.
2. `ttapi-core`: types, the error type, configuration, time-to-live rules, cancellation.
3. `ttapi-client`: the HTTP client with OAuth2, request limiting, retries and circuit breakers.
4. `ttapi-platform`: data collection, processing, caching and streaming.
5. `tt`: the command-line program with its console grid. It is the root package of the workspace.

Dependencies among these five point in one direction: a crate uses crates listed before it and never one listed after it. The fifth crate named on this site, `ttapi-onboarding`, is a separate onboarding utility. It depends only on `ttapi-core` and takes no part in the pipeline.

```text
tt (binary, console grid)
        |
ttapi-platform   collection, processing, caching, streaming
        |
ttapi-client     HTTP, OAuth2, limits, retries, circuit breakers
        |
ttapi-core       types, errors, configuration, time to live
        |
ttapi-polars     Polars, one version and one feature list
```

---

## The path of the data

One run of the pipeline has five phases. They are the phases of the two recorded runs on the [method page](performance-benchmarks.md).

1. **Session.** The HTTP client is built and an OAuth2 token is obtained.
2. **Core data.** Accounts, the symbol list, trading days and holidays are fetched concurrently. Calendars and the expiration series are computed from them.
3. **Symbol data.** For every symbol of the working list the program fetches market metrics, instrument data, quotes, dividends, earnings and option chains. The six kinds run concurrently, each over all symbols.
4. **End-of-day history.** MetaStock CSV files are scanned and imported, the result is complemented with rows from dxFeed and cleaned, and the whole is persisted as one snapshot and loaded.
5. **Final quotes.** A current set of quotes is fetched from dxFeed.

Before a step does any work it checks whether its dataset on disk is still valid. That check is described under Caching.

---

## Concurrency

- I/O is asynchronous on Tokio.
- One semaphore in the HTTP client bounds the requests in flight for the whole program, whichever step issues them. The collector therefore stays inside the API's limits instead of finding them by being rejected.
- CPU-bound work is kept off the async worker threads. Polars queries are collected on Tokio's blocking pool, Parquet files are written there as well, and the MetaStock import parallelises over files with Rayon.
- Long-running tasks take a cancellation token, so a shutdown request stops them at a point the code chose.
- The quote stream over WebSocket handles reconnection itself, including the case where the server asks for it.

---

## Data processing

- Queries are written as Polars lazy frames: the plan is built, optimised by Polars and executed once.
- Every dataset that goes through the cache is written twice, as Parquet for the program and as CSV for reading by eye.
- A Parquet file is written to a temporary file and renamed into place, so a crash does not leave a half-written file under the final name.
- Persisting can run as a background task, so that computation does not wait for the disk.

---

## Caching

- Each dataset has a time to live, set in configuration. A step whose dataset on disk is younger than that reads the file instead of calling the API.
- A derived dataset is also rebuilt when the dataset it is computed from is newer than it. Nothing is invalidated by hand.
- The effect is what the second recorded run shows: 7.86 s instead of 3 m 2 s. That figure measures the cache, not faster computation, and the [method page](performance-benchmarks.md) shows what the cache cannot skip.

---

## Resilience

- **Retries.** A failed GET request is retried up to three times with delays of 100 ms, 400 ms and 800 ms, each with jitter. Other requests follow the configured retry policy.
- **Circuit breakers.** The HTTP client keeps one circuit breaker for each endpoint, so failures are counted for that endpoint and not for the API as a whole.
- **HTTP/2 GOAWAY.** A request that meets a GOAWAY frame is sent again.
- **Partial data.** A step reports for how many symbols it received data and goes on. In the recorded first run the dividends step returned data for 426 of 507 symbols and the run continued.

---

## Errors, lints and logging

- Errors are values. The error type is derived with `thiserror` and functions return `Result`.
- Clippy's pedantic, nursery and cargo lint groups are set to deny for the whole workspace. `unwrap`, `expect`, `panic`, `todo` and `unimplemented` are denied outside tests. [Panic-Free Rust APIs](posts/panic-free-rust-apis.md) explains the rules behind that.
- Logging uses `tracing`. The terminal shows errors only and the full trace goes to a file.

---

## Tests and benchmarks

- Tests run under `cargo nextest`. Besides unit tests there are integration tests of the circuit breakers, property tests with `proptest` and snapshot tests with `insta`.
- The workspace carries Criterion and Divan benchmarks. [Bench-First Rust Development](posts/bench-first-rust-development.md) describes how I use them.

---

## More

- [TTAPI one-pager](ttapi-one-pager.md)
- [How the numbers were measured](performance-benchmarks.md)
- [Demo recordings](demo/ttapi-demo-script.md)

---

## Contact

**Robert Nio**, Senior Rust Engineer
[GitHub](https://github.com/githubrobbi) · [LinkedIn](https://www.linkedin.com/in/robert-nio-46029a/)

---

The TTAPI source code is private. This page contains no proprietary code.

Copyright © 2025-2026 SKY, LLC. All rights reserved.
