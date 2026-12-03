# Smart Contract with ink!

A minimal "greeting" smart contract written in Rust with [ink!](https://use.ink/) 5, the smart-contract language for Substrate / Polkadot chains, plus a small static web page prototype.

![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
![ink! 5](https://img.shields.io/badge/ink!-5.0.0-E6007A)
![Polkadot](https://img.shields.io/badge/Polkadot-E6007A?logo=polkadot&logoColor=white)

## About

This is a small learning and demo project for writing, testing and structuring an ink! smart contract. The contract, `greeting_chat`, stores a single greeting message on chain, lets anyone read it, and lets callers replace it. It comes with both off-chain unit tests and end-to-end (E2E) tests that run against a local node.

## Repository at a glance

| | |
|---|---|
| Created | October 28, 2024 |
| Last commit | November 1, 2024 |
| Commits | 4 |
| Main language | Rust |
| Status | Learning / demo project, no longer maintained |

## What's inside

| Path | Description |
|---|---|
| `greetings/Cargo.toml` | Crate manifest for `greeting_chat` (ink! 5.0.0, `ink_e2e` for E2E tests, `e2e-tests` feature) |
| `greetings/lib.rs` | The contract, its unit tests and its E2E tests |
| `greetings/greetings/ui/index.html` | "Greetings App" page with a text box and a submit button |
| `greetings/greetings/ui/scripts/script.js` | Echoes the entered greeting back on the page |
| `greetings/greetings/ui/styles/styles.css` | Page styling |

## How it works

The contract (`greetings/lib.rs`):

- **Storage:** one `String` field, `greeting`.
- **Constructors:** `new(init_message)` sets a custom greeting; `default()` sets `"Hello, welcome to the chat!"`.
- **Messages:** `set_greeting(new_message)` replaces the stored greeting; `get_greeting()` returns it.
- **Unit tests** (`#[ink::test]`): check the default greeting and that `set_greeting` updates it.
- **E2E tests** (`#[ink_e2e::test]`, behind the `e2e-tests` feature): instantiate the contract as the `alice` and `bob` dev accounts, then read and update the greeting through real calls.

The web page under `ui/` is a front-end mock-up only: its script displays the typed greeting locally and does not yet connect to the contract or a wallet.

## Getting started

Requirements: Rust with the `rust-src` component, [`cargo-contract`](https://github.com/use-ink/cargo-contract), and, for E2E tests, a local contracts node such as `substrate-contracts-node`.

```bash
cd greetings

# Unit tests
cargo test

# End-to-end tests (needs a contracts node available)
cargo test --features e2e-tests

# Build the contract (.contract, .wasm and metadata in target/ink)
cargo contract build
```

To try the page, open `greetings/greetings/ui/index.html` in a browser.

## Commit history

- **October 28, 2024:** initial commit, the `greeting_chat` contract with its tests, and the first version of the web UI.
- **November 1, 2024:** updated the UI files (HTML, script and styles).

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
