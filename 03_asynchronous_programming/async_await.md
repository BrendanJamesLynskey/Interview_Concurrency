# Async/Await — Interview Questions

**Subject:** Concurrency
**Topic:** Event loops, coroutines, async/await, futures, promises
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is the difference between concurrency and parallelism?

**Answer:**

**Concurrency** is about dealing with multiple things at once. **Parallelism** is about doing multiple things at once.

- **Concurrency:** Multiple tasks make progress by interleaving their execution. A single CPU can run concurrent tasks by switching between them. The tasks overlap in time but may not execute simultaneously.

- **Parallelism:** Multiple tasks execute literally at the same time on different CPUs/cores.

**Analogy:** A single cook handling two pots (stirring one while the other simmers) is concurrent. Two cooks each handling one pot is parallel.

**Python asyncio is concurrent but not parallel:**

```python
import asyncio
import time

async def task(name, duration):
    print(f"{name} started at {time.monotonic():.2f}")
    await asyncio.sleep(duration)  # Yields control
    print(f"{name} finished at {time.monotonic():.2f}")

async def main():
    # These run concurrently on ONE thread
    await asyncio.gather(
        task("A", 2),
        task("B", 1),
        task("C", 3),
    )
    # Total time: ~3 seconds (not 6), because they overlap

asyncio.run(main())
```

**C++ parallel execution:**

```cpp
#include <thread>
#include <iostream>

void task(const char* name) {
    std::cout << name << " on thread " << std::this_thread::get_id() << "\n";
}

int main() {
    // Truly parallel: different OS threads on different cores
    std::thread t1(task, "A");
    std::thread t2(task, "B");
    t1.join(); t2.join();
    return 0;
}
```

