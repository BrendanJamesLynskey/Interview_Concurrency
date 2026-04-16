# Synchronisation Primitives — Interview Questions

**Subject:** Concurrency
**Topic:** Mutexes, semaphores, condition variables, barriers, read-write locks
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is a mutex and why is it needed?

**Answer:**

A **mutex** (mutual exclusion) is a synchronisation primitive that ensures only one thread can execute a critical section at a time. It provides two operations: **lock** (acquire) and **unlock** (release).

**Why it is needed:** When multiple threads access shared mutable state, interleaved execution can produce incorrect results. A mutex serialises access to the critical section, ensuring that reads and writes to shared state are consistent.

**C++ example:**

```cpp
#include <mutex>
#include <thread>
#include <iostream>

std::mutex mtx;
int shared_counter = 0;

void increment(int n) {
    for (int i = 0; i < n; i++) {
        std::lock_guard<std::mutex> lock(mtx);
        shared_counter++;
    }
}

int main() {
    std::thread t1(increment, 100000);
    std::thread t2(increment, 100000);
    t1.join(); t2.join();
    std::cout << shared_counter << "\n";  // Always 200000
    return 0;
}
```

**Python example:**

```python
import threading

lock = threading.Lock()
counter = 0

def increment(n):
    global counter
    for _ in range(n):
        with lock:
            counter += 1

t1 = threading.Thread(target=increment, args=(100000,))
t2 = threading.Thread(target=increment, args=(100000,))
t1.start(); t2.start()
t1.join(); t2.join()
print(counter)  # Always 200000
```

**Key properties:**
- **Mutual exclusion:** Only one thread holds the lock at a time
- **Progress:** If no thread holds the lock, a waiting thread will acquire it
- **No starvation (fair mutexes):** Every waiting thread eventually acquires the lock

---

### Q2. What is the difference between a mutex and a spinlock?

**Answer:**

| Aspect | Mutex | Spinlock |
|--------|-------|----------|
| Waiting strategy | Blocks (sleeps), yields CPU | Busy-waits (spins), consumes CPU |
| Context switch | Yes, on contention | No |
| Best for | Long critical sections, user space | Short critical sections, kernel |
| Cost when uncontended | ~20 ns (futex fast path) | ~5-10 ns (atomic exchange) |
| Cost when contended | Context switch (~1-5 us) but frees CPU | Wastes CPU cycles while spinning |

**Hybrid approach:** Modern mutex implementations (Linux futex, Windows SRWLOCK) use an **adaptive strategy**: spin briefly, then block. This combines the low latency of a spinlock for short contention with the CPU efficiency of blocking for long waits.

**When to use a spinlock:**
1. Critical section is extremely short (tens of nanoseconds)
2. Thread cannot sleep (interrupt context in a kernel)
3. Contention is rare

**When to use a mutex:**
1. Critical section may take microseconds or longer
2. I/O or allocation inside the critical section
3. More threads than cores (spinning wastes the core a runnable thread could use)

---

### Q3. What is a semaphore?

**Answer:**

A **semaphore** is a synchronisation primitive with an internal counter. It supports two operations:

- **wait() / acquire() / P():** Decrements the counter. If the counter would go below zero, the calling thread blocks.
- **signal() / release() / V():** Increments the counter. If threads are waiting, one is woken.

**Types:**

1. **Binary semaphore (count = 1):** Behaves like a mutex but with important differences — any thread can release it (not just the owner), and there is no ownership concept.

2. **Counting semaphore (count = N):** Allows up to N threads to access a resource concurrently. Used for resource pools (database connections, bounded buffers).

**Python example — limiting concurrent access:**

```python
import threading
import time

# Allow at most 3 concurrent connections
connection_pool = threading.Semaphore(3)

def access_database(thread_id):
    with connection_pool:
        print(f"Thread {thread_id}: connected")
        time.sleep(1)  # Simulate work
        print(f"Thread {thread_id}: disconnected")

threads = [threading.Thread(target=access_database, args=(i,)) for i in range(10)]
for t in threads: t.start()
for t in threads: t.join()
```

**C++ example:**

```cpp
#include <semaphore>  // C++20
#include <thread>
#include <iostream>
#include <vector>

std::counting_semaphore<3> pool(3);

void access_resource(int id) {
    pool.acquire();
    std::cout << "Thread " << id << " acquired\n";
    std::this_thread::sleep_for(std::chrono::seconds(1));
    pool.release();
    std::cout << "Thread " << id << " released\n";
}

int main() {
    std::vector<std::thread> threads;
    for (int i = 0; i < 10; i++)
        threads.emplace_back(access_resource, i);
    for (auto& t : threads) t.join();
    return 0;
}
```

