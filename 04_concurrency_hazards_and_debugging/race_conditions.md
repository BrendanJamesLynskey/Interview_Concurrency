# Race Conditions and Memory Models — Interview Questions

**Subject:** Concurrency
**Topic:** Data races, race conditions, atomicity, happens-before, memory ordering, memory models
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is the difference between a race condition and a data race?

**Answer:**

The terms are often used interchangeably but have distinct technical meanings.

A **data race** is a specific low-level condition defined by the language memory model: two or more threads access the same memory location concurrently, at least one access is a write, and the accesses are not ordered by synchronisation. In C++ and Go, a data race is **undefined behaviour**. In Java, it produces unspecified but bounded results.

A **race condition** is a higher-level logical bug where the correctness of a computation depends on the relative timing of events. A race condition may exist even in code that has no data races (for example, a check-then-act bug using atomic operations).

```cpp
// Data race — UB in C++
int counter = 0;
void worker() {
    counter++;  // Unsynchronised read-modify-write
}
```

```cpp
// Race condition without a data race
std::atomic<bool> initialised{false};
Resource* resource = nullptr;

void init() {
    if (!initialised.load()) {           // atomic, no data race
        resource = new Resource();        // but still a race condition
        initialised.store(true);          // two threads may both init
    }
}
```

**Why this matters:** Sanitisers like TSan detect data races. Race conditions require reasoning about program logic. A codebase can be data-race-free but riddled with race conditions.

---

### Q2. What is atomicity and why is `x++` not atomic?

**Answer:**

**Atomicity** means an operation completes indivisibly — no other thread can observe a partial or intermediate state.

The expression `x++` is typically compiled to three machine instructions:

1. **Load** the current value of `x` into a register
2. **Increment** the register
3. **Store** the register back into `x`

Between any of these steps another thread may execute its own load/modify/store sequence, causing a lost update.

**Illustration:**

| Step | Thread A | Thread B | Value of x |
|------|----------|----------|------------|
| 1    | load x (0) |          | 0          |
| 2    |          | load x (0) | 0        |
| 3    | inc -> 1 |          | 0          |
| 4    |          | inc -> 1 | 0          |
| 5    | store 1  |          | 1          |
| 6    |          | store 1  | 1          |

Both threads incremented, but `x` ends at 1 instead of 2.

**Making it atomic in C++:**

```cpp
#include <atomic>
std::atomic<int> x{0};
x.fetch_add(1, std::memory_order_relaxed);  // Single atomic RMW
```

**Making it atomic in Python:**

```python
# CPython's GIL makes simple operations "effectively" atomic, but:
# x += 1 still compiles to LOAD_FAST / LOAD_CONST / BINARY_ADD / STORE_FAST
# The GIL can be released between bytecodes. Use a lock or itertools.count().
import threading
lock = threading.Lock()
counter = 0
def inc():
    global counter
    with lock:
        counter += 1
```

**Why this matters:** Candidates who believe `x++` is atomic under a GIL or that `std::atomic<int>` is free will produce subtly broken code.

---

### Q3. What is a critical section?

**Answer:**

A **critical section** is a region of code that accesses shared state and must be executed by only one thread at a time to preserve invariants. Critical sections are protected by synchronisation primitives — typically a mutex.

**Key properties of a correct critical section implementation:**

1. **Mutual exclusion** — At most one thread inside the section.
2. **Progress** — If no thread is inside and threads want to enter, one of them must enter.
3. **Bounded waiting** — A thread's wait time to enter is bounded (no starvation).

**C++ example:**

```cpp
#include <mutex>

class BankAccount {
    std::mutex m_;
    double balance_ = 0.0;
public:
    void transfer(BankAccount& to, double amount) {
        std::scoped_lock lock(m_, to.m_);  // Both locks held atomically
        balance_ -= amount;
        to.balance_ += amount;
    }  // Critical section ends here
};
```

**Design guideline:** Keep critical sections short. Every additional instruction holding a lock reduces scalability. Avoid I/O, allocations, and calls into unknown code while holding a lock.

---

### Q4. What does "happens-before" mean and why does it matter?

**Answer:**

**Happens-before** is a partial order on memory operations defined by the language memory model. If operation A happens-before operation B, then the effects of A are visible to B.

Happens-before is established by:

1. **Program order** within a single thread.
2. **Synchronisation actions** — lock/unlock pairs, atomic release/acquire, thread start/join.
3. **Transitivity** — if A hb B and B hb C, then A hb C.

