# Phase 0 — Setup and first contact

**Goal:** a working Rust toolchain, an editor that helps, and hands-on time with a real
Redis server before writing any Rust.

**Time:** 2–4 hours. Do it in two sittings if that feels better. Do not rush the reading;
do not skip the hands-on part.

---

## 1. Install the Rust toolchain

We use **rustup**, the official installer and version manager. It installs three things:

| Tool | Job |
|------|-----|
| `rustup` | Installs/updates toolchains (stable, beta, nightly) and components |
| `rustc` | The compiler: turns `.rs` files into a binary |
| `cargo` | Build system + package manager: `build`, `run`, `test`, dependencies |

On Ubuntu 24.04, install the C linker first (Rust needs a system linker):

```bash
sudo apt update
sudo apt install -y build-essential curl
```

Then install rustup:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

The script asks how to proceed. Choose **1) Proceed with standard installation**.

What this does: downloads `rustup`, installs a stable toolchain into `~/.rustup`, puts
`cargo`/`rustc` in `~/.cargo/bin`, and adds that directory to your shell's `PATH`.

Load the new `PATH` in the current terminal (or close and reopen it):

```bash
source "$HOME/.cargo/env"
```

Verify:

```bash
rustc --version
cargo --version
rustup show
```

Expected: a version number for each, and a "stable" toolchain. If `rustc` is not found,
the `PATH` was not updated; reopen the terminal or re-run the `source` line.

> **Why not `sudo apt install rustc`?** Ubuntu's package is usually older and does not
> include `rustup`/`cargo` integration. rustup gives you the current stable compiler and
> easy updates (`rustup update`).

---

## 2. Set up an editor

Pick one and learn five shortcuts. The important feature is **inline compiler errors**.

**VS Code** (recommended if you are new to editors):

1. Install VS Code.
2. Install the **rust-analyzer** extension (publisher: The Rust Programming Language).
3. Enable "Format On Save".
4. Open the repository folder: `code /home/daniel/mini-redis`.

**Zed** or **Neovim + rust-analyzer** are also fine. Do not spend hours configuring; a
plain editor plus `cargo check` in a terminal is enough to learn.

Why this matters: rust-analyzer underlines type errors as you type, shows function
signatures, and lets you jump to definitions. That shortens the feedback loop, which is the
single biggest factor in learning speed.

---

## 3. Terminal warm-up

You will live in a terminal. Make sure these are comfortable:

```bash
pwd                 # where am I?
ls -la              # what is here? (-l long, -a include hidden)
cd docs             # go into docs
cd ..               # go up one level
cat README.md       # print a file
```

Also learn: `Ctrl-C` (interrupt the running program), `Ctrl-D` (end input / EOF),
`Tab` (autocomplete), and the up-arrow history.

---

## 4. Put the project under version control

Git records snapshots of the project so you can experiment and go back. We will make one
commit per phase.

First check that your identity is configured:

```bash
git config --global user.name
git config --global user.email
```

If either prints nothing, set them:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Then initialize the repository and make the first commit:

```bash
git init
git add .
git commit -m "phase 0: project plan and orientation docs"
```

The `.gitignore` file already excludes build output (`target/`) and local database files, so
you will not accidentally commit compiled binaries or a large data file.

Useful commands:

```bash
git status          # what changed?
git diff            # exact line changes
git log --oneline   # short history
```

Do not worry about branches yet. One branch, one commit per phase.

---

## 5. Read (and type) the first Rust chapters

Read from **The Rust Book**: <https://doc.rust-lang.org/book/>

| Chapter | What to do | Why |
|---------|-----------|-----|
| 1. Getting Started | Read; install is already done | See the hello-world → cargo workflow |
| 2. Guessing Game | **Type it yourself**, run it, break it | First real program: `let`, `mut`, `match`, `loop`, `Result` |
| 3. Common Concepts | Skim | Variables, types, functions, `if`, loops |
| 4. Ownership | Read slowly | The core idea of Rust; we will revisit it constantly |

You do **not** need to memorize anything. Aim for "I have seen this word before" and
"this example makes sense". The project will make it concrete.

The guessing game uses the `rand` crate. That is fine for the tutorial; we will not add
dependencies to mini-redis yet.

