# Phase 1 — A TCP echo server

> **Goal:** a program that listens on `127.0.0.1:6380`, accepts clients, reads bytes until
> a newline, echoes them back, and serves multiple clients with one thread per connection.
> **Time:** 2–4 hours. **Code size:** about 40 lines.

## Why this phase

Before protocols, commands, and data structures, we need to see the lowest layer with our
own eyes: a **socket**, a **blocking read**, and a **thread**. This phase is small on
purpose. Every line introduces a concept you will use for the rest of the project.

Do not skip the experiments. Reading about `move` is not the same as removing it and
reading the compiler error.

## The mental model

```text
nc / client ──TCP──▶ TcpListener ──accept()──▶ TcpStream ──BufReader──▶ Vec<u8>
                                                                            │
                                                write_all ◀─────────────────┘
```

- `TcpListener` waits for connections on an address and port.
- `accept()` returns one `TcpStream` per client.
- `BufReader` buffers reads from that stream.
- `Vec<u8>` holds the bytes we read.
- `write_all` sends bytes back.

## What you'll build

```text
$ cargo run
listening on 127.0.0.1:6380
client connected: 127.0.0.1:57012
hello
world
client disconnected: 127.0.0.1:57012
```

The `hello`/`world` lines are typed into `nc`; the server echoes them.

## Concepts

**Rust:** `Result<T, E>` and `?`, `use`, `fn`, `let`, `mut`, `Vec<u8>` vs `String`,
`loop`, `match`, `if let`, `BufReader`, the `Read`/`Write` traits, `thread::spawn`,
closures, `move`, ownership and borrowing in function signatures.

**Systems:** IP address, port, socket, connection, `bind`, `listen`, `accept`, blocking
I/O, byte streams vs message boundaries, EOF, file descriptors, one thread per connection,
detached threads.

---

## Step 0 — the Cargo project (already done)

We ran:

```bash
cargo init --name mini-redis
cargo run
```

`cargo run` printed `Hello, world!`. The project now contains:

| Path | Purpose |
|------|---------|
| `Cargo.toml` | Package metadata and dependencies |
| `Cargo.lock` | Exact dependency versions; commit it for a binary |
| `src/main.rs` | Entry point |
| `target/` | Build output; ignored by git |

`cargo run` builds and runs. `cargo check` only type-checks (faster while editing).

`src/main.rs` currently contains:

```rust
fn main() {
    println!("Hello, world!");
}
```

`fn main` is where the program starts. `println!` is a **macro** (the `!`), not a function;
the compiler expands it into printing code.

---

## Step 1 — listen and accept one connection

Replace the contents of `src/main.rs` with:

```rust
use std::io;
use std::net::TcpListener;

fn main() -> io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:6380")?;
    println!("listening on {}", listener.local_addr()?);

    let (stream, addr) = listener.accept()?;
    println!("client connected: {addr}");
    drop(stream);

    Ok(())
}
```

### Line by line

- `use std::io;` brings the `io` module into scope. `io::Result<T>` is shorthand for
  `Result<T, io::Error>`.
- `fn main() -> io::Result<()>` says `main` can fail. `()` is the **unit type**: it means
  "no value". Success is `Ok(())`.
- `TcpListener::bind("127.0.0.1:6380")` asks the OS to reserve that IP and port and listen
  for connections. It returns a `Result`, because the port may be busy or the address may
  be invalid.
- `?` means: if the result is `Err`, return that error from `main` now; if it is `Ok`,
  unwrap the value and continue. It is a `match` in disguise, not an exception.
- `listener.local_addr()?` asks the OS which address it actually bound. This is useful
  when you ask for port `0` and the OS chooses one.
- `listener.accept()?` **blocks** until a client connects. It returns a tuple:
  `(TcpStream, SocketAddr)`. The `TcpStream` is the connection; the address identifies
  the client.
- `drop(stream)` closes the connection immediately. Dropping a `TcpStream` closes its
  **file descriptor**; Rust does this automatically at the end of scope.
- `Ok(())` reports success to the caller (the OS).

### Try it

```bash
cargo run
```

In another terminal:

```bash
nc 127.0.0.1 6380
```

The server prints the client's address and exits; `nc` sees the connection close.

**Checkpoint:** explain why `main` returns a `Result` and what `?` does.

---

## Step 2 — read and echo

