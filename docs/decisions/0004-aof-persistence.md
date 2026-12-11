# ADR 0004: Persist with an append-only file (AOF)

- **Status:** Accepted
- **Date:** 2026-12-11
- **Phase:** 6

## Context

The store lives in RAM and disappears when the process exits. We want the data to survive
a restart and, ideally, a crash. This is a durability problem, not just a "save a file"
problem: the OS may buffer writes, and a crash can cut a record in half.

Redis offers two main approaches: periodic snapshots (RDB) and an append-only command log
(AOF). We only need one for learning.

## Decision

Implement an **append-only file** in RESP format.

- After a mutating command succeeds, serialize the equivalent command and append it.
- Start with `flush + fsync` after every write (`appendfsync always`): correct but slow.
- Add an `everysec` mode with a background flusher once correctness is understood.
- On startup, replay the file in order before accepting clients.
- Store expirations as **absolute** Unix milliseconds (`PEXPIREAT` style) so replay does
  not extend a key's lifetime.
- If the final record is truncated, keep the valid prefix and log a warning.

## Alternatives considered

| Alternative | Why not (for now) |
|-------------|-------------------|
| Snapshot only (RDB-like) | Simpler, but loses all writes since the last snapshot; less instructive about logs. |
| Both AOF and snapshots | Twice the code and two recovery paths; defer. |
| `serde` + JSON | Adds a dependency and hides byte-level framing; also larger files. |
| Database (SQLite) | Moves the interesting problem into someone else's library. |
| No persistence | Misses a core systems topic: durability. |

## Consequences

**Good**

- The log is human-readable (RESP), so `cat` and `tail` are debugging tools.
- Replay is conceptually simple: run the same commands again.
- Teaches `fsync`, buffering, torn writes, and startup recovery.
- The file format is the protocol we already implemented; no second parser.

**Bad**

- The file grows without bound until we add compaction/rewrite.
- Replay time grows with history; startup can become slow.
- `always` is slow; `everysec` can lose up to a second of writes.
- Not all commands are deterministic to replay (ours are, but `INCR` depends on prior
  state; ordering handles it).

## Revisit

After phase 7, consider AOF rewrite/compaction (write a minimal snapshot as commands) or
an RDB-style snapshot. Any change needs a new ADR and a crash test.
