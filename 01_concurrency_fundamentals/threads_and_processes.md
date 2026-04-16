# Threads and Processes — Interview Questions

**Subject:** Concurrency
**Topic:** Threads vs processes, context switching, thread lifecycle, green threads
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is the difference between a process and a thread?

**Answer:**

A **process** is an instance of a running program with its own virtual address space, file descriptors, signal handlers, and OS-level bookkeeping. A **thread** is an execution context within a process that shares the process's address space and resources but has its own stack, program counter, and register set.

| Aspect | Process | Thread |
|--------|---------|--------|
| Address space | Separate (isolated) | Shared within the process |
| Creation cost | High (~fork, page table copy) | Low (~clone with shared VM) |
| Communication | IPC (pipes, sockets, shared memory) | Direct memory access |
| Fault isolation | One process crash does not affect others | One thread crash kills the process |
| Context switch cost | Higher (TLB flush, page table switch) | Lower (same address space) |

**Python example — spawning a process vs a thread:**

```python
import threading
import multiprocessing
import os

def worker(label):
    print(f"{label}: PID={os.getpid()}, thread={threading.current_thread().name}")

# Thread — same PID as parent
t = threading.Thread(target=worker, args=("thread",))
t.start()
t.join()

# Process — different PID
p = multiprocessing.Process(target=worker, args=("process",))
p.start()
p.join()
```

**C++ example — spawning a thread:**

```cpp
#include <iostream>
#include <thread>
#include <unistd.h>

void worker() {
    std::cout << "Thread running in PID " << getpid()
              << ", thread ID " << std::this_thread::get_id() << "\n";
}

int main() {
    std::thread t(worker);
    t.join();
    return 0;
}
```

**Why this matters:** Choosing between threads and processes is a fundamental architectural decision. Threads are cheaper but share failure domains. Processes are more isolated but communication is more expensive.

---

### Q2. What happens during a context switch?

**Answer:**

A **context switch** saves the state of the currently running thread/process and restores the state of the next one to run. The steps are:

1. **Save registers** — The kernel saves the current thread's general-purpose registers, stack pointer, program counter, and flags to a kernel data structure (the task struct or thread control block).

2. **Save floating-point / SIMD state** — FPU, SSE, AVX registers are saved. Modern kernels (Linux 4.x+) eagerly save these rather than using lazy save, because Spectre-class side channels made lazy save dangerous and the cost of XSAVE is now negligible.

3. **Switch stack** — The kernel switches to the new thread's kernel stack.

4. **Switch page tables** (process switch only) — If switching between different processes, the kernel loads the new process's page table base register (CR3 on x86). This may flush the TLB unless PCID/ASID is used.

5. **Restore registers** — The new thread's saved register state is restored.

6. **Return to user space** — The kernel returns via `iret` (x86) or equivalent, resuming execution at the new thread's saved program counter.

**Cost:** A thread context switch within the same process costs roughly 1-5 microseconds on modern hardware. A process switch costs more due to TLB invalidation (mitigated by PCID on x86, ASID on ARM).

**Why this matters:** Context switch overhead directly impacts the scalability of multi-threaded applications. Systems with thousands of goroutines or coroutines avoid kernel context switches by using user-space scheduling.

---

### Q3. Describe the lifecycle of a thread from creation to termination.

**Answer:**

A thread passes through the following states:

1. **Created / New** — Memory for the thread's stack is allocated, the thread control block is initialised, but the thread has not yet been scheduled.

2. **Runnable / Ready** — The thread is eligible to run and is placed on the scheduler's run queue, waiting for a CPU.

3. **Running** — The thread is actively executing on a CPU core.

4. **Blocked / Waiting** — The thread is waiting for an event (I/O completion, lock acquisition, condition variable signal). It is removed from the run queue.

5. **Terminated / Dead** — The thread's function has returned or the thread was cancelled. Its resources may not yet be reclaimed until it is joined or detached.