---

### Q4. What is the difference between a mutex and a binary semaphore?

**Answer:**

Although both allow only one thread to proceed at a time, they differ in important ways:

| Aspect | Mutex | Binary Semaphore |
|--------|-------|------------------|
| Ownership | Only the owning thread can unlock | Any thread can signal |
| Priority inheritance | Supported (on most OSes) | Not supported |
| Recursive locking | Supported (recursive mutex) | Causes deadlock |
| Purpose | Protect a critical section | Signal between threads |

**Ownership matters because:**

1. **Priority inheritance:** If a high-priority thread is waiting for a mutex held by a low-priority thread, the OS can temporarily boost the low-priority thread's priority. This requires knowing who holds the lock. Semaphores have no owner, so priority inheritance cannot work.

2. **Error detection:** If a thread tries to unlock a mutex it does not own, the implementation can detect and report the error. With a semaphore, any release is valid.

3. **Recursive locking:** A thread can lock a recursive mutex multiple times without deadlocking (it must unlock the same number of times). Calling wait() on a binary semaphore you already hold will deadlock.

**Rule of thumb:** Use a mutex to protect data. Use a semaphore to signal between threads or limit concurrency.

---

### Q5. What is a condition variable and when do you use one?

**Answer:**

A **condition variable** allows threads to wait for a specific condition to become true, rather than busy-waiting or polling. It is always used in conjunction with a mutex.

**Operations:**
- **wait(lock):** Atomically releases the mutex and blocks. When woken, re-acquires the mutex before returning.
- **notify_one() / signal():** Wakes one waiting thread.
- **notify_all() / broadcast():** Wakes all waiting threads.

**The wait must always be in a loop** (checking the condition), because of **spurious wakeups** — the OS may wake a thread even when no signal was sent.

**C++ example — producer-consumer:**

```cpp
#include <mutex>
#include <condition_variable>
#include <queue>
#include <thread>
#include <iostream>

std::mutex mtx;
std::condition_variable cv;
std::queue<int> buffer;
const int MAX_SIZE = 10;

void producer() {
    for (int i = 0; i < 100; i++) {
        std::unique_lock<std::mutex> lock(mtx);
        cv.wait(lock, [] { return buffer.size() < MAX_SIZE; });
        buffer.push(i);
        cv.notify_all();
    }
}

void consumer() {
    for (int i = 0; i < 100; i++) {
        std::unique_lock<std::mutex> lock(mtx);
        cv.wait(lock, [] { return !buffer.empty(); });
        int val = buffer.front();
        buffer.pop();
        cv.notify_all();
        std::cout << "Consumed: " << val << "\n";
    }
}

int main() {
    std::thread p(producer), c(consumer);
    p.join(); c.join();
    return 0;
}
```

**Python example:**

```python
import threading
from collections import deque

cv = threading.Condition()
buffer = deque()
MAX_SIZE = 10

def producer():
    for i in range(100):
        with cv:
            cv.wait_for(lambda: len(buffer) < MAX_SIZE)
            buffer.append(i)
            cv.notify_all()

def consumer():
    for i in range(100):
        with cv:
            cv.wait_for(lambda: len(buffer) > 0)
            val = buffer.popleft()
            cv.notify_all()
            print(f"Consumed: {val}")

t1 = threading.Thread(target=producer)
t2 = threading.Thread(target=consumer)
t1.start(); t2.start()
t1.join(); t2.join()
```

---

### Q6. Why must a condition variable wait always be inside a loop?

**Answer:**

Three reasons:

1. **Spurious wakeups:** POSIX and most implementations allow `pthread_cond_wait()` to return even when no signal was sent. This is a deliberate design choice — it simplifies the implementation and allows optimisations. The wait loop re-checks the condition and goes back to sleep if it is not true.

2. **Stolen wakeups:** Another thread may have consumed the resource between the signal and the woken thread re-acquiring the mutex. Consider: thread A signals, thread B (already running and holding the mutex) consumes the item, then thread C (just woken by the signal) re-acquires the mutex and finds nothing.

3. **Broadcast wakeup:** `notify_all()` wakes all waiters, but only one may be able to proceed. The others must re-check and go back to sleep.

**Wrong (no loop):**

```cpp
// BUG: can proceed when condition is false
lock.lock();
if (!ready) cv.wait(lock);  // Spurious wakeup: ready is still false!
process();
lock.unlock();
```

