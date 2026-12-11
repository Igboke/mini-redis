# Phase 0 — Orientation

> **Time:** 2–4 hours, spread over a couple of days. No code yet.
> **Goal:** be able to picture the whole system before we build any of it.

## The one-paragraph version

We are going to build a server that speaks Redis's language. A **server** is a program that
waits for other programs (**clients**) to connect over the network and ask it to do
something. Our server will keep a dictionary of keys and values in memory, understand a
small set of commands (`SET`, `GET`, `DEL`, …), and reply in Redis's wire format. By the
end you will have built every layer yourself: the socket, the protocol parser, the command
dispatcher, the shared store, expiry, and saving to disk.

That is the whole project. The rest of this document explains the pieces and how we will
learn them.

---

## 1. What Redis actually is

Redis is an **in-memory key → value store**. Think of a giant dictionary that lives in a
program's memory:

```text
"user:42:name"  →  "Daniel"
"page:home"     →  "<html>...</html>"
"visits"        →  "153"
```

Programs talk to it over the network. They do not read its memory directly; they send
commands like `GET user:42:name` and receive the value.

Why people use it:

- **Speed.** Data is in RAM, so a lookup takes microseconds instead of a disk seek.
- **Shared state.** Several processes (web workers, background jobs) can share one store.
- **Simple operations.** Counters, caches, sessions, rate limits, queues.
- **Expiry.** "Forget this key in 10 minutes" is a built-in operation.

The important trade-off: **RAM is fast but volatile**. If the process dies, the data is
gone — unless the server writes it to disk. That is why Redis has persistence options, and
why phase 6 exists.

### A real session

```console
$ redis-cli -p 6381 PING
PONG
$ redis-cli -p 6381 SET name daniel
OK
$ redis-cli -p 6381 GET name
"daniel"
$ redis-cli -p 6381 INCR counter
(integer) 1
$ redis-cli -p 6381 INCR counter
(integer) 2
$ redis-cli -p 6381 EXPIRE name 10
(integer) 1
$ redis-cli -p 6381 TTL name
(integer) 10
```

`redis-cli` is a client. It connects over TCP, sends commands in a format called **RESP**,
and prints the replies. Our server will accept the same commands from the same client.

---

## 2. What our mini version will do

A focused subset, enough to learn every layer:

| Command | Meaning | Phase |
|---------|---------|-------|
| `PING` | Liveness check; reply `PONG` | 3 |
| `ECHO msg` | Reply with `msg` | 3 |
| `SET key value` | Store a value | 3 |
| `GET key` | Read a value (or "nil") | 3 |
| `DEL key [key ...]` | Remove keys; reply with count removed | 3 |
| `EXISTS key [key ...]` | Count how many exist | 3 |
| `INCR key` | Treat value as integer, add 1 | 3 |
| `EXPIRE key seconds` | Delete key after a delay | 5 |
| `TTL key` | Seconds until expiry, `-1` if none, `-2` if missing | 5 |
| `SET key value EX seconds` | Store with expiry | 5 |

We will **not** build: clustering, replication, Lua scripting, streams, RESP3, TLS, access
control, or a server that handles 10,000 connections. Those are separate projects.

### Why this subset?

Every command exercises a different idea:

- `PING`/`ECHO`: the request/response loop, with no state.
- `SET`/`GET`/`DEL`: a shared map and ownership of bytes.
- `INCR`: read-modify-write, which is where concurrency bugs live.
- `EXPIRE`/`TTL`: time and background cleanup.
- Persistence: replaying the same commands after a restart.

---

## 3. The architecture

Here is the whole system, drawn once. Do not worry if not every box makes sense yet; we
will build them left to right.

```text
  redis-cli (client)                      our server process
  ┌──────────────┐                       ┌──────────────────────────────────────────┐
  │              │   TCP bytes           │                                          │
  │  GET name    │ ────────────────────▶ │  Listener ──▶ connection thread          │
  │              │                       │                  │                       │
  │              │                       │                  ▼                       │
  │              │                       │            RESP parser                   │
  │              │                       │                  │                       │
  │              │                       │                  ▼                       │
  │              │                       │            Command enum                  │
  │              │                       │                  │                       │
  │              │                       │                  ▼                       │
  │              │                       │            dispatcher ──▶ Store          │
  │              │                       │                  │        (HashMap)      │
  │              │                       │                  │             │         │
  │              │                       │                  ▼             ▼         │
  │              │ ◀──────────────────── │            RESP reply      AOF file      │
  │  "daniel"    │   TCP bytes           │                                          │
  └──────────────┘                       └──────────────────────────────────────────┘
```

### What happens for `GET name`

1. `redis-cli` opens a TCP connection to `127.0.0.1:6380` (our server's port; real Redis
   uses `6379` by default).
2. It writes the request as RESP bytes:
   `*2\r\n$3\r\nGET\r\n$4\r\nname\r\n`.
3. Our **listener** accepts the connection and hands it to a **connection thread**.
4. The thread reads bytes into a **buffer**. The bytes may arrive in pieces; the parser
   keeps asking for more until it has one complete **frame**.
5. The parser turns the frame into `Command::Get(b"name")`.
6. The **dispatcher** asks the **store** for the value.
7. The dispatcher builds a RESP reply: a bulk string, or a null bulk string if missing.
8. The thread writes the reply bytes to the socket and loops back to step 4.

Once you can narrate those eight steps, the project has no magic left in it.

### One deliberate difference from real Redis