**C++ thread lifecycle:**

```cpp
#include <thread>
#include <mutex>
#include <iostream>

std::mutex mtx;

void worker() {
    // Running state
    std::lock_guard<std::mutex> lock(mtx);  // May block here
    std::cout << "Working\n";
    // Returns -> Terminated
}

int main() {
    std::thread t(worker);  // Created -> Runnable -> Running
    t.join();               // Main waits; t's resources are reclaimed
    return 0;
}
```

**Python thread lifecycle:**

```python
import threading
import time

def worker():
    time.sleep(1)  # Blocked (sleeping)
    print("Done")  # Running -> Terminated

t = threading.Thread(target=worker)
# t is Created
t.start()   # t becomes Runnable/Running
t.join()    # Main waits for t to terminate
```

**Detached threads:** A detached thread runs independently; its resources are automatically reclaimed upon termination. In C++: `t.detach()`. In Python, daemon threads (`t.daemon = True`) are similar but are killed abruptly when the main thread exits.

---

### Q4. What is the difference between user-level threads and kernel-level threads?

**Answer:**

| Aspect | User-level threads | Kernel-level threads |
|--------|--------------------|----------------------|
| Managed by | User-space library/runtime | OS kernel |
| Scheduling | Application-controlled | Kernel scheduler |
| Context switch cost | Very cheap (~ns) | More expensive (~us) |
| Parallelism on multi-core | Limited (N:1 model) | Full (1:1 model) |
| Blocking syscall impact | Blocks all threads on that kernel thread | Only blocks the calling thread |

**N:1 model (user-level only):** Many user threads mapped to one kernel thread. Fast context switches but no true parallelism. A blocking syscall blocks all user threads. Used by early green thread implementations.

**1:1 model (kernel-level):** Each user thread maps to one kernel thread. Full parallelism, but creation and switching are more expensive. Used by Linux pthreads (NPTL), Windows threads, and C++ `std::thread`.

**M:N model (hybrid):** M user threads mapped to N kernel threads. The runtime multiplexes user threads onto kernel threads. Go's goroutine scheduler is the most prominent modern example. Erlang's BEAM VM also uses this model.

---

### Q5. What are green threads?

**Answer:**

**Green threads** are threads scheduled by a language runtime or virtual machine rather than by the OS kernel. They are "green" in the sense of being lightweight — typically requiring only a few kilobytes of stack space compared to the 1-8 MB default for OS threads.

**Key characteristics:**

1. **Cooperative or preemptive scheduling** in user space
2. **Very cheap creation** — thousands to millions can coexist
3. **Stack can grow dynamically** — start small, expand as needed
4. **Blocking I/O must be handled specially** — a blocking syscall would block the underlying OS thread, freezing all green threads on it

**Examples:**

| Language/Runtime | Name | Model |
|-----------------|------|-------|
| Go | Goroutines | M:N with work-stealing scheduler |
| Python (asyncio) | Coroutines | N:1 on event loop |
| Java (Project Loom) | Virtual threads | M:N on carrier threads |
| Erlang | Processes | M:N on BEAM schedulers |
| Rust (tokio) | Tasks | M:N on worker threads |

**Go goroutine example:**

```go
// Goroutines are green threads managed by the Go runtime
func main() {
    for i := 0; i < 100_000; i++ {
        go func(n int) {
            // Each goroutine uses ~2 KB initially
            time.Sleep(time.Second)
        }(i)
    }
    time.Sleep(2 * time.Second)
}
```

**Python coroutine (not a true green thread, but similar concept):**

```python
import asyncio

async def worker(n):
    await asyncio.sleep(1)
    return n

async def main():
    # 100,000 concurrent coroutines — trivial memory usage
    tasks = [asyncio.create_task(worker(i)) for i in range(100_000)]
    await asyncio.gather(*tasks)

asyncio.run(main())
```

---

## Intermediate

### Q6. How does the Linux `clone()` system call unify process and thread creation?