**Correct (loop):**

```cpp
lock.lock();
while (!ready) cv.wait(lock);  // Re-checks on every wakeup
process();
lock.unlock();
```

**C++ `cv.wait(lock, predicate)` wraps this pattern:**

```cpp
cv.wait(lock, [] { return ready; });
// Equivalent to: while (!ready) cv.wait(lock);
```

---

## Intermediate

### Q7. What is a barrier and when is it useful?

**Answer:**

A **barrier** is a synchronisation point where threads wait until all participating threads have arrived. Once the last thread arrives, all are released simultaneously.

**Use cases:**
1. **Parallel iterative algorithms:** Each iteration requires all threads to finish before starting the next (e.g., parallel matrix computation, cellular automata).
2. **Phased computation:** Setup phase, compute phase, teardown phase — all threads must finish each phase before the next begins.
3. **Testing:** Ensure all threads start their work at the same time.

**C++ example (C++20 `std::barrier`):**

```cpp
#include <barrier>
#include <thread>
#include <iostream>
#include <vector>

void parallel_computation(std::barrier<>& sync, int id, int iterations) {
    for (int iter = 0; iter < iterations; iter++) {
        // Compute phase
        std::cout << "Thread " << id << " computing iteration " << iter << "\n";
        
        // Wait for all threads to finish this iteration
        sync.arrive_and_wait();
        
        // All threads are here — safe to read each other's results
    }
}

int main() {
    const int num_threads = 4;
    std::barrier sync(num_threads);
    
    std::vector<std::thread> threads;
    for (int i = 0; i < num_threads; i++)
        threads.emplace_back(parallel_computation, std::ref(sync), i, 3);
    for (auto& t : threads) t.join();
    return 0;
}
```

**Python example:**

```python
import threading

barrier = threading.Barrier(4)

def worker(thread_id):
    for iteration in range(3):
        print(f"Thread {thread_id}: computing iteration {iteration}")
        barrier.wait()  # All threads must reach here
        print(f"Thread {thread_id}: barrier passed for iteration {iteration}")

threads = [threading.Thread(target=worker, args=(i,)) for i in range(4)]
for t in threads: t.start()
for t in threads: t.join()
```

**Barrier vs condition variable:** A barrier is a specialised pattern. You could implement a barrier with a mutex, condition variable, and counter, but `std::barrier` is more efficient and less error-prone.

---

### Q8. What is a read-write lock and when is it better than a mutex?

**Answer:**

A **read-write lock** (rwlock, shared-exclusive lock) allows multiple concurrent readers or one exclusive writer:

- **Read lock (shared):** Multiple threads can hold the read lock simultaneously. Blocks only if a writer holds or is waiting for the write lock.
- **Write lock (exclusive):** Only one thread can hold the write lock, and no readers are allowed.

**When it is better than a mutex:**

1. **Read-heavy workloads:** If reads vastly outnumber writes (e.g., a configuration cache, a routing table), a rwlock allows full read concurrency while a mutex would serialise all access.
2. **Long read critical sections:** If reads take significant time, serialising them with a mutex wastes CPU.

**When it is NOT better:**

1. **Write-heavy workloads:** Writers must wait for all readers to finish. If writes are frequent, readers may starve writers (or vice versa, depending on the policy).
2. **Short critical sections:** The rwlock itself has more overhead than a mutex (tracking reader count atomically). For critical sections under ~100 ns, a plain mutex is faster.
3. **High contention:** The atomic read-count update can cause cache-line bouncing across cores, negating the benefit.

**C++ example:**

```cpp
#include <shared_mutex>
#include <thread>
#include <iostream>
#include <vector>
#include <string>
#include <map>

std::shared_mutex rw_lock;
std::map<std::string, int> cache;

int read_cache(const std::string& key) {
    std::shared_lock<std::shared_mutex> lock(rw_lock);  // Shared (read)
    auto it = cache.find(key);
    return (it != cache.end()) ? it->second : -1;
}

void write_cache(const std::string& key, int value) {
    std::unique_lock<std::shared_mutex> lock(rw_lock);  // Exclusive (write)
    cache[key] = value;
}
```

**Python example:**

```python
import threading

class ReadWriteLock:
    def __init__(self):
        self._readers = 0
        self._lock = threading.Lock()
        self._write_lock = threading.Lock()

    def acquire_read(self):
        with self._lock:
            self._readers += 1
            if self._readers == 1:
                self._write_lock.acquire()

    def release_read(self):
        with self._lock:
            self._readers -= 1
            if self._readers == 0:
                self._write_lock.release()

    def acquire_write(self):
        self._write_lock.acquire()

    def release_write(self):
        self._write_lock.release()
```