**Without a happens-before edge, two threads may see writes in different orders.** The compiler and CPU are free to reorder operations, and caches may not propagate writes in program order.

```cpp
// Thread 1                 // Thread 2
data = 42;                  if (ready.load(std::memory_order_acquire)) {
ready.store(true,              assert(data == 42);  // Guaranteed by hb
  std::memory_order_release); }
```

The release store in Thread 1 happens-before the acquire load in Thread 2 (once the load sees true). Therefore `data = 42` happens-before `assert(data == 42)`, and the assertion holds.

**Why this matters:** Happens-before is the formal tool for reasoning about visibility. Any correctness argument about concurrent code ultimately reduces to a happens-before chain.

---

### Q5. What is a memory model?

**Answer:**

A **memory model** is the contract between a language (or hardware) and the programmer that specifies what values a read can observe when concurrent writes occur. It defines:

- Which reorderings the compiler and CPU are allowed to perform
- Which synchronisation operations establish happens-before
- Whether data races are defined, undefined, or bounded behaviour

**Examples:**

| Memory model | Default ordering | Data race behaviour |
|--------------|-----------------|---------------------|
| C++11        | Sequentially consistent for `std::atomic` (relaxed available) | Undefined behaviour |
| Java         | JMM: volatile = acq/rel, synchronized blocks create hb | Unspecified but memory-safe |
| Go           | Release/acquire on channels and mutexes | Undefined behaviour (detected by `-race`) |
| x86 hardware | TSO (Total Store Order) — only StoreLoad can reorder | N/A |
| ARM hardware | Weakly ordered — most reorderings allowed | N/A |

**Why this matters:** Code that appears correct on x86 may break on ARM due to weaker memory ordering. Writing portable concurrent code requires coding to the language memory model, not the hardware.

---

## Intermediate

### Q6. Explain the six `std::memory_order` values in C++.

**Answer:**

C++ offers six memory orderings for atomic operations, from weakest to strongest:

| Ordering | Guarantees | Typical use |
|----------|-----------|-------------|
| `relaxed` | Atomicity only; no ordering with other memory operations | Counters, reference counts (incrementing) |
| `consume` | Data-dependent acquire (deprecated in practice; behaves as acquire) | RCU-style pointer loads |
| `acquire` | No reads/writes after can be reordered before this load | Reading a ready flag |
| `release` | No reads/writes before can be reordered after this store | Publishing a value |
| `acq_rel` | Both acquire and release semantics for RMW operations | `fetch_add` on a handoff counter |
| `seq_cst` | Single total order across all seq_cst operations | Default; easiest to reason about |

**Example — producer/consumer with acquire/release:**

```cpp
std::atomic<int*> ptr{nullptr};
int data = 0;

// Producer
void produce() {
    int* p = new int(42);
    data = 100;
    ptr.store(p, std::memory_order_release);  // Publishes data and *p
}

// Consumer
void consume() {
    int* p;
    while (!(p = ptr.load(std::memory_order_acquire))) { }
    assert(*p == 42);      // Visible due to acquire/release pairing
    assert(data == 100);   // Also visible
}
```

**Key rule:** Acquire pairs with release on the same atomic variable to establish a happens-before edge.

**When to use relaxed:** Only when ordering with respect to other variables does not matter (e.g., a statistics counter you read later under a separate lock).

---

### Q7. Why is double-checked locking broken without memory barriers?

**Answer:**

The classic (broken) double-checked locking in C++:

```cpp
// BROKEN
Singleton* Singleton::instance() {
    if (instance_ == nullptr) {           // 1. Check without lock
        std::lock_guard<std::mutex> lock(m_);
        if (instance_ == nullptr) {       // 2. Check with lock
            instance_ = new Singleton();  // 3. Construct and assign
        }
    }
    return instance_;
}
```

**The bug:** Step 3 actually expands to:

a) Allocate memory for Singleton
b) Run the constructor
c) Assign the pointer to `instance_`

The compiler or CPU may reorder (b) and (c). Another thread can then execute step 1, observe a non-null `instance_`, and dereference a half-constructed object.

**Fix with C++11 atomics:**

