# Producer-Consumer — Interview Questions

**Subject:** Concurrency
**Topic:** Bounded buffers, blocking queues, work stealing, thread pools
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is the producer-consumer problem?

**Answer:**

The **producer-consumer problem** is a classical synchronisation problem where one or more **producer** threads generate data items and place them into a shared buffer, while one or more **consumer** threads remove and process items from the buffer.

**The core challenge:** Producers must not add items when the buffer is full, and consumers must not remove items when the buffer is empty. Both must synchronise access to prevent data corruption.

**Three key conditions:**
1. **Mutual exclusion:** Only one thread modifies the buffer at a time
2. **Not full:** Producers block when the buffer is full
3. **Not empty:** Consumers block when the buffer is empty

**Python example using `queue.Queue`:**

```python
import queue
import threading
import time

buffer = queue.Queue(maxsize=10)  # Bounded buffer

def producer():
    for i in range(50):
        buffer.put(i)  # Blocks if full
        print(f"Produced: {i}")

def consumer():
    for _ in range(50):
        item = buffer.get()  # Blocks if empty
        print(f"Consumed: {item}")
        buffer.task_done()

t1 = threading.Thread(target=producer)
t2 = threading.Thread(target=consumer)
t1.start(); t2.start()
t1.join(); t2.join()
```

**C++ example using condition variables:**

```cpp
#include <queue>
#include <mutex>
#include <condition_variable>
#include <thread>
#include <iostream>

std::queue<int> buffer;
const int MAX_SIZE = 10;
std::mutex mtx;
std::condition_variable not_full, not_empty;

void producer() {
    for (int i = 0; i < 50; i++) {
        std::unique_lock<std::mutex> lock(mtx);
        not_full.wait(lock, [] { return buffer.size() < MAX_SIZE; });
        buffer.push(i);
        std::cout << "Produced: " << i << "\n";
        not_empty.notify_one();
    }
}

void consumer() {
    for (int i = 0; i < 50; i++) {
        std::unique_lock<std::mutex> lock(mtx);
        not_empty.wait(lock, [] { return !buffer.empty(); });
        int val = buffer.front();
        buffer.pop();
        std::cout << "Consumed: " << val << "\n";
        not_full.notify_one();
    }
}

int main() {
    std::thread p(producer), c(consumer);
    p.join(); c.join();
    return 0;
}
```

---

### Q2. What is a bounded buffer and why is bounding important?

**Answer:**

A **bounded buffer** has a fixed maximum capacity. When full, producers must wait. An unbounded buffer has no limit and producers never block.

**Why bounding matters:**

1. **Memory safety:** Without a bound, a fast producer and slow consumer will cause unbounded memory growth, eventually exhausting system memory.

2. **Backpressure:** A bounded buffer provides natural backpressure. When the buffer fills, the producer slows down to match the consumer's rate. This prevents the system from accepting more work than it can handle.

3. **Latency control:** Items in an unbounded queue can wait arbitrarily long. A bounded buffer limits the maximum queueing delay.

4. **Predictable resource usage:** With a known buffer size, you can reason about peak memory usage and allocate accordingly.

**Choosing the buffer size:**
- **Too small:** Producers block frequently, reducing throughput. The system is limited by synchronisation overhead.
- **Too large:** Increased memory usage and latency. Items may wait in the queue for a long time.
- **Rule of thumb:** Size should absorb typical bursts. For steady-state, the size matters less than the production/consumption rate ratio.

---

### Q3. How does a blocking queue differ from a regular queue?

**Answer:**

A **blocking queue** is a thread-safe queue that blocks the calling thread when the requested operation cannot be performed immediately:

| Operation | Regular Queue | Blocking Queue |
|-----------|---------------|----------------|
| Enqueue when full | Error / undefined | Blocks until space is available |
| Dequeue when empty | Error / undefined | Blocks until an item is available |
| Thread safety | Not guaranteed | Built-in |

**Common blocking queue APIs:**

| Language | Class | Bounded | Notes |
|----------|-------|---------|-------|
| Python | `queue.Queue(maxsize)` | Yes | Built-in, GIL-protected internals |
| Java | `ArrayBlockingQueue` | Yes | Lock-based, fair option |
| Java | `LinkedBlockingQueue` | Optional | Separate put/take locks |
| C++ | No standard one | — | Must build from mutex + CV |

**Java example:**