**Note:** This simple implementation can starve writers. Production implementations use writer-preference or fair ordering.

---

### Q9. Explain the difference between `notify_one()` and `notify_all()` on a condition variable. When should you use each?

**Answer:**

- **`notify_one()`:** Wakes exactly one waiting thread (chosen by the scheduler). Use when only one thread can make progress (e.g., one item was added to a queue, and one consumer should wake up).

- **`notify_all()`:** Wakes all waiting threads. Use when multiple threads might be able to make progress, or when the condition change might affect different waiters differently.

**Use `notify_one()` when:**
1. Exactly one waiter can make progress (one item produced, one consumer needed)
2. All waiters are identical (any one can handle the work)
3. Performance matters — waking one is cheaper than waking all

**Use `notify_all()` when:**
1. Multiple waiters might be able to proceed (buffer went from full to empty — multiple producers can proceed)
2. Waiters have different conditions (some wait for "not empty", others wait for "not full")
3. You changed shared state in a way that might affect multiple waiters
4. In doubt — `notify_all()` is always correct (though potentially less efficient)

**The dangerous case — using `notify_one()` when you should use `notify_all()`:**

```python
import threading

cv = threading.Condition()
ready = False

def waiter_a():
    with cv:
        while not ready:
            cv.wait()
        print("A proceeds")

def waiter_b():
    with cv:
        while not ready:
            cv.wait()
        print("B proceeds")

def signal():
    global ready
    with cv:
        ready = True
        cv.notify()  # BUG: only one of A or B wakes up, but both should proceed

threading.Thread(target=waiter_a).start()
threading.Thread(target=waiter_b).start()
threading.Thread(target=signal).start()
```

Fix: use `cv.notify_all()` when the state change affects multiple waiters.

---

### Q10. What is a recursive mutex (reentrant lock)?

**Answer:**

A **recursive mutex** can be locked multiple times by the same thread without deadlocking. The thread must unlock it the same number of times before other threads can acquire it.

**When it is useful:**

1. **Recursive functions** that lock a mutex and call themselves
2. **Method chaining** where one locked method calls another locked method on the same object
3. **Legacy code** where adding a second lock acquisition would deadlock

**C++ example:**

```cpp
#include <mutex>
#include <iostream>

std::recursive_mutex mtx;

void recursive_function(int depth) {
    std::lock_guard<std::recursive_mutex> lock(mtx);
    std::cout << "Depth: " << depth << "\n";
    if (depth > 0) {
        recursive_function(depth - 1);  // Re-locks the same mutex — OK
    }
}

int main() {
    recursive_function(5);
    return 0;
}
```

**Python example:**

```python
import threading

lock = threading.RLock()  # Reentrant lock

def recursive_function(depth):
    with lock:
        print(f"Depth: {depth}")
        if depth > 0:
            recursive_function(depth - 1)

recursive_function(5)
```

**Arguments against recursive mutexes:**

1. **Design smell:** If you need a recursive mutex, it often means the locking granularity is wrong. Consider splitting the function into a locked public method and an unlocked private method.
2. **Performance:** Recursive mutexes are slightly slower (must track owner and count).
3. **Harder to reason about:** The same thread can be in the critical section at multiple levels, making invariant reasoning more complex.

---

### Q11. What is a futex and why is it important for modern mutex implementations?

**Answer:**

A **futex** (fast userspace mutex, Linux) is a kernel mechanism that enables efficient mutex implementation by keeping the fast path entirely in user space.

**How it works:**

1. **Uncontended case (fast path):** The lock is a single atomic integer in user space. Acquiring an uncontended lock is just an atomic compare-and-swap — no system call (~20 ns).

2. **Contended case (slow path):** If the CAS fails (lock is held), the thread calls `futex(FUTEX_WAIT, addr, expected_val)`. The kernel puts the thread to sleep on a wait queue associated with that address.

3. **Unlock:** The owner sets the atomic to "unlocked". If there are waiters (detected by the atomic value encoding), it calls `futex(FUTEX_WAKE, addr, 1)` to wake one waiter.

**Why it matters:**

- **Without futex:** Every lock/unlock requires a system call (hundreds of nanoseconds) even when uncontended. This is the old approach (System V semaphores).
- **With futex:** Uncontended locking is ~20 ns (just an atomic CAS). Only contended locking pays the syscall cost.

