# Glossary

Plain-English definitions of the terms used in this project. Terms are added as they come
up. When a phase introduces a new word, add it here.

---

**ADR (Architecture Decision Record)** — A short note recording a design choice, the
alternatives, and the consequences. Lives in `docs/decisions/`.

**AOF (append-only file)** — A log of every write command, appended to disk. On startup the
server replays it to rebuild its state. See ADR 0004.

**Arc** — "Atomically reference counted" smart pointer. Lets several threads own the same
value; the value is freed when the last owner drops it. Analogy: several people hold keys
to one locker.

**async / await** — Rust syntax for writing code that can pause while waiting, without
dedicating a thread to the wait. Needs a runtime such as Tokio. We do not use it until
phase 8.

**Backpressure** — What happens when a producer sends faster than a consumer can handle.
TCP slows the sender; a server may also refuse new work or bound its queues.

**Blocking** — A call that does not return until it can make progress. Reading an empty
socket blocks the thread until bytes arrive.

**Borrow** — Using a value without taking ownership of it: `&value` (shared) or
`&mut value` (exclusive). The borrow checker enforces that references stay valid.

**Buffer** — A region of memory holding bytes in transit, e.g. bytes read from a socket but
not yet parsed.

**Byte** — 8 bits, values 0–255. Networks carry bytes; text is one possible interpretation
of them. Redis keys and values are byte strings, not necessarily UTF-8.

**Cargo** — Rust's build tool and package manager. `cargo build`, `cargo run`, `cargo test`,
and dependency management all go through it.

**Client** — A program that connects to a server and sends requests. `redis-cli` is one.

**Concurrency** — Multiple tasks making progress in overlapping time. They may or may not
run at the exact same instant (that is *parallelism*).

**Crate** — A Rust package (library or binary). The standard library is the `std` crate.

**Critical section** — Code that must not run concurrently with itself because it touches
shared state. In our project: the code holding the store's mutex.

**Data race** — Two threads access the same memory, at least one writes, and there is no
synchronization. It is undefined behavior in C; Rust prevents it at compile time.

**Deadlock** — Two or more threads wait forever for locks the others hold. Often caused by
acquiring locks in different orders, or holding one lock while waiting for another.

**Enum** — A type with a fixed set of variants, each of which may carry data. Example:
`Frame::Integer(i64)`. Enums plus `match` model protocol messages and state machines.

**EOF (end of file)** — For a socket, the peer closed its side. A read returns `0` bytes.
Our connection loop treats it as "client disconnected".

**File descriptor** — A small integer the OS uses to refer to an open file, socket, or pipe.
On Unix, sockets are file descriptors too.

**Frame** — One complete protocol message. TCP gives us a byte stream with no message
boundaries; the parser's job is to find frames.

**fsync** — Ask the OS to flush buffered file data to durable storage. Without it, a crash
can lose writes the program thought were saved.

**HashMap** — A key → value map with average O(1) lookup. Backed by a hash function. This
is our store's core data structure.

**Heap / stack** — The stack is fast, automatic, and per-call (local variables, fixed
size). The heap is dynamic, allocated explicitly, slower, and can be shared (e.g. `Vec`,
`String`, `Box`).

**Lifetime** — A compile-time label describing how long a reference is valid. Lifetimes
prevent dangling references; you will meet them when functions return references.

**Listener** — A socket that waits for incoming connections. `TcpListener::accept()`
returns a new `TcpStream` for each client.

**Lock** — A synchronization primitive that lets only one thread enter a critical section
at a time.

**match** — Rust's pattern-matching expression. It must be exhaustive: every enum variant
is handled (or a `_` wildcard is used).

**Module** — A namespace that organizes code, usually one per file (`mod protocol;`).
Modules control visibility (`pub`) and keep `main.rs` small.

**Mutex** — "Mutual exclusion" lock. `mutex.lock()` returns a `MutexGuard`; only one guard
can exist at a time; dropping the guard unlocks.

**MutexGuard** — The handle returned by `lock()`. It dereferences to the protected value
and unlocks automatically when it goes out of scope (RAII).

**Option** — `Option<T>` is either `Some(T)` or `None`. Used for "may be absent", e.g. a
key with no expiry.

**Ownership** — Rust's core rule: every value has exactly one owner; when the owner goes
out of scope, the value is dropped. Assigning or passing by value *moves* ownership;
borrowing does not.

**Panic** — An unrecoverable error that stops the current thread (and unwinds by default).
Use it for bugs, not for bad user input.

**Parse / serialize** — Parse: bytes → structured value. Serialize: structured value →
bytes.

**Pipelining** — A client sends several requests without waiting for the replies, then
reads them in order. Our connection loop handles this naturally.

**Port** — A 16-bit number identifying a service on a host. Redis's default is 6379;
mini-redis uses 6380, and the reference Redis in phase 0 runs on 6381.

**Protocol** — An agreed format and order for messages. RESP defines both.

**Race condition** — A bug whose result depends on timing, even if no data race exists.
Example: check-then-act on a key without holding the lock for both steps.

**RAII** — "Resource Acquisition Is Initialization": a value owns a resource and releases it
in `Drop`. Rust uses this for locks, files, and sockets, so cleanup happens on early return
and panic.

**RESP** — REdis Serialization Protocol. A text/binary hybrid: type prefix, optional length,
payload, `\r\n`. See ADR 0002.

**Result** — `Result<T, E>` is either `Ok(T)` or `Err(E)`. Errors are ordinary values, so
the compiler can force you to handle them.

**Send / Sync** — Marker traits. `Send`: a value can be moved to another thread. `Sync`: a
value can be shared by reference across threads. `Arc<Mutex<T>>` is both when `T` is
`Send`.

**Server** — A program that listens for connections and serves requests.

**Socket** — The OS endpoint for network communication, identified by an IP address and a
port. A connected socket is a two-way byte stream.

**Struct** — A named collection of fields, e.g. `struct Entry { value: Vec<u8>, ... }`.

**TCP** — A reliable, ordered, two-way **byte stream** between two endpoints. It does not
preserve message boundaries; that is the application protocol's job.

**Thread** — An independent flow of execution inside a process. Threads share memory, which
is why synchronization is needed.

**Trait** — A set of methods a type can implement; similar to an interface. `Display`,
`From`, and `Send` are traits.

**UTF-8** — A variable-width encoding of Unicode text. Not every byte sequence is valid
UTF-8, which is one reason Redis treats keys/values as raw bytes.

**Unix timestamp** — The number of seconds (or milliseconds) since 1970-01-01 00:00:00 UTC.
Useful for storing absolute expiry times in a file.

**Vec** — A growable array stored on the heap. `Vec<u8>` is our byte buffer type.