```java
BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(10);

// Producer
queue.put(42);  // Blocks if full

// Consumer
int item = queue.take();  // Blocks if empty

// Non-blocking alternatives
boolean success = queue.offer(42);       // Returns false if full
Integer item = queue.poll();              // Returns null if empty
Integer item = queue.poll(1, SECONDS);   // Waits up to 1 second
```

---

### Q4. Implement a thread-safe bounded buffer from scratch using a mutex and condition variables.

**Answer:**

**C++ implementation:**

```cpp
#include <mutex>
#include <condition_variable>
#include <vector>
#include <optional>

template<typename T>
class BoundedBuffer {
    std::vector<T> buffer;
    size_t capacity, count = 0, head = 0, tail = 0;
    std::mutex mtx;
    std::condition_variable not_full, not_empty;

public:
    explicit BoundedBuffer(size_t cap) : buffer(cap), capacity(cap) {}

    void put(T item) {
        std::unique_lock<std::mutex> lock(mtx);
        not_full.wait(lock, [this] { return count < capacity; });
        buffer[tail] = std::move(item);
        tail = (tail + 1) % capacity;
        count++;
        not_empty.notify_one();
    }

    T take() {
        std::unique_lock<std::mutex> lock(mtx);
        not_empty.wait(lock, [this] { return count > 0; });
        T item = std::move(buffer[head]);
        head = (head + 1) % capacity;
        count--;
        not_full.notify_one();
        return item;
    }

    size_t size() {
        std::lock_guard<std::mutex> lock(mtx);
        return count;
    }
};
```

**Python implementation:**

```python
import threading
from collections import deque

class BoundedBuffer:
    def __init__(self, capacity):
        self._buffer = deque()
        self._capacity = capacity
        self._lock = threading.Lock()
        self._not_full = threading.Condition(self._lock)
        self._not_empty = threading.Condition(self._lock)

    def put(self, item):
        with self._not_full:
            while len(self._buffer) >= self._capacity:
                self._not_full.wait()
            self._buffer.append(item)
            self._not_empty.notify()

    def take(self):
        with self._not_empty:
            while len(self._buffer) == 0:
                self._not_empty.wait()
            item = self._buffer.popleft()
            self._not_full.notify()
            return item

    def size(self):
        with self._lock:
            return len(self._buffer)
```

**Key design points:**
- **Circular buffer:** Avoids memory allocation/deallocation per item
- **Two condition variables:** Separating "not full" and "not empty" avoids unnecessary wakeups
- **Wait in a loop:** Handles spurious wakeups and stolen wakeups
- **`notify_one()` not `notify_all()`:** Only one producer/consumer can proceed per item

---

### Q5. What is the difference between a single-producer single-consumer (SPSC) queue and a multi-producer multi-consumer (MPMC) queue?

**Answer:**

| Aspect | SPSC | MPMC |
|--------|------|------|
| Producers | Exactly one | Multiple |
| Consumers | Exactly one | Multiple |
| Synchronisation | Minimal (memory fences only) | Locks or lock-free atomics |
| Performance | Highest throughput | Lower throughput |
| Complexity | Simple | Complex |

**SPSC queue advantages:**
- No CAS loops or contention on the head/tail pointers
- Only memory fences needed (producer writes tail, consumer writes head; each reads the other)
- Can achieve tens of millions of ops/sec

**Lock-free SPSC ring buffer (C++):**

```cpp
#include <atomic>
#include <vector>
#include <optional>

template<typename T, size_t N>
class SPSCQueue {
    std::vector<T> buffer{N};
    alignas(64) std::atomic<size_t> head{0};  // Consumer reads/writes
    alignas(64) std::atomic<size_t> tail{0};  // Producer reads/writes

public:
    bool try_push(const T& item) {
        size_t t = tail.load(std::memory_order_relaxed);
        size_t next = (t + 1) % N;
        if (next == head.load(std::memory_order_acquire))
            return false;  // Full
        buffer[t] = item;
        tail.store(next, std::memory_order_release);
        return true;
    }

    std::optional<T> try_pop() {
        size_t h = head.load(std::memory_order_relaxed);
        if (h == tail.load(std::memory_order_acquire))
            return std::nullopt;  // Empty
        T item = buffer[h];
        head.store((h + 1) % N, std::memory_order_release);
        return item;
    }
};
```

**Note:** `head` and `tail` are on separate cache lines (`alignas(64)`) to avoid false sharing.

---

## Intermediate

### Q6. What is a thread pool and how does it improve performance over thread-per-task?

**Answer:**