```cpp
std::atomic<Singleton*> instance_;
std::mutex m_;

Singleton* Singleton::instance() {
    Singleton* p = instance_.load(std::memory_order_acquire);
    if (p == nullptr) {
        std::lock_guard lock(m_);
        p = instance_.load(std::memory_order_relaxed);
        if (p == nullptr) {
            p = new Singleton();
            instance_.store(p, std::memory_order_release);
        }
    }
    return p;
}
```

**Better still — use `std::call_once` or a function-local static (Meyers singleton):**

```cpp
Singleton& get() {
    static Singleton instance;  // Thread-safe since C++11 (magic statics)
    return instance;
}
```

**Why this matters:** Double-checked locking was a cautionary tale that drove the C++11 and Java 5 memory model revisions. Candidates should recognise the trap.

---

### Q8. Explain the ABA problem.

**Answer:**

The **ABA problem** occurs in lock-free algorithms that use compare-and-swap (CAS) on a pointer. A thread reads a value A, a second thread changes it to B and back to A, and the first thread's CAS succeeds even though the state has changed.

**Classic scenario — lock-free stack:**

```cpp
// Thread 1: pop()
Node* old_head = head.load();          // Reads A
Node* new_head = old_head->next;       // Remembers old A->next
// ... preempted ...
// Meanwhile, Thread 2: pops A, pops B, pushes A back
// Now A.next may point to freed memory or a different node
head.compare_exchange_weak(old_head, new_head);  // Succeeds incorrectly
```

**Solutions:**

1. **Tagged pointers / generation counters** — pack a counter alongside the pointer so that "same pointer, different generation" fails CAS.

```cpp
struct TaggedPtr {
    Node* ptr;
    uint64_t tag;
};
std::atomic<TaggedPtr> head;  // Requires 128-bit CAS (cmpxchg16b)
```

2. **Hazard pointers** — a thread announces which pointers it is about to dereference; memory is not reclaimed until no hazard pointer references it.

3. **Epoch-based reclamation** — deferred reclamation, used by RCU and Crossbeam.

4. **Garbage-collected languages avoid ABA naturally** — Java's `AtomicReference` does not suffer ABA because the GC prevents memory reuse while references exist (though logical ABA on values still exists).

**Why this matters:** Any CAS-based lock-free code must have an answer for ABA, otherwise it is subtly broken.

---

### Q9. Why does torn reads/writes matter for non-atomic types?

**Answer:**

A **torn read** (or torn write) occurs when a memory operation on a multi-word value is interrupted, exposing a value that is half-old and half-new.

**Example — 64-bit writes on a 32-bit machine:**

```cpp
uint64_t timestamp;          // Two 32-bit halves on x86-32

// Writer:
timestamp = new_value;       // Two 32-bit stores
// Reader (another thread):
uint64_t t = timestamp;      // May see high half of old, low half of new
```

On 64-bit hardware, aligned 64-bit reads/writes are typically atomic at the machine level, but **the language does not guarantee this** unless you use `std::atomic`.

**Unaligned accesses are not atomic even on x86.** A `uint64_t` spanning a cache line boundary may be split.

**Defence:**

```cpp
#include <atomic>
std::atomic<uint64_t> timestamp;
timestamp.store(new_value, std::memory_order_relaxed);  // Guaranteed atomic
```

**Python subtlety:** CPython integers are heap-allocated objects; assignment swaps a reference (pointer-sized, atomic on aligned 64-bit). You cannot tear a Python int value itself, but compound operations (`+=`) still race.

**Why this matters:** "It worked in testing" often means the torn access happened to land on the same value. Property-based and sanitiser testing surface these.

---

### Q10. What is sequential consistency and what does it cost?

**Answer:**

**Sequential consistency (SC)** is a memory model in which:

1. Operations within each thread execute in program order
2. All operations form a single global total order consistent with each thread's program order

Intuition: the program behaves as if all threads' operations were interleaved on a single CPU. Every thread observes the same order of operations.

**Cost:** SC prevents many compiler and hardware reorderings. On x86, `seq_cst` stores require an `mfence` (or `xchg`) after the store. On ARM, both loads and stores need fences (`dmb ish`).

**Benchmark order of magnitude on x86:**

| Operation | Latency (cycles) |
|-----------|-----------------|
| Regular store | ~1 |
| Relaxed atomic store | ~1 |
| Release atomic store | ~1 |
| Seq_cst atomic store | ~20-30 (mfence) |
| Mutex lock/unlock | ~20-50 |

**Use SC when:** You want the easiest mental model and the code is not on a hot path.

