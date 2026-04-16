# Concurrency — Interview Preparation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Subject: Concurrency](https://img.shields.io/badge/Subject-Concurrency-blue)](https://en.wikipedia.org/wiki/Concurrency_(computer_science))

## Overview

This repository provides interview preparation material for concurrency and parallelism, covering the depth expected in systems, backend, and infrastructure engineering interviews. The content spans threads and synchronisation primitives, classical concurrency patterns, asynchronous programming models, and the hazards that make concurrent code difficult to write correctly.

The material emphasises practical mechanisms and real-world behaviour over abstract theory. Questions include code examples in both Python and C++ to illustrate language-specific concurrency models and their trade-offs.

## Table of Contents

- [01 Concurrency Fundamentals](#01-concurrency-fundamentals)
- [02 Concurrency Patterns](#02-concurrency-patterns)
- [03 Asynchronous Programming](#03-asynchronous-programming)
- [04 Concurrency Hazards and Debugging](#04-concurrency-hazards-and-debugging)
- [05 Quizzes](#05-quizzes)
- [How to Use](#how-to-use)
- [Related Repositories](#related-repositories)
- [Contributing](#contributing)
- [License](#license)

### 01 Concurrency Fundamentals

Threads, processes, and the synchronisation primitives that coordinate them.

- `threads_and_processes.md` — Threads vs processes, context switching, thread lifecycle, green threads
- `synchronisation_primitives.md` — Mutexes, semaphores, condition variables, barriers, read-write locks

### 02 Concurrency Patterns

Classical concurrency problems and design patterns for multi-threaded systems.

- `producer_consumer.md` — Bounded buffers, blocking queues, work stealing, thread pools
- `readers_writers.md` — Readers-writers problem, dining philosophers, lock-free data structures

### 03 Asynchronous Programming

Event-driven and non-blocking programming models.

- `async_await.md` — Event loops, coroutines, async/await, futures, promises
- `reactive_programming.md` — Observables, backpressure, reactive streams, event-driven architecture

### 04 Concurrency Hazards and Debugging

Bugs unique to concurrent code and the tools to find them.

- `race_conditions.md` — Data races, race conditions, atomicity, happens-before, memory ordering
- `deadlocks_and_livelocks.md` — Deadlock prevention, detection, recovery, livelock, starvation
- `debugging_and_testing.md` — Thread sanitisers, stress testing, deterministic testing, model checking

### 05 Quizzes

Self-assessment quizzes covering each major topic area.

- `quiz_fundamentals_and_patterns.md` — Threads, synchronisation, producer-consumer, readers-writers
- `quiz_async_and_hazards.md` — Async/await, reactive programming, race conditions, deadlocks, debugging

## How to Use

This repository is structured as a progressive concurrency interview course:

1. **Start with fundamentals.** Threads, processes, and synchronisation primitives are the foundation of every concurrency question. Make sure you can explain mutexes, semaphores, and condition variables before moving on.

2. **Concurrency patterns are frequently asked.** Producer-consumer and readers-writers are classic interview problems. Understand bounded buffers, thread pools, and lock-free alternatives.

3. **Async programming is increasingly important.** Modern systems interviews expect familiarity with event loops, async/await, and reactive patterns. Know the difference between concurrency and parallelism.

4. **Hazards are where interviews get difficult.** Race conditions, deadlocks, and memory ordering are the topics that separate strong candidates. Practice reasoning about interleavings.

5. **Use the quizzes to identify weak areas** and return to the relevant section.

## Related Repositories

- **[Interview_Operating_Systems](https://github.com/BrendanJamesLynskey/Interview_Operating_Systems)** — Process scheduling, kernel synchronisation, and memory management
- **[Interview_Distributed_Systems](https://github.com/BrendanJamesLynskey/Interview_Distributed_Systems)** — Distributed consensus, replication, and consistency models
- **[Interview_Python](https://github.com/BrendanJamesLynskey/Interview_Python)** — Python-specific concurrency (GIL, multiprocessing, asyncio)
- **[Interview_CPP](https://github.com/BrendanJamesLynskey/Interview_CPP)** — C++ concurrency (std::thread, atomics, memory model)

## Contributing

Contributions are welcome. Please ensure:

1. Content is technically accurate and clearly explained
2. Examples compile/run correctly in Python 3.10+ and C++17 or later
3. Code snippets demonstrate real concurrency behaviour, not toy examples
4. Quiz questions reflect realistic interview scenarios

For significant additions, please open an issue first to discuss scope and approach.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