Now keep the connection open and echo each line. Replace `src/main.rs` with:

```rust
use std::io::{self, BufRead, BufReader, Write};
use std::net::{TcpListener, TcpStream};

fn handle_client(stream: TcpStream) -> io::Result<()> {
    let peer = stream.peer_addr()?;
    println!("client connected: {peer}");

    let mut reader = BufReader::new(stream);
    let mut line = Vec::new();

    loop {
        line.clear();
        let n = reader.read_until(b'\n', &mut line)?;
        if n == 0 {
            println!("client disconnected: {peer}");
            break;
        }
        reader.get_mut().write_all(&line)?;
    }

    Ok(())
}

fn main() -> io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:6380")?;
    println!("listening on {}", listener.local_addr()?);

    let (stream, addr) = listener.accept()?;
    println!("accepted {addr}");
    handle_client(stream)?;

    Ok(())
}
```

### Line by line

- `handle_client(stream: TcpStream) -> io::Result<()>` takes **ownership** of the
  connection. When the function returns, `stream` is dropped and the socket closes.
- `stream.peer_addr()?` returns the client's address.
- `BufReader::new(stream)` wraps the stream in a buffered reader. `BufReader` owns the
  stream and reads ahead in chunks, which is much faster than one syscall per byte.
- `Vec::new()` creates an empty growable byte buffer. It lives on the heap.
- `loop { ... }` repeats forever until a `break`.
- `line.clear()` empties the vector but keeps its allocated capacity, so we reuse memory
  instead of allocating a new buffer each time.
- `reader.read_until(b'\n', &mut line)?` reads bytes from the socket until it sees a
  newline byte (inclusive) or reaches EOF. It appends them to `line` and returns how many
  bytes it read. `&mut line` lets it modify the buffer.
- `n == 0` means **EOF**: the client closed its side and there are no more bytes. (A read
  returning zero is the standard "end of stream" signal.)
- `reader.get_mut()` borrows the underlying `TcpStream` back from the `BufReader` so we can
  write to it. The bytes already buffered inside `BufReader` stay there for the next read.
- `reader.get_mut().write_all(&line)?` writes every byte. `write` alone may write only
  part of the buffer; `write_all` loops until everything is sent or an error occurs.
  `&line` (a `&Vec<u8>`) coerces to `&[u8]`, which is what `write_all` expects.
- `break` leaves the loop; `Ok(())` reports a normal end.

### Why `Vec<u8>` and not `String`?

A `String` must contain valid UTF-8. A client can send any bytes at all, and Redis keys and
values are **byte strings**, not necessarily text. `Vec<u8>` stores arbitrary bytes without
validation. `read_until` writes bytes, so a `Vec<u8>` is the natural buffer.

### Try it

```bash
cargo run
```

In another terminal:

```bash
nc 127.0.0.1 6380
hello
world
```

You should see `hello` and `world` echoed back. Press `Ctrl-D` to close the connection;
the server logs the disconnect.

**Checkpoint:** explain what `read_until` returns and why `write_all` is safer than
`write`.

---

## Step 3 — one thread per connection

Right now `main` handles one client and exits. To serve many clients, accept in a loop and
spawn a thread for each connection.

Replace `main` (keep `handle_client` from step 2) with:

```rust
use std::io::{self, BufRead, BufReader, Write};
use std::net::{TcpListener, TcpStream};
use std::thread;

fn handle_client(stream: TcpStream) -> io::Result<()> {
    let peer = stream.peer_addr()?;
    println!("client connected: {peer}");

    let mut reader = BufReader::new(stream);
    let mut line = Vec::new();

    loop {
        line.clear();
        let n = reader.read_until(b'\n', &mut line)?;
        if n == 0 {
            println!("client disconnected: {peer}");
            break;
        }
        reader.get_mut().write_all(&line)?;
    }

    Ok(())
}

fn main() -> io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:6380")?;
    println!("listening on {}", listener.local_addr()?);

    for stream in listener.incoming() {
        match stream {
            Ok(stream) => {
                thread::spawn(move || {
                    if let Err(e) = handle_client(stream) {
                        eprintln!("connection error: {e}");
                    }
                });
            }
            Err(e) => eprintln!("accept error: {e}"),
        }
    }

    Ok(())
}
```

### New ideas