A **thread pool** maintains a set of pre-created worker threads that pull tasks from a shared work queue. Instead of creating a new thread for each task, tasks are submitted to the pool, and the next available thread executes them.

**Thread-per-task problems:**
1. **Creation overhead:** Each new thread costs ~20-50 us for kernel setup
2. **Memory overhead:** Each thread's stack (typically 8 MB virtual, 1-2 pages physical)
3. **Scheduling overhead:** Thousands of threads overwhelm the OS scheduler
4. **Resource exhaustion:** Too many threads can exceed OS limits

**Thread pool benefits:**
1. **Amortised creation cost:** Workers are created once
2. **Bounded concurrency:** Fixed number of threads prevents oversubscription
3. **Queue-based load balancing:** Work is distributed as workers become available
4. **Tunable:** Pool size can match hardware (CPU-bound) or load (I/O-bound)

**Python `ThreadPoolExecutor`:**

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import urllib.request

urls = [
    "https://example.com",
    "https://httpbin.org/get",
    "https://jsonplaceholder.typicode.com/posts/1",
]

def fetch(url):
    with urllib.request.urlopen(url) as response:
        return url, response.status

# I/O-bound work: pool size > CPU count is fine
with ThreadPoolExecutor(max_workers=10) as pool:
    futures = {pool.submit(fetch, url): url for url in urls}
    for future in as_completed(futures):
        url, status = future.result()
        print(f"{url}: {status}")
```

**C++ thread pool with `std::async`:**

```cpp
#include <future>
#include <vector>
#include <iostream>

int compute(int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) sum += i;
    return sum;
}

int main() {
    std::vector<std::future<int>> futures;
    for (int i = 0; i < 20; i++) {
        futures.push_back(std::async(std::launch::async, compute, 1000000));
    }
    for (auto& f : futures) {
        std::cout << f.get() << "\n";
    }
    return 0;
}
```

**Sizing the pool:**
- **CPU-bound:** `pool_size = num_cores` (or `num_cores + 1` to handle occasional page faults)
- **I/O-bound:** `pool_size = num_cores * (1 + wait_time / service_time)`
- **Mixed:** Separate pools for CPU and I/O tasks

---

### Q7. What is work stealing and how does it improve thread pool performance?

**Answer:**

**Work stealing** is a scheduling strategy where each worker thread has its own local work queue. When a worker's queue is empty, it "steals" work from another worker's queue.

**How it works:**

1. Each worker thread has a **double-ended queue (deque)**
2. The owning thread **pushes and pops from the bottom** (LIFO — cache-friendly)
3. Thieves **steal from the top** (FIFO — steals oldest/largest tasks)
4. Only stealing requires synchronisation; local push/pop is (mostly) lock-free

```
Worker 0:  [Task A, Task B, Task C]   <- steal from top
                                       -> push/pop from bottom

Worker 1:  [empty]  -- steals Task A from Worker 0's top
```

**Benefits:**

1. **Load balancing:** Work migrates from busy threads to idle threads automatically
2. **Cache locality:** A thread primarily works on its own recently-pushed tasks (LIFO), which are likely still in cache
3. **Low contention:** Most operations are on the local deque (no synchronisation). Stealing is rare and touches only one other deque.
4. **Recursive parallelism:** Fork-join frameworks (Java ForkJoinPool, Intel TBB) use work stealing to parallelise divide-and-conquer algorithms

**Java ForkJoinPool with work stealing:**

```java
import java.util.concurrent.*;

class SumTask extends RecursiveTask<Long> {
    private final int[] array;
    private final int start, end;
    private static final int THRESHOLD = 1000;

