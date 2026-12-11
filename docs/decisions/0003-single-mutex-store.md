# ADR 0003: One shared store behind `Arc<Mutex<...>>`

- **Status:** Accepted
- **Date:** 2026-12-11
- **Phase:** 3–4

## Context

Every client must see the same keyspace. With one thread per connection, several threads
will read and mutate the same `HashMap`. Rust forbids unsynchronized shared mutation at
compile time, so we must choose a synchronization strategy.

## Decision

Keep one `Store` value (a `HashMap<Vec<u8>, Entry>` plus methods) and share it as
`Arc<Mutex<Store>>`. Hold the lock only for the duration of a store operation. Never hold
it while reading from or writing to a socket.

`Arc` = shared ownership across threads. `Mutex` = only one thread may access the inner
value at a time. A `MutexGuard` releases the lock when it goes out of scope (RAII).

## Alternatives considered

| Alternative | Why not (for now) |
|-------------|-------------------|
| `RwLock` | Better for read-heavy workloads, but adds reader/writer trade-offs before the basics are solid. Revisit after measuring. |
| Sharded locks | Scales better, but multiplies the number of lock scopes and deadlock risks. |
| Actor + channel | Clean ownership model, but adds message types and an extra thread; harder to debug for a beginner. |
| One store per connection | Wrong semantics: clients would not share data. |
| `unsafe` + raw pointers | Absolutely not; defeats the purpose of learning Rust. |

## Consequences

**Good**

- Simple to reason about: one lock, one critical section, one place to look.
- `MutexGuard` makes lock scope visible and releases automatically on early return/panic.
- The design teaches the exact problem Redis avoids by being single-threaded.

**Bad**

- A global lock serializes all commands; throughput will plateau under contention.
- Holding the lock too long (especially across I/O) stalls every client. This is a
  deliberate trap we will test for.
- A panicking thread poisons the mutex; we must decide how to handle that.

## Revisit

After phase 6, measure with many concurrent clients. If the single lock is the bottleneck,
evaluate `RwLock` or sharding in a follow-up ADR. Do not optimize before measuring.