Real Redis executes commands on a single thread and uses an event loop for network I/O.
We will use **one thread per connection** and protect the store with a **mutex** (a lock).
This is not the fastest design, but it makes concurrency visible: you will feel the lock,
see the contention, and understand exactly what Redis avoids. Phase 8 can compare the two
approaches with an async rewrite.

---

## 4. What "systems programming" means here

Systems programming is a fuzzy term. For this project it means **working directly with the
resources the operating system gives a process**, instead of letting a framework hide them:

| Concern | In mini-redis | Concepts you will meet |
|---------|---------------|------------------------|
| Communication | TCP sockets | listener, accept, port, byte stream, EOF |
| Data format | RESP | framing, length prefixes, binary safety, parsing |
| Concurrency | thread per client | threads, shared memory, mutex, data race, deadlock |
| Memory | `Vec<u8>`, `HashMap` | ownership, stack vs heap, allocation, borrowing |
| Failure | malformed input, disconnects | `Result`, error types, timeouts, partial reads |
| Durability | append-only file | `fsync`, buffering, crash recovery, torn writes |
| Operations | logs, limits, shutdown | signals, resource limits, observability |

This is **not** kernel development, driver writing, or embedded programming. It is the
layer just above the OS: sockets, files, threads, memory, and the failure modes that appear
when those are combined.

---

## 5. Why Rust for this?

Rust is a compiled language with three properties that matter here:

1. **Memory safety without a garbage collector.**
   No runtime pauses, no "who frees this?" bugs. The compiler tracks ownership.

2. **Data-race freedom.**
   The same ownership rules that prevent use-after-free also prevent two threads from
   mutating shared data without synchronization. The compiler rejects the bug before it
   runs.

3. **Errors are values.**
   `Result<T, E>` forces you to decide what happens when a socket closes or a file cannot
   be opened. There are no hidden exceptions.

It also has excellent tools: `cargo` (build/test/package), `rustc` (very good error
messages), `rustfmt` (formatting), and `clippy` (lints).

The cost is a steep learning curve. The **borrow checker** will reject programs that are
perfectly fine in Python, and the reasons will not always be obvious. That is normal. We
will slow down at exactly those moments, because that is where the learning is.

We are **not** using `async`/`await` in v1. Async is a second language layered on top of
Rust (futures, runtimes, pinning). You should understand threads and blocking I/O first.

---

## 6. How we will work

Every phase follows the same loop:

```text
  READ          PREDICT          BUILD            BREAK            EXPLAIN
phase sheet → what will  →  small steps,  →  change one  →  answer the
+ help-dev     happen?        compile often    thing on       "explain back"
                                               purpose        questions
```

### The rules

1. **One phase at a time.** No skipping. Each phase has a checklist.
2. **Type the code yourself.** Reading code feels like learning; typing it exposes what you
   do not actually know. The agent will show snippets, you reproduce them.
3. **Compile constantly.** `cargo check` after every small change. Do not write 100 lines
   and then compile.
4. **Predict before running.** Write down what you expect. Being wrong is the lesson.
5. **Break it on purpose.** Remove a `move`, hold a lock across a sleep, corrupt an AOF
   line. Then read the error and explain it.
6. **Explain it back.** At the end of each phase, answer five questions without notes. If
   you cannot, we revisit.
7. **Ask "why" any time.** "Why `Arc` and not `Rc`?" is exactly the right question.

### Where things live

| Place | Purpose |
|-------|---------|
| `AGENTS.md` | The contract: goal, rules, phase gate |
| `docs/roadmap.md` | The full plan with Why / Build / Learn / Google / Done |
| `docs/phases/` | One study sheet per phase, plus your notes |
| `docs/decisions/` | ADRs: choices, alternatives, trade-offs |
| `help-dev/` | Reading lists, glossary, debugging guide |

### Why write docs?

Because "I think I understand" and "I can explain it" are different states. Writing forces
the second one. The ADRs also stop us from re-litigating the same choice every week.

---

## 7. Phase 0 checklist

The detailed steps are in [`help-dev/phase-0.md`](../../help-dev/phase-0.md). Summary:

- [ ] Install the Rust toolchain with `rustup`; verify `rustc` and `cargo`.
- [ ] Set up an editor with `rust-analyzer`.
- [ ] Read/skim Rust Book chapters 1–4.
- [ ] Start a throwaway real Redis on port 6381 and talk to it with `redis-cli` and `nc`.
- [ ] Answer the questions below in `docs/phases/00-notes.md`.
- [ ] Be able to sketch the request path from client to store and back.

---

## 8. Questions to answer before phase 1

Rough answers are fine. The point is to surface what is unclear.

1. What is the difference between a **client** and a **server**?
2. What is a **TCP socket**? What is a **port**?
3. Why can't two threads modify the same `HashMap` at the same time without a lock?
4. What does `Result<T, E>` represent? Why does Rust prefer it to exceptions?
5. Trace `GET name`: what happens between pressing Enter in `redis-cli` and seeing
   `"daniel"`? (A rough sketch is enough.)
6. Why does Redis keep data in RAM, and what does it cost?

Write your answers in [`00-notes.md`](00-notes.md). We will correct them together.

---

## 9. What phase 1 looks like

Phase 1 is deliberately small: a program that listens on a port, accepts a connection,
reads a line, and sends the same line back. Then we add one thread per connection so two
clients can be served at once.

It will feel almost too simple. That is the point: it isolates **sockets**, **blocking
I/O**, and **threads** from protocols and data structures, so you can see each one clearly.

When you are ready, tell the agent **"phase 0 done"** and paste your answers. We will
review them, then run `cargo init` and start phase 1.
