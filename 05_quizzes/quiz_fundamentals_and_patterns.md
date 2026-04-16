# Quiz — Concurrency Fundamentals and Patterns

**Subject:** Concurrency
**Topics covered:** Threads, processes, context switching, mutexes, semaphores, condition variables, barriers, read-write locks, producer-consumer, readers-writers, thread pools, lock-free data structures
**Format:** Multiple-choice and short-answer questions. Answers at the end.

---

### Q1. Which of the following is NOT shared between threads of the same process?

a) Heap memory
b) File descriptors
c) Stack
d) Code segment

---

### Q2. Explain the difference between a kernel thread and a user-level thread.

---

### Q3. Which mechanism does a context switch use on x86 to preserve FPU/SIMD state?

a) `iret`
b) `XSAVE` / `XRSTOR`
c) `cpuid`
d) `rdtsc`

---

### Q4. A mutex differs from a binary semaphore primarily because:

a) A mutex is faster
b) A mutex has ownership — only the locking thread may unlock it
c) A semaphore cannot be used for mutual exclusion
d) A semaphore cannot be acquired recursively

---

### Q5. What is the purpose of a condition variable, and why must it always be used with a mutex?

---

### Q6. Which statement about `pthread_cond_wait` is correct?

a) It atomically releases the mutex and blocks until signalled
b) It releases the mutex, sleeps, then re-acquires without atomicity
c) It signals waiters and then sleeps
d) It acquires a new mutex on wakeup

---

### Q7. What is a spurious wakeup and how should you guard against it?

---

### Q8. A read-write lock's main advantage over a plain mutex is:

a) Lower memory use
b) Multiple readers may hold the lock concurrently, improving throughput for read-heavy workloads
c) Writers cannot be starved
d) It prevents deadlock by construction

---

### Q9. Describe the bounded-buffer producer-consumer problem and the synchronisation primitives needed to solve it.

---

### Q10. In a thread pool, why is the task queue typically bounded?

a) To reduce memory use
b) To provide backpressure — producers block when the pool cannot keep up
c) To prevent deadlock
d) To simplify the code

---

### Q11. Which of the following is a classic cause of thread pool deadlock?

a) Too many threads
b) A task that submits another task to the same pool and waits for its result
c) Tasks that run for too long
d) A task that throws an exception

---

### Q12. Why does a naive readers-writers solution that favours readers lead to writer starvation?

---

### Q13. What guarantees does the C++ `std::mutex` provide about fairness?

a) FIFO ordering of waiters
b) No fairness guarantee; a thread may be starved in theory
c) Priority-based ordering
d) Random ordering

---

### Q14. Describe the dining philosophers problem and one solution.

---

### Q15. Which synchronisation primitive would you use to make N threads wait until they have all reached a rendezvous point?

a) Mutex
b) Semaphore
c) Barrier
d) Condition variable

---

### Q16. What is a lock-free data structure and how does it differ from a wait-free one?

---

### Q17. Which of the following is TRUE about Python's Global Interpreter Lock (GIL)?

a) It prevents all data races
b) It allows one thread to execute Python bytecode at a time, but releases around blocking I/O
c) It is released between every machine instruction
d) It makes all Python operations atomic

---

### Q18. What is "work stealing" in the context of thread pools?

---

### Q19. Which is an advantage of processes over threads?

a) Lower creation cost
b) Shared memory for cheap communication
c) Fault isolation — one crashing process does not kill the others
d) Lower context switch cost

---

### Q20. Explain why `std::atomic<T>::is_lock_free()` may return false for some types T.

---

### Q21. A semaphore initialised to 3 is used to limit database connections. If 3 threads hold permits and a 4th calls `acquire()`, what happens?

a) The 4th thread gets a permit too (soft limit)
b) The 4th thread blocks until one of the holders calls `release()`
c) An exception is thrown
d) The 4th thread acquires immediately and the count goes negative

---

### Q22. What does a "spinlock" do and when would you prefer it over a blocking mutex?

---

### Q23. In Python's `queue.Queue`, which method would you use to implement a worker that stops when it receives a sentinel value?

a) `queue.peek()`
b) `queue.get()` combined with a check for the sentinel
c) `queue.close()`
d) `queue.shutdown()`

---

### Q24. Why does a Michael-Scott lock-free queue require a memory-reclamation strategy (hazard pointers, epoch-based reclamation, RCU)?

---

### Q25. What is false sharing and how do you avoid it?

---

## Answers

**A1.** (c). Each thread has its own stack. Heap, file descriptors, and code segment are shared within the process.

**A2.** A **kernel thread** is scheduled directly by the OS — the kernel knows about it, handles its blocking, and assigns it to CPUs. A **user-level thread** is managed by a user-space scheduler (library or language runtime) and is invisible to the kernel; many user threads may share one kernel thread. User-level threads have lower context-switch cost but cannot use all CPUs for parallelism unless mapped onto multiple kernel threads (M:N threading).

**A3.** (b). `XSAVE` / `XRSTOR` save and restore the extended state (FPU, SSE, AVX, AVX-512). Modern kernels use eager save since lazy-save techniques became dangerous due to Spectre-class side channels.

**A4.** (b). A mutex has ownership — only the thread that locked it may unlock it. A semaphore with count 1 can be released by any thread, which makes it a signalling primitive, not mutual exclusion.