**The futex value typically encodes three states:**

```
0 = unlocked
1 = locked, no waiters
2 = locked, with waiters
```

**Simplified futex-based mutex:**

```c
void lock(atomic_int *futex_word) {
    int c;
    if ((c = atomic_exchange(futex_word, 1)) != 0) {
        // Contended
        if (c != 2)
            c = atomic_exchange(futex_word, 2);
        while (c != 0) {
            syscall(SYS_futex, futex_word, FUTEX_WAIT, 2, NULL, NULL, 0);
            c = atomic_exchange(futex_word, 2);
        }
    }
}

void unlock(atomic_int *futex_word) {
    if (atomic_fetch_sub(futex_word, 1) != 1) {
        atomic_store(futex_word, 0);
        syscall(SYS_futex, futex_word, FUTEX_WAKE, 1, NULL, NULL, 0);
    }
}
```

---

### Q12. What is a monitor and how does it relate to Java's `synchronized`?

**Answer:**

A **monitor** is a high-level synchronisation construct that bundles a mutex with one or more condition variables and associates them with an object. Only one thread can execute any monitor method at a time.

**Java's `synchronized`** implements the monitor pattern:

```java
class BoundedBuffer {
    private final int[] buffer;
    private int count = 0, in = 0, out = 0;

    public BoundedBuffer(int size) { buffer = new int[size]; }

    public synchronized void put(int item) throws InterruptedException {
        while (count == buffer.length) wait();  // Condition: not full
        buffer[in] = item;
        in = (in + 1) % buffer.length;
        count++;
        notifyAll();
    }

    public synchronized int get() throws InterruptedException {
        while (count == 0) wait();  // Condition: not empty
        int item = buffer[out];
        out = (out + 1) % buffer.length;
        count--;
        notifyAll();
        return item;
    }
}
```

**How `synchronized` works internally (HotSpot JVM):**

1. **Biased locking** (removed in Java 15+): If only one thread ever locks the object, no atomic operation is needed — just check a thread ID.
2. **Thin lock:** An uncontended lock uses a CAS on the object header's mark word.
3. **Fat lock:** If contention is detected, the JVM inflates the lock to a full OS mutex with a wait queue.

**`wait()` / `notify()` / `notifyAll()`** are the condition variable operations built into every Java object.

**Limitations:** Java's built-in monitor has only one condition queue per object. `java.util.concurrent.locks.ReentrantLock` with `Condition` objects provides multiple condition queues per lock.

---

## Advanced

### Q13. Compare lock-free, wait-free, and obstruction-free progress guarantees.

**Answer:**

These are **non-blocking progress guarantees**, listed from weakest to strongest:

| Guarantee | Definition | Implication |
|-----------|-----------|-------------|
| **Obstruction-free** | A thread makes progress if it runs in isolation (no other thread takes steps) | Weakest. Threads can still livelock if they run concurrently. |
| **Lock-free** | At least one thread makes progress in a finite number of steps, system-wide | Some threads may starve, but the system as a whole always makes progress. |
| **Wait-free** | Every thread makes progress in a bounded number of steps | Strongest. No thread ever starves. Very difficult to implement efficiently. |

**Lock-free example (CAS-based stack):**

```cpp
#include <atomic>

template<typename T>
class LockFreeStack {
    struct Node {
        T data;
        Node* next;
    };
    std::atomic<Node*> head{nullptr};

public:
    void push(const T& val) {
        Node* node = new Node{val, nullptr};
        node->next = head.load();
        while (!head.compare_exchange_weak(node->next, node)) {
            // CAS failed — another thread modified head.
            // node->next is updated to current head; retry.
        }
    }

    bool pop(T& val) {
        Node* node = head.load();
        while (node && !head.compare_exchange_weak(node, node->next)) {
            // Retry
        }
        if (!node) return false;
        val = node->data;
        // Memory management is the hard part (ABA, hazard pointers, etc.)
        return true;
    }
};
```

**Why wait-free is hard:** Ensuring bounded steps for every thread typically requires helping mechanisms — fast threads help slow threads complete their operations. This adds complexity and overhead. In practice, lock-free is usually sufficient.

**Real-world usage:**
- **Lock-free queues:** LMAX Disruptor, Folly's MPMC queue
- **Lock-free hash maps:** `java.util.concurrent.ConcurrentHashMap` (mostly lock-free reads)
- **Wait-free reads:** Many concurrent data structures offer wait-free reads with lock-free writes

---

### Q14. Explain the ABA problem in lock-free data structures.