- `listener.incoming()` is an iterator over incoming connections. Each item is a
  `Result<TcpStream, io::Error>` because accepting can fail.
- `for stream in listener.incoming()` runs forever (a listener does not "finish").
- `match stream { Ok(stream) => ..., Err(e) => ... }` handles both cases. The `Err` arm
  prints and continues instead of killing the server.
- `thread::spawn(move || { ... })` starts a new OS thread that runs the closure. The main
  thread goes back to accepting clients immediately.
- `move` forces the closure to take **ownership** of every variable it uses. In this exact
  code it is technically optional: the body calls `handle_client(stream)`, which consumes
  `stream`, so closure capture inference already captures it by value. Removing `move`
  compiles.
- `move` is still the idiomatic choice for spawned threads: it makes ownership explicit and
  guarantees the closure does not borrow anything from the surrounding scope. If the body
  only borrowed `stream` (for example, `println!("{:?}", stream.peer_addr())`), removing
  `move` would fail with E0373: "closure may outlive the current function, but it borrows
  `stream`". Step 4 shows both versions.
- The closure returns `()`; it prints errors with `eprintln!` (stderr) instead of
  propagating them. A panic in one thread does not kill the process by default.
- Threads are **detached**: we never call `join`. When `main` returns, the process exits
  and all threads die. Graceful shutdown comes in phase 7.

### Try it

```bash
cargo run
```

Open two terminals:

```bash
nc 127.0.0.1 6380   # terminal A
nc 127.0.0.1 6380   # terminal B
```

Type in both. Each connection gets its own thread and its own echo. Close one; the other
keeps working.

**Checkpoint:** explain why `move` is required and what would happen without it.

---

## Step 4 — break it on purpose

Do these, one at a time, and read the output:

1. **Remove `move`** from the closure and run `cargo check`. It compiles — why? Because
   `handle_client(stream)` consumes `stream`, so the closure captures it by value anyway.
   Then change the body to **borrow** the stream instead:

   ```rust
   thread::spawn(|| {
       println!("peer = {:?}", stream.peer_addr());
   });
   ```

   Now `cargo check` fails with E0373: the closure borrows `stream`, which is dropped at
   the end of the loop iteration. Put `move` back and watch it compile. Write down the
   exact error.
2. **Run two servers at once.** The second one fails with `AddrInUse`. Why can only one
   process listen on the same IP:port by default?
3. **Type a line without pressing Enter, then press `Ctrl-D`.** What gets echoed? Why does
   `read_until` return the partial line before EOF?
4. **Kill `nc` with `Ctrl-C`.** Does the server log a disconnect or an error? You may see
   `Connection reset by peer`; that is TCP telling you the peer vanished without a clean
   close.
5. **Print the bytes:** add `println!("line = {:?}", line);` before the echo. `{:?}` is
   debug formatting. What does it show for `hello\n`? (Numbers and characters, including
   the newline byte.)

If something surprises you, write it in `01-notes.md`.

---

## Explain back

Answer these without looking. Rough sentences are fine.

1. What is the difference between a `TcpListener` and a `TcpStream`?
2. What does `accept()` block on, and what does it return?
3. Why use `Vec<u8>` instead of `String` for the buffer?
4. What does `?` do in `handle_client`? What happens to an error in the thread closure?
5. Why is `move` used here? When would removing it actually fail?
6. What does `read_until` return on EOF, and how do we detect it?
7. What happens to the socket when the `TcpStream` is dropped?

---

## Done when

- [ ] `cargo run` prints `listening on 127.0.0.1:6380`.
- [ ] `nc 127.0.0.1 6380` echoes lines.
- [ ] Two clients work at the same time.
- [ ] Disconnecting one client does not kill the server.
- [ ] `cargo fmt --check` is clean.
- [ ] You answered the explain-back questions.
- [ ] `docs/phases/01-notes.md` has your notes, including the E0373 error.
- [ ] Commit: `phase 1: echo server with thread per connection`.

---

## Google prompts

- `rust TcpListener TcpStream example`
- `rust BufReader read_until`
- `rust thread spawn move closure`
- `what is blocking I/O`
- `what is EOF on a TCP socket`
- `rust result question mark operator`
- `what is a file descriptor`
- `TCP byte stream vs message boundaries`

## Notes

Write in [`01-notes.md`](01-notes.md). Include the exact compiler error from the `move`
experiment and anything that surprised you.