**Key insight:** Async/await provides concurrency. Threads/processes provide parallelism. You can combine both (e.g., Python's `asyncio` with `ProcessPoolExecutor`).

---

### Q2. What is an event loop?

**Answer:**

An **event loop** is a programming construct that waits for events (I/O readiness, timers, signals) and dispatches them to registered handlers. It is the core of async programming.

**How it works:**

```
while running:
    events = poll_for_events(timeout)  # epoll/kqueue/IOCP
    for event in events:
        handler = lookup_handler(event)
        handler(event)
```

**Key properties:**
1. **Single-threaded:** The event loop runs on one thread. Handlers must not block.
2. **Non-blocking I/O:** All I/O is performed asynchronously. The loop uses `epoll` (Linux), `kqueue` (macOS/BSD), or IOCP (Windows) to efficiently wait for I/O readiness.
3. **Cooperative scheduling:** Handlers/coroutines run until they yield (via `await`). A handler that does CPU-intensive work blocks the entire loop.

**Python asyncio event loop internals:**

```python
import asyncio
import selectors

# Simplified event loop (conceptual)
class SimpleEventLoop:
    def __init__(self):
        self._selector = selectors.DefaultSelector()
        self._ready = []  # Callbacks ready to run
        self._scheduled = []  # Timer callbacks

    def run_forever(self):
        while True:
            # Run all ready callbacks
            while self._ready:
                callback = self._ready.pop(0)
                callback()
            
            # Poll for I/O events
            timeout = self._get_next_timeout()
            events = self._selector.select(timeout)
            for key, mask in events:
                self._ready.append(key.data)
            
            # Check timers
            self._process_timers()
```

**Common event loop implementations:**

| Platform | Event loop | Multiplexer |
|----------|-----------|-------------|
| Python | `asyncio` | `selectors` (epoll/kqueue/IOCP) |
| Node.js | libuv | epoll/kqueue/IOCP |
| Java | Netty | epoll/NIO |
| Rust | tokio, async-std | mio (epoll/kqueue) |
| C | libevent, libev, libuv | epoll/kqueue/IOCP |

---

### Q3. What is a coroutine?

**Answer:**

A **coroutine** is a function that can suspend its execution and resume later. Unlike regular functions (which run to completion), coroutines can yield control at specific points and be resumed with their state intact.

**Types:**

1. **Stackful coroutines (fibers):** Have their own call stack. Can suspend from any depth in the call chain. Examples: Go goroutines, Lua coroutines, Boost.Fiber.

2. **Stackless coroutines:** Do not have a separate stack. Can only suspend at the top level of the coroutine function. State is stored in a heap-allocated frame. Examples: Python async, C++20 coroutines, Rust async, JavaScript async.

**Python coroutine:**

```python
import asyncio

async def fetch_data(url):
    print(f"Fetching {url}")
    await asyncio.sleep(1)  # Suspend here; event loop runs other coroutines
    print(f"Done fetching {url}")
    return f"data from {url}"

async def main():
    # Create coroutine objects (not started yet)
    coro1 = fetch_data("http://example.com/a")
    coro2 = fetch_data("http://example.com/b")
    
    # Run concurrently
    results = await asyncio.gather(coro1, coro2)
    print(results)

asyncio.run(main())
```

**C++20 coroutine:**

```cpp
#include <coroutine>
#include <iostream>

struct Generator {
    struct promise_type {
        int current_value;
        Generator get_return_object() {
            return Generator{
                std::coroutine_handle<promise_type>::from_promise(*this)
            };
        }
        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(int value) {
            current_value = value;
            return {};
        }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };

    std::coroutine_handle<promise_type> handle;

    bool next() {
        handle.resume();
        return !handle.done();
    }
    int value() { return handle.promise().current_value; }

    ~Generator() { if (handle) handle.destroy(); }
};

Generator fibonacci() {
    int a = 0, b = 1;
    while (true) {
        co_yield a;
        int temp = a;
        a = b;
        b = temp + b;
    }
}

int main() {
    auto gen = fibonacci();
    for (int i = 0; i < 10 && gen.next(); i++) {
        std::cout << gen.value() << " ";
    }
    // Output: 0 1 1 2 3 5 8 13 21 34
    return 0;
}
```

---

### Q4. What is async/await and how does it work?

**Answer:**

**async/await** is syntactic sugar for writing asynchronous code that looks like synchronous code. An `async` function returns a coroutine (or future/promise). `await` suspends the coroutine until the awaited operation completes.

**Under the hood:**

1. The compiler transforms the async function into a state machine.
2. Each `await` point is a state transition.
3. When the coroutine hits `await`, it suspends and returns control to the event loop.
4. When the awaited operation completes, the event loop resumes the coroutine at the next state.

**Python — what the compiler does conceptually:**

```python
# What you write:
async def example():
    x = await fetch("http://example.com")
    y = await parse(x)
    return y

# What the runtime sees (conceptual state machine):
class ExampleStateMachine:
    state = 0
    
    def step(self):
        if self.state == 0:
            self.future = fetch("http://example.com")
            self.state = 1
            return self.future  # Suspend
        elif self.state == 1:
            self.x = self.future.result()
            self.future = parse(self.x)
            self.state = 2
            return self.future  # Suspend
        elif self.state == 2:
            self.y = self.future.result()
            return self.y  # Done
```

**Key rules:**
1. **`await` can only appear inside `async` functions.** This is the "function colour" problem.
2. **`await` does not mean "run in background."** It means "suspend here and let the event loop run other things while waiting."
3. **An `async` function that never `await`s is just a synchronous function with extra overhead.** It will not yield control to the event loop.

---

### Q5. What is a future (or promise)?

**Answer:**

A **future** (Python `Future`, Java `Future`, C++ `std::future`) represents the result of an asynchronous computation that may not be available yet.

A **promise** (JavaScript `Promise`, C++ `std::promise`) is the write side — it provides a way to set the result that the future will return.

| Language | Future type | Promise type |
|----------|------------|-------------|
| Python | `asyncio.Future` / `concurrent.futures.Future` | (set via `set_result()`) |
| JavaScript | `Promise` (combines both) | `resolve` / `reject` callbacks |
| C++ | `std::future<T>` | `std::promise<T>` |
| Java | `CompletableFuture<T>` | `complete()` / `completeExceptionally()` |
| Rust | `Future` trait | (generated by async blocks) |

**C++ future/promise:**

```cpp
#include <future>
#include <thread>
#include <iostream>

int main() {
    std::promise<int> promise;
    std::future<int> future = promise.get_future();

    std::thread t([&promise] {
        // Compute result in background
        int result = 42;
        promise.set_value(result);  // Fulfill the promise
    });

    int value = future.get();  // Blocks until promise is fulfilled
    std::cout << "Result: " << value << "\n";
    t.join();
    return 0;
}
```

**Python `asyncio.Future`:**

```python
import asyncio

async def set_result_later(future):
    await asyncio.sleep(1)
    future.set_result(42)

async def main():
    loop = asyncio.get_event_loop()
    future = loop.create_future()
    asyncio.create_task(set_result_later(future))
    result = await future  # Suspends until result is set
    print(f"Result: {result}")

asyncio.run(main())
```

**JavaScript Promise:**

```javascript
const promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve(42), 1000);
});

promise.then(value => console.log(`Result: ${value}`));
// Or with async/await:
const value = await promise;
```

---

## Intermediate

### Q6. What is the "function colour" problem?

**Answer:**

The **function colour problem** (named by Bob Nystrom, 2015) refers to the fact that in languages with async/await, functions come in two "colours":

- **Red (async):** Must be called with `await`. Can call both red and blue functions.
- **Blue (sync):** Cannot call red functions (or blocks the event loop if it does).

**Problems this causes:**

1. **Viral propagation:** If a function deep in the call stack becomes async, every caller up the chain must also become async.
2. **Ecosystem split:** Libraries must provide both sync and async versions. Python has `requests` (sync) and `aiohttp` (async). Two parallel ecosystems.
3. **Refactoring friction:** Converting sync code to async requires changing every caller.

**Python example of the problem:**

```python
# Sync version:
def get_user(user_id):
    return db.query(f"SELECT * FROM users WHERE id = {user_id}")

def get_user_name(user_id):
    user = get_user(user_id)
    return user.name

# Converting to async requires changing EVERYTHING:
async def get_user(user_id):
    return await db.query(f"SELECT * FROM users WHERE id = {user_id}")

async def get_user_name(user_id):  # Must become async too!
    user = await get_user(user_id)
    return user.name
```

**Languages that avoid the problem:**

| Language | Approach |
|----------|----------|
| Go | Goroutines are transparent. `go func()` looks like regular code. No function colouring. |
| Java (Loom) | Virtual threads are transparent. Blocking calls automatically unmount the virtual thread. |
| Kotlin | `suspend` functions are "coloured" but the `runBlocking` bridge is well-supported. |

**Go has no colour problem:**

```go
func getUser(userID int) User {
    // This blocks the goroutine, not the OS thread
    // No async/await needed
    return db.Query("SELECT * FROM users WHERE id = ?", userID)
}
```

---

### Q7. How does Python's `asyncio` event loop work internally?

**Answer:**

Python's `asyncio` event loop is built on three layers:

**1. I/O multiplexing (`selectors` module):**

The loop uses `selectors.DefaultSelector()`, which wraps `epoll` (Linux), `kqueue` (macOS), or `select` (fallback). This provides efficient waiting for I/O readiness on many file descriptors.

**2. Callback scheduling:**

```python
# Internal structure (simplified)
class EventLoop:
    _ready = deque()        # Callbacks ready to run now
    _scheduled = []         # Heap of (time, callback) for timers
    _selector = selectors.DefaultSelector()

    def _run_once(self):
        # 1. Compute timeout until next timer
        timeout = self._calculate_timeout()
        
        # 2. Wait for I/O events
        events = self._selector.select(timeout)
        for key, mask in events:
            self._ready.append(key.data)
        
        # 3. Fire expired timers
        now = time.monotonic()
        while self._scheduled and self._scheduled[0].time <= now:
            handle = heapq.heappop(self._scheduled)
            self._ready.append(handle.callback)
        
        # 4. Run all ready callbacks
        while self._ready:
            callback = self._ready.popleft()
            callback()
```

**3. Coroutine driving (`Task`):**

An `asyncio.Task` wraps a coroutine and drives it by calling `.send()`:

```python
class Task:
    def __init__(self, coro, loop):
        self._coro = coro
        self._loop = loop
        loop._ready.append(self._step)

    def _step(self):
        try:
            result = self._coro.send(None)  # Resume coroutine
            # result is a Future that the coroutine is awaiting
            result.add_done_callback(self._wakeup)
        except StopIteration as e:
            self.set_result(e.value)  # Coroutine finished

    def _wakeup(self, future):
        self._loop._ready.append(self._step)  # Schedule next step
```

**Key insight:** `await` in Python is syntactic sugar for `yield from`. The coroutine yields a `Future` to the event loop. The event loop registers a callback on that `Future`. When the I/O completes, the callback re-schedules the coroutine.

---

### Q8. Explain `asyncio.gather()` vs `asyncio.wait()` vs `asyncio.as_completed()`.

**Answer:**

| Function | Returns | Cancellation | Use case |
|----------|---------|-------------|----------|
| `gather(*coros)` | Results in input order | Cancels all if one raises (with `return_exceptions=False`) | Run N tasks, get all results |
| `wait(tasks, ...)` | Sets of (done, pending) | Manual | Wait with timeout or first-completion |
| `as_completed(coros)` | Iterator of futures, in completion order | Manual | Process results as they arrive |

**`asyncio.gather()` — run all, get results in order:**

```python
async def main():
    results = await asyncio.gather(
        fetch("url1"),
        fetch("url2"),
        fetch("url3"),
    )
    # results[0] = result of fetch("url1"), even if url2 finished first
```

**`asyncio.wait()` — fine-grained control:**

```python
async def main():
    tasks = {asyncio.create_task(fetch(url)) for url in urls}
    
    # Wait for first completion
    done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)
    
    # Wait with timeout
    done, pending = await asyncio.wait(tasks, timeout=5.0)
    
    # Cancel remaining
    for task in pending:
        task.cancel()
```

**`asyncio.as_completed()` — process in completion order:**

```python
async def main():
    coros = [fetch(url) for url in urls]
    for coro in asyncio.as_completed(coros):
        result = await coro  # Returns results in completion order
        print(f"Got: {result}")
```

---

### Q9. What is structured concurrency and why does it matter?

**Answer:**

**Structured concurrency** ensures that concurrent tasks are scoped to a block of code, analogous to how structured programming scoped control flow to blocks. When the block exits, all tasks launched within it are guaranteed to have completed (or been cancelled).

**The problem without structured concurrency:**

```python
# Fire-and-forget: task outlives the scope that created it
async def bad_example():
    asyncio.create_task(background_work())  # Who cancels this? When?
    return "done"
    # background_work() is still running!
```

**Python `asyncio.TaskGroup` (Python 3.11+):**

```python
async def main():
    async with asyncio.TaskGroup() as tg:
        task1 = tg.create_task(fetch("url1"))
        task2 = tg.create_task(fetch("url2"))
    # Both tasks are guaranteed complete here
    # If either raises an exception, the other is cancelled
    print(task1.result(), task2.result())
```

**Benefits:**
1. **No orphaned tasks:** Every task has a well-defined owner and lifetime.
2. **Error propagation:** If one task fails, siblings are cancelled and the error propagates to the parent.
3. **Resource cleanup:** Like RAII for concurrent tasks.
4. **Reasoning:** You can reason about the concurrency within a scope, just like you reason about control flow within a block.

**Languages with structured concurrency:**
- Python 3.11+ (`TaskGroup`)
- Kotlin (`coroutineScope`, `supervisorScope`)
- Swift (structured concurrency with task groups)
- Java 21+ (`StructuredTaskScope`)

---

### Q10. What is the difference between `threading`, `multiprocessing`, and `asyncio` in Python?

**Answer:**

| Aspect | `threading` | `multiprocessing` | `asyncio` |
|--------|------------|-------------------|-----------|
| Concurrency model | OS threads (1:1) | OS processes | Coroutines on event loop |
| Parallelism | No (GIL) | Yes | No |
| Best for | I/O-bound with blocking APIs | CPU-bound | I/O-bound with async APIs |
| Memory | Shared | Separate (IPC needed) | Shared (single thread) |
| Creation cost | ~50 us | ~50 ms | ~1 us |
| Scalability | Hundreds of threads | Tens of processes | Thousands of coroutines |
| Debugging | Difficult (data races) | Easier (isolation) | Medium (async stack traces) |

**When to use each:**

```python
# I/O-bound with blocking library (requests, psycopg2)
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor(max_workers=10) as pool:
    results = pool.map(requests.get, urls)

# CPU-bound (NumPy, image processing, computation)
from concurrent.futures import ProcessPoolExecutor
with ProcessPoolExecutor() as pool:
    results = pool.map(cpu_heavy_func, data)

# I/O-bound with async library (aiohttp, asyncpg)
async def main():
    async with aiohttp.ClientSession() as session:
        tasks = [session.get(url) for url in urls]
        responses = await asyncio.gather(*tasks)
```

**Combining them:**

```python
import asyncio

async def main():
    loop = asyncio.get_event_loop()
    
    # Run blocking I/O in a thread pool
    result = await loop.run_in_executor(None, blocking_function, arg)
    
    # Run CPU-bound work in a process pool
    with ProcessPoolExecutor() as pool:
        result = await loop.run_in_executor(pool, cpu_heavy, data)
```

---

### Q11. How do JavaScript Promises and the microtask queue work?

**Answer:**

JavaScript's event loop has two task queues:

1. **Macrotask queue:** `setTimeout`, `setInterval`, I/O callbacks, UI events
2. **Microtask queue:** Promise callbacks (`.then()`, `.catch()`, `.finally()`), `queueMicrotask()`, `MutationObserver`

**Execution order:**
1. Run the current synchronous code to completion
2. Drain the entire microtask queue (including microtasks added during processing)
3. Pick ONE macrotask from the macrotask queue
4. Go to step 2

**This means Promises always resolve before the next `setTimeout`:**

```javascript
console.log("1 - sync");

setTimeout(() => console.log("2 - macrotask"), 0);

Promise.resolve().then(() => {
    console.log("3 - microtask");
    Promise.resolve().then(() => console.log("4 - nested microtask"));
});

console.log("5 - sync");

// Output:
// 1 - sync
// 5 - sync
// 3 - microtask
// 4 - nested microtask
// 2 - macrotask
```

**Starvation risk:** An infinite chain of microtasks will starve macrotasks (and the UI rendering):

```javascript
function infinite() {
    Promise.resolve().then(infinite);  // Never gives control back!
}
infinite();  // UI freezes, setTimeout never fires
```

**Python `asyncio` has a similar concept:** Callbacks scheduled with `call_soon()` are similar to microtasks. I/O callbacks are similar to macrotasks.

---

## Advanced

### Q12. How do Rust's async/await and the Future trait work?

**Answer:**

Rust's async is based on **stackless coroutines** and a **poll-based** `Future` trait:

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

**Key design decisions:**

1. **Zero-cost abstraction:** An `async fn` compiles to a state machine struct. No heap allocation per future (unless boxed). No runtime overhead when not suspended.

2. **Poll-based (lazy):** Futures do nothing until polled. The executor polls the future, which returns `Pending` if not ready. The `Waker` in `Context` is used to signal the executor to re-poll when progress can be made.

3. **No built-in runtime:** Rust's standard library provides the `Future` trait but no executor. Users choose a runtime: `tokio`, `async-std`, `smol`.

4. **`Pin`:** Ensures self-referential futures (which hold references to their own stack frames) are not moved in memory after first poll.

```rust
use tokio;

async fn fetch(url: &str) -> String {
    let response = reqwest::get(url).await.unwrap();
    response.text().await.unwrap()
}

#[tokio::main]
async fn main() {
    let (a, b) = tokio::join!(
        fetch("https://example.com"),
        fetch("https://httpbin.org/get"),
    );
    println!("Results: {}, {}", a.len(), b.len());
}
```

**Compiler-generated state machine (conceptual):**

```rust
// async fn example() -> i32 {
//     let x = step1().await;
//     let y = step2(x).await;
//     x + y
// }
//
// Compiles to approximately:
enum ExampleFuture {
    State0 { step1_future: Step1Future },
    State1 { x: i32, step2_future: Step2Future },
    Done,
}

impl Future for ExampleFuture {
    type Output = i32;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<i32> {
        match self.get_mut() {
            State0 { step1_future } => {
                match step1_future.poll(cx) {
                    Poll::Ready(x) => { *self = State1 { x, step2_future: step2(x) }; self.poll(cx) }
                    Poll::Pending => Poll::Pending,
                }
            }
            State1 { x, step2_future } => {
                match step2_future.poll(cx) {
                    Poll::Ready(y) => { *self = Done; Poll::Ready(*x + y) }
                    Poll::Pending => Poll::Pending,
                }
            }
            Done => panic!("polled after completion"),
        }
    }
}
```

---

### Q13. Compare callback-based, promise-based, and async/await-based asynchronous programming.

**Answer:**

**1. Callbacks (Node.js pre-promises):**

```javascript
// Callback hell
fs.readFile('a.txt', (err, a) => {
    if (err) return handleError(err);
    fs.readFile('b.txt', (err, b) => {
        if (err) return handleError(err);
        fs.writeFile('c.txt', a + b, (err) => {
            if (err) return handleError(err);
            console.log('Done');
        });
    });
});
```

**Problems:** Deep nesting ("callback hell"), error handling is manual and error-prone, difficult to compose.

**2. Promises:**

```javascript
fs.promises.readFile('a.txt')
    .then(a => fs.promises.readFile('b.txt').then(b => [a, b]))
    .then(([a, b]) => fs.promises.writeFile('c.txt', a + b))
    .then(() => console.log('Done'))
    .catch(err => handleError(err));
```

**Improvement:** Chainable, unified error handling with `.catch()`, composable with `Promise.all()`.

**3. Async/await:**

```javascript
async function combine() {
    try {
        const a = await fs.promises.readFile('a.txt');
        const b = await fs.promises.readFile('b.txt');
        await fs.promises.writeFile('c.txt', a + b);
        console.log('Done');
    } catch (err) {
        handleError(err);
    }
}
```

**Improvement:** Reads like synchronous code, standard try/catch error handling, debuggable with standard tools.

**Comparison:**

| Aspect | Callbacks | Promises | Async/Await |
|--------|-----------|----------|-------------|
| Readability | Poor (nesting) | Moderate (chaining) | Excellent (sequential) |
| Error handling | Manual | `.catch()` | `try/catch` |
| Composition | Difficult | `Promise.all()` | `asyncio.gather()` / `await` |
| Debugging | Hard (no stack trace) | Better (promise chains) | Standard stack traces |
| Cancellation | Manual | No built-in | AbortController / Task.cancel() |

---

### Q14. What is cooperative cancellation in async programming?

**Answer:**

**Cooperative cancellation** means a task can only be cancelled at points where it checks for cancellation. The runtime cannot forcibly stop a coroutine mid-execution (unlike preemptive thread cancellation).

**Python `asyncio` cancellation:**

```python
import asyncio

async def long_task():
    try:
        while True:
            await asyncio.sleep(1)  # Cancellation point
            print("Working...")
    except asyncio.CancelledError:
        print("Task cancelled, cleaning up")
        raise  # Re-raise to propagate cancellation

async def main():
    task = asyncio.create_task(long_task())
    await asyncio.sleep(3)
    task.cancel()  # Request cancellation
    try:
        await task
    except asyncio.CancelledError:
        print("Task was cancelled")

asyncio.run(main())
```

**How it works:**
1. `task.cancel()` sets a flag on the task.
2. At the next `await` point, a `CancelledError` is thrown into the coroutine.
3. The coroutine can catch `CancelledError` for cleanup, but should re-raise it.
4. If the coroutine never `await`s, it cannot be cancelled (it is running synchronously).

**C# `CancellationToken` (the gold standard):**

```csharp
async Task LongTask(CancellationToken ct) {
    while (!ct.IsCancellationRequested) {
        await Task.Delay(1000, ct);  // Throws if cancelled
        Console.WriteLine("Working...");
    }
}

var cts = new CancellationTokenSource();
var task = LongTask(cts.Token);
cts.CancelAfter(TimeSpan.FromSeconds(3));
```

**JavaScript `AbortController`:**

```javascript
const controller = new AbortController();
const signal = controller.signal;

fetch('https://example.com', { signal })
    .then(response => response.json())
    .catch(err => {
        if (err.name === 'AbortError') console.log('Fetch cancelled');
    });

// Cancel after 5 seconds
setTimeout(() => controller.abort(), 5000);
```

---

### Q15. Explain how `io_uring` improves async I/O on Linux.

**Answer:**

**`io_uring`** (Linux 5.1+) is a high-performance async I/O interface that replaces the older `aio` and reduces the overhead of `epoll`-based event loops.

**Key innovation: shared ring buffers between user space and kernel.**

Two rings:
1. **Submission Queue (SQ):** User space writes I/O requests. Kernel reads them.
2. **Completion Queue (CQ):** Kernel writes I/O results. User space reads them.

Both rings are in shared memory — no system call needed for submission or completion polling (with `IORING_SETUP_SQPOLL`).

**Traditional async I/O:**
```
for each I/O:
    syscall(epoll_wait)     // 1 syscall
    syscall(read/write)     // 1 syscall per I/O
    // = 2 syscalls per I/O operation
```

**`io_uring`:**
```
batch N I/O requests into SQ
syscall(io_uring_enter)    // 1 syscall for N requests
poll CQ for completions     // 0 syscalls (shared memory)
// = 1 syscall for N I/O operations (or 0 with SQPOLL)
```

**Python example with `liburing` bindings:**

```python
# Using the 'io_uring' or 'uvloop' package
import asyncio
import uvloop  # Uses io_uring on Linux when available

asyncio.set_event_loop_policy(uvloop.EventLoopPolicy())

async def main():
    # uvloop uses io_uring internally for file I/O
    reader, writer = await asyncio.open_connection('example.com', 80)
    writer.write(b'GET / HTTP/1.1\r\nHost: example.com\r\n\r\n')
    data = await reader.read(1024)
    print(data.decode())

asyncio.run(main())
```

**Performance improvements:**
- **Batching:** Submit many I/O ops with one syscall
- **Zero-copy:** `IORING_OP_SEND_ZC`, `IORING_OP_SPLICE`
- **Kernel-side polling:** `IORING_SETUP_SQPOLL` runs a kernel thread that polls the SQ, eliminating syscalls entirely
- **Fixed buffers:** Pre-register buffers to avoid per-I/O mapping

**Impact on async frameworks:** `tokio` (Rust) has experimental `io_uring` support. Python's `uvloop` benefits from `io_uring` for file operations. The performance gain is most significant for high-IOPS workloads (NVMe SSDs, network-intensive servers).

---

### Q16. How does C++20's coroutine machinery work (promise_type, co_await, co_yield)?

**Answer:**

C++20 coroutines are a compiler feature, not a library. The compiler generates a state machine from `co_await`, `co_yield`, and `co_return` expressions. The user must provide a `promise_type` that controls the coroutine's behaviour.

**Components:**

1. **Coroutine frame:** Heap-allocated structure holding the coroutine's local variables and suspension state.

2. **Promise type:** Controls what happens at each lifecycle point:
   - `initial_suspend()` — What happens when the coroutine is first called
   - `final_suspend()` — What happens when the coroutine finishes
   - `return_value()` / `return_void()` — What happens at `co_return`
   - `yield_value()` — What happens at `co_yield`
   - `get_return_object()` — What the caller receives

3. **Awaitable/Awaiter:** Any object used with `co_await` must provide:
   - `await_ready()` — Is the result available immediately?
   - `await_suspend(handle)` — Suspend the coroutine and schedule resumption
   - `await_resume()` — Return the result when resumed

**Example — async task with co_await:**

```cpp
#include <coroutine>
#include <optional>
#include <iostream>

template<typename T>
struct Task {
    struct promise_type {
        std::optional<T> result;
        std::coroutine_handle<> continuation;

        Task get_return_object() {
            return Task{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() { return {}; }

        struct FinalAwaiter {
            bool await_ready() noexcept { return false; }
            std::coroutine_handle<> await_suspend(
                std::coroutine_handle<promise_type> h) noexcept {
                if (h.promise().continuation)
                    return h.promise().continuation;  // Resume awaiter
                return std::noop_coroutine();
            }
            void await_resume() noexcept {}
        };
        FinalAwaiter final_suspend() noexcept { return {}; }

        void return_value(T value) { result = std::move(value); }
        void unhandled_exception() { std::terminate(); }
    };

    std::coroutine_handle<promise_type> handle;

    // Make Task co_await-able
    bool await_ready() { return false; }
    void await_suspend(std::coroutine_handle<> h) {
        handle.promise().continuation = h;
        handle.resume();  // Start the task
    }
    T await_resume() { return *handle.promise().result; }

    ~Task() { if (handle) handle.destroy(); }
};

Task<int> compute() {
    co_return 42;
}

Task<int> main_task() {
    int x = co_await compute();
    std::cout << "Result: " << x << "\n";
    co_return x;
}
```

---

### Q17. What is the difference between `asyncio.create_task()`, `asyncio.ensure_future()`, and bare `await`?

**Answer:**

```python
import asyncio

async def work():
    await asyncio.sleep(1)
    return 42
```

**1. `await work()` — sequential, no concurrency:**

```python
async def main():
    result1 = await work()  # Wait 1 second
    result2 = await work()  # Wait another 1 second
    # Total: 2 seconds
```

**2. `asyncio.create_task(work())` — schedule for concurrent execution:**

```python
async def main():
    task1 = asyncio.create_task(work())  # Scheduled immediately
    task2 = asyncio.create_task(work())  # Scheduled immediately
    result1 = await task1
    result2 = await task2
    # Total: ~1 second (concurrent)
```

**3. `asyncio.ensure_future()` — coerces to Task or Future:**

```python
# If passed a coroutine, wraps it in a Task (like create_task)
# If passed a Future, returns it unchanged
# Deprecated in favor of create_task() for coroutines
```

**Key difference:** `await` suspends the current coroutine until the awaited thing completes. `create_task()` schedules the coroutine on the event loop and returns a `Task` immediately — the coroutine runs concurrently with the current coroutine.

**Common mistake:**

```python
# WRONG: this is sequential, not concurrent
async def main():
    a = await fetch("url1")
    b = await fetch("url2")

# RIGHT: concurrent
async def main():
    a, b = await asyncio.gather(fetch("url1"), fetch("url2"))

# ALSO RIGHT:
async def main():
    task_a = asyncio.create_task(fetch("url1"))
    task_b = asyncio.create_task(fetch("url2"))
    a = await task_a
    b = await task_b
```

---

### Q18. How does Java's CompletableFuture work and how does it compare to async/await?

**Answer:**

`CompletableFuture<T>` is Java's composable async API. It supports callback chaining similar to JavaScript Promises:

```java
CompletableFuture<String> future = CompletableFuture
    .supplyAsync(() -> fetchData("url1"))     // Run in ForkJoinPool
    .thenApply(data -> parse(data))            // Transform result
    .thenCombine(
        CompletableFuture.supplyAsync(() -> fetchData("url2")),
        (a, b) -> a + b                        // Combine two results
    )
    .exceptionally(ex -> "fallback");          // Handle errors

String result = future.join();  // Block until complete
```

**Key operations:**

| Operation | Description |
|-----------|-------------|
| `supplyAsync(supplier)` | Run supplier in a thread pool, return future |
| `thenApply(fn)` | Transform the result (like `.map()`) |
| `thenCompose(fn)` | Chain futures (like `.flatMap()` / `.then()` returning Promise) |
| `thenCombine(future, fn)` | Combine two independent futures |
| `allOf(futures...)` | Wait for all futures |
| `anyOf(futures...)` | Wait for first future |
| `exceptionally(fn)` | Handle errors (like `.catch()`) |

**Comparison with async/await:**

| Aspect | CompletableFuture | async/await |
|--------|-------------------|-------------|
| Style | Functional chaining | Sequential code |
| Readability | Moderate (chains get complex) | Excellent |
| Debugging | Hard (callback chain stack traces) | Standard stack traces |
| Error handling | `.exceptionally()` / `.handle()` | try/catch |
| Cancellation | `.cancel()` (best effort) | Cooperative (CancelledError) |

**Java 21 virtual threads make CompletableFuture less necessary:**

```java
// With virtual threads, blocking is cheap — no need for callbacks
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> a = executor.submit(() -> fetchData("url1"));
    Future<String> b = executor.submit(() -> fetchData("url2"));
    String result = a.get() + b.get();  // Blocking is fine on virtual threads
}
```

---

### Q19. What are the pitfalls of mixing sync and async code?

**Answer:**

**1. Blocking the event loop:**

```python
import asyncio
import time

async def bad():
    time.sleep(5)  # BLOCKS THE ENTIRE EVENT LOOP
    # Should be: await asyncio.sleep(5)

async def also_blocked():
    print("This won't run until bad() finishes sleeping")

asyncio.gather(bad(), also_blocked())
```

**2. Calling async from sync (bridging):**

```python
# WRONG in most contexts:
def sync_function():
    result = asyncio.run(async_function())  # Creates a new event loop
    # Fails if an event loop is already running!

# CORRECT: use run_in_executor for blocking code
async def async_function():
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(None, blocking_function)
```

**3. Shared mutable state without locks:**

```python
# In single-threaded asyncio, you usually don't need locks...
counter = 0

async def increment():
    global counter
    counter += 1  # Safe: no preemption between await points

# But if you await between read and write:
async def bad_increment():
    global counter
    temp = counter
    await asyncio.sleep(0)  # Another coroutine can run here!
    counter = temp + 1      # Lost update!
```

**4. Starvation from CPU-bound async code:**

```python
async def cpu_bound():
    # Never yields — starves all other coroutines
    total = 0
    for i in range(10**8):
        total += i
    return total

# Fix: offload to thread/process pool
async def cpu_bound_fixed():
    loop = asyncio.get_event_loop()
    return await loop.run_in_executor(None, compute_heavy)
```

**5. Resource cleanup across sync/async boundaries:**

```python
# WRONG: __del__ is sync, cannot await
class AsyncResource:
    async def close(self):
        await self.connection.close()
    
    def __del__(self):
        # Cannot call await here!
        self.close()  # Returns a coroutine object, never awaited

# CORRECT: use async context manager
class AsyncResource:
    async def __aenter__(self):
        return self
    
    async def __aexit__(self, *args):
        await self.connection.close()
```

---

### Q20. How does tokio (Rust's async runtime) schedule tasks across threads?

**Answer:**

**tokio** is a multi-threaded async runtime for Rust. It uses a work-stealing scheduler to distribute async tasks across a pool of worker threads.

**Architecture:**

1. **Worker threads:** N OS threads (default: number of CPU cores). Each has a local task queue.
2. **Work stealing:** When a worker's queue is empty, it steals tasks from another worker's queue.
3. **I/O driver:** Built on `mio` (which uses `epoll`/`kqueue`). Each worker can poll for I/O events.
4. **Timer wheel:** Efficient timer management for `tokio::time::sleep` and timeouts.

**Execution model:**

```
Worker 0: [Task A] -> poll -> Pending -> [Task B] -> poll -> Ready(42)
Worker 1: [Task C] -> poll -> Pending -> steal Task D from Worker 0
```

**Key design decisions:**

1. **Cooperative scheduling with budget:** Each task gets a budget (e.g., 128 poll iterations). If it exceeds the budget without yielding, tokio forces a yield to prevent starvation.

2. **`Send` requirement:** Tasks spawned with `tokio::spawn` must be `Send` (safe to move between threads). This is enforced at compile time.

3. **`!Send` tasks:** Use `tokio::task::spawn_local` for tasks that are not `Send` (e.g., holding `Rc` references). These are pinned to one thread.

```rust
use tokio;

#[tokio::main]  // Starts the multi-threaded runtime
async fn main() {
    let handle = tokio::spawn(async {
        // This task may run on any worker thread
        tokio::time::sleep(std::time::Duration::from_secs(1)).await;
        42
    });
    
    let result = handle.await.unwrap();
    println!("Result: {}", result);
}
```

**`tokio::main` expands to:**

```rust
fn main() {
    tokio::runtime::Builder::new_multi_thread()
        .worker_threads(num_cpus::get())
        .enable_all()
        .build()
        .unwrap()
        .block_on(async { /* your code */ });
}
```

**Performance:** tokio can handle millions of concurrent connections with microsecond-level latency. The work-stealing scheduler ensures even load distribution across cores, and the poll-based `Future` trait avoids the overhead of callback registration.