**Relax when:** Profiling shows `seq_cst` operations are a bottleneck and you can reason about happens-before explicitly. Most real code should stay with the default.

---

### Q11. What is a benign data race and why is "benign" a misnomer?

**Answer:**

A **benign data race** is one the programmer believes is harmless — for example, a statistics counter where "off by one" is acceptable, or a flag where any of the racing values would be valid.

**Under the C++ and Go memory models, no data race is benign.** A data race is undefined behaviour, which means the compiler may:

- Assume the racing memory is not modified (load once, use many times)
- Introduce torn reads if it concludes the value fits in a single register
- Eliminate the read entirely if it can prove the value is constant on this thread

**Real example:**

```cpp
bool should_stop = false;

// Thread 1
while (!should_stop) {
    do_work();
}

// Thread 2
should_stop = true;  // Data race
```

The compiler may hoist `should_stop` into a register and loop forever, because "in this thread nothing modifies `should_stop`".

**Fix:**

```cpp
std::atomic<bool> should_stop{false};  // Or volatile in embedded contexts
```

**Why this matters:** "Benign" races regularly manifest as infinite loops, missed updates, or mysterious crashes after a compiler upgrade. The correct stance is: every shared-mutable variable needs synchronisation or atomic access.

---

### Q12. How does the Go race detector work?

**Answer:**

Go's `-race` flag enables a runtime data race detector based on **ThreadSanitizer (TSan)**. It instruments all memory accesses and records happens-before edges from channel operations, mutexes, `WaitGroup`, `sync.Once`, etc.

**Mechanism (vector clocks):**

1. Each goroutine has a vector clock tracking the logical time on every other goroutine.
2. On each memory access, the runtime records (address, goroutine, clock).
3. For each address, it keeps a shadow state of the last few reads/writes.
4. When an access happens that is not ordered by happens-before with a prior conflicting access, a race is reported.

**Cost:** 5-10x slowdown, 5-10x memory increase. Intended for testing, not production.

```go
// Build and test with race detection:
// go test -race ./...
// go run -race main.go
```

**Limitations:**

- Only detects races that actually occur during execution — absence of reports does not prove the code is race-free.
- Shadow memory is bounded; very old accesses may be forgotten.
- Does not reason about memory ordering beyond Go's happens-before rules.

**Python equivalent:** The GIL prevents low-level data races but not race conditions. Tools like `threading.excepthook` and `tracemalloc` help; there is no TSan-equivalent for CPython because the C runtime already uses locks.

---

## Advanced

### Q13. Explain store buffers and how they introduce reordering on x86.

**Answer:**

Modern x86 CPUs have **store buffers** — per-core FIFO queues that hold retired stores waiting to commit to the L1 cache. A store is retired by the pipeline and placed in the store buffer; the CPU continues executing subsequent instructions before the store becomes globally visible.

**The one reordering x86 allows (StoreLoad):**

```
Thread 1:               Thread 2:
store r1 -> [a]         store r1 -> [b]
load [b] -> r2          load [a] -> r2
```

Both threads may see `r2 == 0` because each thread's store sits in its own store buffer while it reads the other variable from the cache (which still shows the old value).

**This is the core of the Dekker/Peterson algorithm breakage.** Correct mutual exclusion on x86 requires an `mfence` (or a locked instruction) between the store and the load to drain the store buffer.

```cpp
// Sequentially consistent store on x86 compiles to:
//   mov  [x], eax
//   mfence           ; drains store buffer
// Or equivalently:
//   xchg [x], eax    ; locked instruction, implicit fence
```

**Why this matters:** x86 is often described as "strongly ordered", but this one reordering is enough to break naive lock-free code. Candidates claiming "x86 does not reorder" are wrong in exactly this case.

---

### Q14. What is the C++ `std::atomic_thread_fence` and when would you use it instead of per-operation memory orders?

**Answer:**

`std::atomic_thread_fence(order)` is a standalone memory fence that does not operate on a specific variable. It applies ordering to atomic operations already in flight.

**Differences from per-operation ordering:**

| Per-operation order | Stand-alone fence |
|---------------------|-------------------|
| Tied to a specific atomic | Applies to any atomics before/after |
| Easier to reason about | More flexible, harder to verify |
| Compiler may optimise better | Compiler less informed |

**Use case — batching:**