Optional but useful: install **Rustlings** after phase 1 and do a few exercises per day.
<https://rustlings.rust-lang.org/>

---

## 6. Meet a real Redis

We will start a **throwaway** Redis server on port `6381` (mini-redis will use `6380`;
Redis's real default is `6379`). Persistence is disabled so it cannot write files, and the
separate port means the reference server can coexist with ours later.

In terminal 1:

```bash
redis-server --port 6381 --save "" --appendonly no
```

Leave it running. You should see a startup banner and `Ready to accept connections`.

In terminal 2, talk to it:

```bash
redis-cli -p 6381 PING
# PONG

redis-cli -p 6381 SET name daniel
# OK

redis-cli -p 6381 GET name
# "daniel"

redis-cli -p 6381 INCR counter
# (integer) 1

redis-cli -p 6381 INCR counter
# (integer) 2

redis-cli -p 6381 EXPIRE name 10
# (integer) 1

redis-cli -p 6381 TTL name
# (integer) 10   (may be 9 if a second passed)

redis-cli -p 6381 GET missing
# (nil)
```

### Look at the raw bytes

`redis-cli` hides the wire format. Use `nc` (netcat) to send the exact bytes:

```bash
printf '*1\r\n$4\r\nPING\r\n' | nc -q 1 127.0.0.1 6381
# +PONG
```

Decode it:

- `*1\r\n` — an array with **1** element.
- `$4\r\n` — a bulk string of length **4**.
- `PING\r\n` — the four bytes `P`, `I`, `N`, `G`.
- `\r\n` — carriage return + line feed, the terminator for every line in RESP.

The server replies `+PONG\r\n` (a **simple string**; the terminal hides the `\r\n`).

Try an inline command, which Redis also accepts:

```bash
printf 'PING\r\n' | nc -q 1 127.0.0.1 6381
# +PONG
```

And a request with two arguments:

```bash
printf '*3\r\n$3\r\nSET\r\n$4\r\nname\r\n$6\r\ndaniel\r\n' | nc -q 1 127.0.0.1 6381
# +OK
```

If your `nc` does not support `-q`, use `nc -w 1 ...` or:

```bash
printf '*1\r\n$4\r\nPING\r\n' | timeout 1 nc 127.0.0.1 6381
```

Stop the Redis server with `Ctrl-C` in terminal 1. This is exactly the protocol we will
parse in phase 2.

---

## 7. Google prompts

Do not read ten articles. Pick one good result per question and write **two sentences** in
your notes.

- `what is redis used for`
- `TCP vs UDP simply explained`
- `what is a socket and what is a port`
- `text protocol vs binary protocol`
- `Rust ownership explained`
- `stack vs heap memory`
- `what is a data race`
- `what is a blocking read`

Good places to land: the official Redis docs, the Rust Book, Beej's Guide, and MDN for
networking basics.

---

## 8. Answer the questions

Open [`../docs/phases/00-notes.md`](../docs/phases/00-notes.md) and fill in the six
questions from the orientation sheet. Rough answers are welcome. Mark anything you had to
guess — those are the best starting points for phase 1.

---

## 9. Checkpoint

You are ready for phase 1 when all of these are true:

- [ ] `rustc --version` and `cargo --version` work in a **fresh** terminal.
- [ ] `rustup show` reports a stable toolchain.
- [ ] Your editor shows inline Rust errors (test it on a file with a deliberate typo).
- [ ] You ran the guessing game and can explain `let`, `mut`, `match`, and `loop`.
- [ ] You talked to a real Redis with both `redis-cli` and raw RESP via `nc`.
- [ ] You can decode `*2\r\n$3\r\nGET\r\n$4\r\nname\r\n` by hand.
- [ ] You wrote answers to the six questions in `docs/phases/00-notes.md`.
- [ ] You can sketch the request path: client → TCP → listener → parser → command → store
      → reply → client.
- [ ] The repository is initialized with git and the phase 0 commit exists
      (`git log --oneline` shows it).

When the list is done, tell the agent **"phase 0 done"** and paste your answers. We will
review them, then initialize the Cargo project and start phase 1.

> **Do not run `cargo new` inside this folder yet.** Phase 1 uses `cargo init` so the
> existing docs and git history stay at the repository root.
