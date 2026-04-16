# Quiz — Asynchronous Programming and Concurrency Hazards

**Subject:** Concurrency
**Topics covered:** Event loops, coroutines, async/await, futures, promises, reactive streams, backpressure, data races, memory ordering, deadlocks, livelock, starvation, sanitisers, model checking
**Format:** Multiple-choice and short-answer questions. Answers at the end.

---

### Q1. What is the key difference between concurrency and parallelism?

---

### Q2. Which is TRUE of an `async` function in Python (`async def`)?

a) Calling it runs the function immediately
b) Calling it returns a coroutine object that must be awaited or scheduled on a loop
c) It runs on a new OS thread
d) It cannot call synchronous functions

---

### Q3. What is the role of the event loop in asyncio?

---

### Q4. Which of the following will block the Python asyncio event loop?

a) `await asyncio.sleep(1)`
b) `await aiohttp.get(url)`
c) `time.sleep(1)` inside an async function
d) `await asyncio.gather(a, b)`

---

### Q5. Explain the difference between a Future and a Promise.

---

### Q6. In reactive streams, what is backpressure and why is it needed?

---

### Q7. Which reactive operator limits the rate of downstream consumption by dropping events?

a) `buffer`
b) `debounce`
c) `throttle` or `sample`
d) `flatMap`

---

### Q8. What is the difference between a hot observable and a cold observable?

---

### Q9. A data race requires all of the following EXCEPT:

a) Two or more threads accessing the same memory location
b) At least one of the accesses being a write
c) The accesses being on the same CPU core
d) The accesses being unsynchronised

---

### Q10. Explain the difference between a data race and a race condition.

---

### Q11. Why is `x++` not atomic even when `x` is a single 32-bit integer?

---

### Q12. Which C++ memory order allows the weakest ordering while still providing atomicity?

a) `memory_order_seq_cst`
b) `memory_order_acquire`
c) `memory_order_release`
d) `memory_order_relaxed`

---

### Q13. What is the "happens-before" relation and why does it matter?

---

### Q14. List the four Coffman conditions for deadlock.

---

### Q15. Which of the following prevents deadlock by breaking the "circular wait" condition?

a) Using try-lock with timeout
b) Acquiring all locks in a consistent global order
c) Using immutable data structures
d) Using priority inheritance

---

### Q16. What is priority inversion and how is it typically mitigated?

---

### Q17. Explain livelock and give a simple example.

---

### Q18. ThreadSanitizer (TSan) detects data races by:

a) Comparing the output of runs with different thread counts
b) Instrumenting memory accesses and tracking vector-clock happens-before
c) Running the program under a deterministic scheduler
d) Using hardware performance counters

---

### Q19. Why is stress testing alone insufficient for verifying lock-free data structures?

---

### Q20. What is TLA+ used for and what does it verify?

---

### Q21. Which class of bug does `go test -race` NOT detect?

a) Unsynchronised writes to a shared variable
b) Logic race conditions that do not manifest as data races
c) Races between goroutines through a shared map
d) Races on an atomic variable accessed without synchronisation

---

### Q22. What is the ABA problem in lock-free programming and one way to solve it?

---

### Q23. Why can double-checked locking be broken without appropriate memory barriers?

---

### Q24. Describe a typical workflow for reproducing an intermittent concurrency bug.

---

### Q25. Why is `rr` (Record and Replay) particularly valuable for debugging race conditions?

---

## Answers

**A1.** **Concurrency** is dealing with multiple tasks that may overlap in time, potentially by interleaving on a single CPU. **Parallelism** is executing multiple tasks literally at the same time on different CPUs/cores. Concurrency is a structuring tool; parallelism is a performance property. A program can be concurrent without being parallel (asyncio on one thread), parallel without being concurrent (simple SIMD), or both (multithreaded server).

**A2.** (b). Calling an async function returns a coroutine object; the body does not execute until the coroutine is awaited or scheduled (e.g., `asyncio.create_task`, `asyncio.run`).

**A3.** The event loop is the scheduler for asynchronous tasks. It runs ready coroutines until they `await` something, then it suspends them and runs other ready work. It also manages I/O readiness (via `epoll`/`kqueue`/IOCP), timers, and callback scheduling. One event loop typically runs on one OS thread.

**A4.** (c). `time.sleep(1)` is a synchronous call that blocks the OS thread running the event loop, so no other coroutine can progress. The other options yield control back to the loop.

**A5.** In most modern usage the terms are interchangeable, but historically: a **Future** represents a value that will be available in the future (read-side view — "I will get a result"). A **Promise** is the write-side handle used to set that value (write-side view — "I will provide a result"). Some frameworks combine them (Python's `asyncio.Future` is both); others separate them (C++'s `std::future` and `std::promise`).

**A6.** Backpressure is a signalling mechanism by which a slow consumer tells a fast producer to slow down. Without it, a fast producer overwhelms a slow consumer, leading to unbounded memory growth or dropped events. Backpressure is essential in reactive streams to maintain system stability under varying load.