**Answer:**

On Linux, both `fork()` and `pthread_create()` are implemented via the `clone()` system call. The flags passed to `clone()` determine what is shared:

| Flag | Meaning |
|------|---------|
| `CLONE_VM` | Share virtual memory (address space) |
| `CLONE_FS` | Share filesystem info (cwd, umask) |
| `CLONE_FILES` | Share file descriptor table |
| `CLONE_SIGHAND` | Share signal handlers |
| `CLONE_THREAD` | Same thread group (same PID from user's perspective) |

**Process creation (`fork`):** `clone()` with no sharing flags. The child gets copies of everything (via COW for memory).

**Thread creation (`pthread_create`):** `clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD | ...)`. The new task shares everything with the parent except its stack and register state.

This unified model means Linux has no fundamental distinction between processes and threads at the kernel level — they are all tasks with varying degrees of sharing.

```c
// Simplified: what pthread_create does internally
clone(thread_fn, stack_top,
      CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD,
      arg);
```

---

### Q7. What is thread-local storage (TLS) and when would you use it?

**Answer:**

**Thread-local storage** provides each thread with its own copy of a variable. While threads share the process's address space, TLS variables are per-thread, giving each thread private data without synchronisation.

**Use cases:**

1. **Per-thread caches** — Avoid contention on a shared cache
2. **Error codes** — `errno` in C is thread-local
3. **Random number generators** — Per-thread RNG avoids locking
4. **Per-thread allocators** — jemalloc uses thread-local arenas
5. **Request context** — Web frameworks store request-scoped data in TLS

**C++ example:**

```cpp
#include <iostream>
#include <thread>

thread_local int counter = 0;  // Each thread gets its own copy

void increment() {
    for (int i = 0; i < 1000; i++) {
        counter++;  // No synchronisation needed — it's thread-local
    }
    std::cout << "Thread " << std::this_thread::get_id()
              << ": counter = " << counter << "\n";
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);
    t1.join();
    t2.join();
    // Both print 1000, independently
    return 0;
}
```

**Python example:**

```python
import threading

local = threading.local()

def worker(name):
    local.name = name  # Per-thread attribute
    print(f"Thread {local.name}")

t1 = threading.Thread(target=worker, args=("Alice",))
t2 = threading.Thread(target=worker, args=("Bob",))
t1.start(); t2.start()
t1.join(); t2.join()
```

**Implementation:** On Linux/x86-64, TLS is accessed via the `fs` segment register. Each thread's TCB (thread control block) contains a pointer to its TLS block. The compiler emits `fs:`-relative accesses for `thread_local` variables.

---

### Q8. Explain the difference between preemptive and cooperative multitasking in the context of threading.

**Answer:**

**Preemptive multitasking:** The scheduler can forcibly suspend a running thread at any point (typically via a timer interrupt) and switch to another thread. The thread does not need to cooperate.

- Used by: OS kernel schedulers, Go's goroutine scheduler (since Go 1.14)
- Advantage: No thread can monopolise the CPU
- Disadvantage: Threads can be preempted at any point, requiring careful synchronisation

**Cooperative multitasking:** A thread/coroutine runs until it explicitly yields control (by calling `yield`, `await`, or a blocking operation). The scheduler cannot forcibly preempt it.

- Used by: Python asyncio, JavaScript, early Go (pre-1.14), many coroutine libraries
- Advantage: No preemption within a critical section — simpler reasoning about data access
- Disadvantage: A CPU-bound task that never yields starves all other tasks

**Python asyncio is cooperative:**

```python
import asyncio

async def cpu_bound():
    # This starves all other coroutines on this event loop
    total = 0
    for i in range(10**8):
        total += i
    return total

async def io_bound():
    await asyncio.sleep(1)  # Yields control at 'await'
    print("io_bound completed")

async def main():
    # io_bound won't run until cpu_bound finishes (cooperative!)
    await asyncio.gather(cpu_bound(), io_bound())

asyncio.run(main())
```

**Go goroutines are preemptive (since 1.14):** The runtime inserts preemption points at function prologues and uses asynchronous preemption (signal-based) to interrupt tight loops.

---

### Q9. What is the cost of creating a thread, and how do thread pools amortise that cost?

**Answer:**

**Thread creation cost:**

1. **Kernel work:** Allocating a task struct, setting up the stack, cloning signal handlers, registering with the scheduler. On Linux, `pthread_create` takes roughly 20-50 microseconds.
2. **Stack allocation:** Default stack size is 8 MB (virtual) on Linux. Physical pages are allocated on demand (typically 1-2 pages initially).
3. **TLS setup:** Thread-local storage blocks must be initialised.

**Thread pool:** Pre-creates a fixed number of threads that wait for work items on a shared queue. Benefits:

- **Amortises creation cost** — Threads are created once, reused for many tasks
- **Bounds resource usage** — Limits the number of concurrent threads
- **Reduces scheduling overhead** — Fewer threads means less contention on the scheduler

**C++ thread pool (simplified):**

```cpp
#include <thread>
#include <queue>
#include <mutex>
#include <condition_variable>
#include <functional>
#include <vector>

class ThreadPool {
    std::vector<std::thread> workers;
    std::queue<std::function<void()>> tasks;
    std::mutex mtx;
    std::condition_variable cv;
    bool stop = false;

public:
    ThreadPool(size_t n) {
        for (size_t i = 0; i < n; i++) {
            workers.emplace_back([this] {
                while (true) {
                    std::function<void()> task;
                    {
                        std::unique_lock<std::mutex> lock(mtx);
                        cv.wait(lock, [this] { return stop || !tasks.empty(); });
                        if (stop && tasks.empty()) return;
                        task = std::move(tasks.front());
                        tasks.pop();
                    }
                    task();
                }
            });
        }
    }

    void submit(std::function<void()> task) {
        {
            std::lock_guard<std::mutex> lock(mtx);
            tasks.push(std::move(task));
        }
        cv.notify_one();
    }

    ~ThreadPool() {
        { std::lock_guard<std::mutex> lock(mtx); stop = true; }
        cv.notify_all();
        for (auto& w : workers) w.join();
    }
};
```

**Python thread pool:**

```python
from concurrent.futures import ThreadPoolExecutor
import time

def task(n):
    time.sleep(0.1)
    return n * n

with ThreadPoolExecutor(max_workers=4) as pool:
    futures = [pool.submit(task, i) for i in range(20)]
    results = [f.result() for f in futures]
```

---

### Q10. What is Python's Global Interpreter Lock (GIL) and how does it affect multi-threaded Python programs?

**Answer:**

The **GIL** is a mutex that protects access to CPython's internal data structures. Only one thread can execute Python bytecode at a time, even on a multi-core machine.

**Impact:**

- **CPU-bound threads:** Cannot achieve parallelism. Two CPU-bound threads on a 2-core machine will be slower than a single thread due to lock contention and context switching overhead.
- **I/O-bound threads:** The GIL is released during I/O operations (file reads, network calls, `time.sleep`), so I/O-bound multi-threading works well.
- **C extensions:** The GIL is released when calling into C code (NumPy, database drivers), allowing true parallelism for compute-heavy C code.

**Workarounds:**

1. **`multiprocessing`** — Separate processes, each with its own GIL
2. **`concurrent.futures.ProcessPoolExecutor`** — High-level process pool
3. **C extensions** — NumPy, SciPy release the GIL internally
4. **`asyncio`** — For I/O-bound workloads
5. **Sub-interpreters** (Python 3.12+) — Multiple interpreters with separate GILs
6. **Free-threaded CPython** (Python 3.13+, experimental) — GIL can be disabled at build time

```python
import threading
import time

counter = 0

def increment():
    global counter
    for _ in range(1_000_000):
        counter += 1  # NOT atomic despite the GIL!

t1 = threading.Thread(target=increment)
t2 = threading.Thread(target=increment)
t1.start(); t2.start()
t1.join(); t2.join()
print(counter)  # Often less than 2,000,000 — counter += 1 is
                 # multiple bytecodes, and the GIL can release between them
```

**Why `counter += 1` is not atomic even with the GIL:** The operation compiles to `LOAD_GLOBAL`, `LOAD_CONST`, `BINARY_ADD`, `STORE_GLOBAL` — four bytecodes. The GIL can be released between any two bytecodes (every 100 bytecodes by default, or at I/O). Two threads can both load the same value, increment it, and store the same result.

---

## Advanced

### Q11. How does Go's goroutine scheduler (GMP model) work?

**Answer:**

Go's scheduler uses the **GMP model:**

- **G (Goroutine):** A lightweight thread managed by the Go runtime. Starts with a 2 KB stack that grows dynamically.
- **M (Machine):** An OS thread. M executes G's.
- **P (Processor):** A logical processor (scheduling context). P holds a local run queue of G's. The number of P's is set by `GOMAXPROCS` (defaults to number of CPU cores).

**Scheduling mechanics:**

1. Each P has a **local run queue** (LRQ) of goroutines ready to run.
2. An M must acquire a P to execute goroutines.
3. When a goroutine blocks on a syscall, the M detaches from P, and another M picks up P to keep running other goroutines.
4. **Work stealing:** When a P's LRQ is empty, it steals half the goroutines from another P's LRQ.
5. A **global run queue** (GRQ) holds overflow goroutines. P checks GRQ every 61 scheduling ticks.

**Preemption:** Since Go 1.14, goroutines can be preempted asynchronously via signals (`SIGURG`), preventing tight loops from blocking the scheduler.

```
     P0            P1
   [LRQ]         [LRQ]
   G1 G2 G3      G4 G5
     |              |
     M0             M1        M2 (parked, waiting for P)
     |              |
   [CPU 0]       [CPU 1]

   Global Run Queue: G6, G7
```

**Why this matters:** The GMP model allows Go to efficiently schedule millions of goroutines across a small number of OS threads, combining the low overhead of user-space scheduling with true multi-core parallelism.

---

### Q12. What are the trade-offs between 1:1, N:1, and M:N threading models?

**Answer:**

| Model | Description | Pros | Cons | Examples |
|-------|-------------|------|------|----------|
| **1:1** | Each user thread = 1 kernel thread | True parallelism, simple | Expensive creation/switching, limited scalability | pthreads, C++ std::thread, Java (pre-Loom) |
| **N:1** | All user threads on 1 kernel thread | Very cheap, simple scheduler | No parallelism, blocking syscall blocks all | Early green threads, Python asyncio |
| **M:N** | M user threads on N kernel threads | Cheap + parallel, flexible | Complex runtime, potential issues with TLS, debugging | Go goroutines, Java virtual threads, Erlang |

**M:N complexity:**

1. **Blocking syscalls:** Must be handled carefully. Go parks the OS thread and creates/uses another. Java virtual threads unmount from carrier threads.
2. **Thread-local storage:** User threads migrate between OS threads, so OS-level TLS is not per-user-thread.
3. **Debugging:** Stack traces mix user and kernel threads. Traditional debuggers may not understand the user-level scheduler.
4. **Priority inversion:** A user-space scheduler must handle priority correctly or risk starvation.
5. **Signal handling:** Signals are delivered to OS threads, not user threads. The runtime must dispatch signals to the correct user thread.

---

### Q13. Explain how Java's virtual threads (Project Loom) differ from platform threads.

**Answer:**

**Platform threads** (traditional Java threads) are thin wrappers around OS threads (1:1 model). Each platform thread costs ~1 MB of stack and requires a kernel context switch.

**Virtual threads** (Java 21+) are lightweight, M:N scheduled threads managed by the JVM:

1. **Cheap to create:** A virtual thread starts with a few hundred bytes of stack, allocated on the heap as stack frames. Millions can coexist.
2. **Mounted on carrier threads:** Virtual threads execute on a pool of platform threads (carrier threads). When a virtual thread blocks on I/O, it is **unmounted** from its carrier, freeing the carrier for other virtual threads.
3. **Blocking is cheap:** `Thread.sleep()`, `InputStream.read()`, `Lock.lock()` all unmount the virtual thread rather than blocking the carrier.
4. **Compatible with existing code:** Virtual threads implement the same `Thread` API. Existing `synchronized` blocks and `ThreadLocal` work (though `synchronized` can pin the virtual thread to a carrier).

**Pinning problem:** When a virtual thread enters a `synchronized` block or calls a native method, it is **pinned** to its carrier thread and cannot be unmounted. This negates the benefit of virtual threads. The fix is to use `ReentrantLock` instead of `synchronized`.

```java
// Java 21+
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) {
        executor.submit(() -> {
            Thread.sleep(Duration.ofSeconds(1));  // Unmounts, doesn't block carrier
            return "done";
        });
    }
}
```

---

### Q14. How do fibers/coroutines differ from threads at the implementation level?

**Answer:**

**Threads** (OS-level) have kernel-managed stacks, are preemptively scheduled, and require kernel transitions for creation and context switching.

**Fibers/coroutines** are user-space constructs with the following implementation differences:

1. **Stack management:**
   - **Stackful coroutines (fibers):** Each has its own stack, can suspend from any depth. Context switch saves/restores stack pointer. Examples: Go goroutines, Boost.Fiber, Ruby fibers.
   - **Stackless coroutines:** No separate stack. Suspended state is stored in a heap-allocated frame object. Can only suspend at the top level. Examples: Python generators/async, C++20 coroutines, Rust async.

2. **Context switch mechanism:**
   - **Stackful:** `swapcontext()` or equivalent — saves registers, swaps stack pointers. ~10-50 ns.
   - **Stackless:** Compiler transforms the function into a state machine. Resumption is a function call + state restore. ~1-10 ns.

3. **Scheduling:** Coroutines are cooperatively scheduled in user space. No timer interrupts, no kernel involvement.

**C++20 stackless coroutine:**

```cpp
#include <coroutine>
#include <iostream>

struct Task {
    struct promise_type {
        Task get_return_object() { return {}; }
        std::suspend_never initial_suspend() { return {}; }
        std::suspend_never final_suspend() noexcept { return {}; }
        void return_void() {}
        void unhandled_exception() {}
    };
};

Task example() {
    std::cout << "Before suspend\n";
    co_await std::suspend_always{};  // Compiler creates state machine here
    std::cout << "After resume\n";
}
```

**Python coroutine:**

```python
async def example():
    print("Before suspend")
    await asyncio.sleep(0)  # Yields control to event loop
    print("After resume")
```

---

### Q15. What is the C10K problem and how has it been solved?

**Answer:**

The **C10K problem** (posed by Dan Kegel in 1999) asked: how can a single server handle 10,000 concurrent connections? At the time, the thread-per-connection model broke down because 10,000 OS threads consumed too much memory and caused excessive context switching.

**Solutions evolved over time:**

1. **Non-blocking I/O with `select()`/`poll()`** — A single thread multiplexes many connections. `select()` is O(n) per call and limited to 1024 file descriptors. `poll()` removes the fd limit but remains O(n).

2. **`epoll` (Linux), `kqueue` (BSD), IOCP (Windows)** — O(1) event notification. Only returns file descriptors that are ready. This is the foundation of modern event-driven servers.

3. **Event loop frameworks** — libevent, libev, libuv (used by Node.js), Netty (Java), asyncio (Python), tokio (Rust).

4. **Lightweight threads** — Go goroutines, Erlang processes, Java virtual threads. The runtime handles multiplexing internally, presenting a simple blocking API to the programmer.

**Modern scale:** The C10K problem is long solved. The current challenge is **C10M** (10 million connections), which requires kernel bypass (DPDK, io_uring), zero-copy networking, and careful NUMA-aware design.

**Python example using epoll-based asyncio:**

```python
import asyncio

async def handle_client(reader, writer):
    data = await reader.read(1024)
    writer.write(data)  # Echo
    await writer.drain()
    writer.close()

async def main():
    server = await asyncio.start_server(handle_client, '0.0.0.0', 8888)
    async with server:
        await server.serve_forever()

asyncio.run(main())  # Handles thousands of connections on one thread
```

---

### Q16. Explain NUMA-aware thread placement and why it matters for concurrent programs.

**Answer:**

**NUMA (Non-Uniform Memory Access)** means that memory access latency depends on the physical location of the memory relative to the CPU. A CPU accessing its local DRAM is ~100 ns; accessing remote DRAM on another socket is ~150-300 ns.

**Why it matters for concurrency:**

1. **Thread migration:** If a thread is migrated to a different NUMA node, its data is now remote, increasing access latency by 50-200%.
2. **Shared data structures:** A lock or queue accessed by threads on multiple NUMA nodes causes cross-node coherence traffic, which is much more expensive than local coherence.
3. **Memory allocation:** `malloc()` by default allocates on the node where the calling thread runs. If another thread on a different node primarily uses that memory, every access is remote.

**Mitigation strategies:**

1. **Pin threads to NUMA nodes:** `pthread_setaffinity_np()`, `taskset`, `numactl`
2. **Allocate memory locally:** `mbind()`, `numa_alloc_onnode()`
3. **Partition data by node:** Each thread works primarily on data allocated on its local node
4. **Use NUMA-aware allocators:** jemalloc, tcmalloc have NUMA modes

**C++ example — thread pinning:**

```cpp
#include <pthread.h>
#include <sched.h>

void pin_to_core(int core_id) {
    cpu_set_t cpuset;
    CPU_ZERO(&cpuset);
    CPU_SET(core_id, &cpuset);
    pthread_setaffinity_np(pthread_self(), sizeof(cpuset), &cpuset);
}
```

**Python example (using `os.sched_setaffinity`):**

```python
import os

def pin_to_cores(cores):
    os.sched_setaffinity(0, cores)

# Pin current process to cores 0-3 (likely NUMA node 0)
pin_to_cores({0, 1, 2, 3})
```

---

### Q17. What is the thundering herd problem in the context of thread wakeups?

**Answer:**

The **thundering herd** occurs when many threads are waiting on the same event (e.g., a condition variable, an `accept()` on a socket). When the event fires, all waiters are woken, but only one can actually make progress. The rest wake up, find nothing to do, and go back to sleep — wasting CPU on context switches and cache pollution.

**Classic example:** Multiple threads blocked on `accept()`. When a new connection arrives, the kernel wakes all threads, but only one successfully accepts the connection. The others wake for nothing.

**Solutions:**

1. **`EPOLLEXCLUSIVE` (Linux 4.5+):** Only one thread blocked on an epoll fd is woken per event.
2. **`SO_REUSEPORT`:** Each thread has its own socket; the kernel distributes connections among them.
3. **`pthread_cond_signal()` vs `pthread_cond_broadcast()`:** Signal wakes one waiter; broadcast wakes all. Use signal when only one waiter can make progress.
4. **Work-stealing queues:** One thread dequeues work; others steal only when their own queues are empty.

```python
import threading

cv = threading.Condition()
work_available = False

def worker(name):
    with cv:
        while not work_available:
            cv.wait()  # All workers block here
        # Only one should proceed
        print(f"{name} got work")

# cv.notify() wakes one thread (correct)
# cv.notify_all() wakes all threads (thundering herd if only one can proceed)
```

---

### Q18. What is false sharing and how do you avoid it?

**Answer:**

**False sharing** occurs when two threads modify different variables that happen to reside on the same cache line (typically 64 bytes). Although the variables are logically independent, the hardware coherence protocol bounces the cache line between cores, causing severe performance degradation.

**Example of false sharing:**

```cpp
struct Counters {
    int counter_a;  // Thread 1 writes this
    int counter_b;  // Thread 2 writes this
    // Both on the same 64-byte cache line!
};
```

Every time thread 1 increments `counter_a`, thread 2's cached copy of the line is invalidated (and vice versa). The result is continuous MESI invalidations even though the threads never share data.

**Fix — padding to separate cache lines:**

```cpp
struct alignas(64) PaddedCounter {
    int value;
};

struct Counters {
    PaddedCounter counter_a;  // Own cache line
    PaddedCounter counter_b;  // Own cache line
};
```

**C++17 `std::hardware_destructive_interference_size`:**

```cpp
struct alignas(std::hardware_destructive_interference_size) Counter {
    std::atomic<int> value{0};
};
```

**Python is generally immune** to false sharing at the Python level because the GIL serialises access. But C extensions and multiprocessing shared memory can suffer from it.

**Detection:** Use `perf c2c` on Linux to identify cache lines with heavy cross-core sharing.

---

### Q19. Compare the concurrency models of Python, C++, Java, Go, and Rust.

**Answer:**

| Language | Thread model | Parallelism | Memory safety | Key mechanisms |
|----------|-------------|-------------|---------------|----------------|
| **Python** | 1:1 (OS threads) + GIL | I/O only (threads); CPU via multiprocessing | Runtime checks | threading, multiprocessing, asyncio |
| **C++** | 1:1 (OS threads) | Full | Manual / RAII | std::thread, std::atomic, std::mutex, C++20 coroutines |
| **Java** | 1:1 + M:N (virtual threads) | Full | GC + runtime | Thread, ExecutorService, virtual threads, synchronized |
| **Go** | M:N (goroutines) | Full | GC + race detector | goroutines, channels, sync package |
| **Rust** | 1:1 (OS threads) + async | Full | Compile-time (ownership + borrow checker) | std::thread, tokio, Send/Sync traits |

**Rust's unique approach:** The type system enforces thread safety at compile time. `Send` means a type can be transferred between threads. `Sync` means a type can be shared between threads via reference. The compiler rejects data races statically — they are impossible in safe Rust.

---

### Q20. What happens when you create more threads than CPU cores? When is it beneficial?

**Answer:**

When there are more threads than cores, the OS scheduler **time-slices** threads across the available cores. At any given moment, only N threads (where N is the number of cores) are actually running; the rest are waiting in the run queue.

**When oversubscription is beneficial:**

1. **I/O-bound workloads:** Threads spend most of their time blocked on I/O. While one thread waits for a network response, another can use the CPU. Having more threads than cores keeps the CPUs busy.

2. **Latency hiding:** In database systems, while one query waits for disk I/O, another query can execute on the same core.

**When oversubscription hurts:**

1. **CPU-bound workloads:** Extra threads just add context-switch overhead without doing useful work. The optimal number of CPU-bound threads is typically equal to the number of cores.

2. **Cache thrashing:** More threads means more working sets competing for cache space.

3. **Lock contention:** More threads contending on the same locks increases wait time and coherence traffic.

**Rule of thumb:**
- CPU-bound: `num_threads = num_cores`
- I/O-bound: `num_threads = num_cores * (1 + wait_time / compute_time)`
- Mixed: Profile and tune

```python
import os
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

num_cores = os.cpu_count()

# I/O-bound: more threads than cores is fine
io_pool = ThreadPoolExecutor(max_workers=num_cores * 4)

# CPU-bound: match core count, use processes to bypass GIL
cpu_pool = ProcessPoolExecutor(max_workers=num_cores)
```
