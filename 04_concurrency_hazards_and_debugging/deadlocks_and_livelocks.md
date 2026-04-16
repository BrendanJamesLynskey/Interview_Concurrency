# Deadlocks, Livelocks, and Starvation — Interview Questions

**Subject:** Concurrency
**Topic:** Coffman conditions, deadlock prevention, detection, recovery, livelock, starvation, priority inversion
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is a deadlock?

**Answer:**

A **deadlock** is a state in which two or more threads are each waiting for a resource held by another, and none can make progress. The waiting is circular and the threads are stuck permanently (no timeout, no preemption).

**Minimal example:**

```cpp
#include <mutex>
#include <thread>

std::mutex mA, mB;

void t1() {
    std::lock_guard l1(mA);      // Holds A
    std::this_thread::sleep_for(std::chrono::milliseconds(10));
    std::lock_guard l2(mB);      // Wants B
}

void t2() {
    std::lock_guard l1(mB);      // Holds B
    std::this_thread::sleep_for(std::chrono::milliseconds(10));
    std::lock_guard l2(mA);      // Wants A — deadlock
}
```

**Symptoms:**

- Threads hang indefinitely with stack traces frozen at lock acquisition.
- `top` shows the process idle but unable to make progress.
- `pstack` or a debugger shows threads waiting on futex/mutex operations.

**Why this matters:** Deadlocks are the most common fatal concurrency bug. They are easy to create accidentally and hard to reproduce once in production.

---

### Q2. What are the four Coffman conditions for deadlock?

**Answer:**

Coffman et al. (1971) showed that deadlock requires **all four** of the following conditions to hold simultaneously. Removing any one prevents deadlock.

1. **Mutual exclusion** — At least one resource is held in a non-shareable mode.
2. **Hold and wait** — A thread holds at least one resource while waiting to acquire others.
3. **No preemption** — Resources cannot be forcibly taken from a thread; they must be released voluntarily.
4. **Circular wait** — There exists a cycle of threads T1 -> T2 -> ... -> Tn -> T1, each waiting for a resource held by the next.

**Prevention strategies target each condition:**

| Condition | Prevention technique |
|-----------|----------------------|
| Mutual exclusion | Use lock-free or read-mostly (RCU) algorithms |
| Hold and wait | Acquire all resources at once, or release before waiting |
| No preemption | Use timeouts (`try_lock_for`) and back off |
| Circular wait | Impose a global lock ordering |

**Why this matters:** The Coffman conditions provide a checklist. When diagnosing a deadlock, identify which conditions are present and which one is easiest to break.

---

### Q3. What is lock ordering and why does it prevent deadlock?

**Answer:**

**Lock ordering** is the discipline of always acquiring locks in the same global order. If every thread follows the same order, no circular wait can form.

**Example — transferring money between two accounts:**

```cpp
class Account {
    mutable std::mutex m_;
    int id_;
    double balance_;

public:
    friend void transfer(Account& a, Account& b, double amount) {
        // Acquire in order of id to prevent deadlock
        Account& first  = (a.id_ < b.id_) ? a : b;
        Account& second = (a.id_ < b.id_) ? b : a;

        std::lock_guard l1(first.m_);
        std::lock_guard l2(second.m_);
        a.balance_ -= amount;
        b.balance_ += amount;
    }
};
```

**C++17 alternative using `std::scoped_lock`:**

```cpp
void transfer(Account& a, Account& b, double amount) {
    std::scoped_lock lock(a.m_, b.m_);  // Deadlock-free lock acquisition
    a.balance_ -= amount;
    b.balance_ += amount;
}
```

`std::scoped_lock` (and `std::lock`) use a deadlock-avoidance algorithm: try-lock with backoff until all locks are held. No ordering needed, but slightly more expensive.

**Why this matters:** In any system with multiple locks, the lock order should be documented and enforced. Many production deadlocks trace back to code paths that acquired locks in the wrong order.

