# ADR 0001: Standard-library blocking I/O and one thread per connection

- **Status:** Accepted
- **Date:** 2026-12-11
- **Phase:** 1 (applies through phase 7)

## Context

We need to serve multiple clients at once. Rust offers several models:

- blocking I/O with one OS thread per connection;
- an event loop over non-blocking sockets (what Redis actually does);
- an async runtime such as Tokio.

The learner is new to Rust and to systems programming. The network layer should expose
control flow that can be read top to bottom and debugged with ordinary tools.

## Decision

For phases 1–7 we will use `std::net` with **blocking sockets** and
`std::thread::spawn` for **one thread per connection**. Async is a possible phase 8
rewrite, after the threaded version is understood.

## Alternatives considered

| Alternative | Why not (for now) |
|-------------|-------------------|
| Tokio / async-std | Adds `async`/`await`, futures, a runtime, and pinning before the learner has seen ownership. Excellent later. |
| `mio` event loop | Closest to real Redis, but epoll/kqueue, readiness, and state machines at once is too much. |
| Single-threaded accept loop | Cannot serve two clients concurrently; hides the need for shared-state reasoning. |

## Consequences

**Good**

- Every request has a visible call stack: accept → read → parse → dispatch → write.
- Panics and backtraces point at real code, not a runtime scheduler.
- We are forced to confront shared state, locks, and lock scope — which is the point.
- No dependencies, so the build stays fast and the supply chain stays empty.

**Bad**

- Each connection costs a thread (a stack reservation, plus kernel scheduling).
- A slow or idle client holds a thread; a few thousand connections would hurt.
- This is *not* how Redis scales. Redis runs commands on one thread and uses an event
  loop for I/O.
- We will need a mutex around the store, which real Redis avoids by being single-threaded.

## Revisit

At phase 8, after the threaded server is complete, optionally rebuild the network layer
with Tokio and compare throughput, code shape, and debuggability. That comparison is the
lesson; do not rewrite earlier.