**Answer:**

The **ABA problem** occurs in CAS-based algorithms when:

1. Thread 1 reads value A from a shared location
2. Thread 1 is preempted
3. Thread 2 changes the value from A to B, then back to A
4. Thread 1 resumes and CAS succeeds (it sees A as expected) — but the underlying state has changed

**Example with a lock-free stack:**

```
Stack: A -> B -> C

Thread 1: reads head = A, prepares to pop (next = B)
Thread 1: preempted

Thread 2: pops A (stack: B -> C)
Thread 2: pops B (stack: C)
Thread 2: pushes A back (stack: A -> C)

Thread 1: resumes, CAS(head, A, B) succeeds!
Stack is now: B -> ??? (B was freed by Thread 2!)
```

**Solutions:**

1. **Tagged pointers / version counter:** Pair the pointer with a monotonically increasing counter. CAS operates on the pair. Even if the pointer returns to the same value, the counter will differ.

```cpp
struct TaggedPtr {
    Node* ptr;
    uint64_t tag;
};
std::atomic<TaggedPtr> head;

// CAS checks both pointer AND tag
TaggedPtr old = head.load();
TaggedPtr new_val = {old.ptr->next, old.tag + 1};
head.compare_exchange_weak(old, new_val);
```

2. **Hazard pointers:** Each thread publishes the pointers it is currently using. Memory is only reclaimed when no thread has a hazard pointer to it.

3. **Epoch-based reclamation (EBR):** Threads enter/exit "epochs". Memory freed in epoch N is only reclaimed when all threads have advanced past epoch N.

4. **RCU (Read-Copy-Update):** Readers access data without locks. Writers create a new version, then wait for all readers to finish (grace period) before freeing the old version. Used extensively in the Linux kernel.

---

### Q15. What is RCU (Read-Copy-Update) and why is it used in the Linux kernel?

**Answer:**

**RCU** is a synchronisation mechanism optimised for read-heavy, rarely-written data structures. It provides:

- **Zero-cost reads:** Readers do not acquire any lock, do not execute any atomic instruction, and do not write any shared memory. They simply read the pointer and use the data.
- **Deferred writes:** Writers create a new copy of the data, atomically swap the pointer, then wait for all existing readers to finish before freeing the old copy.

**Key concepts:**

1. **Read-side critical section:** `rcu_read_lock()` ... `rcu_read_unlock()`. These are essentially no-ops on non-preemptible kernels (they just disable preemption).

2. **Grace period:** The time after a pointer swap until all pre-existing readers have finished their read-side critical sections. After the grace period, the old data can be safely freed.

3. **`synchronize_rcu()`:** Blocks until a grace period has elapsed.

4. **`call_rcu()`:** Defers a callback to run after a grace period (non-blocking).

**Why the Linux kernel uses RCU heavily:**

1. **Routing tables:** Read on every packet, updated rarely. RCU allows lockless reads at wire speed.
2. **File descriptor tables:** Read on every syscall, rarely modified.
3. **Module lists, sysfs, procfs:** Read frequently, written rarely.

**Simplified user-space RCU concept:**

```python
import threading
import copy
import time

class RCUProtected:
    def __init__(self, data):
        self._data = data
        self._lock = threading.Lock()

    def read(self):
        """Zero-cost read — just return current pointer."""
        return self._data  # No lock!

    def update(self, new_data):
        """Copy-update-swap pattern."""
        with self._lock:
            self._data = new_data
            # In real RCU, we'd wait for a grace period
            # before freeing old_data
```

**Trade-offs:**
- Readers pay zero synchronisation cost
- Writers pay the cost of copying and waiting for a grace period
- Memory usage is temporarily doubled (old + new copy) during the grace period
- Only suitable for pointer-based data structures

---

### Q16. Explain how `std::atomic` memory orderings work in C++.

**Answer:**

C++11 defines six memory orderings that control how atomic operations are ordered relative to other memory accesses:

| Ordering | Guarantee |
|----------|-----------|
| `memory_order_relaxed` | No ordering guarantees. Only atomicity is guaranteed. |
| `memory_order_consume` | Data-dependent operations after the load are ordered. (Effectively deprecated; compilers treat it as `acquire`.) |
| `memory_order_acquire` | No reads/writes in the current thread can be reordered before this load. |
| `memory_order_release` | No reads/writes in the current thread can be reordered after this store. |
| `memory_order_acq_rel` | Both acquire and release semantics (for read-modify-write operations). |
| `memory_order_seq_cst` | Total ordering across all threads. Default and strongest. |

