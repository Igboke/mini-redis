# Documentation

This folder holds the **plan** and the **why**. Code comments explain *what*; these files
explain *why it is this way* and *what to learn next*.

## Index

| File | What it is |
|------|------------|
| [roadmap.md](roadmap.md) | The full phase plan: build, learn, Google, done |
| [phases/00-orientation.md](phases/00-orientation.md) | Phase 0 study sheet: the mental model |
| [phases/01-echo-server.md](phases/01-echo-server.md) | Phase 1 study sheet: sockets, bytes, threads |
| [decisions/](decisions/) | Architecture Decision Records (ADRs) |
| [decisions/0000-template.md](decisions/0000-template.md) | Template for new decisions |

Self-study material lives outside this folder in [`../help-dev/`](../help-dev/README.md).

## How to read the docs for a phase

1. `AGENTS.md` — the contract and the phase gate.
2. `docs/phases/NN-*.md` — the study sheet for the phase.
3. `docs/decisions/*.md` — decisions that affect the phase.
4. `help-dev/phase-NN.md` — reading, exercises, and setup.

## Architecture Decision Records (ADRs)

An ADR is a short note that captures a choice and its trade-offs. We write one when:

- there were real alternatives;
- the choice will be expensive to reverse;
- future-you will ask "why on earth did we do this?"

Format: **Context → Decision → Alternatives → Consequences → Revisit**. Keep each ADR
under one page. Accepted decisions can be superseded, never silently edited into a
different decision.

## Notes

Phase notes are written by Daniel. The agent may append a clearly marked `Reviewer notes`
section with corrections, but never rewrites Daniel's answers. Rough notes are fine. The
act of writing "what confused me" is part of learning. Use `docs/phases/NN-notes.md`.
