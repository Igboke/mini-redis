# ADR 0005: Standard library first, minimal dependencies

- **Status:** Accepted
- **Date:** 2026-12-11
- **Phase:** all

## Context

Rust's ecosystem is one of its strengths, but reaching for a crate too early hides the
concepts we are here to learn. On the other hand, reimplementing everything is a waste of
time and can teach bad habits.

## Decision

Use the **standard library** for phases 1–5. Every new dependency must have a short ADR
that answers:

1. What problem does it solve?
2. What would the standard-library version cost us?
3. Is it maintained and reasonably small?
4. What is the exit plan if it disappears?

Likely, justified additions later:

| Crate | When | Why |
|-------|------|-----|
| `ctrlc` | phase 7 | Portable Ctrl-C handling without `unsafe` signal code |
| `tempfile` | dev-dependency, phase 6 | Isolated AOF files in tests |
| `clap` | optional, phase 7 | Argument parsing with help text; only if hand-rolled parsing gets noisy |
| `bytes` | optional | Ergonomic zero-copy buffers; only if profiling/ergonomics justify it |
| `tracing` | optional | Structured logs; only after plain `eprintln!` is insufficient |

## Alternatives considered

| Alternative | Why not (for now) |
|-------------|-------------------|
| Use the usual stack (`tokio`, `serde`, `clap`, `tracing`) from day one | Fast to a demo, but the learner would spend the project configuring other people's abstractions. |
| No dependencies ever | Unrealistic and dogmatic; `ctrlc` and `tempfile` earn their place. |
| Copy a tutorial's dependency list | Teaches nothing about trade-offs. |

## Consequences

**Good**

- Deep familiarity with `std`: `net`, `io`, `sync`, `thread`, `time`, `fs`, `env`.
- No supply-chain surprises, fast builds, fewer version conflicts.
- Every line in the dependency tree is understood.

**Bad**

- More boilerplate: argument parsing, signal handling, and test fixtures take longer.
- We may write a worse version of a solved problem (e.g. logging).
- Some idioms in the wild assume crates; our code will look more manual.

## Revisit

At the start of each phase, ask whether a crate would remove accidental complexity without
removing the lesson. If yes, write the ADR and add it. "It is popular" is not a reason.
