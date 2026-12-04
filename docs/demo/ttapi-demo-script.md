---
title: "TTAPI: demo recordings"
description: "Screen recordings of the two TTAPI pipeline runs measured on 2025-11-13: the first from an empty cache, the second from a warm one."
image: /assets/social/ttapi-card.png
---

# TTAPI: demo recordings

**Author:** Robert Nio · **Updated:** 2026-12-04 · **Recorded:** 2025-11-13

These are the screen recordings of the two runs behind every TTAPI figure on this site. Each shows the terminal while the program runs: one line for each step, with the number of items and the time the step took. The [method page](../performance-benchmarks.md) lists those timings and derives the quoted figures from them.

Both runs were made on an Apple M1 Pro (8 cores, 16 GB RAM) with a release build of version 0.1.281.

---

## First run: empty cache

<video width="100%" controls>
  <source src="TTAPI%201st%20run%202025-11-13.mov" type="video/quicktime">
  <source src="TTAPI%201st%20run%202025-11-13.mov" type="video/mp4">
  Your browser does not play this video. <a href="TTAPI%201st%20run%202025-11-13.mov">Download the recording</a>.
</video>

[Download the recording](TTAPI%201st%20run%202025-11-13.mov) (8.8 MB, 3 m 12 s)

The program starts with nothing on disk and runs the whole pipeline in 3 m 2 s:

- Core data: 22,348 symbols, 76,109 trading days and the calendars built from them.
- Symbol data for 507 symbols: market metrics, instrument data, quotes, dividends, earnings and option chains.
- End-of-day history: 27.7 million rows imported from MetaStock CSV files, complemented with 1.7 million rows from dxFeed, cleaned and persisted as one snapshot of 29.25 million rows.

---

## Second run: warm cache

<video width="100%" controls>
  <source src="TTAPI%202nd%20run%202025-11-13.mov" type="video/quicktime">
  <source src="TTAPI%202nd%20run%202025-11-13.mov" type="video/mp4">
  Your browser does not play this video. <a href="TTAPI%202nd%20run%202025-11-13.mov">Download the recording</a>.
</video>

[Download the recording](TTAPI%202nd%20run%202025-11-13.mov) (3.2 MB, 17 s)

The same command, started 55 seconds after the first run had finished, completes in 7.86 s. The steps of the first run appear again, but most of them now read a file from disk or are skipped. This run measures the cache and not faster computation. What still takes time is what the cache cannot skip: session setup, loading the 2.69 GB snapshot and the final quotes.

---

## The two runs side by side

| Phase | First run | Second run |
|---|---|---|
| Session setup | 1.9 s | 2.0 s |
| Core data | 6.3 s | 93 ms |
| Symbol data for 507 symbols | 25.2 s | 85 ms |
| End-of-day history | 2 m 26.7 s | 4.0 s |
| Final quotes | 1.7 s | 1.7 s |
| **Whole run** | **3 m 2 s** | **7.86 s** |

The [method page](../performance-benchmarks.md) explains how the phase times follow from the step timings, and what the measurement does not show.

---

## More

- [TTAPI one-pager](../ttapi-one-pager.md)
- [Architecture](../architecture-deep-dive.md)
- [How the numbers were measured](../performance-benchmarks.md)

---

## Contact

**Robert Nio**, Senior Rust Engineer
[GitHub](https://github.com/githubrobbi) · [LinkedIn](https://www.linkedin.com/in/robert-nio-46029a/)

---

The TTAPI source code is private. This page contains no proprietary code.

Copyright © 2025-2026 SKY, LLC. All rights reserved.