---

### Q4. What is livelock and how does it differ from deadlock?

**Answer:**

**Livelock** is a state in which threads keep executing but make no progress. Unlike deadlock (threads frozen), livelocked threads are busy but stuck.

**Classic example — "two polite people in a corridor":**

Each thread holds a resource and, upon detecting possible deadlock, releases and retries. If both threads always detect contention and always back off, they repeatedly release and re-acquire without ever succeeding.

```cpp
void transfer(Account& from, Account& to, double amount) {
    while (true) {
        std::unique_lock l1(from.m_);
        if (l1.try_lock()) {                // Got first
            std::unique_lock l2(to.m_, std::try_to_lock);
            if (l2.owns_lock()) {           // Got both
                from.balance_ -= amount;
                to.balance_   += amount;
                return;
            }
            // Release and retry — may livelock
        }
        std::this_thread::yield();
    }
}
```

**Differences:**

| Aspect | Deadlock | Livelock |
|--------|----------|----------|
| CPU usage | 0% (sleeping) | High (busy retrying) |
| Progress | None | None |
| Detection | Waiter graph cycle | Harder — threads are "running" |
| Prevention | Lock ordering | Randomised backoff, priorities |

**Fix — randomised exponential backoff:**

```cpp
std::this_thread::sleep_for(
    std::chrono::microseconds(random_in_range(1, backoff_ceiling))
);
```

**Why this matters:** Livelock is easy to miss in monitoring because threads appear active. Watch for high CPU with no throughput.

---

### Q5. What is starvation?

**Answer:**

**Starvation** occurs when a thread is perpetually denied a resource it needs, even though the resource is repeatedly available. Unlike deadlock, the system as a whole makes progress — just not for the starved thread.

**Common causes:**

1. **Priority inversion or priority-based schedulers** — low-priority threads never run because high-priority threads monopolise the CPU.
2. **Unfair locks** — an `std::mutex` gives no fairness guarantees; a thread may repeatedly lose lock races.
3. **Reader-writer locks with reader preference** — a continuous stream of readers starves writers.
4. **Condition variable spurious wakeups combined with fast re-acquisition** — one thread re-acquires the lock before others wake.

**Example — writer starvation:**

```cpp
std::shared_mutex rwlock;  // std::shared_mutex does NOT guarantee writer fairness
// A new reader can always acquire shared ownership, indefinitely postponing writers.
```

**Defences:**

