# Roadmap

This is the expanded plan. `AGENTS.md` holds the rules; this file explains the route.

## The shape of the journey

Each phase adds **one layer** and leaves the server runnable. We never build the whole
thing in our heads first. The order is chosen so that every new concept has a concrete
reason to exist *right now*:

```text
bytes over TCP  →  a real protocol  →  commands  →  shared state
      →  time/expiry  →  disk/durability  →  operations  →  one stretch goal
```

If a phase feels too big, split it. If a phase feels trivial, do the "break it" exercise
before moving on.

---

## Phase 0 — Orientation

**Why now.** You cannot debug a system you cannot picture. Before typing Rust, we agree on
what a Redis server is, what "systems programming" means here, and how the learning loop
works.

**Build.** This documentation set, the repo layout, and the toolchain.

**Learn.**
- Rust: what `rustc`, `cargo`, and `rustup` each do.
- Systems: client/server, TCP, ports, sockets, processes, memory, concurrency.

**Google.** `what is redis used for` · `TCP vs UDP` · `what is a socket` · `what is a port`
· `stack vs heap` · `what is a data race`.

**Done when.** The checklist in `help-dev/phase-0.md` is complete and you can sketch the
request path from `redis-cli` to a stored value and back.

---

## Phase 1 — A TCP echo server

**Why now.** The fastest way to make systems programming real is to watch bytes leave one
program and arrive in another. No protocol, no store, no locks — just a socket and a
thread.

**Build.**
- `cargo init` in this repository (do not create a nested folder).
- Listen on `127.0.0.1:6380`.
- Accept one connection, read bytes until newline, echo them back.
- Move each connection into `std::thread::spawn` so two clients work at once.
- Log connect/disconnect and handle EOF without panicking.

**Learn.**
- Rust: project layout, `main`, `Result`, `?`, `String` vs `&str`, `Vec<u8>`, `move`
  closures, `std::net`, `std::thread`.
- Systems: listening socket, accepted socket, port, blocking read, thread stack, EOF.

**Google.** `rust tcp echo server std::net` · `rust thread spawn move closure` ·
`rust string vs str` · `rust question mark operator` · `what happens when a tcp client
disconnects`.

**Done when.** Two terminals can connect with `nc`, each gets its own echo, a disconnect
does not kill the server, and you can explain why the thread needs `move`.

---

## Phase 2 — The RESP protocol

**Why now.** A raw byte pipe is not a protocol. Redis clients speak RESP (REdis
Serialization Protocol). Parsing it teaches framing, binary safety, and error handling —
the heart of network programming.

**Build.**
- A `Frame` enum for the RESP2 types we need: simple string, error, integer, bulk string,
  array.
- A parser that reads from a buffered stream and handles **partial** input.
- A serializer that turns a `Frame` back into bytes.
- Unit tests: round-trip, split packets, malformed input, null bulk string.

**Learn.**
- Rust: enums with data, `match`, `Option`, `Vec<u8>` slicing, `TryFrom`, custom error
  enums, `From<io::Error>`, `read_exact`, unit tests.
- Systems: protocol vs transport, framing, `\r\n`, length-prefixed data, binary-safe
  strings, buffering, incremental parsing.

**Google.** `RESP protocol specification` · `rust enum with data` · `rust custom error
type` · `rust read_exact` · `rust TryFrom` · `why protocols use length prefixes`.

**Done when.** Tests cover a frame split across two reads, `*1\r\n$4\r\nPING\r\n` parses
correctly, and garbage input returns an error instead of a panic.

---

## Phase 3 — Commands and replies

**Why now.** Frames are just envelopes. Now we open them, decide what the client wants,
and produce a Redis-shaped reply.

**Build.**
- `Command` enum: `PING`, `ECHO`, `SET`, `GET`, `DEL`, `EXISTS`, `INCR`.
- Convert `Frame` → `Command`, rejecting arity/type errors with RESP error replies.
- A dispatch function: `Command` + store → `Frame`.
- Minimal shared store (`Arc<Mutex<HashMap<...>>>`) so multiple connections see the same
  data. Phase 4 explains the concurrency in depth.
- A connection loop: parse → dispatch → write → repeat (pipelining works naturally).

**Learn.**
- Rust: `HashMap`, `derive`, `From`/`TryFrom`, error enums, ownership in function
  signatures, iterators (lightly).
- Systems: request/response, dispatch tables, protocol errors vs application errors,
  backpressure basics.

**Google.** `rust hashmap` · `rust implement From for enum` · `redis command
documentation` · `RESP error reply format` · `what is pipelining`.

**Done when.** `redis-cli -p 6380 PING` returns `PONG`, `SET`/`GET` work, wrong arity
returns a clear error, and the server survives a client sending nonsense.

---

## Phase 4 — Shared state and concurrency

**Why now.** The previous phase made the compiler happy; this phase makes *you* understand
why it is safe. Threads plus shared mutable data is where most beginners get lost.

**Build.**
- A real `Store` type with methods (`get`, `set`, `del`, `exists`, `incr`).
- `Arc<Mutex<Store>>` shared by connection threads.
- Strict lock discipline: never hold the lock while reading from or writing to a socket.
- A stress test: N threads × M `INCR`s must produce exactly N×M.
- Compare `Mutex` with `RwLock` in a short experiment; write down the result.

**Learn.**
- Rust: `Arc`, `Mutex`, `MutexGuard`, `Send`, `Sync`, borrowing across threads, lock
  scope, poisoning.
- Systems: data races vs race conditions, critical sections, contention, deadlock,
  why Redis itself is single-threaded.

**Google.** `rust arc mutex explained` · `rust mutex poisoning` · `rust send sync` ·
`what is a data race` · `why is redis single threaded`.

