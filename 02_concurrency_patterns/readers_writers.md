# Readers-Writers — Interview Questions

**Subject:** Concurrency
**Topic:** Readers-writers problem, dining philosophers, lock-free data structures
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is the readers-writers problem?

**Answer:**

The **readers-writers problem** involves concurrent access to a shared resource where:

- **Multiple readers** can access the resource simultaneously (reads do not conflict)
- **Writers** require exclusive access (a write conflicts with both reads and writes)

**The challenge:** Designing a synchronisation protocol that maximises concurrency for readers while ensuring writers get exclusive access.

**Three variants:**

| Variant | Policy | Trade-off |
|---------|--------|-----------|
| **First readers-writers** | Readers have priority. As long as any reader is active, new readers can enter. | Writers can starve if readers arrive continuously. |
| **Second readers-writers** | Writers have priority. When a writer is waiting, no new readers can enter. | Readers can starve if writers arrive continuously. |
| **Third readers-writers** | Fair / FIFO. Requests are served in arrival order. | No starvation, but lower concurrency. |

**Python implementation (first variant — readers priority):**

```python
import threading

class ReadersWriterLock:
    def __init__(self):
        self._readers = 0
        self._readers_lock = threading.Lock()
        self._resource_lock = threading.Lock()

    def acquire_read(self):
        with self._readers_lock:
            self._readers += 1
            if self._readers == 1:
                self._resource_lock.acquire()  # First reader locks resource

    def release_read(self):
        with self._readers_lock:
            self._readers -= 1
            if self._readers == 0:
                self._resource_lock.release()  # Last reader unlocks resource

    def acquire_write(self):
        self._resource_lock.acquire()

    def release_write(self):
        self._resource_lock.release()
```

**C++ implementation (using `std::shared_mutex`):**

```cpp
#include <shared_mutex>
#include <thread>
#include <iostream>
#include <vector>

std::shared_mutex rw_mutex;
int shared_data = 0;

void reader(int id) {
    std::shared_lock<std::shared_mutex> lock(rw_mutex);
    std::cout << "Reader " << id << " reads: " << shared_data << "\n";
}

void writer(int id, int value) {
    std::unique_lock<std::shared_mutex> lock(rw_mutex);
    shared_data = value;
    std::cout << "Writer " << id << " wrote: " << value << "\n";
}

int main() {
    std::vector<std::thread> threads;
    for (int i = 0; i < 5; i++)
        threads.emplace_back(reader, i);
    threads.emplace_back(writer, 0, 42);
    for (int i = 5; i < 10; i++)
        threads.emplace_back(reader, i);
    for (auto& t : threads) t.join();
    return 0;
}
```

---

### Q2. How does writer starvation occur in the first readers-writers problem?

**Answer:**

In the **readers-priority** variant, a writer waits for all current readers to finish. But if new readers keep arriving before the last current reader finishes, the writer never gets to run.

**Timeline showing starvation:**

```
Time 0:  Reader 1 enters (readers = 1, resource locked)
Time 1:  Reader 2 enters (readers = 2)
Time 2:  Writer requests access — must wait for readers = 0
Time 3:  Reader 1 exits (readers = 1) — writer still waiting
Time 4:  Reader 3 enters (readers = 2) — new reader allowed!
Time 5:  Reader 2 exits (readers = 1) — writer still waiting
Time 6:  Reader 4 enters (readers = 2) — starvation continues...
```

**Solution — writer-preference or fair ordering:**

```python
import threading

class FairReadersWriterLock:
    """No-starvation readers-writer lock using a turnstile."""
    def __init__(self):
        self._readers = 0
        self._readers_lock = threading.Lock()
        self._resource_lock = threading.Lock()
        self._turnstile = threading.Lock()  # Prevents new readers when writer waits

    def acquire_read(self):
        self._turnstile.acquire()
        self._turnstile.release()  # Pass through turnstile
        with self._readers_lock:
            self._readers += 1
            if self._readers == 1:
                self._resource_lock.acquire()

    def release_read(self):
        with self._readers_lock:
            self._readers -= 1
            if self._readers == 0:
                self._resource_lock.release()

    def acquire_write(self):
        self._turnstile.acquire()  # Block new readers at turnstile
        self._resource_lock.acquire()

    def release_write(self):
        self._resource_lock.release()
        self._turnstile.release()
```

The **turnstile** is a lock that writers hold while waiting. New readers cannot pass the turnstile, so they queue up. Once current readers finish, the writer proceeds. After the writer finishes, readers pass through the turnstile again.

---

### Q3. What is the dining philosophers problem?

**Answer:**

Five philosophers sit around a table with five forks (one between each pair). Each philosopher alternates between thinking and eating. To eat, a philosopher needs both the left and right fork.