**Acquire-release pattern (most common):**

```cpp
#include <atomic>
#include <thread>
#include <cassert>

std::atomic<bool> ready{false};
int data = 0;

void producer() {
    data = 42;                                    // (1)
    ready.store(true, std::memory_order_release);  // (2)
    // Release: (1) is guaranteed to be visible before (2)
}

void consumer() {
    while (!ready.load(std::memory_order_acquire)) {}  // (3)
    // Acquire: everything before the release in producer is visible
    assert(data == 42);  // (4) guaranteed to see data = 42
}
```

**Relaxed ordering (when you only need atomicity):**

```cpp
std::atomic<int> counter{0};

void increment() {
    // Only need atomic increment, no ordering with other variables
    counter.fetch_add(1, std::memory_order_relaxed);
}
```

**Sequential consistency (default, strongest):**

```cpp
std::atomic<int> x{0}, y{0};

// Thread 1:
x.store(1);  // seq_cst by default

// Thread 2:
y.store(1);  // seq_cst by default

// Thread 3:
if (x.load() == 1 && y.load() == 0) {
    // If this is observed...
}

// Thread 4:
if (y.load() == 1 && x.load() == 0) {
    // ...then this CANNOT be observed (with seq_cst)
    // Total order: either x=1 happens before y=1 or vice versa
}
```

**Performance impact:** On x86, `seq_cst` stores require an `MFENCE` or `LOCK`-prefixed instruction. `release` stores and `acquire` loads are free (x86 provides these naturally). On ARM/RISC-V (weaker memory models), the differences are more significant.

---

### Q17. What is a latch and how does it differ from a barrier?

**Answer:**

A **latch** is a single-use synchronisation point: threads wait until a counter reaches zero, and then all proceed. Unlike a barrier, a latch cannot be reset.

| Aspect | Latch | Barrier |
|--------|-------|---------|
| Reusable | No (single-use) | Yes |
| Who decrements | Any thread (can decrement multiple times) | Each thread arrives once |
| Use case | Wait for N events to complete | Synchronise N threads at a point |

**C++20 `std::latch`:**

```cpp
#include <latch>
#include <thread>
#include <iostream>
#include <vector>

int main() {
    std::latch done(3);

    auto worker = [&done](int id) {
        std::cout << "Worker " << id << " starting\n";
        // Do work...
        done.count_down();  // Signal completion
    };

    std::vector<std::thread> threads;
    for (int i = 0; i < 3; i++)
        threads.emplace_back(worker, i);

    done.wait();  // Main thread waits for all 3 workers
    std::cout << "All workers done\n";

    for (auto& t : threads) t.join();
    return 0;
}
```

**Python equivalent (using `threading.Event` or `CountDownLatch`):**

```python
import threading

class CountDownLatch:
    def __init__(self, count):
        self._count = count
        self._lock = threading.Lock()
        self._event = threading.Event()

    def count_down(self):
        with self._lock:
            self._count -= 1
            if self._count <= 0:
                self._event.set()

    def wait(self):
        self._event.wait()

latch = CountDownLatch(3)

def worker(thread_id):
    print(f"Worker {thread_id} done")
    latch.count_down()

threads = [threading.Thread(target=worker, args=(i,)) for i in range(3)]
for t in threads: t.start()
latch.wait()
print("All workers done")
for t in threads: t.join()
```

---

### Q18. What are the POSIX thread cancellation mechanisms and their pitfalls?

**Answer:**

POSIX threads support **cancellation** — requesting that a thread terminate early.

**Cancellation types:**

1. **Deferred cancellation (default):** The thread is cancelled only at **cancellation points** — specific functions like `pthread_cond_wait()`, `read()`, `sleep()`, `pthread_testcancel()`.

2. **Asynchronous cancellation:** The thread can be cancelled at any point. Extremely dangerous because the thread might be in the middle of modifying a data structure or holding a lock.

**Setting cancellation:**

```c
pthread_setcancelstate(PTHREAD_CANCEL_ENABLE, NULL);   // Enable
pthread_setcanceltype(PTHREAD_CANCEL_DEFERRED, NULL);  // Deferred
pthread_cancel(thread);  // Request cancellation
```

**Cleanup handlers:** `pthread_cleanup_push()` / `pthread_cleanup_pop()` register functions to run when the thread is cancelled, allowing resource cleanup (unlock mutexes, free memory, close files).

**Pitfalls:**

