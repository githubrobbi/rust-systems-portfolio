---
title: "Panic-Free Rust APIs"
description: "Keeping panics out of a Rust service: Clippy lints that deny unwrap, expect and panic, typed errors with thiserror, partial failures, shutdown, property tests, and what the lints do not catch."
---

# Panic-Free Rust APIs

**Author:** Robert Nio · **Updated:** 2026-12-04

A panic ends whatever was in flight. On the main thread the process exits. In a spawned Tokio task the task ends, and nobody notices unless someone reads the join handle. For a data pipeline that means a run which stops at symbol 312 of 507 because one response lacked a field.

This write-up describes the rules I use to keep panics out of library and service code. They are the rules TTAPI is built under. The examples are written for this page; they are not TTAPI code.

---

## Where panics come from

There are two groups.

The first group is written on purpose:

- `unwrap()` and `expect()` on an `Option` or a `Result`
- `panic!`, `todo!`, `unimplemented!`, `unreachable!`

The second group is implicit in ordinary-looking code:

- indexing and slicing out of bounds (`v[i]`, `&s[a..b]`)
- integer division by zero
- integer overflow, which panics in debug builds and wraps silently in release builds unless `overflow-checks` is on
- a conflicting borrow of a `RefCell`
- any of the above inside a dependency

The first group can be forbidden by a lint. The second needs API choices (`get` instead of indexing, `checked_*` arithmetic) and tests.

---

## Rule 1: deny the explicit panics in the lint configuration

```toml
# Cargo.toml of the workspace
[workspace.lints.clippy]
unwrap_used = "deny"
expect_used = "deny"
panic = "deny"
todo = "deny"
unimplemented = "deny"
```

```toml
# Cargo.toml of each member crate
[lints]
workspace = true
```

```toml
# clippy.toml
allow-unwrap-in-tests = true
allow-expect-in-tests = true
allow-panic-in-tests = true
```

With this in place `cargo clippy` fails on an `unwrap()` in production code, and tests may still use it. The rule is only as strong as the gate: Clippy has to run on every change, with warnings as errors.

TTAPI sets these five lints to deny for the whole workspace, next to Clippy's pedantic, nursery and cargo groups.

Two more lints from Clippy's restriction group cover part of the implicit sources: `indexing_slicing` and `arithmetic_side_effects`. They are noisy in numeric code, so decide for each crate whether they pay for themselves.

---

## Rule 2: errors are types

When `unwrap()` is gone, every failure needs somewhere to go. I give each layer its own error enum and let `thiserror` write the boilerplate.

```rust
use thiserror::Error;

/// What can go wrong when talking to the API.
#[derive(Debug, Error)]
pub enum ApiError {
    #[error("request failed")]
    Transport(#[from] reqwest::Error),

    #[error("HTTP {status}: {body}")]
    Status { status: u16, body: String },
}

/// What can go wrong with the data once it has arrived.
#[derive(Debug, Error, PartialEq, Eq)]
pub enum DataError {
    #[error("field `{0}` is missing")]
    MissingField(&'static str),

    #[error("none of the {requested} requested symbols returned data")]
    NoData { requested: usize },
}

/// The error type of the crate's public API.
#[derive(Debug, Error)]
pub enum PipelineError {
    #[error(transparent)]
    Api(#[from] ApiError),

    #[error(transparent)]
    Data(#[from] DataError),

    #[error(transparent)]
    Io(#[from] std::io::Error),
}
```

Three details matter here:

- `#[from]` generates the `From` implementation, so `?` converts on the way up.
- The outer enum uses `#[error(transparent)]`. Its message is the inner message, and the inner error is not printed a second time when a reporter walks the source chain.
- A variant carries what the caller needs in order to decide: a status code, the name of the missing field, the number of symbols requested.

---

## Rule 3: a fallible function says so in its signature

The version that panics:

```rust
async fn fetch_quote(client: &reqwest::Client, base_url: &str, symbol: &str) -> Quote {
    let response = client
        .get(format!("{base_url}/quotes/{symbol}"))
        .send()
        .await
        .unwrap(); // panics on any network error

    response.json::<Quote>().await.unwrap() // panics on unexpected JSON
}
```