**The problem:** If all five philosophers pick up their left fork simultaneously, no one can pick up their right fork — **deadlock**.

**Naive (deadlocking) solution:**

```python
import threading
import time

forks = [threading.Lock() for _ in range(5)]

def philosopher(id):
    left = forks[id]
    right = forks[(id + 1) % 5]
    while True:
        # Think
        time.sleep(0.1)
        # Eat (DEADLOCK RISK)
        left.acquire()
        right.acquire()
        print(f"Philosopher {id} eating")
        time.sleep(0.1)
        right.release()
        left.release()
```

**Solutions:**

**1. Resource ordering (Dijkstra's solution):** Always pick up the lower-numbered fork first. This breaks the circular wait condition.

```python
def philosopher(id):
    first = min(id, (id + 1) % 5)
    second = max(id, (id + 1) % 5)
    while True:
        time.sleep(0.1)
        forks[first].acquire()
        forks[second].acquire()
        print(f"Philosopher {id} eating")
        time.sleep(0.1)
        forks[second].release()
        forks[first].release()
```

**2. Limit concurrent diners:** Allow at most 4 philosophers to attempt eating simultaneously (using a semaphore). This guarantees at least one can get both forks.

```python
table = threading.Semaphore(4)

def philosopher(id):
    left = forks[id]
    right = forks[(id + 1) % 5]
    while True:
        time.sleep(0.1)
        table.acquire()  # At most 4 at the table
        left.acquire()
        right.acquire()
        print(f"Philosopher {id} eating")
        time.sleep(0.1)
        right.release()
        left.release()
        table.release()
```

**3. Try-lock with backoff:** Attempt to acquire both forks non-blockingly. If either fails, release what you have and retry.

```python
import random

def philosopher(id):
    left = forks[id]
    right = forks[(id + 1) % 5]
    while True:
        time.sleep(0.1)
        if left.acquire(blocking=False):
            if right.acquire(blocking=False):
                print(f"Philosopher {id} eating")
                time.sleep(0.1)
                right.release()
                left.release()
            else:
                left.release()
                time.sleep(random.uniform(0, 0.01))  # Backoff
```

---

### Q4. What are the four Coffman conditions for deadlock?

**Answer:**

All four conditions must hold simultaneously for a deadlock to occur:

1. **Mutual exclusion:** At least one resource can only be held by one thread at a time.

2. **Hold and wait:** A thread holding at least one resource is waiting to acquire additional resources held by other threads.

3. **No preemption:** Resources cannot be forcibly taken from a thread; they must be released voluntarily.

4. **Circular wait:** A circular chain of threads exists, where each thread holds a resource that the next thread in the chain is waiting for.

**Breaking any one condition prevents deadlock:**

| Condition | How to break it |
|-----------|----------------|
| Mutual exclusion | Use shareable resources (read-only data, immutable objects) |
| Hold and wait | Acquire all resources atomically, or release all before requesting new ones |
| No preemption | Allow timeouts (`try_lock`), or let the OS preempt resource holders |
| Circular wait | Impose a global ordering on resource acquisition |

**In practice,** breaking **circular wait** via lock ordering is the most common approach. It is simple, has no runtime overhead, and can be verified statically.

---

### Q5. What is the sleeping barber problem?

**Answer:**

A barber shop has one barber, one barber chair, and N waiting chairs. If there are no customers, the barber sleeps. When a customer arrives:

- If the barber is sleeping, the customer wakes the barber and sits in the barber chair.
- If the barber is busy but waiting chairs are available, the customer sits and waits.
- If all chairs are full, the customer leaves.

**This is a producer-consumer variant** where customers are producers and the barber is a consumer, with a bounded waiting area.

**Python solution:**

```python
import threading
import time
import random

class BarberShop:
    def __init__(self, num_chairs):
        self._waiting = 0
        self._num_chairs = num_chairs
        self._lock = threading.Lock()
        self._customer_ready = threading.Semaphore(0)
        self._barber_ready = threading.Semaphore(0)
        self._done_cutting = threading.Semaphore(0)

    def barber(self):
        while True:
            self._customer_ready.acquire()  # Sleep until customer arrives
            self._barber_ready.release()     # Signal ready to cut
            print("Barber: cutting hair")
            time.sleep(random.uniform(0.5, 1.5))
            self._done_cutting.release()     # Done

    def customer(self, customer_id):
        with self._lock:
            if self._waiting >= self._num_chairs:
                print(f"Customer {customer_id}: no seats, leaving")
                return
            self._waiting += 1
            print(f"Customer {customer_id}: waiting ({self._waiting} in queue)")

        self._customer_ready.release()  # Wake barber
        self._barber_ready.acquire()    # Wait for barber

        with self._lock:
            self._waiting -= 1

        print(f"Customer {customer_id}: getting haircut")
        self._done_cutting.acquire()    # Wait for haircut to finish
        print(f"Customer {customer_id}: done")

shop = BarberShop(num_chairs=3)
threading.Thread(target=shop.barber, daemon=True).start()

for i in range(10):
    threading.Thread(target=shop.customer, args=(i,)).start()
    time.sleep(random.uniform(0.1, 0.5))
```

---

## Intermediate

### Q6. Compare optimistic and pessimistic concurrency control.

**Answer:**

| Aspect | Pessimistic | Optimistic |
|--------|-------------|------------|
| Assumption | Conflicts are likely | Conflicts are rare |
| Mechanism | Lock before accessing data | Access without locking, validate before commit |
| Blocking | Yes (waiters block) | No (retry on conflict) |
| Throughput under low contention | Lower (lock overhead) | Higher (no lock overhead) |
| Throughput under high contention | Stable (waiters sleep) | Degrades (many retries) |
| Examples | Mutex, rwlock, `SELECT FOR UPDATE` | CAS loops, MVCC, STM, seqlocks |

**Optimistic example (CAS-based counter):**

```cpp
#include <atomic>

std::atomic<int> counter{0};

void increment() {
    int old_val, new_val;
    do {
        old_val = counter.load();
        new_val = old_val + 1;
    } while (!counter.compare_exchange_weak(old_val, new_val));
    // If another thread changed counter between load and CAS, retry
}
```

**Pessimistic example (mutex-based counter):**

```cpp
std::mutex mtx;
int counter = 0;

void increment() {
    std::lock_guard<std::mutex> lock(mtx);
    counter++;
}
```

**Database analogy:**
- **Pessimistic:** `SELECT ... FOR UPDATE` (locks the row)
- **Optimistic:** Read the row, compute changes, write with a version check (`UPDATE ... WHERE version = v`). If version changed, retry.

**Software Transactional Memory (STM)** is an optimistic approach: read a set of memory locations, compute new values, and atomically commit all changes. If any location was modified by another thread during the computation, the transaction is rolled back and retried.

---

### Q7. What is a lock-free queue and how does it work?

**Answer:**

A **lock-free queue** provides enqueue and dequeue operations without using locks. It uses atomic compare-and-swap (CAS) operations instead. The key property is that at least one thread makes progress in a finite number of steps, even if other threads are delayed or preempted.

**Michael-Scott lock-free queue (simplified C++):**

```cpp
#include <atomic>

template<typename T>
class LockFreeQueue {
    struct Node {
        T data;
        std::atomic<Node*> next{nullptr};
        Node() = default;
        Node(T val) : data(std::move(val)) {}
    };

    std::atomic<Node*> head;
    std::atomic<Node*> tail;

public:
    LockFreeQueue() {
        Node* sentinel = new Node();
        head.store(sentinel);
        tail.store(sentinel);
    }

    void enqueue(T value) {
        Node* node = new Node(std::move(value));
        while (true) {
            Node* last = tail.load();
            Node* next = last->next.load();
            if (last == tail.load()) {
                if (next == nullptr) {
                    // Try to link new node at the end
                    if (last->next.compare_exchange_weak(next, node)) {
                        // Advance tail (if we fail, another thread will do it)
                        tail.compare_exchange_weak(last, node);
                        return;
                    }
                } else {
                    // Tail is behind; help advance it
                    tail.compare_exchange_weak(last, next);
                }
            }
        }
    }

    bool dequeue(T& result) {
        while (true) {
            Node* first = head.load();
            Node* last = tail.load();
            Node* next = first->next.load();
            if (first == head.load()) {
                if (first == last) {
                    if (next == nullptr) return false;  // Empty
                    tail.compare_exchange_weak(last, next);  // Help tail
                } else {
                    result = next->data;
                    if (head.compare_exchange_weak(first, next)) {
                        delete first;  // Reclaim sentinel
                        return true;
                    }
                }
            }
        }
    }
};
```

**Key techniques:**
1. **Sentinel node:** Separates head and tail so enqueue and dequeue never contend on the same pointer.
2. **Helping:** If a thread observes that `tail` is behind, it helps advance it. This ensures progress even if the enqueueing thread is preempted.
3. **ABA avoidance:** The original Michael-Scott queue uses tagged pointers or hazard pointers for safe memory reclamation.

---

### Q8. Explain the concept of lock-free linked lists and the challenges they present.

**Answer:**

A **lock-free linked list** allows concurrent insert, delete, and search operations without locks. The fundamental challenge is that multiple operations may modify adjacent nodes simultaneously.

**Harris's lock-free linked list** uses **logical deletion**:

1. **Insert:** Find the correct position, CAS the new node's next pointer to the successor, then CAS the predecessor's next from the successor to the new node.

2. **Delete:** First, **logically mark** the node by setting a flag bit in its next pointer (using the lowest bit, since pointers are aligned). Then, **physically unlink** the node by CAS-ing the predecessor's next to skip the marked node.

3. **Search:** Traverse the list, skipping marked (logically deleted) nodes. Help physically unlink them as you go.

**Why logical deletion is needed:** Without it, consider:

```
A -> B -> C

Thread 1: delete B (set A.next = C)
Thread 2: insert X after B (set B.next = X, then set... B is gone!)
```

Thread 2's insert is lost because B was unlinked. With logical deletion, Thread 2 sees B is marked and retries.

**Challenges:**
1. **Memory reclamation:** When is it safe to free a deleted node? Other threads may still hold pointers to it. Solutions: hazard pointers, epoch-based reclamation, RCU.
2. **ABA problem:** A node is deleted and its memory reused for a new node at the same address.
3. **Complexity:** Lock-free linked lists are notoriously hard to implement correctly. Formal verification (model checking) is recommended.

---

### Q9. What is a concurrent hash map and how does Java's `ConcurrentHashMap` work?

**Answer:**

A **concurrent hash map** supports concurrent reads and writes from multiple threads with high throughput.

**Java's `ConcurrentHashMap` (Java 8+):**

1. **Internal structure:** Array of `Node` entries. Each bucket can be a linked list (few entries) or a red-black tree (many entries, for O(log n) lookup under high collision).

2. **Read operations** are lock-free. They use `volatile` reads of the node array and node values. No synchronisation needed for reads.

3. **Write operations** lock individual buckets using `synchronized` on the first node of the bucket. Different buckets can be written concurrently.

4. **Resizing** (rehashing) is done cooperatively: multiple threads can participate in copying entries to the new table.

**Key operations:**

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();

// Atomic operations
map.put("key", 1);
map.putIfAbsent("key", 2);      // Only inserts if key is absent
map.replace("key", 1, 42);      // CAS: replace 1 with 42
map.compute("key", (k, v) -> v == null ? 1 : v + 1);  // Atomic compute
map.merge("key", 1, Integer::sum);  // Atomic merge
```

**C++ equivalent (no standard concurrent map, but common approaches):**

```cpp
#include <mutex>
#include <shared_mutex>
#include <unordered_map>
#include <vector>

template<typename K, typename V, size_t NumBuckets = 64>
class ConcurrentHashMap {
    struct Bucket {
        std::shared_mutex mutex;
        std::unordered_map<K, V> map;
    };
    std::vector<Bucket> buckets{NumBuckets};

    Bucket& get_bucket(const K& key) {
        return buckets[std::hash<K>{}(key) % NumBuckets];
    }

public:
    V get(const K& key) {
        auto& bucket = get_bucket(key);
        std::shared_lock lock(bucket.mutex);
        return bucket.map.at(key);
    }

    void put(const K& key, V value) {
        auto& bucket = get_bucket(key);
        std::unique_lock lock(bucket.mutex);
        bucket.map[key] = std::move(value);
    }
};
```

**Performance characteristics:**
- Reads: Lock-free (Java) or shared lock (C++ striped approach)
- Writes: Per-bucket locking → N concurrent writes to N different buckets
- Resizing: Cooperative in Java; requires exclusive lock in simple C++ implementations

---

### Q10. What is the double-checked locking pattern and why was it broken in early Java?

**Answer:**

**Double-checked locking (DCL)** is a pattern for lazy initialisation of a singleton in a multi-threaded environment. The goal is to avoid locking on every access after initialisation.

**The pattern:**

```java
class Singleton {
    private static volatile Singleton instance;

    public static Singleton getInstance() {
        if (instance == null) {            // First check (no lock)
            synchronized (Singleton.class) {
                if (instance == null) {    // Second check (with lock)
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

**Why it was broken before Java 5:**

The problem was instruction reordering. `instance = new Singleton()` involves:
1. Allocate memory
2. Call constructor (initialise fields)
3. Assign reference to `instance`

Without `volatile`, the compiler/CPU could reorder steps 2 and 3:
1. Allocate memory
2. Assign reference to `instance` (now non-null!)
3. Call constructor

Thread B could see a non-null `instance` (skipping both checks) but access an uninitialised object.

**Java 5+ fix:** The `volatile` keyword provides a happens-before guarantee. All writes before the `volatile` store are visible to any thread that reads the `volatile` variable.

**C++ equivalent (C++11+):**

```cpp
#include <mutex>

class Singleton {
    static Singleton* instance;
    static std::mutex mtx;

public:
    static Singleton* getInstance() {
        // C++11 guarantees: if instance is atomic or volatile, this is safe
        // But the best C++11 approach is:
        static Singleton s;  // Thread-safe in C++11 ("magic statics")
        return &s;
    }
};
```

**C++11 "magic statics":** Local static variables are guaranteed to be initialised exactly once, even if multiple threads enter the function simultaneously. The compiler generates the equivalent of DCL with proper barriers. This is the recommended approach in C++.

**Python does not need DCL** because module-level code is executed once at import time, and the GIL serialises access. Singletons are typically implemented as module-level instances.

---

## Advanced

### Q11. Describe Software Transactional Memory (STM) and its trade-offs.

**Answer:**

**Software Transactional Memory** provides database-like transactions for in-memory data. Code within a transaction reads and writes shared variables freely. At commit time, the runtime checks whether any read variable was modified by another transaction. If so, the transaction is rolled back and retried.

**Haskell's STM (the canonical implementation):**

```haskell
import Control.Concurrent.STM

transfer :: TVar Int -> TVar Int -> Int -> STM ()
transfer from to amount = do
    fromBalance <- readTVar from
    toBalance <- readTVar to
    if fromBalance < amount
        then retry  -- Block until condition changes
        else do
            writeTVar from (fromBalance - amount)
            writeTVar to (toBalance + amount)

-- Usage
atomically $ transfer accountA accountB 100
```

**Key properties:**
1. **Composable:** Transactions can be composed (`orElse` in Haskell). This is impossible with locks.
2. **No deadlock:** Transactions do not hold locks. They retry automatically on conflict.
3. **Optimistic:** No blocking during execution; conflict detection at commit time.

**Trade-offs:**

| Pro | Con |
|-----|-----|
| No deadlock | Overhead of logging reads/writes |
| Composable | Retries waste work under high contention |
| Simple programming model | Cannot perform irrevocable side effects (I/O) inside transactions |
| No priority inversion | Memory overhead for transaction logs |

**Why STM has not become mainstream:**

1. **Performance:** Logging overhead and retries make it slower than well-tuned fine-grained locking for most workloads.
2. **I/O restriction:** Cannot perform I/O (network, disk, print) inside a transaction, because I/O cannot be rolled back.
3. **Debugging:** Retries are invisible, making performance problems hard to diagnose.
4. **Language support:** Only Haskell and Clojure have first-class STM. Most languages lack the type system to enforce transaction purity.

---

### Q12. How do you implement a lock-free skip list?

**Answer:**

A **skip list** is a probabilistic data structure providing O(log n) search, insert, and delete. A **lock-free skip list** uses CAS operations at each level to maintain the structure without locks.

**Key ideas:**

1. **Logical deletion first:** Mark the node's next pointer at the bottom level, then unlink at each level from top to bottom.

2. **Insert from bottom to top:** Insert the node at the bottom level first (making it immediately findable), then add links at higher levels.

3. **Helping:** If a traversing thread encounters a marked (logically deleted) node, it helps unlink it.

**Simplified structure:**

```cpp
struct Node {
    int key;
    int height;
    std::atomic<Node*> next[MAX_HEIGHT];  // One per level
    // Each next pointer has a mark bit for logical deletion
};

class LockFreeSkipList {
    Node* head;  // Sentinel with key = MIN
    Node* tail;  // Sentinel with key = MAX

    bool find(int key, Node* preds[], Node* succs[]) {
        // Traverse from top level down, finding predecessors and successors
        // Help unlink any marked nodes encountered
        // Returns true if key is found (unmarked) at level 0
    }

    bool insert(int key) {
        int height = random_height();
        Node* node = new Node(key, height);
        while (true) {
            Node* preds[MAX_HEIGHT], *succs[MAX_HEIGHT];
            if (find(key, preds, succs)) return false;  // Already exists
            // Link at level 0
            node->next[0].store(succs[0]);
            if (!preds[0]->next[0].compare_exchange_weak(succs[0], node))
                continue;  // Retry
            // Link at higher levels
            for (int i = 1; i < height; i++) {
                // CAS at each level; if it fails, refind and retry
            }
            return true;
        }
    }
};
```

**Real-world usage:** Java's `ConcurrentSkipListMap` and `ConcurrentSkipListSet` are lock-free skip list implementations in the standard library.

---

### Q13. Explain hazard pointers and how they solve the memory reclamation problem.

**Answer:**

In lock-free data structures, a thread may read a pointer to a node, but before it uses the node, another thread deletes and frees it. Reading freed memory is undefined behaviour.

**Hazard pointers** (Maged Michael, 2004) solve this by letting each thread publish the pointers it is currently using:

1. Each thread has a small, fixed set of **hazard pointer slots** (typically 1-2 per thread).
2. Before accessing a node, the thread publishes the node's address in its hazard pointer slot.
3. When a thread wants to free a node, it puts the node on a **retired list** instead of freeing immediately.
4. Periodically, a thread scans all hazard pointers from all threads. Any retired node whose address is NOT in any hazard pointer can be safely freed.

**Pseudocode:**

```
// Reader:
hp[my_thread] = node;          // Publish hazard pointer
memory_fence();                // Ensure publication is visible
if (head != node) {            // Validate node is still accessible
    hp[my_thread] = null;
    retry;
}
// Use node safely...
hp[my_thread] = null;          // Clear hazard pointer

// Reclaimer:
retired_list.add(node);
if (retired_list.size() > threshold) {
    hazards = collect_all_hazard_pointers();
    for (node in retired_list) {
        if (node not in hazards) {
            free(node);
            retired_list.remove(node);
        }
    }
}
```

**Comparison with epoch-based reclamation:**

| Aspect | Hazard pointers | Epoch-based (EBR) |
|--------|----------------|-------------------|
| Per-access overhead | 1 store + fence per pointer | 1 atomic increment per critical section |
| Memory bound | Tight (O(threads * hazard_slots)) | Loose (depends on grace period length) |
| Stalled thread impact | Only that thread's nodes are delayed | Entire epoch is delayed |
| Implementation complexity | Moderate | Simpler |

---

### Q14. What is the ABA problem and how do tagged pointers solve it?

**Answer:**

The **ABA problem** (covered briefly in synchronisation_primitives.md) is critical for lock-free data structures. A CAS operation succeeds because it sees the expected value A, but the value changed from A to B and back to A. The CAS cannot detect this.

**Tagged pointer solution:**

Pair each pointer with a monotonically increasing tag (version number). CAS operates on the (pointer, tag) pair. Even if the pointer returns to the same value, the tag will be different.

**C++ implementation using double-width CAS:**

```cpp
#include <atomic>
#include <cstdint>

struct TaggedPtr {
    void* ptr;
    uint64_t tag;

    bool operator==(const TaggedPtr& other) const {
        return ptr == other.ptr && tag == other.tag;
    }
};

// On x86-64, use CMPXCHG16B for 128-bit CAS
// GCC: __sync_bool_compare_and_swap_16 or std::atomic<TaggedPtr> with -mcx16

std::atomic<TaggedPtr> head;

void push(void* node) {
    TaggedPtr old_head = head.load();
    TaggedPtr new_head;
    do {
        set_next(node, old_head.ptr);
        new_head = {node, old_head.tag + 1};
    } while (!head.compare_exchange_weak(old_head, new_head));
}
```

**Alternatives to tagged pointers:**
1. **Hazard pointers:** Prevent the node from being freed/reused while any thread references it.
2. **Epoch-based reclamation:** Defer freeing until no thread could possibly reference the node.
3. **RCU:** Similar deferral, optimised for read-heavy workloads.

---

### Q15. Describe a lock-free ring buffer for real-time audio processing.

**Answer:**

Real-time audio requires **wait-free** or **lock-free** communication between the audio thread (which must never block) and the control thread (UI, parameter changes).

**Requirements:**
- Audio thread: Must never block, allocate memory, or acquire locks
- Control thread: Can block, but should not starve the audio thread
- SPSC pattern: One producer (control), one consumer (audio)

**Implementation:**

```cpp
#include <atomic>
#include <array>
#include <cstddef>

template<typename T, size_t N>
class AudioRingBuffer {
    static_assert((N & (N - 1)) == 0, "N must be power of 2");
    std::array<T, N> buffer;
    alignas(64) std::atomic<size_t> write_pos{0};
    alignas(64) std::atomic<size_t> read_pos{0};

public:
    // Called by control thread (producer)
    bool try_write(const T& item) {
        size_t w = write_pos.load(std::memory_order_relaxed);
        size_t r = read_pos.load(std::memory_order_acquire);
        if (w - r >= N) return false;  // Full
        buffer[w & (N - 1)] = item;
        write_pos.store(w + 1, std::memory_order_release);
        return true;
    }

    // Called by audio thread (consumer) — must be wait-free
    bool try_read(T& item) {
        size_t r = read_pos.load(std::memory_order_relaxed);
        size_t w = write_pos.load(std::memory_order_acquire);
        if (r >= w) return false;  // Empty
        item = buffer[r & (N - 1)];
        read_pos.store(r + 1, std::memory_order_release);
        return true;
    }

    size_t available() const {
        return write_pos.load(std::memory_order_acquire)
             - read_pos.load(std::memory_order_relaxed);
    }
};
```

**Python equivalent (for prototyping only — not suitable for real-time):**

```python
import multiprocessing
import ctypes

class AudioRingBuffer:
    def __init__(self, capacity):
        self._capacity = capacity
        self._buffer = multiprocessing.Array(ctypes.c_float, capacity)
        self._write_pos = multiprocessing.Value('L', 0)
        self._read_pos = multiprocessing.Value('L', 0)

    def try_write(self, value):
        w = self._write_pos.value
        r = self._read_pos.value
        if w - r >= self._capacity:
            return False
        self._buffer[w % self._capacity] = value
        self._write_pos.value = w + 1
        return True

    def try_read(self):
        r = self._read_pos.value
        w = self._write_pos.value
        if r >= w:
            return None
        value = self._buffer[r % self._capacity]
        self._read_pos.value = r + 1
        return value
```

**Design points:**
- Power-of-2 size enables masking instead of modulo (faster)
- Separate cache lines for read/write positions prevent false sharing
- No locks, no allocation — safe for real-time audio callbacks
- Monotonically increasing positions avoid ABA issues

---

### Q16. What is the sleeping barber problem variant with multiple barbers, and how does it differ from a thread pool?

**Answer:**

The **multi-barber** variant has K barbers and N waiting chairs. Each barber serves one customer at a time. This is structurally identical to a **thread pool** with K workers and a bounded queue of size N.

**Mapping:**

| Barber shop | Thread pool |
|-------------|------------|
| Customer arrives | Task submitted |
| Waiting chairs (N) | Task queue (bounded, size N) |
| Barber (K) | Worker thread (K) |
| Customer leaves (full) | Task rejected (queue full) |
| Barber sleeps | Worker blocks on empty queue |
| Haircut duration | Task execution time |

**The key difference is conceptual, not structural.** A thread pool is a general-purpose abstraction; the sleeping barber emphasises the synchronisation protocol (semaphores, signalling between customer and barber threads).

```python
import threading
import time
import queue

class MultiBarberShop:
    def __init__(self, num_barbers, num_chairs):
        self._queue = queue.Queue(maxsize=num_chairs)
        self._barbers = []
        for i in range(num_barbers):
            t = threading.Thread(target=self._barber_loop, args=(i,), daemon=True)
            t.start()
            self._barbers.append(t)

    def _barber_loop(self, barber_id):
        while True:
            customer = self._queue.get()  # Sleep if no customers
            print(f"Barber {barber_id} serving customer {customer}")
            time.sleep(0.5)  # Haircut
            self._queue.task_done()

    def customer_arrives(self, customer_id):
        try:
            self._queue.put_nowait(customer_id)
            print(f"Customer {customer_id} waiting")
        except queue.Full:
            print(f"Customer {customer_id} leaving (full)")
```

---

### Q17. Explain the cigarette smokers problem and why it cannot be solved with semaphores alone (in the original formulation).

**Answer:**

**The problem:** Three smokers and one agent. Each smoker has an infinite supply of one ingredient (paper, tobacco, or matches). The agent places two random ingredients on the table. The smoker with the third ingredient should pick them up, make a cigarette, and smoke.

**Why it is hard:** With only semaphores signalling which ingredients are available, a smoker cannot atomically check "are the two ingredients I need both present?" A smoker wakes up, sees one ingredient, but cannot determine if the other one was placed by the agent or consumed by another smoker.

**Parnas (1975)** showed this cannot be solved with semaphores if:
1. The agent code cannot be modified
2. Conditional synchronisation (testing semaphore values without blocking) is not available

**Solution with helper threads (pusher pattern):**

```python
import threading
import random

# Ingredients
PAPER, TOBACCO, MATCH = 0, 1, 2

agent_sem = threading.Semaphore(1)
ingredient_sems = [threading.Semaphore(0) for _ in range(3)]  # One per ingredient

# Track what's on the table
lock = threading.Lock()
on_table = [False, False, False]
smoker_sems = [threading.Semaphore(0) for _ in range(3)]

def pusher(ingredient):
    """Helper thread that wakes the correct smoker."""
    while True:
        ingredient_sems[ingredient].acquire()
        with lock:
            on_table[ingredient] = True
            # Check if the other two ingredients are present
            for smoker in range(3):
                needed = [i for i in range(3) if i != smoker]
                if all(on_table[i] for i in needed):
                    on_table[needed[0]] = False
                    on_table[needed[1]] = False
                    smoker_sems[smoker].release()
                    break

def smoker(smoker_id, has_ingredient):
    while True:
        smoker_sems[smoker_id].acquire()
        print(f"Smoker {smoker_id} (has {has_ingredient}) is smoking")
        agent_sem.release()  # Signal agent to place more ingredients

def agent():
    while True:
        agent_sem.acquire()
        ingredients = random.sample([PAPER, TOBACCO, MATCH], 2)
        for i in ingredients:
            ingredient_sems[i].release()
```

The **pusher threads** solve the problem by combining ingredient information into a decision about which smoker to wake.

---

### Q18. What is a turnstile in concurrent programming?

**Answer:**

A **turnstile** is a synchronisation pattern using a semaphore initialised to 0. It acts as a gate: all threads block at the turnstile until one thread "opens" it by signalling. Once open, threads pass through one at a time.

**Pattern:**

```python
import threading

turnstile = threading.Semaphore(0)  # Locked initially

def worker(thread_id):
    print(f"Thread {thread_id} waiting at turnstile")
    turnstile.acquire()    # Block until released
    print(f"Thread {thread_id} passed through")
    turnstile.release()    # Let the next thread through (chain reaction)

# Start workers
threads = [threading.Thread(target=worker, args=(i,)) for i in range(5)]
for t in threads: t.start()

# Open the turnstile — one release triggers a chain
import time; time.sleep(0.5)
turnstile.release()  # First thread passes, releases for next, etc.

for t in threads: t.join()
```

**Uses:**
1. **Barrier implementation:** Threads wait at a turnstile until the last thread arrives and opens it.
2. **Readers-writers:** The writer-priority variant uses a turnstile to block new readers when a writer is waiting (as shown in Q2 above).
3. **Two-phase barrier:** First turnstile gathers all threads; second turnstile releases them.

---

### Q19. Compare channel-based concurrency (Go/Rust) with shared-memory concurrency (C++/Java).

**Answer:**

| Aspect | Channels (message passing) | Shared memory |
|--------|---------------------------|---------------|
| Communication | Send/receive messages | Read/write shared variables |
| Synchronisation | Implicit in channel operations | Explicit locks, atomics |
| Data ownership | Transferred with message | Shared, protected by locks |
| Deadlock potential | Yes (circular channel dependencies) | Yes (circular lock dependencies) |
| Data race potential | Low (ownership transfer) | High (requires discipline) |
| Performance | Copy overhead for large messages | Direct access, no copying |
| Composability | `select` (Go), `select!` (Rust) | Difficult (lock ordering) |

**Go's philosophy: "Do not communicate by sharing memory; share memory by communicating."**

```go
// Channel-based: data flows through channels, no shared state
func pipeline(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for v := range in {
            out <- v * 2
        }
        close(out)
    }()
    return out
}
```

**Rust enforces ownership transfer:**

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();

thread::spawn(move || {
    let data = vec![1, 2, 3];
    tx.send(data).unwrap();
    // data is moved — cannot use it here (compile error)
});

let received = rx.recv().unwrap();
```

**Shared memory is sometimes necessary:**
- Channels have copy overhead for large data
- Some algorithms require concurrent read/write to shared data structures
- Latency-critical code cannot afford message-passing overhead

**In practice, both models are used.** Go has `sync.Mutex` for shared memory when channels are inefficient. Rust has `Arc<Mutex<T>>` for shared state alongside channels. The choice depends on the access pattern.

---

### Q20. What is a concurrent skip list and why is it preferred over a concurrent balanced tree?

**Answer:**

A **concurrent skip list** is a skip list augmented for thread-safe concurrent access. It is preferred over balanced trees for concurrent use because:

1. **No global rebalancing:** Balanced trees (AVL, red-black) require rebalancing after insertions/deletions, which can touch many nodes and is hard to do concurrently. Skip lists insert/delete by modifying only local pointers.

2. **Lock-free implementations exist:** The Michael-Scott / Herlihy-Shavit lock-free skip list provides linearisable concurrent operations. Lock-free balanced trees are much harder (and often impractical).

3. **Per-node locking is natural:** Even lock-based concurrent skip lists only need to lock 2-3 nodes per operation (the predecessor and successor at each level).

4. **Read operations can be lock-free:** Readers traverse the list without locks if using volatile/atomic pointer reads.

**Java's standard library provides:**
- `ConcurrentSkipListMap<K,V>` — concurrent sorted map
- `ConcurrentSkipListSet<E>` — concurrent sorted set

There is no `ConcurrentTreeMap` because concurrent balanced trees are impractical.

```java
ConcurrentSkipListMap<String, Integer> map = new ConcurrentSkipListMap<>();
map.put("alice", 1);
map.put("bob", 2);
map.put("charlie", 3);

// Concurrent range queries
SortedMap<String, Integer> range = map.subMap("alice", "charlie");

// Atomic operations
map.putIfAbsent("dave", 4);
map.replace("alice", 1, 10);
```

**Trade-off:** Skip lists have O(log n) expected time (probabilistic). Balanced trees have O(log n) worst case. But the constant factors and concurrency advantages of skip lists more than compensate in practice.