1. **Resource leaks:** If a thread is cancelled while holding a lock or allocated memory, cleanup handlers must release them.
2. **Async cancellation + locks = undefined behaviour:** The thread can be cancelled between acquiring a lock and registering the cleanup handler.
3. **C++ destructors:** POSIX cancellation throws a special exception in some implementations (glibc). If destructors are not exception-safe, resources leak.
4. **Portability:** Cancellation behaviour varies across platforms.

**Modern recommendation:** Avoid POSIX cancellation. Use cooperative cancellation — a shared `std::atomic<bool>` flag that the thread checks periodically.

```cpp
std::atomic<bool> cancel_requested{false};

void worker() {
    while (!cancel_requested.load()) {
        // Do work
    }
    // Clean up normally
}
```

---

### Q19. Explain the concept of lock elision using hardware transactional memory (HTM).

**Answer:**

**Lock elision** uses hardware transactional memory (Intel TSX, IBM POWER HTM) to optimistically execute a critical section without actually acquiring the lock. If no conflict occurs, the lock was never taken and multiple threads can execute the critical section concurrently.

**How it works:**

1. Thread begins a hardware transaction (`XBEGIN` on x86)
2. Thread reads the lock variable — it must be "unlocked"
3. Thread executes the critical section inside the transaction
4. Thread commits the transaction (`XEND`) — if no other thread modified the same cache lines, the transaction succeeds
5. If another thread did conflict, the transaction aborts and the thread falls back to actually acquiring the lock

**Benefits:**
- Multiple threads can execute a critical section concurrently if they access disjoint data
- No cache-line bouncing on the lock variable (it is read but never written)
- Transparent — existing lock-based code gets a speedup without modification

**Limitations:**
1. **Transaction capacity:** HTM has limited capacity (L1 cache-sized). Large critical sections will always abort.
2. **System calls abort transactions:** Cannot do I/O inside a transaction.
3. **Page faults abort transactions.**
4. **Intel TSX was disabled** on many processors due to security vulnerabilities (TAA, ZombieLoad). Its practical availability is limited.

```cpp
// GCC built-in for lock elision (if available)
void critical_section(pthread_mutex_t *lock) {
    pthread_mutex_lock(lock);  // May be elided by the runtime
    // ... work ...
    pthread_mutex_unlock(lock);
}
// Compile with -mrtm and link with -lpthread
// glibc can automatically attempt lock elision
```

---

### Q20. How do sequence locks (seqlocks) work and when are they preferable to rwlocks?

**Answer:**

A **seqlock** uses a sequence counter to allow readers to detect whether a writer was active during their read. Readers never block writers.

**Mechanism:**

1. The sequence counter starts at 0 (even = no writer active)
2. **Writer:** Increments counter to odd (start), performs write, increments counter to even (end). Writer holds a lock to exclude other writers.
3. **Reader:** Reads the counter, reads the data, reads the counter again. If the counter changed or is odd, the read was concurrent with a write — retry.

```cpp
#include <atomic>

class SeqLock {
    std::atomic<uint32_t> seq{0};
    // Data protected by the seqlock
    int x, y;

public:
    void write(int new_x, int new_y) {
        // Only one writer at a time (external mutex for multi-writer)
        uint32_t s = seq.load(std::memory_order_relaxed);
        seq.store(s + 1, std::memory_order_release);  // Odd = writing
        x = new_x;
        y = new_y;
        seq.store(s + 2, std::memory_order_release);  // Even = done
    }

    std::pair<int, int> read() {
        int rx, ry;
        uint32_t s;
        do {
            s = seq.load(std::memory_order_acquire);
            if (s & 1) continue;  // Writer active, retry
            rx = x;
            ry = y;
        } while (seq.load(std::memory_order_acquire) != s);
        return {rx, ry};
    }
};
```

**When seqlocks beat rwlocks:**

1. **Writers must never wait for readers.** In an rwlock, a writer waits for all readers to finish. In a seqlock, the writer just writes — readers retry if they detect a conflict.
2. **Very frequent reads, rare writes.** Readers pay no synchronisation cost on the happy path (just two loads of the counter).
3. **Small, simple data.** The data must be readable in a single pass — if reading involves pointer chasing, the pointer might be invalidated mid-read.

**Used in Linux kernel:** The `jiffies` counter (system time) uses a seqlock. Time is read on almost every timer interrupt; it is written rarely. Readers must never delay the writer.

**Limitation:** Readers may read torn (inconsistent) data during a concurrent write. The data must be plain-old-data (no pointers, no dynamic allocation). The retry loop handles this, but reading garbage temporarily is unavoidable.
