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