    SumTask(int[] array, int start, int end) {
        this.array = array;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {
        if (end - start <= THRESHOLD) {
            long sum = 0;
            for (int i = start; i < end; i++) sum += array[i];
            return sum;
        }
        int mid = (start + end) / 2;
        SumTask left = new SumTask(array, start, mid);
        SumTask right = new SumTask(array, mid, end);
        left.fork();        // Push to local deque
        long rightResult = right.compute();  // Execute directly
        long leftResult = left.join();       // Get result (may steal if not done)
        return leftResult + rightResult;
    }
}

// Usage
ForkJoinPool pool = new ForkJoinPool();  // Uses work stealing
int[] data = new int[1_000_000];
long sum = pool.invoke(new SumTask(data, 0, data.length));
```

**Work stealing vs global queue:**

| Aspect | Global queue | Work stealing |
|--------|-------------|---------------|
| Contention | All threads contend on one queue | Minimal (mostly local access) |
| Cache locality | Poor (any thread gets any task) | Good (LIFO local access) |
| Load balancing | Natural (round-robin) | Adaptive (steal when idle) |
| Implementation | Simple | Complex (lock-free deques) |

---

### Q8. Explain the multiple-producer multiple-consumer (MPMC) bounded queue problem and its solutions.

**Answer:**

An MPMC bounded queue allows any number of producer threads and any number of consumer threads to operate concurrently. This is harder than SPSC because:

1. Multiple producers contend on the tail pointer
2. Multiple consumers contend on the head pointer
3. Both head and tail must be updated atomically with respect to each other

**Solution 1: Single lock (simple, low throughput)**

```python
import threading
from collections import deque

class MPMCQueue:
    def __init__(self, capacity):
        self._queue = deque()
        self._capacity = capacity
        self._lock = threading.Lock()
        self._not_full = threading.Condition(self._lock)
        self._not_empty = threading.Condition(self._lock)

    def put(self, item):
        with self._not_full:
            while len(self._queue) >= self._capacity:
                self._not_full.wait()
            self._queue.append(item)
            self._not_empty.notify()

    def get(self):
        with self._not_empty:
            while not self._queue:
                self._not_empty.wait()
            item = self._queue.popleft()
            self._not_full.notify()
            return item
```

**Solution 2: Two locks (Java's LinkedBlockingQueue approach)**

Separate locks for put (tail) and get (head). Producers and consumers do not contend with each other, only among themselves.

**Solution 3: Lock-free MPMC queue**

Uses per-slot sequence numbers to coordinate access without locks:

```cpp
#include <atomic>
#include <vector>
#include <optional>

template<typename T>
class MPMCQueue {
    struct Slot {
        std::atomic<size_t> sequence;
        T data;
    };

    std::vector<Slot> buffer;
    size_t mask;
    alignas(64) std::atomic<size_t> enqueue_pos{0};
    alignas(64) std::atomic<size_t> dequeue_pos{0};

public:
    explicit MPMCQueue(size_t capacity)
        : buffer(capacity), mask(capacity - 1) {
        // capacity must be power of 2
        for (size_t i = 0; i < capacity; i++)
            buffer[i].sequence.store(i, std::memory_order_relaxed);
    }

    bool try_push(const T& item) {
        size_t pos = enqueue_pos.load(std::memory_order_relaxed);
        while (true) {
            Slot& slot = buffer[pos & mask];
            size_t seq = slot.sequence.load(std::memory_order_acquire);
            intptr_t diff = static_cast<intptr_t>(seq) - static_cast<intptr_t>(pos);
            if (diff == 0) {
                if (enqueue_pos.compare_exchange_weak(pos, pos + 1,
                        std::memory_order_relaxed))
                {
                    slot.data = item;
                    slot.sequence.store(pos + 1, std::memory_order_release);
                    return true;
                }
            } else if (diff < 0) {
                return false;  // Full
            } else {
                pos = enqueue_pos.load(std::memory_order_relaxed);
            }
        }
    }