```cpp
std::atomic<int> a, b, c;

// Without fence: three release stores (three fences on ARM)
a.store(1, std::memory_order_release);
b.store(2, std::memory_order_release);
c.store(3, std::memory_order_release);

// With fence: one fence, three relaxed stores
a.store(1, std::memory_order_relaxed);
b.store(2, std::memory_order_relaxed);
c.store(3, std::memory_order_relaxed);
std::atomic_thread_fence(std::memory_order_release);
```

**Rule of thumb:** Prefer per-operation ordering unless profiling shows fence amortisation matters. Code with standalone fences is notoriously hard to verify — even experts make mistakes.

---

### Q15. What is the "publication safety" pattern for immutable objects?

**Answer:**

**Publication safety** is the guarantee that once an immutable object is published to other threads, they observe it in a fully constructed state.

**Common bug:**

```java
// Java — broken publication
class Config {
    final Map<String, String> settings;
    Config() {
        settings = new HashMap<>();
        settings.put("host", "localhost");
    }
}

class Holder {
    static Config config;  // Not volatile, not final
}

// Thread 1
Holder.config = new Config();
// Thread 2
Holder.config.settings.get("host");  // May NPE — partially constructed
```

**Reason:** Without `final` fields (Java) or release/acquire semantics (C++), another thread can observe `Holder.config != null` while the interior of `Config` is still being initialised.

**Correct patterns:**

- **Java:** Use `final` fields, or publish through `volatile`, or use `AtomicReference`.
- **C++:** Publish through `std::atomic<std::shared_ptr<Config>>` with release, consume with acquire. Alternatively, publish via a `std::call_once`.
- **Go:** Use `sync.Once` or channels; Go's memory model guarantees `sync.Once.Do` establishes hb.
- **Python:** Relies on GIL; any global set in one thread is visible to others at the next bytecode boundary, but you should still use `threading.Event` or locks for logical readiness.

**Why this matters:** "Just-in-time initialisation" code frequently races during object publication. The fix is cheap (one release store, one acquire load) but only if you know to apply it.

---

### Q16. How do Linux futex operations provide efficient sleep/wake for contended mutexes?

**Answer:**

A **futex** (fast userspace mutex) is a kernel primitive that provides atomic compare-and-sleep operations. Modern mutex implementations (glibc NPTL, musl, folly) are built on futexes.

**Uncontended fast path (userspace only):**

```
1. CAS the futex word from 0 (unlocked) to 1 (locked). Done.
```

**Contended slow path (kernel call):**

```
1. CAS from 0 to 1 fails.
2. Set the word to 2 (locked, has waiters).
3. Call FUTEX_WAIT(addr, 2) — kernel atomically checks that *addr == 2 and sleeps.
4. On unlock, if the word was 2, call FUTEX_WAKE(addr, 1) to wake one waiter.
```

**Why this is fast:** In the common case of no contention, a futex mutex is just a single atomic CAS — no syscall. The kernel is only involved when a thread actually needs to sleep.

**Implications:**

- Acquiring and releasing an uncontended mutex costs ~20-30 cycles.
- Contended acquire costs ~1-5 microseconds (syscall).
- Spin-then-block strategies (adaptive mutex) further reduce contention costs.

**Why this matters:** Understanding the fast/slow path explains why fine-grained locking is acceptable in modern runtimes and why spinlocks can be worse than mutexes in userspace (no adaptive behaviour).

---

### Q17. Explain the relationship between cache coherence and memory ordering.

**Answer:**

**Cache coherence** and **memory ordering** are related but distinct.

**Cache coherence** (MESI, MOESI) ensures that all cores eventually agree on the value of each cache line. Any write is eventually propagated to other cores' caches. It says nothing about *when* or *in what order*.

**Memory ordering** governs the relative order in which one core's memory operations become visible to others. Even on a fully coherent system, store buffers, load buffers, and out-of-order execution create reorderings.

**Analogy:**

- Coherence = "All observers will eventually agree on the final value of each variable."
- Ordering = "All observers agree on the *sequence* of values they saw."

**Example:** x86 is cache-coherent and TSO-ordered. ARM is cache-coherent but weakly ordered — the same store may reach different cores in different orders relative to other stores.

**Cost observations:**

- Cache line bouncing (ping-pong between cores) is expensive: ~50-200 cycles for a line to migrate to another core's L1.
- False sharing (two unrelated variables in the same line) causes unnecessary bouncing.
- Aligning per-thread data to cache line boundaries (typically 64 bytes) removes false sharing.