**A7.** (c). `throttle` or `sample` drop events to limit the downstream rate. `buffer` accumulates events (no drop). `debounce` emits only after a quiet period. `flatMap` is a transformation, not a rate-limiting operator.

**A8.** A **cold observable** starts producing values when subscribed to, and each subscriber gets its own independent sequence (e.g., a file read). A **hot observable** produces values regardless of subscribers; late subscribers miss earlier values (e.g., mouse events, stock ticks). Cold becomes hot via operators like `publish` and `share`.

**A9.** (c). Data races do not require being on the same core — two threads on different cores accessing shared memory unsynchronised is a data race. The other three are required conditions.

**A10.** A **data race** is a low-level, language-memory-model definition: unsynchronised concurrent access to the same location with at least one write. A **race condition** is a higher-level logical bug where correctness depends on timing. You can have race conditions without data races (e.g., check-then-act bugs using only atomic operations). In C++/Go, data races are undefined behaviour.

**A11.** `x++` compiles to load, increment, store — three operations. Between any two of them another thread can execute its own load/modify/store, causing a lost update. Use `std::atomic<int>::fetch_add` or equivalent for atomic increment.

**A12.** (d). `memory_order_relaxed` provides atomicity with no ordering guarantees — the cheapest atomic operation.

**A13.** Happens-before is a partial order on memory operations. If A happens-before B, then B observes the effects of A. It is established by program order within a thread and by synchronisation (locks, atomic release/acquire, channel operations, thread start/join). Without a happens-before edge between two accesses, the memory model permits reorderings that may violate correctness.

**A14.** (1) **Mutual exclusion** — resources held non-shareably, (2) **Hold and wait** — a thread holds resources while waiting for more, (3) **No preemption** — resources cannot be forcibly taken, (4) **Circular wait** — a cycle of threads each waiting for the next. Deadlock requires all four simultaneously.

**A15.** (b). A consistent global lock-order prevents cycles because every thread acquires locks in the same direction. (a) breaks "no preemption" via timeout. (c) avoids locks entirely. (d) addresses priority inversion, not cyclic deadlock.

**A16.** Priority inversion occurs when a high-priority thread is blocked on a resource held by a low-priority thread, while a medium-priority thread preempts the low-priority one — effectively making the high-priority thread wait for the medium-priority thread. Mitigated by **priority inheritance** (low-priority holder temporarily inherits the blocked thread's priority) or **priority ceiling** (holders are raised to a precomputed ceiling). Famously hit the Mars Pathfinder mission.

**A17.** Livelock is when threads keep executing but make no progress — they are not blocked but never complete useful work. Example: two threads each hold a resource, both detect possible contention, both release and retry, repeat indefinitely. Unlike deadlock (0% CPU), livelock burns CPU. Fix with randomised backoff.

**A18.** (b). TSan instruments memory accesses (at compile time) and synchronisation operations. It maintains a vector-clock happens-before graph; a conflicting access pair with no happens-before path is reported as a race.

**A19.** Stress tests exercise only the interleavings that happen to occur during the run. Lock-free data structures often have bugs that manifest only under specific memory-ordering interleavings on specific hardware. Exhaustive or bounded exploration tools (Loom, CHESS) and memory-model verifiers (herd, litmus7) are needed to provide stronger assurance.

**A20.** TLA+ is a specification language for concurrent and distributed systems. The TLC model checker verifies that a specification satisfies invariants (safety — "nothing bad happens") and temporal properties (liveness — "something good eventually happens"). Used at AWS (DynamoDB, S3), Microsoft (Cosmos DB), MongoDB, and elsewhere to find subtle protocol bugs before implementation.

**A21.** (b). `-race` detects data races — unsynchronised access to shared memory. It does not detect higher-level logic race conditions (e.g., a TOCTOU bug on data accessed via atomics). Logic races require property-based tests and careful review.

**A22.** ABA: a thread reads a pointer value A; another thread changes it to B and back to A; the first thread's CAS succeeds but the underlying state has changed (e.g., the node was freed and reallocated). Solutions: tagged pointers with a generation counter, hazard pointers, or epoch-based reclamation (as in RCU).

**A23.** Classic double-checked locking does `if (instance == null) { lock; if (instance == null) instance = new Singleton(); }`. The assignment `instance = new Singleton()` expands to allocate, construct, and assign — the compiler/CPU may reorder construction and assignment. Another thread may then see a non-null `instance` pointing to a half-constructed object. Fix with release/acquire atomics or a function-local static (C++11 magic statics).

**A24.** (1) Capture state at failure (core dump, logs, thread dumps). (2) Identify the violated invariant. (3) Add structured logging (beware of altering timing). (4) Run under sanitisers (TSan) which may catch the underlying defect. (5) Widen race windows with delays, more threads, longer runs. (6) Use deterministic replay tools (rr) if available. (7) Reduce the failing scenario to the smallest reproducer.

**A25.** rr records an execution deterministically and allows gdb-based replay with *reverse execution*. You can step backward from a failure to see what happened before, and hardware watchpoints in reverse show the last write to a memory location. For race conditions that occur once in thousands of runs, this lets you study the exact failing execution indefinitely without needing to reproduce it.
