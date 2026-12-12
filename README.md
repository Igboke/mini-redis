# mini-redis

A small Redis-compatible server written in Rust, built as a learning project.

The point is not to clone Redis. The point is to understand every layer:
TCP sockets, a binary protocol, command dispatch, shared state, expiry, persistence,
and how to keep a server process healthy.

## Start here

1. [docs/phases/00-orientation.md](docs/phases/00-orientation.md) — what we are building and why.
2. [docs/roadmap.md](docs/roadmap.md) — the full phase plan.
3. [help-dev/phase-0.md](help-dev/phase-0.md) — setup checklist.
4. [AGENTS.md](AGENTS.md) — how the project is run and how teaching works.

## Status

**Phase 1: TCP echo server.** The Cargo project is scaffolded; the echo server is the
current exercise. See [docs/phases/01-echo-server.md](docs/phases/01-echo-server.md).

## Layout

```text
docs/       design decisions, phase plans, notes
help-dev/   reading lists, glossary, debugging guide
src/        the server (created in phase 1)
tests/      integration tests (created in phase 3+)
```
