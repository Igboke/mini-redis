# Phase 1 — My notes

Fill this in as you go. The agent will append `Reviewer notes` below; your answers stay
untouched.

- **Started:**
- **Finished:**

## What I built

i built an echo server. we have a functin that handle client connection and one that acts as the server, typing text into the client gets it echoed back to you

## The E0373 experiment

Paste the exact compiler error you saw when you removed `move`:

```text
i removed move and it compiled successfully
```

What does the error mean in your own words?

no error seen

## Explain-back answers

### 1. `TcpListener` vs `TcpStream`

TcpListener is the server-side acceptor that binds to a local address/port and waits (accept) for incoming client connections. TcpStream is the active bidirectional byte-stream connection—used on both the client (after connecting) and the server (for each accepted client)—to read and write data over TCP.

### 2. What does `accept()` block on and return?

In Rust's std::net::TcpListener, accept() blocks the calling thread until the operating system kernel places a completed incoming TCP connection (one that has finished the three-way handshake) into the socket's accept queue—or until a socket/OS error occurs.

### 3. Why `Vec<u8>` instead of `String`?

Using Vec<u8> (raw bytes) instead of String (guaranteed valid UTF-8) for network buffers, wire protocols, and stored values avoids unnecessary validation overhead and handles arbitrary binary data safely.

### 4. What does `?` do in `handle_client`?

In a function like handle_client that returns a Result<..., E>, the ? operator is shorthand for unpacking an Ok(value) or returning early with an Err(err).

### 5. Why does the closure need `move`?

i dont think it does, because handle_client(stream) consumes stream.

### 6. What does `read_until` return on EOF?

Ok(0) if zero bytes were read before EOF—meaning the stream was already at EOF when the call started and buf gets no new bytes appended.

Ok(n) (where n > 0) if some bytes were read before EOF without encountering the delimiter—those n bytes are appended to buf, and the next call to read_until will return Ok(0).

### 7. What happens when the `TcpStream` is dropped?

the connection closes and resources are freed

## Things that confused me

<!-- bullet points -->

## "Aha" moments

<!-- bullet points -->

## Questions for the agent

<!-- bullet points -->

---

## Reviewer notes (agent)

> Your answers above are untouched. These are corrections and extensions.

### What I built

Correct: `handle_client` owns one connection and runs the read/echo loop; `main` accepts
and spawns a thread per client. That is the core of the phase.

### The E0373 experiment — you are right, and my phase sheet was wrong

Removing `move` from **this exact code** compiles. That is a subtle and important point. I
have corrected `01-echo-server.md`.

Why it compiles:

- A closure captures each variable in the least restrictive way that still works.
- `handle_client(stream)` **consumes** `stream`, so the closure must capture it by value,
  even without the `move` keyword.
- `move` forces by-value capture for every used variable. It is not the only way to get
  by-value capture, but it is the explicit, idiomatic choice for `thread::spawn`.

To actually see E0373, make the closure **borrow** instead of consume:

```rust
thread::spawn(|| {
    println!("peer = {:?}", stream.peer_addr());
});
```

`peer_addr` takes `&self`, so the closure borrows `stream`. The thread may outlive the
current loop iteration, so the compiler rejects it. I verified this on your machine:

```text
error[E0373]: closure may outlive the current function, but it borrows `stream`,
              which is owned by the current function
help: to force the closure to take ownership of `stream` ..., use the `move` keyword
```

Add `move` and it compiles. So: `move` is recommended, but in this code it is not strictly
required because the body already moves the stream.

### Q1 — `TcpListener` vs `TcpStream`

Correct. Add: the listener is bound to a local address and is not itself a connection;
`accept()` creates a new `TcpStream` for each client. `TcpStream` implements `Read` and
`Write`, which is how we read and echo bytes.

### Q2 — `accept()`

Correct about blocking. The question also asks what it returns:
`io::Result<(TcpStream, SocketAddr)>`. The stream is the connection; the address is the
client's IP:port.

### Q3 — `Vec<u8>` vs `String`

Correct. Add the project-specific reason: Redis keys and values are **binary-safe**. A key
does not have to be UTF-8, so `String` would reject valid data.

### Q4 — `?`

Correct. Add: `?` only works in a function that returns `Result` (or `Option`), and it
converts the error with `From` when needed. It is an early return, not an exception.

### Q5 — `move`

Your reasoning is correct for this code. See the E0373 note above. The nuance: `move` is
still recommended because it makes ownership explicit and prevents the closure from
borrowing anything from the surrounding scope.

### Q6 — `read_until` on EOF

Correct. Add: if the delimiter is found, the delimiter byte is included in the bytes
appended to the buffer. `Ok(0)` happens only when EOF is reached before any bytes are read.

### Q7 — dropping `TcpStream`

Correct. The file descriptor is closed. If the stream was cloned with `try_clone`, the
connection stays open until the last clone is dropped.

### Status

`cargo check` and `cargo fmt --check` pass. I ran the server and connected with `nc`; the
echo and disconnect logging work. Before calling phase 1 done:

- [ ] Open two `nc` sessions at once and confirm they are independent.
- [ ] Commit the phase 1 work.