**A5.** A condition variable lets a thread wait for a predicate to become true without busy-waiting. It must be used with a mutex because the predicate is protected by that mutex — the wait operation atomically releases the mutex and blocks, preventing a lost-wakeup race where a signal arrives between the predicate check and the actual block.

**A6.** (a). `pthread_cond_wait` atomically releases the mutex and blocks. On wakeup, it re-acquires the mutex before returning. The atomicity is essential to prevent missed signals.

**A7.** A spurious wakeup is when a thread waiting on a condition variable wakes without any explicit signal or broadcast. They can occur due to kernel implementation details or signal handling. Always call `cond_wait` in a loop that re-checks the predicate: `while (!ready) cond.wait(lock);`.

**A8.** (b). Read-write locks allow multiple concurrent readers, which improves throughput when reads dominate. They are more expensive than plain mutexes per operation, so the advantage only holds for genuinely read-heavy workloads.

**A9.** A bounded buffer has a fixed capacity. Producers add items; consumers remove them. Synchronisation needs: a mutex to protect the buffer's internal state, a "not full" condition variable (producers wait when buffer is full), and a "not empty" condition variable (consumers wait when buffer is empty). Equivalently, two counting semaphores — "empty slots" initialised to capacity and "full slots" initialised to 0 — plus a mutex for buffer access.

**A10.** (b). A bounded queue provides backpressure. When the pool cannot keep up, producers block (or receive a rejection), preventing unbounded memory growth. An unbounded queue hides capacity problems until the process runs out of memory.

**A11.** (b). If a task submits to the same pool and waits, and the pool is saturated, the submitted task cannot run because no thread is free — the waiting task is holding a thread that the submitted task needs. This is the "pool deadlock" or "hold and wait" on the thread resource.

**A12.** If readers always take precedence, a continuous stream of overlapping readers keeps the lock in shared mode. A writer must wait for all readers to release, but new readers arrive before the previous ones leave, so the writer never gets the lock. Solutions: writer-preference or FIFO policies; block new readers once a writer is waiting.

**A13.** (b). `std::mutex` makes no fairness guarantee. Implementations typically prefer to give the lock back to the most recent releaser for cache locality, which can starve waiters in theory — in practice it is rarely a problem.

**A14.** Five philosophers sit around a table with forks between them; each needs both adjacent forks to eat. If all grab left fork simultaneously, everyone deadlocks. Solutions: (1) resource hierarchy — number forks, always take lower-numbered first; (2) arbiter — a central authority grants permission, limiting concurrent attempts; (3) Chandy-Misra — forks carry clean/dirty state and are exchanged on request.

**A15.** (c). A barrier is designed exactly for rendezvous — every thread calls `barrier.wait()`, and all are released only when the last thread arrives.

**A16.** A **lock-free** algorithm guarantees system-wide progress: at least one thread makes progress in a bounded number of steps. A **wait-free** algorithm guarantees per-thread progress: every thread makes progress in a bounded number of steps regardless of others. Wait-free is strictly stronger. Most practical "lock-free" data structures are lock-free but not wait-free.

**A17.** (b). The GIL serialises Python bytecode execution; only one thread runs Python at a time. It is released around blocking I/O and in C-extension code that releases it. The GIL does not make all operations atomic — compound operations like `x += 1` still require a user-level lock.

**A18.** In work-stealing thread pools (Fork/Join, Go scheduler, Tokio), each worker has its own deque of tasks. When a worker's deque empties, it "steals" tasks from another worker's deque (typically from the opposite end). Work stealing balances load without a central queue becoming a bottleneck.

**A19.** (c). Processes have fault isolation — a crash in one process does not affect others. Threads share an address space; a memory error in one thread typically corrupts state visible to all threads in the process.

**A20.** For large types (e.g., a struct > 16 bytes) that do not fit in a hardware-atomic word, `std::atomic<T>` must use a lock internally (a hash table of mutexes keyed by address). Such instances are not lock-free. `is_lock_free()` reports whether the implementation uses hardware atomics or a lock.

**A21.** (b). The 4th thread blocks inside `acquire()` until one of the 3 permit holders calls `release()`. The semaphore count goes to 0 while the 4th thread waits, and a wakeup happens on release.

**A22.** A spinlock loops on a compare-and-swap until the lock is free — no kernel involvement. Prefer spinlocks when (1) critical sections are very short (< 100 ns), (2) you own the scheduler (kernel, DPDK, pinned-core user-space), or (3) blocking is impossible (interrupt context). In general user-space code, blocking mutexes are usually better because a preempted spinner wastes CPU.

**A23.** (b). Use `queue.get()` in a loop; compare the retrieved item against the sentinel (often `None`) and break when matched. Call `task_done()` afterward if using `queue.join()` coordination.

**A24.** Lock-free queues free nodes after dequeueing, but another thread may still hold a pointer into the freed node (it read `head` before the dequeue). Freeing too early causes use-after-free. Hazard pointers, epoch-based reclamation, or RCU delay reclamation until no thread can possibly still reference the node.

**A25.** False sharing occurs when two variables used by different threads happen to share the same cache line. Writes by either thread invalidate the cache line on the other's CPU, causing unnecessary cache-coherence traffic. Avoid by padding/aligning per-thread data to cache-line boundaries (typically 64 bytes), e.g., using `alignas(64)` in C++ or `sync/atomic.CachePadded`-style wrappers.