- Use fair locks (`pthread_mutexattr_setrobust` with priority protocols, Java's `ReentrantLock(true)`).
- Use writer-preference or write-bias RW locks (e.g., Linux kernel's `rw_semaphore`).
- Prefer bounded queues with FIFO ordering over unordered contention.

**Why this matters:** Starvation causes latency outliers. Even if average throughput is high, P99 latency can balloon. Fairness and tail latency often go together.

---

## Intermediate

### Q6. How do you detect a deadlock at runtime?

**Answer:**

**Offline detection:**

1. **Waiter graph analysis** — take a stack trace of every thread, build a graph of "thread X waiting on lock owned by thread Y". A cycle indicates deadlock.

```
# Linux:
gcore <pid>              # Dump core
gdb <binary> <core>
(gdb) thread apply all bt
# Look for threads in pthread_mutex_lock or futex_wait
```

2. **Helgrind / DRD (Valgrind tools)** — detect lock order violations that could lead to deadlock, even without an actual deadlock during the run.

3. **Java's `ThreadMXBean.findDeadlockedThreads()`** — JVM tracks lock ownership and reports cycles.

```java
ThreadMXBean bean = ManagementFactory.getThreadMXBean();
long[] deadlocked = bean.findDeadlockedThreads();
if (deadlocked != null) {
    // Capture thread info and dump
}
```

**Online detection:**

1. **Timeout-based** — if a thread holds a lock longer than a threshold, log and alert. Combined with `try_lock_for` to fail fast.

2. **Watchdog threads** — a monitor periodically samples thread states; if all worker threads are blocked on locks with no forward progress, it raises an alarm.

3. **Instrumentation** — custom lock wrappers record acquisition order. A lock-order inversion that could deadlock is flagged even without the deadlock occurring.

**Why this matters:** Production deadlocks are caught via monitoring and dumps. Having the tools ready before you need them avoids long outages.

---

### Q7. What is priority inversion and how is it solved?

**Answer:**

**Priority inversion** occurs when a high-priority thread is blocked waiting for a resource held by a low-priority thread, while a medium-priority thread preempts the low-priority thread — effectively making the high-priority thread wait for the medium-priority one.

**Classic case — Mars Pathfinder (1997):**

1. Low-priority bus-management task held a mutex on the information bus.
2. Medium-priority communications task preempted it.
3. High-priority bus-management task blocked on the mutex.
4. A watchdog timer triggered a system reset because the high-priority task was starved.

**Solutions:**

1. **Priority inheritance** — when a high-priority thread blocks on a mutex held by a low-priority thread, the low-priority thread temporarily inherits the higher priority until it releases the lock.

```c
pthread_mutexattr_t attr;
pthread_mutexattr_init(&attr);
pthread_mutexattr_setprotocol(&attr, PTHREAD_PRIO_INHERIT);
pthread_mutex_init(&mutex, &attr);
```

2. **Priority ceiling** — each mutex has a ceiling priority. A thread acquiring it is raised to the ceiling. Prevents inversion entirely but requires knowing the ceiling in advance.

3. **Priority protection** — a variant of ceiling used in real-time systems.

**Why this matters:** Priority inversion is primarily a real-time systems concern, but it also appears in mixed-priority cloud workloads and in OS kernels. The Mars Pathfinder incident is a famous teaching case.

---

### Q8. How does `std::scoped_lock` avoid deadlock with multiple mutexes?

**Answer:**

`std::scoped_lock` (C++17) and `std::lock` (C++11) acquire multiple locks using a **deadlock-avoidance algorithm** that is equivalent to a randomised try-and-back-off.

**Algorithm outline:**

1. Try to lock mutex 1.
2. Try-lock mutex 2. If it fails, release mutex 1 and start over (possibly with a different starting mutex).
3. Continue until all mutexes are held, then succeed.

The standard does not mandate a specific algorithm, but all major implementations avoid deadlock without requiring a global lock order.

```cpp
void transfer(Account& a, Account& b, double amount) {
    std::scoped_lock lock(a.m_, b.m_);   // No need to order manually
    a.balance_ -= amount;
    b.balance_ += amount;
}
```

**Trade-offs:**

- **Safe:** No ordering discipline needed.
- **Cost:** Slightly higher than ordered locking on heavily contended paths due to repeated try-locks.
- **Starvation:** In theory, pathological contention can cause livelock, but implementations use backoff to mitigate.

**When to still use manual ordering:** In very hot paths or when locks are acquired in arbitrary nested patterns. When the code is straightforward, `scoped_lock` is the right default.

**Why this matters:** `scoped_lock` is the modern idiom. Any C++17 codebase should use it instead of hand-rolled lock acquisition.

---

### Q9. Explain the dining philosophers problem and one solution.

**Answer:**

**Problem (Dijkstra, 1965):** Five philosophers sit at a round table. Between each pair of philosophers is a single fork. Each philosopher alternates between thinking and eating; eating requires both adjacent forks. If each philosopher picks up their left fork first, all five can deadlock.

**Solution 1 — resource hierarchy (lock ordering):**

Number the forks 0-4. Each philosopher picks up the lower-numbered fork first, then the higher. The one philosopher who would otherwise take fork 4 then fork 0 instead takes fork 0 then fork 4. This breaks the circular wait.

```cpp
void philosopher(int id, std::mutex forks[5]) {
    int left  = id;
    int right = (id + 1) % 5;
    int first = std::min(left, right);
    int second = std::max(left, right);
    while (true) {
        think();
        std::scoped_lock lock(forks[first], forks[second]);
        eat();
    }
}
```

**Solution 2 — waiter (arbiter):**

A central arbiter grants permission to pick up forks. Only 4 of the 5 philosophers can try to eat at once — which guarantees at least one can acquire both forks. This avoids deadlock by enforcing mutual exclusion on the act of attempting.

**Solution 3 — Chandy-Misra algorithm (distributed):**

Forks carry state (clean/dirty). Clean forks are kept; dirty forks are given to the requester who cleans them. Proven deadlock-free and starvation-free in a distributed setting.

**Why this matters:** The dining philosophers is a canonical illustration of how mutual exclusion and symmetric algorithms produce deadlock. Every solution is an instance of breaking one of the Coffman conditions.

---

### Q10. What is a lock hierarchy and how is it enforced?

**Answer:**

A **lock hierarchy** is a partial order over locks. Acquiring a lock is permitted only if its level is lower than every lock currently held by the thread (or strictly higher, depending on convention).

**Example — a simple hierarchical lock in C++:**

```cpp
class HierarchicalMutex {
    std::mutex m_;
    const unsigned hierarchy_value_;
    unsigned previous_hierarchy_value_;
    static thread_local unsigned this_thread_hierarchy_value_;

    void check_for_hierarchy_violation() {
        if (this_thread_hierarchy_value_ <= hierarchy_value_) {
            throw std::logic_error("Mutex hierarchy violated");
        }
    }
    void update_hierarchy_value() {
        previous_hierarchy_value_ = this_thread_hierarchy_value_;
        this_thread_hierarchy_value_ = hierarchy_value_;
    }

public:
    explicit HierarchicalMutex(unsigned v) : hierarchy_value_(v) {}

    void lock() {
        check_for_hierarchy_violation();
        m_.lock();
        update_hierarchy_value();
    }
    void unlock() {
        this_thread_hierarchy_value_ = previous_hierarchy_value_;
        m_.unlock();
    }
    bool try_lock() {
        check_for_hierarchy_violation();
        if (!m_.try_lock()) return false;
        update_hierarchy_value();
        return true;
    }
};
thread_local unsigned HierarchicalMutex::this_thread_hierarchy_value_(UINT_MAX);
```

**Benefits:**

- **Deadlock impossible by construction** — circular wait would require holding higher and lower level locks simultaneously, which the hierarchy forbids.
- **Failures loud and early** — attempting to violate the order throws immediately, not when a deadlock occurs.

**Drawbacks:**

- Must assign a level to every lock — in large codebases this is organisationally expensive.
- Breaks down for locks in libraries you do not control.

**Why this matters:** Hierarchical locking is the gold standard for systems with many locks. Databases, file systems, and kernels use lock-ranking systematically.

---

### Q11. Why does a try-lock with timeout not fully solve deadlock?

**Answer:**

Using `try_lock_for(timeout)` breaks the "no preemption" Coffman condition — a thread can give up on a lock. But it introduces new problems:

1. **Livelock** — if multiple threads all time out and retry in synchrony, they can repeatedly collide. Fix with randomised backoff.

2. **Latency injection** — every timeout adds the timeout duration to worst-case latency. In an RPC server, a 100 ms deadlock timeout produces a 100 ms tail latency spike.

3. **Correctness risk** — after a timeout, the thread has partial work. It must carefully roll back or retry from a safe state. If it proceeds with incomplete data, it may corrupt invariants.

4. **Hides the bug** — a timeout-based solution may mask a real design error (incorrect lock ordering) by making it look like rare slowness rather than a deadlock.

**Correct usage pattern:**

```cpp
if (!mutex.try_lock_for(std::chrono::milliseconds(50))) {
    // 1. Log which lock we failed to acquire and our stack
    // 2. Release any locks we already hold
    // 3. Exponential backoff with jitter
    // 4. Retry (up to a bounded count), or abort the operation safely
}
```

**Why this matters:** Timeouts are a defensive measure, not a substitute for correct locking. They provide observability (the timeout log is a deadlock signal) but should not be the primary mechanism of correctness.

---

### Q12. How does Python's GIL interact with deadlocks?

**Answer:**

The **Global Interpreter Lock (GIL)** serialises bytecode execution across threads — only one Python thread runs at a time. However, user-level locks (`threading.Lock`, `threading.RLock`) are independent of the GIL and can still deadlock.

**GIL does not prevent deadlocks among Python locks:**

```python
import threading

lock_a = threading.Lock()
lock_b = threading.Lock()

def t1():
    with lock_a:
        time.sleep(0.01)
        with lock_b:  # Waits for t2 to release lock_b
            pass

def t2():
    with lock_b:
        time.sleep(0.01)
        with lock_a:  # Waits for t1 to release lock_a
            pass
# Classic deadlock, GIL makes no difference.
```

**A GIL-specific deadlock pitfall — `fork()` after holding locks:**

If a thread holds a lock and another thread calls `os.fork()`, the child inherits the locked mutex with no thread to release it. The child then deadlocks on any acquire. Python's `multiprocessing` default start method changed from `fork` to `spawn` on macOS (Python 3.8) partly for this reason.

**Reentrancy:**

- `threading.Lock` is not reentrant — acquiring twice in the same thread deadlocks.
- `threading.RLock` is reentrant — same thread can re-acquire.

**Why this matters:** The GIL is a common source of misconceptions. It protects Python object state during a single bytecode but provides no guarantees across bytecode boundaries or user-level locks.

---

## Advanced

### Q13. How would you implement distributed deadlock detection?

**Answer:**

In a distributed system, processes hold resources on different nodes and lock managers are also distributed. Centralised deadlock detection is often impractical.

**Chandy-Misra-Haas edge-chasing algorithm:**

1. When a process P1 suspects it might be deadlocked (waiting too long), it sends a **probe message** `(initiator, sender, receiver)` to the process holding the resource it wants.
2. Each process receiving a probe forwards it along the waits-for edges.
3. If the initiator receives its own probe back, a cycle exists — deadlock detected.

```
Process A ----waits-for----> Process B ----waits-for----> Process A
Probe(A) -> B                Probe(A) -> A   => Deadlock
```

**Handling detection:**

- **Victim selection** — abort one process in the cycle. Criteria: priority, work invested, cost to restart.
- **Rollback** — restore state to a checkpoint before lock acquisition (if transactions are supported).

**Alternative: timeout-based**

Distributed databases (DynamoDB, Spanner) often use **deadlock-avoidance via lease timeouts** rather than detection: every lock has a TTL; if the holder fails or hangs, the lease expires and the lock is reclaimed. This trades correctness for simplicity — a slow holder may lose its lease to a perceived failure.

**Formal approaches:**

- **Wait-die** (older process waits, younger dies) and **wound-wait** (older wounds younger) are pre-emptive schemes that prevent deadlock but not starvation.
- Spanner uses **wound-wait with timestamps** — deterministic, deadlock-free.

**Why this matters:** Distributed deadlocks are rare but expensive. Most real systems rely on leases and client retries rather than explicit detection.

---

### Q14. What is a convoy and how does it relate to lock contention?

**Answer:**

A **lock convoy** occurs when a group of threads repeatedly queue on the same mutex in the same order. Even if the work done under the lock is short, the convoy forces threads to wait for each other in lock-step, eliminating any concurrency.

**Symptoms:**

- High lock contention metrics.
- Threads have very similar CPU usage profiles (they all do the same work in sequence).
- Throughput does not improve with more cores — adding threads just lengthens the convoy.

**Root causes:**

1. **Unfair wakeup policies** — FIFO queues perpetuate convoys. Paradoxically, unfair mutexes are better for throughput (the current holder may re-acquire immediately after release, keeping cache hot).
2. **Preemption of the lock holder** — if the OS preempts a thread holding a lock, all waiters stall for the scheduler quantum.
3. **Contention on a single shared resource** (e.g., a global allocator, a global config read).

**Mitigations:**

- **Lock-free or sharded data structures.** Replace the global lock with N per-shard locks. E.g., CPython's per-subinterpreter GIL (PEP 684), Java's `ConcurrentHashMap` with striped locks.
- **Batching.** Each thread accumulates work and flushes under the lock in bulk, reducing acquisition frequency.
- **Adaptive mutexes.** Linux futex-based mutexes spin briefly before sleeping, avoiding context switches on short critical sections.

**Why this matters:** Convoys are a scalability killer. Profile under load with `perf lock` or `perf contention` (where available) to detect them.

---

### Q15. Explain RCU (Read-Copy-Update) and how it avoids locking in the read path.

**Answer:**

**RCU** (Read-Copy-Update) is a synchronisation mechanism used heavily in the Linux kernel. It enables lock-free reads while writers use copy-on-write semantics.

**Core idea:**

1. **Readers** access the shared data structure without any lock. They traverse pointers and read data directly.
2. **Writers** make a copy of the data, modify it, and publish the new version via an atomic pointer swap.
3. **Old versions** are retained until all pre-existing readers have finished. Reclamation uses "grace periods": the writer waits until every CPU has had a context switch, guaranteeing no thread holds a reference to the old version.

```c
// Linux kernel-style
rcu_read_lock();                          // No-op on most archs; marks read side
struct node *p = rcu_dereference(head);   // Load with acquire semantics
process(p);
rcu_read_unlock();

// Writer
struct node *new_p = allocate_and_fill();
struct node *old_p = xchg(&head, new_p);  // Publish atomically
synchronize_rcu();                        // Wait for all readers to finish
free(old_p);
```

**Properties:**

- **Reader cost:** Near-zero — just an `rcu_dereference` (acquire load on weak archs, compiler barrier on x86).
- **Writer cost:** High — must wait for a grace period (10s of ms in the kernel).
- **Use case:** Read-mostly data that is updated rarely. Perfect for routing tables, configuration, subsystem registration.

**User-space implementations:** `liburcu`, `crossbeam::epoch` (Rust), `folly::rcu` (C++).

**Why this matters:** RCU is how the Linux kernel scales read-heavy paths to thousands of cores. Any candidate claiming "lock-free" should understand RCU — it is a real, widely-deployed technique.

---

### Q16. Describe a real-world deadlock you have debugged (or would debug).

**Answer:**

**Scenario — database connection pool deadlock:**

A service uses a connection pool (max 10 connections). Each request acquires a connection, starts a transaction, and within the transaction calls another service that also needs a connection from the same pool. Under load, all 10 connections are held by transactions that are each waiting for a new connection to make their nested call. Deadlock.

**Debugging steps:**

1. **Observability**
   - Dashboard shows requests queuing on the connection pool (`pool_checkout_wait_ms` spiking).
   - Thread dump shows every thread in `pool.acquire()`.
   - No CPU usage — classic deadlock signature.

2. **Root cause identification**
   - Pool is bounded to 10, but a transaction re-enters the pool. The dependency graph is a self-loop.
   - This is the "hold and wait" Coffman condition.

3. **Immediate mitigation**
   - Increase pool size temporarily.
   - Add a timeout on `pool.acquire()` so requests fail fast instead of wedging.
   - Roll back the recent change that introduced the nested acquire.

4. **Structural fix**
   - Pass the existing connection through to the nested operation (reuse, don't re-acquire).
   - Or split the work — release the connection before the nested call, then re-acquire after (breaks hold-and-wait).
   - Or use two separate pools for different layers, so the outer layer cannot consume the inner pool's capacity.

5. **Regression prevention**
   - Add a load test that saturates the outer pool.
   - Add a lint rule forbidding pool acquisition inside an active transaction.
   - Document the invariant in the connection-pool interface.

**Why this matters:** Deadlocks in production rarely look like the textbook "two mutexes, wrong order". They are usually resource-exhaustion deadlocks (pools, semaphores, bounded queues) that are far easier to introduce.

---

### Q17. How do async/await models avoid thread-based deadlocks and what new hazards do they introduce?

**Answer:**

Async/await uses a single-threaded (per-thread) event loop with cooperative scheduling. Many classical thread-based deadlocks do not apply:

- **No two OS threads blocking on each other's mutexes** in the event-loop model — there is only one OS thread.
- **Deadlocks on `pthread_mutex`** require concurrent blocking; the event loop runs one coroutine at a time.

**New hazards:**

1. **Sync-over-async deadlock:**

```python
async def worker():
    await asyncio.sleep(0.1)
    return 42

def bad():
    loop = asyncio.get_event_loop()
    return loop.run_until_complete(worker())  # Inside an already-running loop: error or deadlock
```

If called from within an already-running event loop, Python raises `RuntimeError`. In languages without this safeguard (or via a different loop), it deadlocks.

2. **Async deadlock via `asyncio.Lock`:**

```python
lock = asyncio.Lock()
async def t1():
    async with lock:
        await asyncio.sleep(0.01)
        async with other_lock: ...
# Same lock-ordering issue as threads; the event loop does not save you.
```

3. **Starvation — one coroutine that never `await`s blocks all others.** CPU-bound work in an async context freezes the event loop.

```python
async def bad():
    while True:
        compute_heavy()   # Never yields — starves every other coroutine
```

4. **Callback hell with synchronous wrappers.** `loop.run_in_executor()` calling back into an async API can recursively block the loop.

5. **Hanging coroutines:** a coroutine awaiting a future that is never resolved looks like a leak but is effectively a deadlock between coroutines.

**Why this matters:** Async is sold as "no deadlocks", but deadlock-like hangs remain. They are harder to spot because stack traces show the event loop, not the hung coroutine. Tools like `asyncio.all_tasks()` and aiomonitor are the async equivalent of thread dumps.

---

### Q18. What are the trade-offs of spinlocks vs blocking mutexes?

**Answer:**

**Spinlock:** a waiter loops on a compare-and-swap until the lock is free. No OS involvement.

**Blocking mutex:** a waiter calls into the kernel (via futex) and is descheduled until the lock is released.

**Comparison:**

| Property | Spinlock | Blocking mutex |
|----------|----------|----------------|
| Best case (no contention) | ~1 atomic op | ~1 atomic op |
| Waiting cost | Burns a CPU | Thread sleeps |
| Critical section length | Very short (nanoseconds) | Short-to-long (microseconds+) |
| Kernel involvement | None | Syscall on contention |
| Works in interrupt handlers | Yes | No (cannot sleep) |
| Priority inversion | Worse — spinner stalls holder | Better with priority inheritance |

**When spinlocks are correct:**

1. **Kernel code** — interrupt handlers cannot sleep, so mutexes are unavailable.
2. **Very short critical sections (< 100 ns)** on a dedicated core.
3. **User-space when you own the scheduling** — e.g., DPDK, kernel bypass networking, database engines pinned to cores.

**When spinlocks are wrong:**

1. **General-purpose user-space code.** If the holder is preempted, the spinner burns a quantum's worth of CPU before the holder is rescheduled. Throughput collapses.
2. **With many more threads than cores.** Spinners waste cores that the holder needs to run.

**Adaptive mutex:** a hybrid — spin briefly (a few hundred cycles), then block. Linux's `PTHREAD_MUTEX_ADAPTIVE_NP`, Java's biased locking, and folly's `DistributedMutex` all use this pattern. Best of both worlds for typical workloads.

**Why this matters:** Spinlocks have a reputation for being "fast" that is mostly undeserved in user-space. Use blocking or adaptive mutexes unless you have measured a specific win.

---

### Q19. How do you design a system to be deadlock-free by construction?

**Answer:**

Several architectural patterns make deadlock impossible without runtime detection.

**1. Single-threaded actors with message passing**

Each component runs on one thread and communicates only via async messages (mailboxes). No shared mutable state means no locks.

- Erlang/Elixir processes, Akka actors.
- Services in a microservice architecture communicating via HTTP/gRPC.

**Trade-off:** All coordination becomes asynchronous. Deadlocks are replaced by request pipelines and timeouts.

**2. Lock-free data structures**

Use CAS-based queues, stacks, and hash tables. No thread ever blocks on another.

- `folly::MPMCQueue`, `Crossbeam::channel`.
- Java's `ConcurrentLinkedQueue`.

**Trade-off:** Much harder to get right; memory reclamation (ABA, use-after-free) is non-trivial.

**3. Hierarchical locking with compile-time enforcement**

Associate a rank with every lock; compiler or linter rejects code that acquires locks out of order. Rust's type system can encode this via phantom types.

**4. Functional/immutable data**

Persistent data structures (Clojure's immutable maps, Scala's `Vector`) require no locks for reads. Writers return new versions.

**Trade-off:** Memory overhead (versioning), GC pressure.

**5. Single writer, many readers (RCU, seqlock)**

Only one thread writes; readers use lock-free snapshots. Avoids mutual exclusion on the read path entirely.

**6. Transaction memory / optimistic concurrency**

Software transactional memory (STM) — threads run transactions; the runtime detects conflicts and retries. No locks, no deadlock, but livelock and starvation become concerns.

**Why this matters:** "Make it deadlock-free by construction" is a stronger claim than "we use locks carefully". In high-assurance systems (avionics, trading, databases), the former is often a hard requirement.

---

### Q20. How do modern languages (Rust, Go) help or hinder avoiding these hazards?

**Answer:**

**Rust:**

- **Ownership and borrow checker** prevent data races at compile time. `Send` and `Sync` traits mark thread-safe types; a non-Sync type cannot be shared across threads.
- **Mutex API forces lock-with-scope**: `let guard = m.lock().unwrap(); guard.field = 1;` — the guard owns the data inside, there is no way to access it without holding the lock.
- **Still possible to deadlock** — Rust does not prevent lock-order cycles. But it prevents data races entirely in safe code.

**Go:**

- **Channels as first-class primitives** encourage CSP-style communication, reducing lock usage.
- **`go run -race`** uses TSan for runtime data race detection.
- **Goroutines are cheap** — easy to spawn too many and exhaust memory.
- **No compile-time prevention of races** — channels can still be misused (closed-channel sends panic, nil-channel sends hang).
- **Classic lock deadlocks are still possible** via `sync.Mutex`.

**Comparison:**

| Hazard | C++ | Java | Go | Rust | Python |
|--------|-----|------|----|----|--------|
| Data races | UB | Possible | Possible (-race detects) | Prevented (safe code) | GIL masks many |
| Deadlocks | Possible | Possible | Possible | Possible | Possible |
| Priority inversion | Pthread support | JVM-dependent | No RT support | Pthread support | GIL makes complex |
| Runtime detection | TSan, Helgrind | ThreadMXBean | -race | Miri, Loom | Limited |

**Why this matters:** Choice of language significantly affects which hazards you worry about. Rust eliminates a whole category (data races); Go makes async easy but keeps the deadlock surface; C++ gives full control and full responsibility. No language removes deadlock without restricting the model (actors, STM, single-threaded event loops).
