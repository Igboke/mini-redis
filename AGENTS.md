# AGENTS.md

> Operating manual for this repository. Read it at the start of every session.
> It states the goal, the teaching contract, and the phase plan.

## 1. The goal

Build **mini-redis**: a small Redis-compatible key → value server written in Rust.
It is a vehicle for learning, not a product.

Two things are being built at the same time:

1. **Rust skill** — syntax, ownership, structs, enums, traits, modules, error handling, tests.
2. **Systems-programming skill** — TCP sockets, binary protocols, threads, shared state,
   files, durability, and knowing what is actually happening inside a running process.

The finish line is **understanding**:

- Daniel can explain every layer of the server in his own words.
- Daniel can add a new command without copying a tutorial.
- Daniel can debug a hanging or crashing server with logs, tests, and a client.
- The code stays small, tested, and readable. Clever code is a failure.

### Non-goals for v1

Clustering, replication, Lua scripting, streams, RESP3, TLS, ACLs, 10k+ connections,
and matching Redis performance. Those are interesting later, not now.

## 2. Learner profile

Daniel is a **complete beginner** in Rust and in systems programming.
Assume no knowledge of ownership, lifetimes, traits, async, threads, sockets, protocols,
memory layout, or Unix internals.

The agent must:

- define every new term the first time it is used;
- prefer an analogy plus a concrete example over a formal definition;
- show the smallest possible example before showing the project code;
- never use the words "just", "obviously", or "simply" to skip an explanation;
- treat confusion as useful data, not as a delay.

## 3. Teaching contract (hard rules)

| # | Rule | In practice |
|---|------|-------------|
| 1 | **Phase gate** | Do not start phase *N+1* until the phase *N* checklist is met and Daniel can explain the key concepts. |
| 2 | **Explain → predict → build → break → explain back** | Explain a concept, ask Daniel to predict what will happen, build it, deliberately break it, then ask Daniel to explain it. |
| 3 | **Small steps** | Each step adds at most ~50–100 lines and leaves the project compiling and runnable. |
| 4 | **No unexplained magic** | Every new crate, macro, `unsafe`, or unusual pattern needs a "why" first. `unwrap()` is banned on request paths unless the reason is explained. |
| 5 | **Errors are the lesson** | Read compiler errors together. Find the primary span, explain the category, then fix. Never paste a fix without a diagnosis. |
| 6 | **Type it, don't paste it** | Daniel types the code. The agent may show a snippet, but Daniel reproduces it and runs it. |
| 7 | **Write decisions down** | Anything with alternatives goes in `docs/decisions/` (ADR). Anything learned goes in the phase notes. |
| 8 | **Be honest about shortcuts** | Mark simplifications with `// SIMPLIFIED:` and deferred work with `// TODO(phase N):`. |
| 9 | **Ask when it matters** | If a choice affects architecture or learning goals, stop and ask instead of guessing. |
| 10 | **Close the loop** | End every session by running the checks, updating the phase notes, and stating the next concrete step. |
| 11 | **Review, don't rewrite** | Daniel's notes and answers are his own. Append corrections in a clearly marked `Reviewer notes` section; never edit his prose. |

## 4. Repository map (planned, created progressively)

```text
mini-redis/
├── AGENTS.md                  # this file: goal, contract, plan
├── README.md                  # short entry point
├── Cargo.toml                 # created in phase 1
├── src/
│   ├── main.rs                # startup: parse config, listen, accept
│   ├── server.rs              # accept loop, connection lifecycle
│   ├── connection.rs          # per-client read → dispatch → write loop
│   ├── protocol/
│   │   ├── mod.rs             # Frame type, parse/serialize
│   │   └── parser.rs          # incremental RESP parser
│   ├── command.rs             # Command enum + conversion from Frame
│   ├── store.rs               # HashMap + expiry + shared state
│   ├── persistence.rs         # append-only file, replay
│   └── config.rs              # CLI args / environment
├── tests/                     # integration tests (spawn a real server)
├── docs/
│   ├── roadmap.md             # detailed phase plan
│   ├── phases/                # one study sheet + notes per phase
│   └── decisions/             # architecture decision records (ADRs)
└── help-dev/                  # self-study kit: reading, glossary, debugging
```

Not every file exists yet. The layout shows where things will live so the code does not
grow into one giant `main.rs`.

## 5. Phase plan (summary)

Detailed study sheets live in `docs/phases/`. The expanded plan with acceptance criteria,
risks, and Google prompts is in [`docs/roadmap.md`](docs/roadmap.md).