The version that returns its failures:

```rust
use serde::Deserialize;

#[derive(Debug, Deserialize)]
pub struct Quote {
    pub symbol: String,
    pub price: Option<f64>,
    pub volume: Option<u64>,
}

pub async fn fetch_quote(
    client: &reqwest::Client,
    base_url: &str,
    symbol: &str,
) -> Result<Quote, ApiError> {
    let response = client
        .get(format!("{base_url}/quotes/{symbol}"))
        .send()
        .await?;

    let status = response.status();
    if !status.is_success() {
        // The body is only context for the message. If it cannot be read,
        // an empty string is a correct fallback.
        let body = response.text().await.unwrap_or_default();
        return Err(ApiError::Status { status: status.as_u16(), body });
    }

    Ok(response.json::<Quote>().await?)
}
```

`unwrap_or_default()` is not `unwrap()`: it cannot panic, and the lint does not flag it. It is still a decision and deserves the comment, because a default that hides a failure is a bug of its own.

---

## Rule 4: one failure does not end the batch

A loop that uses `?` on every item stops at the first failure. For a batch of 507 symbols that is rarely what is wanted. The alternative is to collect both outcomes and let the caller decide.

```rust
pub struct Batch {
    pub quotes: Vec<Quote>,
    pub failed: Vec<String>,
}

pub async fn fetch_all(
    client: &reqwest::Client,
    base_url: &str,
    symbols: &[String],
) -> Result<Batch, DataError> {
    let mut quotes = Vec::with_capacity(symbols.len());
    let mut failed = Vec::new();

    for symbol in symbols {
        match fetch_quote(client, base_url, symbol).await {
            Ok(quote) => quotes.push(quote),
            Err(error) => {
                tracing::warn!(%symbol, %error, "quote not fetched");
                failed.push(symbol.clone());
            }
        }
    }

    if quotes.is_empty() {
        return Err(DataError::NoData { requested: symbols.len() });
    }
    Ok(Batch { quotes, failed })
}
```

The failed symbols are returned and not only logged. A caller that needs every symbol can treat a non-empty `failed` as an error, and a caller that tolerates gaps can report them. In TTAPI each symbol-data step prints for how many symbols it received data. In the recorded run on the [method page](../performance-benchmarks.md) the dividends step returned data for 426 of 507 symbols and the run went on.

---

## Rule 5: a missing value is an error or a decision

An `Option` in a deserialised struct is honest about the input. Code further down should not have to deal with it again. I convert once, at the boundary, into a type that has no `Option` left.

```rust
pub struct PricedQuote {
    pub symbol: String,
    pub price: f64,
    pub volume: u64,
}

impl TryFrom<Quote> for PricedQuote {
    type Error = DataError;

    fn try_from(quote: Quote) -> Result<Self, Self::Error> {
        Ok(Self {
            price: quote.price.ok_or(DataError::MissingField("price"))?,
            volume: quote.volume.ok_or(DataError::MissingField("volume"))?,
            symbol: quote.symbol,
        })
    }
}
```

A default is the other legitimate answer, but only when the default is a valid value in the domain. A missing volume might be zero. A missing price is not zero, and `quote.price.unwrap_or(0.0)` would turn a gap in the data into a wrong number that no later check can find.

---

## Rule 6: a task ends on request, and its result is read

A panic inside `tokio::spawn` does not take the process down. Tokio catches it at the task boundary and hands it to the join handle as an error. If nobody awaits the handle, the task is gone and the program keeps running without it. So a background task needs two things: a way to be told to stop, and somebody who reads how it ended.

```rust
use std::time::Duration;

use tokio_util::sync::CancellationToken;

async fn refresh() -> Result<(), PipelineError> {
    // fetch, transform, store
    Ok(())
}

async fn run_worker(cancel: CancellationToken) {
    let mut ticks = tokio::time::interval(Duration::from_secs(60));
    loop {
        tokio::select! {
            () = cancel.cancelled() => break,
            _tick = ticks.tick() => {
                if let Err(error) = refresh().await {
                    tracing::error!(%error, "refresh failed, trying again at the next tick");
                }
            }
        }
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let cancel = CancellationToken::new();
    let worker = tokio::spawn(run_worker(cancel.clone()));

    tokio::signal::ctrl_c().await?;
    cancel.cancel();

    // An error here is a JoinError: the worker panicked or was aborted.
    worker.await?;
    Ok(())
}
```

