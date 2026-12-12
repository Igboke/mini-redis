# Phase 0 — My notes

Fill this in as you go. Rough notes are fine; the goal is to make your thinking visible.
Do not let the agent write this file for you.

- **Started:**
- **Finished:**

## Answers to the six questions

### 1. What is the difference between a client and a server?

a client sends requests while the server receives it, processes it and can send a response

### 2. What is a TCP socket? What is a port?

a port directs incoming network traffic to a service or app. TCP combines ip address and port in the operationg syste, (guess)

### 3. Why can't two threads modify the same HashMap at the same time without a lock?

it leads to race conditions

### 4. What does `Result<T, E>` represent? Why does Rust prefer it to exceptions?

In Rust, Result<T, E> represents an operation that can either succeed with a value of type T or fail with an error of type E. Rust prefers it over exceptions because it makes errors visible in function signatures and forces you to handle them explicitly, avoiding hidden control-flow jumps or unexpected crashes.

### 5. Trace `GET name` from Enter to the printed value.

1. **Input & Read:**
2. **Parse:**
3. **Encode & Send:**
4. **Lookup:**
5. **Respond & Print:**

### 6. Why does Redis keep data in RAM, and what does it cost?

sub-millisecond latency and high throughput by avoiding disk I/O bottlenecks. In exchange for that speed, it imposes higher memory costs, strict capacity ceilings bounded by physical RAM, and persistence/durability trade-offs.

## Things that confused me

<!-- bullet points -->

## "Aha" moments

<!-- bullet points -->

## Questions for the agent

<!-- bullet points -->

---

## Reviewer notes (agent)

> Added after Daniel's answers. The answers above are untouched. These are corrections and
> extensions, like a teacher's comments on a submitted exercise.

### Q1 — client/server

Correct. One extension: a server usually listens on a known address and port, and can serve
many clients. Later (pub/sub) it can also push messages without a request. The
request/response pattern is the common case, not a law of nature.

### Q2 — port vs socket vs TCP

Your sentence "a port directs incoming network traffic to a service or app" is basically
right: the OS uses the destination port to choose which socket receives the data.

The correction: **TCP does not combine the IP address and port — a socket does.**

- **IP address** — which host on the network.
- **Port** — which service/process on that host (0–65535).
- **Socket** — the OS endpoint, identified by IP + port. A TCP connection is identified by
  four values: source IP:port and destination IP:port.
- **TCP** — the transport protocol that provides a reliable, ordered, two-way byte stream.
  It uses IP for addressing and ports for multiplexing.

Analogy: IP = building address, port = apartment number, socket = the mailbox, TCP = the
courier that guarantees the letters arrive in order.

### Q3 — the mechanism behind the race

"Race conditions" is the right category, but the specific failure is a **lost update**:

```text
Thread A reads counter = 0
Thread B reads counter = 0
Thread A writes 1
Thread B writes 1        // expected 2, actual 1
```

At the memory level this is a **data race**: two threads access the same memory, at least
one writes, with no synchronization. Rust rejects that at compile time. A mutex makes the
whole read-modify-write one atomic operation.

Important distinction for phase 4: a mutex around two *separate* operations can still leave
a race condition. The lock must cover the whole check-then-act sequence.

### Q4 — Result

Correct. Additions:

- `Result<T, E>` is an enum: `Ok(T)` or `Err(E)`.
- `?` is shorthand for "if this is `Err`, return it from the function now."
- `panic!` still exists for bugs. The difference is that *expected* failures are part of the
  type and cannot be silently ignored.

### Q5 — answered in chat

Your trace is correct in its broad strokes. Refinements:

- **Step 1:** pressing Enter hands the line to `redis-cli`; `redis-cli` parses its own
  command-line syntax and decides what to send. The server never sees the text `GET name`;
  it sees RESP bytes.
- **Step 2:** the client does not validate the command against the store. It may check its
  own syntax, but the server is the authority on whether `GET` exists and whether the
  number of arguments is correct.
- **Step 3:** the bytes are `*2\r\n$3\r\nGET\r\n$4\r\nname\r\n`. TCP carries a byte stream;
  it may split or merge those bytes, so the server needs a buffer and a parser that waits
  for a complete **frame**.
- **Step 4:** the server accepts the TCP connection, reads bytes in a connection thread,
  parses one frame, turns it into `Command::Get(b"name")`, and locks the store for the
  lookup. Keys are bytes, not necessarily UTF-8 text.
- **Step 5:** the reply is a RESP bulk string: `$6\r\ndaniel\r\n`, or `$-1\r\n` for a
  missing key. `redis-cli` decodes it and prints `"daniel"` or `(nil)`.

The one missing word in your trace is **frame**: TCP gives bytes, not messages; the
parser's job is to find the complete RESP frame. That is the core of phase 2.

### Q6 — RAM

Correct. Additions: RAM is volatile, so persistence (AOF/RDB) and replication are the
mitigations. Memory costs more per GB than disk, and capacity is bounded, so Redis needs
eviction policies when it is full.

### `match` and `loop` — refinement

Your `match` description ("similar to case") is a good start, but Rust's `match` is more
than a switch:

- It is an **expression**: it produces a value.
- It matches **patterns**, not only equality: `Some(x)`, `Ok(v)`, ranges, tuples, enums.
- It must be **exhaustive**: every possible value must be handled, or you add `_`.
- Arms can bind variables and destructure.

```rust
let label = match guess.cmp(&secret) {
    Ordering::Less => "too small",
    Ordering::Greater => "too big",
    Ordering::Equal => "correct",
};
```

`loop` is an **infinite** loop: there is no condition in the header. You leave it with
`break`, and `break value` can return a value from the loop. `while` is the loop with a
condition in the header.

```rust
let answer = loop {
    if ready() {
        break 42;
    }
};
```

In the guessing game, the `break` inside `Ordering::Equal` is what ends the program. If you
used `while` or `for`, the exit condition would be in the header instead.

### Cargo and dependencies

There was a misunderstanding: **Cargo is not banned.** Cargo is Rust's build tool, and we
use it from phase 1. ADR 0005 says we avoid *third-party dependencies* in the mini-redis
project at first, so that we learn the standard library. A scratch exercise like the
guessing game may use `cargo` and `rand` freely.