    std::optional<T> try_pop() {
        size_t pos = dequeue_pos.load(std::memory_order_relaxed);
        while (true) {
            Slot& slot = buffer[pos & mask];
            size_t seq = slot.sequence.load(std::memory_order_acquire);
            intptr_t diff = static_cast<intptr_t>(seq) - static_cast<intptr_t>(pos + 1);
            if (diff == 0) {
                if (dequeue_pos.compare_exchange_weak(pos, pos + 1,
                        std::memory_order_relaxed))
                {
                    T item = slot.data;
                    slot.sequence.store(pos + mask + 1, std::memory_order_release);
                    return item;
                }
            } else if (diff < 0) {
                return std::nullopt;  // Empty
            } else {
                pos = dequeue_pos.load(std::memory_order_relaxed);
            }
        }
    }
};
```

This is based on Dmitry Vyukov's bounded MPMC queue, one of the most efficient lock-free MPMC queues known.

---

### Q9. What is the LMAX Disruptor and why is it fast?

**Answer:**

The **LMAX Disruptor** is a high-performance inter-thread messaging library developed by LMAX Exchange for financial trading systems. It replaces traditional blocking queues with a pre-allocated ring buffer and achieves throughput of ~100 million messages per second.

**Key design principles:**

1. **Pre-allocated ring buffer:** All slots are allocated up front. No GC pressure, no allocation on the hot path.

2. **Mechanical sympathy:** Designed around how CPUs actually work:
   - **Cache-line padding** between sequence counters prevents false sharing
   - **Sequential memory access** ensures prefetcher effectiveness
   - Ring buffer entries are accessed in order, maximising L1/L2 cache hits

3. **Single-writer principle:** Each sequence counter is written by exactly one thread, eliminating write contention.

4. **No locks:** Uses memory barriers (volatile reads/writes in Java) instead of locks.

5. **Batching:** Consumers can process multiple items per wake-up, amortising the cost of memory barriers.

**Architecture:**

```
Producer -> [Ring Buffer] -> Consumer 1
                          -> Consumer 2
                          -> Consumer 3 (depends on Consumer 1)

Sequence barriers control dependencies between consumers.
```

**Why it beats `BlockingQueue`:**

| Aspect | ArrayBlockingQueue | Disruptor |
|--------|-------------------|-----------|
| Lock | ReentrantLock on put/take | No locks |
| Allocation | Wraps items in nodes | Pre-allocated slots |
| False sharing | Head/tail on same cache line | Padded sequence counters |
| Batching | One item at a time | Batch processing |
| Latency (99th %ile) | ~1 ms | ~1 us |

---

### Q10. How do you implement graceful shutdown of a thread pool?

**Answer:**

Graceful shutdown must:
1. Stop accepting new tasks
2. Complete all in-progress and queued tasks
3. Clean up worker threads without deadlock

**Python implementation:**

```python
import threading
import queue

class GracefulThreadPool:
    _SENTINEL = object()  # Poison pill

    def __init__(self, num_workers):
        self._queue = queue.Queue()
        self._workers = []
        self._shutdown = False

        for _ in range(num_workers):
            t = threading.Thread(target=self._worker_loop, daemon=True)
            t.start()
            self._workers.append(t)

    def _worker_loop(self):
        while True:
            task = self._queue.get()
            if task is self._SENTINEL:
                self._queue.task_done()
                break
            try:
                task()
            except Exception as e:
                print(f"Task failed: {e}")
            finally:
                self._queue.task_done()

    def submit(self, fn, *args, **kwargs):
        if self._shutdown:
            raise RuntimeError("Pool is shut down")
        self._queue.put(lambda: fn(*args, **kwargs))

    def shutdown(self, wait=True):
        self._shutdown = True
        # Send one poison pill per worker
        for _ in self._workers:
            self._queue.put(self._SENTINEL)
        if wait:
            for w in self._workers:
                w.join()
```

**C++ implementation patterns:**

```cpp
class ThreadPool {
    std::vector<std::thread> workers;
    std::queue<std::function<void()>> tasks;
    std::mutex mtx;
    std::condition_variable cv;
    bool stop = false;

public:
    ~ThreadPool() { shutdown(); }

