# Rust systems portfolio: Robert Nio

Public material from my Rust systems work: how one system is built, what was measured on it and how.

This repository is the source of the site at <https://githubrobbi.github.io/rust-systems-portfolio/>. Most of it is about TTAPI, a private Rust workspace. The TTAPI source code is not in this repository; the pages describe the system and show no source.

---

## Pages

- [Portfolio home](https://githubrobbi.github.io/rust-systems-portfolio/)
- [TTAPI one-pager](https://githubrobbi.github.io/rust-systems-portfolio/ttapi-one-pager.html): the short overview, and the place to start
- [TTAPI architecture](https://githubrobbi.github.io/rust-systems-portfolio/architecture-deep-dive.html): crate layering, the path of the data, concurrency, caching, resilience
- [How the numbers were measured](https://githubrobbi.github.io/rust-systems-portfolio/performance-benchmarks.html): environment, step timings, derivations, limits
- [TTAPI demo recordings](https://githubrobbi.github.io/rust-systems-portfolio/demo/ttapi-demo-script.html): the two measured runs on video
- [Panic-Free Rust APIs](https://githubrobbi.github.io/rust-systems-portfolio/posts/panic-free-rust-apis.html)
- [Bench-First Rust Development](https://githubrobbi.github.io/rust-systems-portfolio/posts/bench-first-rust-development.html)

---

## Projects

1. **docenta**: private retrieval engine for AI agents. <https://docenta.ai>
2. **UFFS**: open-source NTFS search engine. <https://uffs.io>, code at <https://github.com/skyllc-ai/UltraFastFileSearch>. Current canonical benchmark (v0.5.120): 30/30 head-to-head cells faster than Everything at p50 (median ~2.8× faster) and a full 7-drive, 23.3M-record CSV export in 12.0 s (~1.95M records/sec). Every number is version-stamped and backed by raw logs in the [benchmark hub](https://github.com/skyllc-ai/UltraFastFileSearch/tree/main/docs/benchmarks).
3. **TTAPI**: the subject of this repository. The code is private; the pages above are its public description.
4. **md2html**: open-source Markdown-to-HTML renderer. <https://github.com/githubrobbi/md2html>
5. **rust-forge-template**: the quality gates of these projects as a reusable project template. <https://github.com/skyllc-ai/rust-forge-template>

---

## What is measured

The TTAPI figures on the site come from two recorded runs of its data pipeline on 2025-11-13 on an Apple M1 Pro (8 cores, 16 GB RAM):

- The whole pipeline ran in 3 m 2 s from an empty cache and in 7.86 s from a warm one. The second figure measures the cache and not faster computation.
- In the first run, 27.7 million rows of end-of-day history were imported from MetaStock CSV files in 63 seconds, about 439,000 rows a second.

These figures come from single runs on one workload and one machine. The method page shows the timings the program printed, how each figure is derived and what the measurement does not show.

---

## Repository layout

```text
docs/
├── index.md
├── ttapi-one-pager.md
├── architecture-deep-dive.md
├── performance-benchmarks.md
├── demo/
│   ├── ttapi-demo-script.md
│   └── two screen recordings (.mov)
└── posts/
    ├── panic-free-rust-apis.md
    └── bench-first-rust-development.md
```

GitHub Pages builds the site from `docs/` with Jekyll.

---

## Contact

**Robert Nio**, Senior Rust Engineer
[GitHub](https://github.com/githubrobbi) · [LinkedIn](https://www.linkedin.com/in/robert-nio-46029a/)

---

## License

Documentation: Creative Commons Attribution 4.0 International (CC BY 4.0).
TTAPI source code: MPL-2.0 OR LicenseRef-TTAPI-Commercial. It is not included in this repository.

See [LICENSE](LICENSE) for the full terms.

Copyright © 2025-2026 SKY, LLC. All rights reserved.