```cpp
struct alignas(64) Counter {
    std::atomic<uint64_t> value;
    char padding[64 - sizeof(std::atomic<uint64_t>)];
};
```

**Why this matters:** Scaling atomic-heavy code often comes down to removing false sharing, not reducing atomicity.

---

### Q18. How would you prove a lock-free queue is linearisable?

**Answer:**

**Linearisability** is the strongest common correctness condition for concurrent objects: every operation appears to take effect instantaneously at some point (the **linearisation point**) between its invocation and completion, and the resulting sequential history must be legal for the abstract data type.

**Proof technique:**

1. **Identify the linearisation point** for each operation. For a Michael-Scott queue:
   - `enqueue` linearises at the successful CAS that appends the new node to `tail->next`.
   - `dequeue` linearises at the successful CAS that advances `head`.

2. **Show that the abstract state transitions match the ADT**. A sequence of enqueue/dequeue linearisation points must produce a valid FIFO history.

3. **Handle edge cases**: empty queue, concurrent helping, the two-CAS `enqueue` where a helper thread may advance `tail` on behalf of the original enqueuer. These helper operations must not change the linearisation.

4. **Use an invariant-based argument** or a formal tool like TLA+ / Spin / CBMC. Hand-written proofs for lock-free code are notoriously error-prone — several published algorithms have been shown wrong years later.

**Why this matters:** "Works in testing" is not a proof of linearisability. The Java Memory Model ships with proofs for its core primitives; production lock-free code should be similarly scrutinised.

---

### Q19. What is a memory-ordering bug that appeared in a real-world codebase, and how was it diagnosed?

**Answer:**

A well-known case: **the Linux kernel's `seqcount_t` on ARM**.

A seqcount allows a reader to take a snapshot of data without a lock by reading a sequence counter, reading the data, and re-reading the counter:

```c
do {
    seq = read_seqcount_begin(&sc);
    copy = data;   // May be torn, but we will retry
} while (read_seqcount_retry(&sc, seq));
```

**The bug:** On ARM, the reader's data load could be reordered before the initial seqcount read. The reader would observe a stale seqcount that matched the retry but data that preceded the update, violating correctness.

**Fix:** An `smp_rmb()` (read memory barrier) inserted between the seqcount load and the data load. Equivalent to `std::memory_order_acquire` in C++.

**How it was diagnosed:**

1. Fuzzing-like stress tests on ARM hardware revealed occasional stale data.
2. Reading the ARMv8 memory model documentation showed the allowed reordering.
3. A formal model (`herd` tool, litmus tests) reproduced the bug at the memory-model level.
4. The fix was verified by the same litmus tests.

**Why this matters:** Real memory-ordering bugs are rare but devastating. They manifest only under load on weakly-ordered hardware and are often found years after deployment. Formal tools — litmus tests, CBMC, Spin — are the only reliable way to find them.

---

### Q20. When would you prefer relaxed atomics, and what safety rules apply?

**Answer:**

**Relaxed atomics** (`std::memory_order_relaxed`, `atomic.LoadInt64` in Go, `Atomic*.lazySet` in Java) provide atomicity with no ordering. They are the cheapest form of atomic operation.

**Legitimate uses:**

1. **Independent counters** — reference counts (increment path), statistics, approximate counts where the exact ordering does not matter.
2. **Snapshot reads** where the consumer will later re-synchronise through another mechanism.
3. **Idempotent flags** that are set at most once and read without ordering requirements (e.g., "work has been posted" where the work itself is posted via another acquire/release).

**Safety rules:**

- **Do not use relaxed to publish data.** If the atomic acts as a flag for a non-atomic payload, use release/acquire.
- **Reference-count decrement must synchronise.** Typically `fetch_sub(1, acq_rel)` so the destructor (on count reaching 0) observes all prior operations on the object.

```cpp
// Reference count decrement pattern
if (refcount.fetch_sub(1, std::memory_order_acq_rel) == 1) {
    delete this;   // All prior users' writes are visible here
}
```

- **Relaxed reads can observe stale values indefinitely.** There is no guarantee of progress. If you need the latest value, you need at least acquire ordering and probably a wakeup mechanism.

**Why this matters:** Relaxed ordering is the easiest to misuse. Bugs are timing-dependent, hardware-dependent, and often survive years before manifesting. Use relaxed only when you can state the happens-before argument in one sentence.