    void shutdown() {
        {
            std::lock_guard<std::mutex> lock(mtx);
            stop = true;
        }
        cv.notify_all();  // Wake all workers
        for (auto& w : workers) {
            if (w.joinable()) w.join();
        }
    }
    // Workers check 'stop' flag:
    // cv.wait(lock, [this] { return stop || !tasks.empty(); });
    // if (stop && tasks.empty()) return;
};
```

**Shutdown strategies:**

| Strategy | Behaviour |
|----------|-----------|
| **Poison pill** | Put a special sentinel item in the queue. Each worker exits when it dequeues the sentinel. |
| **Flag + notify** | Set a boolean flag and wake all workers. Workers check the flag after waking. |
| **`shutdown()` + `awaitTermination()`** | Java's ExecutorService pattern: stop accepting new tasks, then wait for completion. |
| **`shutdownNow()`** | Cancel in-progress tasks (via interruption in Java). |

---

### Q11. Compare blocking queues across languages: Python's `queue.Queue`, Java's `BlockingQueue`, and Go channels.

**Answer:**

| Feature | Python `queue.Queue` | Java `ArrayBlockingQueue` | Go `chan` |
|---------|---------------------|---------------------------|-----------|
| Bounded | Yes (`maxsize`) | Yes (capacity) | Yes (buffered) or No (unbuffered) |
| Blocking put | `put()` | `put()` | `ch <- val` |
| Blocking get | `get()` | `take()` | `val := <-ch` |
| Timeout | `put(item, timeout=5)` | `offer(item, 5, SECONDS)` | `select` with `time.After` |
| Close | No built-in close | No built-in close | `close(ch)` |
| Multiple consumers | Yes | Yes | Yes (only one receives each item) |
| `select` / multiplex | No | No | `select` statement |
| Implementation | Mutex + condition variables | ReentrantLock + Conditions | Runtime-managed with goroutine parking |

**Go channels are unique because:**

1. **Unbuffered channels** synchronise sender and receiver (rendezvous). The sender blocks until a receiver is ready.
2. **`select` statement** can wait on multiple channels simultaneously.
3. **`close(ch)`** signals that no more values will be sent. Receivers see the zero value after close.

```go
ch := make(chan int, 10)  // Buffered channel, capacity 10

// Producer
go func() {
    for i := 0; i < 100; i++ {
        ch <- i  // Blocks if channel is full
    }
    close(ch)  // Signal no more items
}()

// Consumer
for val := range ch {  // Iterates until channel is closed
    fmt.Println(val)
}
```

---

## Advanced

### Q12. What is the fork-join pattern and how does it relate to work stealing?

**Answer:**

The **fork-join** pattern recursively splits a problem into sub-tasks (fork), processes them in parallel, and combines the results (join).

**Steps:**
1. **Fork:** If the task is large enough, split it into two or more sub-tasks and submit them for parallel execution.
2. **Base case:** If the task is small enough, solve it directly.
3. **Join:** Wait for sub-tasks to complete and combine their results.

**Connection to work stealing:** Fork-join generates a tree of tasks. Work stealing efficiently distributes these tasks across threads:
- When a thread forks, it pushes sub-tasks to its local deque
- It then immediately works on one sub-task itself (avoiding the overhead of a context switch)
- Idle threads steal from other threads' deques
- LIFO local access + FIFO stealing ensures that large tasks (near the root) are stolen, keeping all threads busy

**Python example with `concurrent.futures`:**

```python
from concurrent.futures import ThreadPoolExecutor
import functools

def parallel_merge_sort(arr, pool, depth=0, max_depth=3):
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    
    if depth < max_depth:
        # Fork: submit left half to pool
        left_future = pool.submit(parallel_merge_sort, arr[:mid], pool, depth + 1, max_depth)
        # Work on right half directly
        right = parallel_merge_sort(arr[mid:], pool, depth + 1, max_depth)
        # Join: wait for left result
        left = left_future.result()
    else:
        # Base case: sort sequentially
        left = sorted(arr[:mid])
        right = sorted(arr[mid:])
    
    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result

import random
data = [random.randint(0, 10000) for _ in range(100000)]
with ThreadPoolExecutor(max_workers=4) as pool:
    sorted_data = parallel_merge_sort(data, pool)
```

**C++ example with `std::async`:**

```cpp
#include <algorithm>
#include <future>
#include <vector>

template<typename Iter>
void parallel_sort(Iter begin, Iter end, int depth = 0) {
    auto size = std::distance(begin, end);
    if (size < 1000 || depth > 4) {
        std::sort(begin, end);
        return;
    }
    auto mid = begin + size / 2;
    auto left = std::async(std::launch::async, parallel_sort<Iter>, begin, mid, depth + 1);
    parallel_sort(mid, end, depth + 1);  // Right half in current thread
    left.get();  // Join
    std::inplace_merge(begin, mid, end);
}
```

---

### Q13. How do you handle poison pills, cancellation tokens, and graceful termination in producer-consumer systems?

**Answer:**

**Poison pill:** A special sentinel value placed in the queue that tells consumers to shut down.

```python
import queue
import threading

POISON = None  # Sentinel

def consumer(q, consumer_id):
    while True:
        item = q.get()
        if item is POISON:
            print(f"Consumer {consumer_id} shutting down")
            q.task_done()
            break
        process(item)
        q.task_done()

# Shutdown: send one poison pill per consumer
for _ in range(num_consumers):
    q.put(POISON)
```

**Cancellation token (cooperative cancellation):**

```python
import threading

class CancellationToken:
    def __init__(self):
        self._cancelled = threading.Event()

    def cancel(self):
        self._cancelled.set()

    @property
    def is_cancelled(self):
        return self._cancelled.is_set()

