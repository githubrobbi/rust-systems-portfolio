---
title: "Rust systems portfolio"
description: "Public material from Robert Nio's Rust systems work: TTAPI, a private workspace for options analytics and market data, how it is built, how its numbers were measured, and two engineering write-ups."
image: /assets/social/ttapi-card.png
---

# Rust systems portfolio

**Author:** Robert Nio · **Updated:** 2026-12-04

This site holds public material from my Rust systems work: how one system is built, what was measured on it and how. Most of it is about TTAPI. The TTAPI code is private, so the pages describe it and show no source.

---

## TTAPI

TTAPI is the Rust workspace that my own trading firm, SKY, LLC, runs on. It collects market data, builds the datasets and computes the options analytics.

What was measured, in two recorded runs on 2025-11-13 on an Apple M1 Pro (8 cores, 16 GB RAM):

- The whole data pipeline ran in 3 m 2 s from an empty cache and in 7.86 s from a warm one.
- The second figure measures the cache and not faster computation: a step is skipped when its inputs have not changed.
- In the first run, 27.7 million rows of end-of-day history were imported from MetaStock CSV files in 63 seconds, about 439,000 rows a second.
- The program times every step itself. The [method page](performance-benchmarks.md) shows those timings, derives each figure from them and lists the limits of the measurement.

The pages:

- [TTAPI one-pager](ttapi-one-pager.md): the short overview, and the place to start
- [Architecture](architecture-deep-dive.md): crate layering, the path of the data, concurrency, caching, resilience
- [How the numbers were measured](performance-benchmarks.md): environment, step timings, derivations, limits
- [Demo recordings](demo/ttapi-demo-script.md): the two measured runs on video

---

## Write-ups

- [Panic-Free Rust APIs](posts/panic-free-rust-apis.md): lints that deny `unwrap`, `expect` and `panic`, typed errors, partial failures, shutdown
- [Bench-First Rust Development](posts/bench-first-rust-development.md): harness first, a baseline, one change at a time, and a number that states its method

---

## Projects

1. **docenta**: private retrieval engine for AI agents. [docenta.ai](https://docenta.ai)
2. **UFFS**: open-source NTFS search engine. [uffs.io](https://uffs.io), [repository](https://github.com/skyllc-ai/UltraFastFileSearch)
3. **TTAPI**: the subject of this site. [One-pager](ttapi-one-pager.md)
4. **md2html**: open-source Markdown-to-HTML renderer. [Repository](https://github.com/githubrobbi/md2html)
5. **rust-forge-template**: the quality gates of these projects as a reusable project template. [Repository](https://github.com/skyllc-ai/rust-forge-template)

---

## Contact

**Robert Nio**, Senior Rust Engineer
[GitHub](https://github.com/githubrobbi) · [LinkedIn](https://www.linkedin.com/in/robert-nio-46029a/)

---

The TTAPI source code is private. This site contains no proprietary code.

Copyright © 2025-2026 SKY, LLC. All rights reserved.