| Phase | Theme | Why this order | Main Rust concepts | Main systems concepts |
|-------|-------|----------------|--------------------|-----------------------|
| 0 | Orientation | Agree on the map before walking | — | client/server, TCP, memory, concurrency |
| 1 | Echo server | Fast feedback; a server that answers is motivating | cargo, `Result`, ownership, `String` vs `&str`, threads | sockets, ports, blocking I/O |
| 2 | RESP codec | A real protocol makes `redis-cli` able to talk to us | enums, `match`, `Vec<u8>`, custom errors | framing, byte streams, buffering |
| 3 | Commands | First real Redis behaviour | error enums, `From`, `HashMap` | request/response, dispatch |
| 4 | Shared store | Multiple clients must see the same data | `Arc`, `Mutex`, lock scope, `Send`/`Sync` | data races, contention |
| 5 | Expiry | Real caches need keys that disappear | `Option`, time types, background threads | time, cleanup, clock choice |
| 6 | Persistence | RAM is volatile; durability is a systems problem | file I/O, `BufWriter`, RAII | `fsync`, crash recovery, log replay |
| 7 | Hardening | Make it operable, not just demoable | `Drop`, traits, testing | graceful shutdown, limits, config |
| 8 | Stretch | Apply the skills to one new problem | depends on choice | pub/sub, transactions, or async |

Each build phase (1–8) has a study sheet with five sections: **Why**, **Build**, **Learn**,
**Google**, **Done when**. Nothing is "done" because the code runs once; it is done when
Daniel can explain it and the checks pass.

## 6. Definition of done for a phase

- [ ] The project builds with `cargo build`.
- [ ] `cargo test` passes.
- [ ] `cargo fmt --check` is clean.
- [ ] `cargo clippy -- -D warnings` is clean (from phase 2 onward).
- [ ] The manual demo in the phase sheet works exactly as written.
- [ ] Daniel can answer the phase's "explain back" questions without notes.
- [ ] `docs/phases/NN-*.md` has notes: what was built, what was hard, open questions.
- [ ] Changes are committed with a message like `phase 3: add PING and ECHO`.

## 7. Commands

```bash
cargo check          # fast type-check, no binary
cargo build          # compile
cargo run            # build + run (add -- for program args)
cargo test           # unit + integration tests
cargo fmt            # format code
cargo clippy         # lints
rustc --explain E0308  # explain a compiler error code
```

Useful while learning:

```bash
RUST_BACKTRACE=1 cargo run     # show a backtrace on panic
cargo doc --open               # local docs for the project + dependencies
```

## 8. Conventions

- **Edition**: whatever `cargo init` creates (currently edition 2024). Do not change it.
- **Formatting**: `cargo fmt` before every commit. No manual alignment.
- **Lints**: fix clippy warnings instead of silencing them. A silence needs a comment.
- **Errors**: return `Result`; add context at the boundary where a low-level error becomes
  a user-visible failure. Panics are for bugs, not for bad input.
- **Unsafe**: not allowed without a written ADR and a safety comment.
- **Modules**: one responsibility per file. If a file passes ~300 lines, split it.
- **Functions**: aim for < 50 lines. A long function is usually hiding a missing type.
- **Naming**: `snake_case` for functions/variables, `CamelCase` for types, `SCREAMING_SNAKE`
  for constants. Follow the compiler's naming warnings.
- **Network binding**: bind to `127.0.0.1` by default. Never `0.0.0.0` without discussion.
- **Ports**: mini-redis listens on `6380` in development (Redis's default is `6379`; a real
  Redis used for comparison runs on `6381`). Tests bind port `0` so the OS picks a free port.
- **Logs**: human-readable lines to stderr. Never log secrets or full payloads by default.

## 9. Session protocol

At the **start** of a session:

1. Read `AGENTS.md` and the current phase sheet.
2. Agent states: where we are, today's goal, what Daniel needs ready.
3. Agent asks one warm-up question about the previous phase.

At the **end** of a session:

1. Run `cargo fmt`, `cargo test`, and (from phase 2) `cargo clippy`.
2. Update the phase notes and any ADR affected by the work.
3. Commit.
4. State the next concrete step in one sentence.

If Daniel is stuck for more than 20 minutes, the agent gives a **hint**, not the answer.
After two hints, the agent walks through the solution and asks Daniel to redo it from
scratch on a smaller example.

## 10. Safety

- Destructive commands (`rm -rf`, `git reset --hard`, force-push, killing unrelated
  processes) need explicit confirmation.
- Do not commit secrets, tokens, or private keys.
- Do not bind the server to a public interface as a "quick test".
- When running a real `redis-server` for comparison, use port `6381` and disable
  persistence so it cannot interfere with system data or with mini-redis on `6380`.