    def wait(self, timeout=None):
        return self._cancelled.wait(timeout)

token = CancellationToken()

def worker(token):
    while not token.is_cancelled:
        # Do work
        pass
    print("Worker cancelled gracefully")

# Cancel after some time
token.cancel()
```

**C++ `std::stop_token` (C++20):**

```cpp
#include <stop_token>
#include <thread>
#include <iostream>

void worker(std::stop_token stoken) {
    while (!stoken.stop_requested()) {
        // Do work
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
    std::cout << "Worker stopped\n";
}

int main() {
    std::jthread t(worker);  // jthread supports stop tokens
    std::this_thread::sleep_for(std::chrono::seconds(1));
    t.request_stop();  // Cooperative cancellation
    // t.join() is automatic with jthread
    return 0;
}
```

**Ordering guarantees during shutdown:**

1. **Drain first:** Process all queued items before stopping.
2. **Cancel in-flight:** Interrupt currently-executing tasks (useful for long-running tasks).
3. **Timeout:** Wait a bounded time for graceful shutdown, then force-terminate.

---

### Q14. Describe the actor model and how it avoids shared-state concurrency.

**Answer:**

The **actor model** replaces shared memory with message passing. Each actor:

1. Has **private state** (no shared mutable state)
2. Communicates via **asynchronous messages**
3. Processes **one message at a time** (no internal concurrency)
4. Can **create new actors**, **send messages**, and **change its behaviour** for the next message

**Benefits:**
- No locks, no data races — state is private and access is serialised by the message queue
- Location transparency — actors can be local or remote
- Fault isolation — one actor's crash does not affect others (supervisor patterns)
- Natural scalability — actors can be distributed across machines

**Erlang/OTP is the canonical implementation:**

```erlang
-module(counter).
-export([start/0, increment/1, get/1]).

start() ->
    spawn(fun() -> loop(0) end).

loop(Count) ->
    receive
        {increment, From} ->
            From ! {ok, Count + 1},
            loop(Count + 1);
        {get, From} ->
            From ! {count, Count},
            loop(Count)
    end.
```

**Python actor-like pattern:**

```python
import threading
import queue

class Actor:
    def __init__(self):
        self._mailbox = queue.Queue()
        self._thread = threading.Thread(target=self._run, daemon=True)
        self._thread.start()

    def _run(self):
        while True:
            message = self._mailbox.get()
            if message is None:
                break
            self._handle(message)

    def _handle(self, message):
        raise NotImplementedError

    def send(self, message):
        self._mailbox.put(message)

    def stop(self):
        self._mailbox.put(None)

class CounterActor(Actor):
    def __init__(self):
        super().__init__()
        self._count = 0

    def _handle(self, message):
        if message["type"] == "increment":
            self._count += 1
        elif message["type"] == "get":
            message["reply_queue"].put(self._count)

counter = CounterActor()
counter.send({"type": "increment"})
counter.send({"type": "increment"})

reply = queue.Queue()
counter.send({"type": "get", "reply_queue": reply})
print(reply.get())  # 2
counter.stop()
```

**Trade-offs:**
- **Pro:** Eliminates shared-state bugs entirely
- **Con:** Message passing overhead; request-reply pattern is inherently slower than direct shared memory access
- **Con:** Difficult to implement transactions spanning multiple actors (requires saga pattern or two-phase commit)

---

### Q15. What is backpressure in producer-consumer systems and how do you implement it?

**Answer:**

**Backpressure** is a mechanism for a slow consumer to signal a fast producer to slow down, preventing unbounded resource growth.

**Without backpressure:** A fast producer and slow consumer leads to:
- Unbounded queue growth → OOM
- Increasing latency (items wait longer in the queue)
- Cascading failures in distributed systems

**Backpressure strategies:**

| Strategy | Mechanism | Effect on producer |
|----------|-----------|--------------------|
| **Blocking (bounded queue)** | `queue.put()` blocks when full | Producer blocks until space is available |
| **Drop newest** | Reject new items when queue is full | Data loss, but bounded resource usage |
| **Drop oldest** | Evict oldest item when queue is full | Data loss, but keeps most recent data |
| **Rate limiting** | Token bucket, leaky bucket | Producer is throttled to a fixed rate |
| **Reactive pull** | Consumer requests items when ready | Producer only produces on demand |

**Python example — rate-limited producer:**

```python
import threading
import time
import queue

class TokenBucket:
    def __init__(self, rate, capacity):
        self._rate = rate
        self._capacity = capacity
        self._tokens = capacity
        self._last_time = time.monotonic()
        self._lock = threading.Lock()

    def acquire(self):
        with self._lock:
            now = time.monotonic()
            elapsed = now - self._last_time
            self._tokens = min(self._capacity, self._tokens + elapsed * self._rate)
            self._last_time = now
            if self._tokens >= 1:
                self._tokens -= 1
                return True
            return False

    def wait(self):
        while not self.acquire():
            time.sleep(0.01)

bucket = TokenBucket(rate=100, capacity=10)  # 100 items/sec, burst of 10

def producer(q):
    for i in range(1000):
        bucket.wait()  # Backpressure: wait for token
        q.put(i)
```

**Reactive Streams backpressure (conceptual):**

```python
class Subscriber:
    def __init__(self, publisher):
        self._publisher = publisher
        self._requested = 0

    def request(self, n):
        """Request n more items from publisher."""
        self._requested += n
        self._publisher.produce(n)

    def on_next(self, item):
        self._requested -= 1
        self.process(item)
        if self._requested == 0:
            self.request(10)  # Request more when buffer is low
```

---

### Q16. How does Go's `select` statement enable complex producer-consumer patterns?

**Answer:**

Go's `select` statement waits on multiple channel operations simultaneously, proceeding with whichever is ready first. This enables patterns that are cumbersome with traditional blocking queues.

**Fan-in (multiple producers, one consumer):**

```go
func fanIn(ch1, ch2 <-chan int) <-chan int {
    merged := make(chan int)
    go func() {
        defer close(merged)
        for ch1 != nil || ch2 != nil {
            select {
            case v, ok := <-ch1:
                if !ok { ch1 = nil; continue }
                merged <- v
            case v, ok := <-ch2:
                if !ok { ch2 = nil; continue }
                merged <- v
            }
        }
    }()
    return merged
}
```

**Timeout pattern:**

```go
select {
case result := <-resultCh:
    fmt.Println("Got result:", result)
case <-time.After(5 * time.Second):
    fmt.Println("Timed out")
}
```

**Non-blocking send/receive:**

```go
select {
case ch <- value:
    // Sent successfully
default:
    // Channel full, drop or handle
}
```

**Priority channel (drain high-priority first):**

```go
for {
    select {
    case msg := <-highPriority:
        process(msg)
    default:
        select {
        case msg := <-highPriority:
            process(msg)
        case msg := <-lowPriority:
            process(msg)
        }
    }
}
```

**Why `select` is powerful:** It composes channel operations without polling or callbacks. The Go runtime parks the goroutine until one of the cases is ready, using efficient internal scheduling rather than OS-level blocking.

---

### Q17. What is the pipeline pattern and how do you implement it with bounded buffers?

**Answer:**

A **pipeline** chains processing stages where the output of one stage feeds into the input of the next. Each stage runs concurrently and communicates via bounded buffers.

```
[Read Data] --buffer--> [Parse] --buffer--> [Transform] --buffer--> [Write]
```

**Benefits:**
1. **Concurrent execution:** All stages run simultaneously
2. **Throughput:** Pipeline throughput is limited by the slowest stage, but all stages run in parallel
3. **Bounded memory:** Each inter-stage buffer limits memory usage

**Python pipeline:**

```python
import threading
import queue

def stage(name, input_q, output_q, transform_fn):
    while True:
        item = input_q.get()
        if item is None:  # Poison pill
            if output_q:
                output_q.put(None)
            break
        result = transform_fn(item)
        if output_q:
            output_q.put(result)

# Create stages connected by bounded queues
q1 = queue.Queue(maxsize=100)
q2 = queue.Queue(maxsize=100)
q3 = queue.Queue(maxsize=100)

t1 = threading.Thread(target=stage, args=("parse", q1, q2, parse_data))
t2 = threading.Thread(target=stage, args=("transform", q2, q3, transform_data))
t3 = threading.Thread(target=stage, args=("write", q3, None, write_data))

for t in [t1, t2, t3]: t.start()

# Feed data into the pipeline
for item in data_source:
    q1.put(item)
q1.put(None)  # Signal end

for t in [t1, t2, t3]: t.join()
```

**Go pipeline (idiomatic):**

```go
func generate(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            out <- n
        }
    }()
    return out
}

func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            out <- n * n
        }
    }()
    return out
}

func main() {
    ch := generate(2, 3, 4, 5)
    out := square(square(ch))  // Pipeline: generate -> square -> square
    for v := range out {
        fmt.Println(v)
    }
}
```

**Pipeline sizing considerations:**
- Buffer sizes should absorb inter-stage rate variations
- The slowest stage determines overall throughput
- Multiple workers per stage can parallelize the bottleneck stage (fan-out/fan-in)
