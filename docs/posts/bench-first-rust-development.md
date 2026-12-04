---
title: "Bench-First Rust Development"
description: "Measure before optimizing: a benchmark harness first, a baseline, one change at a time, and a number that is published with its method. The recorded TTAPI runs are the worked example."
---

# Bench-First Rust Development

**Author:** Robert Nio · **Updated:** 2026-12-04

The rule is short: no optimization without a measurement before and after it, and no published number without its method next to it. This write-up describes how I apply that rule in Rust, and uses the recorded runs of TTAPI as the worked example. The code examples are written for this page; they are not TTAPI code.

---

## Two kinds of measurement

They answer different questions and need different tools.

- **A microbenchmark** times one function on a fixed input, many times, and reports a distribution. It suits code that is deterministic and bound by the CPU: parsing, a transformation, a statistic. Criterion and Divan are the tools.
- **An end-to-end run** times the whole program on real input. It suits work that is bound by the network, the disk or a third-party API, where one iteration takes seconds or minutes and cannot be repeated a hundred times. The tool is the program itself: each stage records how long it took.

Using a microbenchmark harness on a function that calls a live API measures the API. Using a stopwatch on a function that takes 200 nanoseconds measures the stopwatch.

---

## 1. The harness comes first

The benchmark exists before the function is worth optimizing, so that the first version already has a number.

```toml
# Cargo.toml
[dev-dependencies]
criterion = "0.8"

[[bench]]
name = "parse_closes"
harness = false
```

```rust
// benches/parse_closes.rs
use std::hint::black_box;

use criterion::{criterion_group, criterion_main, BenchmarkId, Criterion, Throughput};
use quotes::parse_closes; // the library function under test: fn(&str) -> Vec<f64>

/// `rows` lines of the form `date,volume,close`.
fn sample_csv(rows: u64) -> String {
    (0..rows)
        .map(|day| format!("2025-01-02,{day},{}.25\n", 100 + day % 50))
        .collect()
}

fn bench_parse_closes(c: &mut Criterion) {
    let mut group = c.benchmark_group("parse_closes");
    for rows in [1_000_u64, 100_000] {
        let csv = sample_csv(rows);
        group.throughput(Throughput::Elements(rows));
        group.bench_with_input(BenchmarkId::from_parameter(rows), &csv, |b, csv| {
            b.iter(|| parse_closes(black_box(csv)));
        });
    }
    group.finish();
}

criterion_group!(benches, bench_parse_closes);
criterion_main!(benches);
```

```bash
cargo bench --bench parse_closes
```

Three things make this benchmark usable later:

- The input is generated, so the benchmark needs no file that can go missing or change.
- It runs at two sizes. A function that is fine at 1,000 rows and slow at 100,000 shows it here.
- `Throughput::Elements` makes Criterion report rows per second next to the time, which is the figure a reader can compare.

Divan does the same job with less ceremony and a shorter run. I use Criterion where I want its statistics and its comparison against a saved baseline.

---

## 2. A baseline, then one change at a time

The first version is the simplest one that is correct. It is measured and kept. Each change after that is measured against it, alone. Two changes in one step leave the question open which of them did the work.

The usual order for a collector that makes one request per symbol looks like this.

**Baseline: one request after the other.**

```rust
use thiserror::Error;

#[derive(Debug, serde::Deserialize)]
pub struct Quote {
    pub symbol: String,
    pub price: f64,
}

#[derive(Debug, Error)]
pub enum FetchError {
    #[error(transparent)]
    Http(#[from] reqwest::Error),

    #[error("the request limiter was closed")]
    LimiterClosed(#[from] tokio::sync::AcquireError),
}

async fn fetch_quote(
    client: &reqwest::Client,
    base_url: &str,
    symbol: &str,
) -> Result<Quote, FetchError> {
    let response = client
        .get(format!("{base_url}/quotes/{symbol}"))
        .send()
        .await?
        .error_for_status()?;
    Ok(response.json().await?)
}

pub async fn fetch_sequential(
    client: &reqwest::Client,
    base_url: &str,
    symbols: &[String],
) -> Vec<Result<Quote, FetchError>> {
    let mut results = Vec::with_capacity(symbols.len());
    for symbol in symbols {
        results.push(fetch_quote(client, base_url, symbol).await);
    }
    results
}
```

**Change 1: bounded concurrency.**

```rust
use futures::future::join_all;
use tokio::sync::Semaphore;

pub async fn fetch_bounded(
    client: &reqwest::Client,
    base_url: &str,
    symbols: &[String],
    limit: &Semaphore,
) -> Vec<Result<Quote, FetchError>> {
    let requests = symbols.iter().map(|symbol| async move {
        // The permit is held until the end of this block.
        let _permit = limit.acquire().await?;
        fetch_quote(client, base_url, symbol).await
    });
    join_all(requests).await
}
```

All requests are started, and the semaphore decides how many are in flight at once. Because the semaphore is passed in, one limit can cover every caller in the program, which is what an API's rate limit applies to. The number of permits is itself a parameter to measure: too few leave time on the table, too many are answered with rejections and retries.

**Change 2: a cache with a time to live.**

```rust
use std::{fs, io, path::Path, time::Duration};

/// True when the file exists and was modified less than `ttl` ago.
fn is_fresh(path: &Path, ttl: Duration) -> io::Result<bool> {
    let modified = match fs::metadata(path) {
        Ok(metadata) => metadata.modified()?,
        Err(error) if error.kind() == io::ErrorKind::NotFound => return Ok(false),
        Err(error) => return Err(error),
    };
    // A modification time in the future, after a clock change, counts as stale.
    Ok(modified.elapsed().is_ok_and(|age| age < ttl))
}
```

