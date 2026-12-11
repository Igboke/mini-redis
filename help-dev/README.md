# help-dev

Your self-study kit. This folder is not documentation of the code; it is **how to learn
the code**. Use it before, during, and after each phase.

## Contents

| File | Use it for |
|------|-----------|
| [phase-0.md](phase-0.md) | Toolchain setup, first reading, first contact with Redis |
| [glossary.md](glossary.md) | Plain-English definitions of every term we use |

Future phases get their own `phase-N.md` with a reading list, exercises, and Google
prompts.

## The study loop

```text
READ  →  PREDICT  →  BUILD  →  BREAK  →  EXPLAIN  →  NOTE
```

- **Read** the phase sheet and the suggested chapters. 20–30 minutes, not a whole book.
- **Predict** what the code will do before running it. Write one sentence.
- **Build** in small steps. Compile after each step.
- **Break** something on purpose: remove a `move`, hold a lock too long, send invalid
  bytes. Read the error.
- **Explain** the result out loud, in your own words, without looking.
- **Note** what surprised you in `docs/phases/NN-notes.md`.

If you can't complete a step, that is data, not failure. Write down exactly where your
mental model stopped matching reality.

## How to read a compiler error

Rust errors are long but usually precise. Read them in this order:

1. **The first line.** It names the category, e.g. "borrow of moved value".
2. **The `-->` location.** That is the primary site. Ignore the rest for a moment.
3. **The `help:` lines.** The compiler often suggests a fix. Understand *why* it works
   before applying it.
4. **The error code.** Run `rustc --explain E0382` (or whatever code is shown) for a
   worked example.
5. **Shrink it.** If the error is confusing, reproduce it in 5 lines.

Common beginner errors and what they usually mean:

| Error | Usual cause |
|-------|-------------|
| `cannot borrow ... as mutable` | Two references, one of them mutable; or a borrow outlives its owner |
| `borrow of moved value` | A value was passed by value, then used again; borrow it or clone deliberately |
| `mismatched types` / E0308 | `String` vs `&str`, `u8` vs `u32`, missing `&`; read both types in the message |
| `the trait bound ... is not satisfied` | A type lacks a method/trait; often missing `#[derive(...)]` or wrong type |
| `use of undeclared crate or module` | Missing `mod`/`use`, or dependency not in `Cargo.toml` |
| `cannot find value ... in this scope` | Typo, or the variable was moved/dropped earlier |

## How to Google well

- Search the **exact error text in quotes**, plus `rust`.
- Prefer official sources:
  - `doc.rust-lang.org/book` — The Rust Book
  - `doc.rust-lang.org/std` — standard library docs
  - `doc.rust-lang.org/error_codes` — error index
  - `redis.io/docs` — Redis commands and protocol
- For crates: `docs.rs/<crate>`.
- Add `site:doc.rust-lang.org` to filter out content farms.
- Read **one** good result and write two sentences in your notes. Do not open ten tabs.
- If a blog post is older than a few years, check the edition/version it targets.

Useful queries:

```text
"borrow of moved value" rust
rust arc mutex explained
RESP protocol specification
what is a tcp socket
rust read_exact example
```

## Debugging toolbox

| Tool | What it does |
|------|--------------|
| `cargo check` | Type-check without producing a binary; fastest feedback |
| `cargo run` | Build and run |
| `println!` / `dbg!` | Print values; `dbg!(x)` also prints file/line |
| `RUST_BACKTRACE=1 cargo run` | Show where a panic happened |
| `nc 127.0.0.1 6380` | Connect to your server as a raw client |
| `redis-cli -p 6380` | Talk to your server with the real client |
| `ss -ltnp` | Show listening sockets and owning processes |
| `ps -T -p <pid>` | Show threads in a process |
| `strace -f -e trace=network ./target/debug/mini-redis` | Trace syscalls (later; powerful but noisy) |

When a server "hangs", the usual suspects are: waiting for bytes that will never arrive, a
lock held forever, or a client that connected but never sent a newline.

## Reading list

Start here, in this order:

1. **The Rust Book**, chapters 1–4. Read chapter 2 by typing the guessing game, not by
   copying it. Skim 3 and 4; you will return to ownership many times.
   <https://doc.rust-lang.org/book/>
2. **Rustlings** (optional, after phase 1). Small exercises that make the compiler a
   teacher. <https://rustlings.rust-lang.org/>
3. **The Rust Standard Library docs** for `std::net`, `std::io`, `std::sync`,
   `std::thread`, `std::time`, `std::fs`. Look things up when you need them, not before.
4. **Beej's Guide to Network Programming** — written for C, but the concepts (sockets,
   `bind`, `listen`, `accept`, byte streams) are universal. Read the first few sections.
   <https://beej.us/guide/bgnet/>
5. **RESP protocol specification** — short and precise. Read it before phase 2.
   <https://redis.io/docs/latest/develop/reference/protocol-spec/>
6. **Redis command docs** — the reference for exact reply shapes.
   <https://redis.io/docs/latest/commands/>

## Rules of engagement

1. **Type code, don't paste it.** Muscle memory matters, and typos teach you what the
   compiler sees.
2. **Keep a mistakes log.** One line per bug: symptom → cause → fix. Re-reading it before
   a phase is the cheapest revision.
3. **The 20-minute rule.** Stuck for 20 minutes? Ask for a hint. Stuck for 40? Ask for a
   walkthrough. Struggling silently is not a virtue.
4. **Explain out loud.** If you cannot say it in plain English, you do not know it yet.
5. **One new thing at a time.** If a change introduces two unfamiliar concepts, split it.