`refresh()` is awaited inside the branch and not raced against the token. A refresh that has started therefore runs to its end, and cancellation takes effect between two refreshes. That is a choice: it keeps a half-finished write from being dropped, at the price of a slower shutdown.

---

## Rule 7: test that the function returns for every input

A property test feeds a function inputs nobody thought of. A panic anywhere in the call fails the test, and `proptest` shrinks the input to a small one that still fails.

```rust
use thiserror::Error;

#[derive(Debug, PartialEq, Eq)]
pub struct Symbol(String);

#[derive(Debug, Error, PartialEq, Eq)]
pub enum SymbolError {
    #[error("symbol is empty")]
    Empty,

    #[error("character {0:?} is not allowed in a symbol")]
    InvalidChar(char),
}

pub fn parse_symbol(input: &str) -> Result<Symbol, SymbolError> {
    let trimmed = input.trim();
    if trimmed.is_empty() {
        return Err(SymbolError::Empty);
    }
    let allowed = |c: char| c.is_ascii_alphanumeric() || matches!(c, '.' | '/' | '-');
    if let Some(bad) = trimmed.chars().find(|c| !allowed(*c)) {
        return Err(SymbolError::InvalidChar(bad));
    }
    Ok(Symbol(trimmed.to_ascii_uppercase()))
}

#[cfg(test)]
mod tests {
    use proptest::prelude::*;

    use super::*;

    proptest! {
        // Any string at all: the parser has to return, and whatever it
        // accepts has to be in normal form.
        #[test]
        fn parse_symbol_returns_for_every_input(input in any::<String>()) {
            if let Ok(Symbol(text)) = parse_symbol(&input) {
                prop_assert!(!text.is_empty());
                prop_assert!(text
                    .chars()
                    .all(|c| c.is_ascii_uppercase() || c.is_ascii_digit() || matches!(c, '.' | '/' | '-')));
            }
        }
    }
}
```

The test asserts something about the accepted values. An assertion that the result is either `Ok` or `Err` would be true by construction and would only prove that the function returned.

---

## What the lints do not catch

"Panic-free" is a discipline and not a proof.

- The five lints find explicit panics in my own code. They say nothing about indexing, arithmetic, `RefCell`, or what a dependency does.
- Tests are allowed to panic, because an assertion is a panic by design.
- `debug_assert!` is a good place for an internal invariant: it is checked in debug builds and in tests, and it costs nothing in a release build.
- When an invariant can be violated by input from outside, it is not an invariant. It gets an error variant.
- Out of memory and stack overflow abort the process whatever the code says.

---

## Summary

1. Deny `unwrap`, `expect`, `panic`, `todo` and `unimplemented` in the workspace lints, and run Clippy as a gate.
2. Give each layer an error enum and derive it with `thiserror`.
3. Put the failure into the signature and convert with `?`.
4. In a batch, collect failures and return them.
5. Resolve `Option` once, at the boundary, into an error or a default that is valid in the domain.
6. Give every background task a cancellation token, and read its join handle.
7. Property-test parsers and numeric code against arbitrary input.

---

## More

- [TTAPI architecture](../architecture-deep-dive.md): where these rules sit in a real workspace
- [Bench-First Rust Development](bench-first-rust-development.md)
- [TTAPI one-pager](../ttapi-one-pager.md)

---

## Contact

**Robert Nio**, Senior Rust Engineer
[GitHub](https://github.com/githubrobbi) · [LinkedIn](https://www.linkedin.com/in/robert-nio-46029a/)

---

The examples on this page were written for it. The TTAPI source code is private and none of it appears here.

Copyright © 2025-2026 SKY, LLC. All rights reserved.