A step asks `is_fresh` first and reads the file when the answer is yes.

A cache changes what is being measured. The run after it is not a faster version of the same work, it is a run in which the work was not done. Both numbers are worth having, and they must not be mixed: the cold number says how fast the code is, the warm number says how well the cache is designed.

I give no figures for these three versions. They are illustrations, and what each step gains depends on the API and on the network. The measured case is the next section.

---

## 3. Worked example: the TTAPI pipeline

TTAPI's data pipeline is network-bound for most of its phases, so it is measured end to end. The program times each step and prints the duration. Two runs were recorded on 2025-11-13 on an Apple M1 Pro (8 cores, 16 GB RAM): the first from an empty cache, the second 55 seconds after the first had finished.

| Phase | First run (empty cache) | Second run (warm cache) |
|---|---|---|
| Session setup | 1.9 s | 2.0 s |
| Core data | 6.3 s | 93 ms |
| Symbol data for 507 symbols | 25.2 s | 85 ms |
| End-of-day history, 29.25 million rows | 2 m 26.7 s | 4.0 s |
| Final quotes | 1.7 s | 1.7 s |
| **Whole run** | **3 m 2 s** | **7.86 s** |

The [method page](../performance-benchmarks.md) has the timing of every step and the derivation of each figure. Three things can be read from the table, and none of them was visible before the numbers existed:

- **The warm run measures the cache.** 23x is the ratio between doing the work and finding it done.
- **The warm run has a floor.** Session setup, loading the 2.69 GB snapshot and the final quotes happen in every run. Together they are 7.7 of the 7.86 seconds. The cached steps themselves take under 0.2 s, so there is nothing left to gain there.
- **The cold run is end-of-day history.** That phase is about 80 percent of the 3 m 2 s. Inside it, the CSV import (27.7 million rows in 63 s, about 439,000 rows a second) is local work and the dxFeed complement (another 63 s) is network work. Those are two different problems.

---

## 4. Profile before changing code

A benchmark says how long. A profile says where. Changing code without the second is guessing.

```bash
# CPU profile of a Criterion benchmark as a flamegraph
cargo flamegraph --bench parse_closes -- --bench

# Peak memory of a whole run: "maximum resident set size" in the output
/usr/bin/time -l ./target/release/my-program    # macOS
/usr/bin/time -v ./target/release/my-program    # Linux, GNU time
```

For allocations, a heap profiler such as `dhat` or heaptrack shows which call sites allocate. For async code, `tokio-console` shows tasks that are slow to be polled.

A profile is evidence for one build on one input. I write down the finding and the change it led to, and then run the benchmark again, because a hot spot in a flamegraph is a hypothesis until the timing confirms it.

---

## 5. Make the run repeatable

A number is useful later only when the run behind it can be described exactly. I record:

- the hardware and the operating system
- the toolchain (`rustc -Vv`) and the build profile
- the commit
- the input: which data, how much of it, and the state of the cache
- how many runs were made and which one is reported
- the raw output, unedited

For a microbenchmark Criterion keeps most of this under `target/criterion`. For an end-to-end run the program's own output is the record, so it is worth making that output complete.

The TTAPI runs above show both sides. The output carries the version, the build date and the timing of every step, and the runs were recorded on video. They are also one run each, on live data sources, without a figure for memory. The method page says so under its limits.

---

## 6. Guard against regressions

Criterion can compare a run against a saved baseline.

```bash
git switch main
cargo bench --bench parse_closes -- --save-baseline main

git switch my-change
cargo bench --bench parse_closes -- --baseline main
```

The second run reports the change for each benchmark and says whether it is outside the noise.

This is reliable on a quiet machine of my own. On shared CI runners the noise between two runs can be larger than the regression that the gate is meant to catch, so a timing gate there needs a generous threshold or a dedicated runner. A benchmark that counts instructions instead of measuring time is the alternative for CI.

---

## 7. Report the number with its method

A performance figure that leaves the team should carry:

- the number and its unit
- what was run, on which input
- the machine and the date
- how often it was run
- how the figure was derived from the raw output
- what was not measured

The last point is the one most often left out. A cold run and a warm run are two measurements. A comparison with another tool is a measurement only when the other tool was run on the same work. A figure without its method is a claim.

---

## Tools

- [Criterion](https://crates.io/crates/criterion): statistical microbenchmarks, saved baselines
- [Divan](https://crates.io/crates/divan): microbenchmarks with little setup
- [cargo-flamegraph](https://github.com/flamegraph-rs/flamegraph): CPU profiles
- Instruments on macOS and `perf` on Linux: sampling profilers
- [tokio-console](https://github.com/tokio-rs/console): a live view of async tasks

---

## More

- [How the TTAPI numbers were measured](../performance-benchmarks.md)
- [TTAPI architecture](../architecture-deep-dive.md)
- [Panic-Free Rust APIs](panic-free-rust-apis.md)

---

## Contact

**Robert Nio**, Senior Rust Engineer
[GitHub](https://github.com/githubrobbi) · [LinkedIn](https://www.linkedin.com/in/robert-nio-46029a/)

---

The examples on this page were written for it. The TTAPI source code is private and none of it appears here.

Copyright © 2025-2026 SKY, LLC. All rights reserved.
