# ADR 0002: Speak RESP2 over TCP

- **Status:** Accepted
- **Date:** 2026-12-11
- **Phase:** 2

## Context

Clients and servers need a shared format for messages. We could invent one, use JSON, or
use Redis's own protocol. A real protocol lets us test with `redis-cli` and forces us to
handle framing and binary-safe data.

RESP (REdis Serialization Protocol) has two widely deployed versions. RESP2 is small and
enough for every command in our scope.

## Decision

Implement a **subset of RESP2** over TCP:

| Type | Prefix | Example |
|------|--------|---------|
| Simple string | `+` | `+PONG\r\n` |
| Error | `-` | `-ERR unknown command\r\n` |
| Integer | `:` | `:42\r\n` |
| Bulk string | `$` | `$5\r\nhello\r\n` |
| Null bulk string | `$` | `$-1\r\n` |
| Array | `*` | `*2\r\n$3\r\nGET\r\n$4\r\nname\r\n` |

Requests are arrays of bulk strings. We will also accept **inline commands**
(`PING\r\n`) because it makes debugging with `nc` pleasant; it is a small addition, not a
requirement.

## Alternatives considered

| Alternative | Why not (for now) |
|-------------|-------------------|
| Custom line protocol | Easy, but teaches nothing about length prefixes or real clients. |
| JSON lines | Readable, but no `redis-cli` compatibility and heavy parsing for a binary store. |
| HTTP | Wrong shape for a persistent, stateful binary protocol. |
| RESP3 | More types (maps, sets, push) with no command in scope that needs them. |

## Consequences

**Good**

- `redis-cli` and other Redis clients can talk to our server, which gives us a free,
  strict test harness.
- The parser teaches byte-oriented programming, `\r\n` framing, and length prefixes.
- Binary-safe keys and values (no UTF-8 requirement) come for free if we use `Vec<u8>`.

**Bad**

- We must handle incremental input: a frame can arrive in pieces, and several frames can
  arrive in one read.
- Malformed or oversized lengths are a denial-of-service risk; phase 7 adds limits.
- RESP2 has no way to express some richer types; we simply do not need them.

## Revisit

Only if a phase-8 feature needs RESP3 (for example push messages for pub/sub). Inline
command support can be dropped later if it causes parser ambiguity.