**Done when.** The stress test passes repeatedly, no lock is held across network I/O, and
you can explain the difference between `Arc` and `Mutex` without looking it up.

---

## Phase 5 — Expiry

**Why now.** A cache without expiry is a memory leak. This phase introduces time,
background work, and the difference between wall-clock and monotonic time.

**Build.**
- `EXPIRE key seconds`, `TTL key`, and `SET key value EX seconds`.
- `Entry { value, expires_at_ms: Option<u64> }` using absolute Unix milliseconds.
- Lazy expiration on every read.
- A background sweeper thread (every ~100 ms) that removes expired keys.
- Tests with short TTLs; avoid flaky sleeps by allowing a small tolerance.

**Learn.**
- Rust: `SystemTime`, `Duration`, `Instant`, `Option`, `Arc`, channels or `Condvar`,
  sleeping threads.
- Systems: wall clock vs monotonic clock, clock jumps, active vs lazy cleanup, memory
  reclamation.

**Google.** `rust systemtime unix timestamp` · `rust instant vs systemtime` ·
`redis expire lazy active` · `rust condvar example` · `why monotonic clock`.

**Done when.** `TTL` returns `-1` for no expiry and `-2` for a missing key, expired keys
are never returned by `GET`, and idle CPU stays near zero.

---

## Phase 6 — Persistence (append-only file)

**Why now.** Everything so far dies with the process. Writing a log to disk and replaying
it teaches durability, crash safety, and file I/O — core systems skills.

**Build.**
- Append every mutating command to a file in RESP format.
- Replay the file on startup, in order, before accepting clients.
- Flush policy: start with `flush + fsync` per write (correct, slow), then add an
  `everysec` mode with a background flusher.
- Tolerate a truncated final command after a crash (log a warning, keep the valid prefix).
- Store expiry as an **absolute** timestamp (e.g. `PEXPIREAT`) so replay does not extend
  a key's life.
- Tests: restart preserves data; corrupt tail does not prevent startup.

**Learn.**
- Rust: `File`, `OpenOptions`, `BufWriter`, `flush`, `sync_all`/`sync_data`, `?` with
  context, RAII, startup sequencing.
- Systems: write-ahead logging, `fsync` vs `fdatasync`, atomic rename, torn writes, crash
  recovery, log compaction.

**Google.** `rust append to file` · `fsync vs fdatasync` · `write ahead log explained` ·
`atomic file replace rust` · `redis AOF persistence`.

**Done when.** `SET` → kill -9 → restart → `GET` returns the value with the `always`
policy, and you can explain exactly what `fsync` guarantees and what it does not.

---

## Phase 7 — Hardening and operations

**Why now.** A server that only works in the happy path is a demo. This phase is about
limits, configuration, shutdown, logging, and tests that exercise the real binary.

**Build.**
- Config from CLI args/env: port, bind address, AOF path, fsync policy, max clients.
- Max frame size and read timeout; reject oversized input with a clear error.
- Graceful shutdown: stop accepting, let in-flight commands finish, flush the AOF, exit.
- Structured, level-based logging to stderr (no secret/payload dumps).
- Integration tests that spawn the server on port `0` and talk RESP over TCP.
- `cargo clippy -- -D warnings` clean.

**Learn.**
- Rust: `Drop`, traits (`FromStr`, `Display`), generics (lightly), `Result` composition,
  `std::env`, `AtomicBool`, testing patterns, binary vs library crates.
- Systems: signals, graceful shutdown, resource limits, backpressure, observability,
  configuration hygiene.

**Google.** `rust graceful shutdown tcp listener` · `rust ctrlc crate` · `rust drop
trait` · `rust integration tests CARGO_BIN_EXE` · `tcp backpressure slow client`.

**Done when.** Ctrl-C flushes and exits cleanly, a bad config prints a useful error, the
integration suite passes, and clippy is clean.

---

## Phase 8 — One stretch goal (choose one)

**Why now.** You have the fundamentals. Pick the problem that interests you and apply the
same loop: design, build, test, explain.

Options:

1. **Pub/Sub** — `SUBSCRIBE`, `PUBLISH`, `UNSUBSCRIBE`. Learn channels, per-connection
   state, and fan-out. Rust: `mpsc`, `broadcast`, `Arc`, lifetimes.
2. **Transactions** — `MULTI`, `EXEC`, `DISCARD`. Learn queuing, atomic execution, and
   error semantics. Rust: state machines, enums.
3. **Async rewrite** — rebuild the network layer with `tokio`. Learn `async`/`await`,
   futures, and why the runtime exists. Compare with the threaded version you already
   understand.

Write an ADR before starting. The goal is comparison and understanding, not speed.

---

## What we deliberately defer

| Topic | Why not now |
|-------|-------------|
| Async/tokio | It hides control flow. Learn blocking I/O and threads first. |
| RESP3 | RESP2 is enough to talk to real clients; RESP3 adds types we do not need. |
| Replication/cluster | Distributed systems is a second project. |
| Lua scripting | Requires embedding a language runtime; little Rust learning per unit of pain. |
| Performance tuning | Correctness and clarity first; measure only after phase 6. |
| `unsafe` | Not needed for this project. |

## Risks and how we handle them

- **Borrow-checker wall.** Normal. We shrink the example, draw the ownership, and use
  `clone` deliberately (and label it) before optimizing.
- **Threads feel magical.** Every thread gets a name in logs and a diagram in the notes.
- **Protocol parser bugs.** Tests come before features: split frames, empty input, huge
  lengths, invalid types.
- **Expiry flakiness.** Tests use tolerances and `Instant`, never exact sleeps.
- **Persistence confusion.** We write down what `fsync` does and physically test a crash.
- **Scope creep.** Non-goals are listed in `AGENTS.md`; new ideas go to a "later" list.
