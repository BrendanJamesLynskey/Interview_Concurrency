# Debugging and Testing Concurrent Code — Interview Questions

**Subject:** Concurrency
**Topic:** Thread sanitisers (TSan), stress testing, deterministic testing, model checking (TLA+), reproducing concurrency bugs
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. Why are concurrency bugs hard to reproduce?

**Answer:**

Concurrency bugs depend on the **interleaving** of operations across threads. An interleaving depends on:

- Scheduler decisions (which thread runs next, for how long)
- Cache state (hot/cold lines affect timing)
- Memory ordering on the underlying hardware
- System load (other processes contending for CPU, I/O)
- Precise timing of external events (network, disk)

In a 3-thread program with 100 instructions each, the number of possible interleavings is astronomical (`(3n)! / (n!)^3`). Most tests exercise only a tiny fraction. A bug that occurs in 0.01% of interleavings may appear only once in a hundred thousand runs.

**Practical consequences:**

- "It works in development" is meaningless — dev machines have low load.
- "It passed CI" is weak evidence — CI typically runs each test once.
- Bugs often surface first in production when load or latency changes.

**Tools that address this:**

- Sanitisers (TSan) find data races regardless of whether they manifest as visible bugs.
- Stress tests multiply the number of interleavings explored.
- Deterministic schedulers force specific interleavings.
- Model checkers explore all interleavings exhaustively.

**Why this matters:** Candidates who understand this non-determinism stop relying on repeated test runs as "proof" and invest in the tools that actually find concurrency bugs.

---

### Q2. What is ThreadSanitizer (TSan) and how does it detect data races?

**Answer:**

**ThreadSanitizer (TSan)** is a runtime data race detector built into LLVM/Clang and GCC. It instruments memory accesses and synchronisation operations at compile time, tracking happens-before relationships at run time.

**Core technique — vector clocks:**

1. Each thread maintains a vector clock: `VC[i]` = the latest time thread `i` has observed.
2. On synchronisation (mutex lock/unlock, atomic release/acquire), vector clocks are updated to reflect happens-before.
3. Each memory access records `(thread, VC, kind)` in a per-address shadow.
4. When two conflicting accesses are observed without a happens-before edge between them, TSan reports a race.

**Usage:**

```bash
# C++
clang++ -fsanitize=thread -g -O1 program.cpp -o program
./program

# Go (built in)
go test -race ./...
go run -race main.go

# Rust (via Miri for memory model, or Loom for exhaustive scheduling)
cargo +nightly miri test
```

**Cost:**

- 5-15x slowdown.
- 5-10x memory overhead.
- Designed for testing, not production.

**Limitations:**

- Only detects races that actually occur during the run.
- Some races on uninstrumented code (libraries without `-fsanitize=thread`) are missed.
- Does not detect higher-level race conditions that do not manifest as data races.

**Why this matters:** TSan is the single most valuable tool for catching concurrency bugs early. Any codebase with shared mutable state should run TSan in CI.

---

### Q3. What is stress testing in the context of concurrency?

**Answer:**

**Stress testing** runs a concurrent program under aggressive conditions — many threads, high contention, small delays, repeated for thousands of iterations — with the goal of widening the window for rare interleavings to occur.

**Key techniques:**

1. **Parametric thread count** — run with N = 1, 2, 4, 8, 16, 64, 1024 threads. Many bugs appear only above a threshold.

2. **Repeat the test thousands of times.** A bug that appears in 1 of 10,000 runs will almost never be caught by a single-shot test.

3. **Inject artificial delays** at strategic points (e.g., between two operations that must happen atomically). This widens the race window and forces the bug.

```cpp
// Inject delay to widen race window
std::atomic<bool> initialised{false};
void init() {
    if (!initialised.load()) {
        std::this_thread::sleep_for(std::chrono::microseconds(1));  // Stress
        instance = new Singleton();
        initialised.store(true);
    }
}
```

4. **Randomise scheduling** via `sched_yield()`, `std::this_thread::yield()`, or OS-level tools (`cpulimit`, `nice`).

5. **Vary CPU affinity** — pin threads to different cores, sometimes the same core. Surfaces bugs that depend on true parallelism vs time-slicing.

**Example — Linux kernel LTP (Linux Test Project)** runs thousands of stress tests across hardware configurations before each release.

**Why this matters:** Stress testing is the minimum bar for concurrent code. It is cheap (automated) and catches a surprising number of bugs that escape unit tests.

---

### Q4. How do you reproduce an intermittent concurrency bug?

**Answer:**

A systematic approach:

**1. Capture state at the failure**

When the bug occurs, grab a core dump (`gcore`, `ulimit -c unlimited`), full thread backtraces (`gdb thread apply all bt`), and all logs. Avoid restarting the failed process without capturing state.

**2. Identify the invariant that was violated**

Every concurrency bug corresponds to a broken invariant (e.g., "the counter equals the sum of increments", "the queue head and tail are consistent"). Precisely stating the invariant narrows the search.

**3. Instrument strategically**

Add logging that records thread IDs, lock acquisitions, and key variable changes. Use structured logging so you can grep by event type. Beware — logging may change timing and hide the bug (Heisenbug).

**4. Run under sanitisers**

TSan, UBSan, ASan may reveal the underlying defect (data race, invalid pointer) even if the failure mode is different.

**5. Increase pressure**

- More threads.
- Longer runs (days, not seconds).
- Higher load on the rest of the system.
- Inject random `sleep(rand())` or `sched_yield()` at suspect points.

**6. Deterministic replay**

If the runtime supports it, record and replay:
- rr (Mozilla's record-replay debugger for Linux) records a single-threaded view of a multithreaded execution and replays deterministically.
- CHESS (Microsoft Research) enumerates interleavings.
- Jepsen tests for distributed systems.

**7. Reduce the failing scenario**

Binary-search the input and configuration until you have the smallest reproducing case. Delete code, comment out features, reduce thread counts — anything that keeps the bug while shrinking the surface.

**Why this matters:** Heisenbugs famously "go away when you look at them". A disciplined workflow beats ad-hoc retrying.

---

### Q5. What is deterministic testing for concurrent code?

**Answer:**

**Deterministic testing** forces a specific interleaving of operations so that a test either always passes or always fails — the execution is reproducible.

**Approaches:**

**1. Mock the clock and scheduler**

Replace `std::this_thread::sleep_for`, `asyncio.sleep`, and timer APIs with a mock clock controlled by the test. Replace the real scheduler with one that runs tasks in a defined order.

```python
# pytest-asyncio with a controlled loop
async def test_timeout(event_loop):
    with mock.patch('asyncio.sleep', new=AsyncMock()):
        await my_coroutine()
```

**2. Single-thread simulation**

Run "concurrent" tests on a single thread that steps each virtual thread one operation at a time, covering all interesting interleavings.

**3. Deterministic runtimes**

Some frameworks provide deterministic runtimes:

- Rust's **Loom** runs tests exhaustively over all possible schedules, verifying no schedule violates an invariant.
- **FoundationDB's simulator** runs the entire distributed database single-threaded with fault injection, producing deterministic test failures.
- **Shadow** (network simulator for Tor) provides deterministic network simulation.

**4. Event sourcing in tests**

Record every external event (system calls, timer fires, network messages). The test injects the same events each run, making the behaviour deterministic.

**Example — Loom in Rust:**

```rust
#[test]
fn concurrent_increment() {
    loom::model(|| {
        let counter = Arc::new(AtomicU64::new(0));
        let handles: Vec<_> = (0..2).map(|_| {
            let c = counter.clone();
            thread::spawn(move || c.fetch_add(1, Ordering::Relaxed))
        }).collect();
        for h in handles { h.join().unwrap(); }
        assert_eq!(counter.load(Ordering::Relaxed), 2);
    });
}
// Loom runs this test under every permitted interleaving.
```

**Why this matters:** Deterministic tests turn flaky concurrency tests into reliable ones. They also catch bugs that stress tests would miss because they exhaustively explore the schedule space.

---

## Intermediate

### Q6. How does Valgrind's Helgrind differ from TSan?

**Answer:**

Both detect data races and lock-order violations, but differ in approach and trade-offs.

| Aspect | Helgrind | ThreadSanitizer |
|--------|----------|-----------------|
| Mechanism | Dynamic binary instrumentation (Valgrind VM) | Compile-time instrumentation |
| Compilation required | No — works on unmodified binaries | Yes — `-fsanitize=thread` |
| Performance | ~20-50x slowdown | ~5-15x slowdown |
| False positives | More frequent (less precise hb tracking) | Rare |
| Lock-order checking | Yes — flags potential deadlock orders | Limited |
| Language support | Any language producing ELF binaries | C/C++/Objective-C/Go/Rust |
| Memory overhead | Very high | Moderate (~5-10x) |

**When to choose which:**

- **TSan** for routine CI of C++/Go/Rust code.
- **Helgrind** when you cannot recompile (closed-source binary, third-party library), or when you specifically want lock-order analysis.

**Companion tool — DRD:** Another Valgrind tool focused specifically on data races (lighter than Helgrind). Sometimes used in combination.

**Why this matters:** Knowing which tool to reach for saves hours. TSan is the first choice for most projects; Helgrind fills the gap when source is unavailable.

---

### Q7. What is model checking and when would you use TLA+?

**Answer:**

**Model checking** is a formal verification technique: you describe your system as a state machine, specify invariants (properties that must always hold), and a checker exhaustively explores reachable states to find counterexamples.

**TLA+** (Leslie Lamport) is a specification language for concurrent and distributed systems. The **TLC model checker** runs a TLA+ spec and verifies:

- **Safety properties** — "nothing bad happens" (e.g., two clients never think they hold the same lease).
- **Liveness properties** — "something good eventually happens" (e.g., every pending write is eventually committed).

**Example — TLA+ spec of a two-phase commit:**

```tla
---- MODULE TwoPhaseCommit ----
EXTENDS Integers, Sequences

VARIABLES coordinator, participants, messages

TypeOK == coordinator \in {"init", "prepared", "committed", "aborted"}

CommitSafety ==
  \A p \in participants :
     (p.state = "committed") => (coordinator = "committed")

Liveness ==
  <>[](\A p \in participants : p.state \in {"committed", "aborted"})
=============================
```

**When to use TLA+:**

1. **Distributed algorithms** — consensus (Paxos, Raft), replication, leader election.
2. **Critical concurrent data structures** — lock-free queues, transactional memory.
3. **Protocols with subtle invariants** — caching, coherence, handover.

**Industry uses:**

- **AWS** used TLA+ to verify DynamoDB and S3 replication protocols — found bugs in designs that had passed code review.
- **Microsoft** has verified portions of Azure Cosmos DB.
- **MongoDB** verifies its replication protocol with TLA+.

**Limitations:**

- Only verifies the model; real code may still diverge.
- State explosion limits how large a system can be modelled.
- Requires learning a new language and mathematical style.

**Why this matters:** For algorithms where bugs are catastrophic (consensus, distributed transactions), model checking is cheap insurance. Running a TLA+ spec for a day can reveal bugs that would take years of production debugging.

---

### Q8. How does `go test -race` work under the hood?

**Answer:**

`go test -race` compiles the program with TSan-style instrumentation:

1. **Every memory access** to non-atomic variables is replaced with a call into the race runtime (`__tsan_read1`, `__tsan_write8`, etc.).

2. **Channel operations, mutex operations, `sync.Once`, `WaitGroup`, `atomic.*`** create happens-before edges in the runtime's vector-clock graph.

3. **The runtime maintains shadow memory** — a per-address record of the last few accesses and their vector clocks. Shadow memory is typically 8 bytes per byte of program memory.

4. On each access, the runtime checks whether a prior conflicting access exists without a happens-before edge. If so, it reports a race with stack traces for both.

**Cost:**

- 5-15x slowdown.
- 5-10x memory use.
- Not for production — typically used in CI and local testing.

**Practical workflow:**

```bash
# Normal CI
go test ./...

# Nightly race check
go test -race ./...

# Specific test with race
go test -race -run TestConcurrentSet ./pkg/cache
```

**Limitations:**

- Only detects races that occur during the run; increase test iterations with `-count=100`.
- Only instruments Go code; cgo calls are not instrumented.
- Some classes of races (higher-level logic races) are outside its scope.

**Why this matters:** `-race` is so cheap to enable that skipping it is indefensible in a Go codebase. Most production race bugs would have been caught at merge time.

---

### Q9. What is fault injection for concurrency testing?

**Answer:**

**Fault injection** deliberately introduces failures or perturbations to verify the system handles them correctly. For concurrency, this typically means:

1. **Delay injection** — random sleeps at chosen points to expand race windows.

```cpp
#ifdef INJECT_DELAY
    std::this_thread::sleep_for(std::chrono::microseconds(rand() % 100));
#endif
```

2. **Scheduler perturbation** — calls to `sched_yield()` or syscall-like points to encourage context switches at test-relevant moments.

3. **Thread preemption simulation** — in user-space schedulers (Go, Erlang, async runtimes), force preemption at every yield point.

4. **Mutex contention injection** — replace mutexes with instrumented versions that record acquisition order and optionally inject contention (spinning) to reveal unfairness.

5. **Network / IO fault injection** — for distributed systems, tools like Toxiproxy, Pumba, or Chaos Mesh inject packet loss, latency, and partitions to stress concurrency at the protocol level.

**Jepsen** (Kyle Kingsbury) is the canonical example — a framework for fault-injection testing of distributed systems. Jepsen testing has found bugs in nearly every commercial distributed database.

**Internal fault injection at scale — Chaos Engineering:**

- Netflix's Chaos Monkey randomly terminates instances in production.
- Google's DiRT (Disaster Recovery Tests) deliberately fails components.
- These practices complement concurrency testing at the infrastructure level.

**Why this matters:** Real failures cluster — timeouts happen alongside partitions, not in isolation. Fault injection in test forces your code to confront realistic failure combinations.

---

### Q10. How do you write a unit test that reliably exercises a race condition?

**Answer:**

Classic unit tests run once and pass or fail. For races, you need to widen the race window and repeat.

**Pattern — barrier + loop:**

```cpp
TEST(Counter, ConcurrentIncrement) {
    Counter c;
    constexpr int ITERS = 10000;
    constexpr int THREADS = 4;
    std::barrier bar(THREADS);

    auto worker = [&] {
        bar.arrive_and_wait();         // All threads start simultaneously
        for (int i = 0; i < ITERS; i++) c.increment();
    };

    std::vector<std::thread> ts;
    for (int i = 0; i < THREADS; i++) ts.emplace_back(worker);
    for (auto& t : ts) t.join();

    EXPECT_EQ(c.value(), THREADS * ITERS);
}
```

**Key techniques:**

1. **Use a barrier** to ensure threads start simultaneously, maximising overlap.
2. **Loop many times** — a single call rarely hits the race.
3. **Run under TSan** — if a race exists, TSan will find it even without a user-visible failure.
4. **Repeat the test** — `--gtest_repeat=100` in GoogleTest, `-count=100` in Go.
5. **Inject delays** — widen the race window via conditional sleeps (guarded by a compile flag or environment variable).

**Anti-pattern — "sleep enough that the race happens":**

Tests that rely on timing are flaky and slow. Replace timing assumptions with synchronisation points (barriers, signals).

**Deterministic alternative with Loom (Rust) or similar frameworks:** run the test over every possible interleaving. Much better coverage than stochastic stress tests, if the framework supports your language and abstractions.

**Why this matters:** Writing a test that reliably exercises a race is a skill. Candidates who have done it recognise the barrier+loop+TSan pattern; those who have not will suggest brittle sleep-based tests.

---

### Q11. What is happens-before in the context of debugging, and how do you trace it?

**Answer:**

When debugging a race, the question is not "what did each thread do?" but "what could thread B have observed when it ran this code?". Happens-before answers that.

**Trace workflow:**

1. **Identify the two conflicting accesses** (read and write, or two writes).
2. **List every synchronisation primitive** touched by each thread — locks, atomics, condvars, channels, thread starts/joins.
3. **Draw the happens-before graph** as edges: mutex unlock hb mutex lock, atomic release hb atomic acquire that sees the value, etc.
4. **Ask: is there a path in the graph from the write to the read?** If no, the read may observe stale data — the bug is explained.

**Tool support:**

- TSan reports races with both stack traces and the most recent synchronisation events, making the hb gap explicit.
- Helgrind shows lock acquisition/release history.
- `rr` allows replaying and stepping through multithreaded executions deterministically.

**Example — missing acquire:**

```cpp
std::atomic<int*> ptr{nullptr};
int data;

// Writer
data = 42;
ptr.store(new_obj, std::memory_order_relaxed);  // BUG: not release

// Reader
int* p = ptr.load(std::memory_order_relaxed);
if (p) use(*p);                                 // May see old *p or stale data
```

No release/acquire pairing, so no hb edge exists between `data = 42` and the reader's use. TSan would report the race on `data`.

**Why this matters:** Happens-before is the conceptual lens for reading race-detector output. Without it, you stare at stack traces without understanding why they are a bug.

---

### Q12. How do you debug a Python deadlock involving asyncio?

**Answer:**

asyncio deadlocks manifest as "all tasks are pending, none can run". Traditional stack traces are unhelpful — every thread shows the event loop.

**Debug tools:**

1. **`asyncio.all_tasks()` + `task.get_stack()`** — list every pending task and show where it is suspended.

```python
import asyncio, traceback

async def dump_tasks():
    for t in asyncio.all_tasks():
        print(f"Task: {t.get_name()}, coro: {t.get_coro()}")
        t.print_stack()
```

2. **`PYTHONASYNCIODEBUG=1`** — enables asyncio debug mode. Slow callbacks (> 100 ms) are logged; unawaited coroutines raise warnings.

3. **`aiomonitor`** — adds a live console you can telnet into and inspect running tasks, cancel tasks, and force garbage collection.

4. **`loop.set_debug(True)`** — programmatic debug mode.

5. **py-spy** — produces flame graphs of CPU and wall time, revealing coroutines stuck in `await`.

**Common causes:**

- Blocking call (`requests.get()`, file I/O) inside an async handler — freezes the loop.
- Acquiring an `asyncio.Lock` in a wrong order.
- `await` on a future that is never resolved (missing `set_result`).
- `asyncio.run_until_complete` called from within a running loop.
- Cyclic task dependencies (task A awaits B which awaits A).

**Example — cyclic await:**

```python
async def a():
    return await fut_a
async def b():
    fut_a.set_result(await fut_b)  # b waits for a, a waits for b -- deadlock
```

**Why this matters:** Async deadlocks need different tools than thread deadlocks. Knowing `all_tasks()` and aiomonitor is the minimum for debugging asyncio services in production.

---

## Advanced

### Q13. How would you test a lock-free data structure for linearisability?

**Answer:**

Testing lock-free code is uniquely hard because subtle memory-ordering bugs pass most tests.

**Testing approach — layered:**

**1. Unit tests** — happy-path correctness under no contention.

**2. Stress tests with invariant checks** — run N threads for M iterations, then assert global invariants (e.g., no element lost, no duplicates).

```cpp
// Each thread enqueues K unique items, then all threads dequeue.
// Assert the union of all dequeued items equals the union of enqueued items.
```

**3. Linearisability checker** — explicitly verify linearisability using tools like:

- **lincheck** (JCStress-based, Kotlin/Java) — automatically tests linearisability of concurrent data structures.
- **porcupine** — Go linearisability checker.
- Custom checker: record every operation with invocation and response timestamps; brute-force search for a sequential history consistent with the real timestamps.

**4. Exhaustive exploration** — Loom (Rust) or CHESS enumerate interleavings for small inputs.

**5. Memory-model litmus tests** — `herd`, `litmus7` from the ARM/POWER memory-model researchers. Express your algorithm as a small litmus test and check it against the hardware model.

**6. Model check with TLA+ or Spin** — formalise the algorithm and verify safety/liveness properties.

**7. Run under TSan** on every test, including stress and linearisability tests.

**Real-world example:** The Java ConcurrentHashMap uses JCStress (a JSR-133 harness) that runs millions of iterations across specific interleavings. Every merge exercises these tests.

**Why this matters:** Published lock-free algorithms have repeatedly been found buggy years after peer review (e.g., Scott's dual queue had a subtle bug fixed a decade later). Testing must be commensurate with the stakes.

---

### Q14. What is PULSE / CHESS and how does systematic interleaving exploration work?

**Answer:**

Systematic interleaving exploration tools (CHESS, PULSE, Concuerror) attempt to **exhaustively enumerate all interesting schedules** of a concurrent program, not just stress-test random ones.

**Core technique — preemption-bounded search:**

Interleavings grow combinatorially with program size. CHESS limits exploration to schedules with at most K preemptions, based on the empirical observation that almost all real concurrency bugs reproduce within 2-3 preemptions.

**Algorithm:**

1. Wrap every synchronisation primitive with CHESS's scheduler.
2. At each sync point, CHESS picks which thread runs next.
3. After a test run, CHESS backtracks, picks a different choice, and reruns.
4. Pruning and partial-order reduction eliminate equivalent schedules.

**CHESS (Microsoft Research)** found bugs in Windows kernel code, Dryad, and CLR libraries.

**Concuerror** is a similar tool for Erlang; found bugs in OTP library code.

**Loom (Rust)** is a modern equivalent for Rust:

```rust
loom::model(|| {
    let lock = Arc::new(Mutex::new(0));
    let h = {
        let lock = lock.clone();
        thread::spawn(move || *lock.lock().unwrap() += 1)
    };
    *lock.lock().unwrap() += 1;
    h.join().unwrap();
    // Loom verifies this across every C++20-memory-model interleaving.
});
```

**Cost:** Exhaustive exploration is feasible only on small tests — dozens of operations, 2-3 threads. Larger tests must rely on stress testing and bounded search.

**Why this matters:** Bounded exploration provides "mathematical-style" assurance for small critical data structures. It is the difference between "we tested a lot" and "we tested every interleaving".

---

### Q15. How do you use `rr` to debug a concurrency bug?

**Answer:**

**rr** (Record and Replay) is a Linux tool from Mozilla that records a program's execution (including all non-determinism) and replays it deterministically. You can then use gdb to step backward and forward through the exact execution that produced the bug.

**Workflow:**

```bash
# Record the failing run
rr record ./my_program --flags

# If it fails, replay with gdb
rr replay
(rr) continue
# ... bug hits
(rr) reverse-continue    # Step BACKWARD to the previous breakpoint
(rr) reverse-stepi       # Backward single instruction
```

**Key capabilities:**

- **Reverse execution** — step backward to see what happened before the crash.
- **Deterministic replay** — the same execution replays identically, letting you add breakpoints or inspect state without re-hitting the race.
- **Hardware watchpoints in reverse** — "show me the last write to this memory location" — extremely useful for data race diagnosis.

**Limitations:**

- Linux-only, single-process (but multithreaded).
- Intel CPUs only (requires specific hardware performance counters).
- Recording adds ~2x overhead; replay is fast.
- Does not record kernel events directly; syscalls are replayed from recorded results.

**When rr is invaluable:**

1. **Heisenbug** — the bug only occurs once in a thousand runs. Record, and you can replay the failing run indefinitely.
2. **Use-after-free** — `reverse-continue` with a watchpoint on the freed memory reveals the last legitimate writer.
3. **Race condition** — step backward through both threads' executions to see the interleaving.

**Why this matters:** rr changes debugging from "reproduce it again" to "examine this exact failure as long as needed". For rare concurrency bugs it is often the only practical tool.

---

### Q16. Describe the difference between testing for race conditions and testing for race-free correctness.

**Answer:**

These are dual testing goals and require different strategies.

**Testing for race conditions (finding bugs):**

- Goal: provoke races so they manifest as visible failures.
- Tools: stress tests, TSan, fault injection, randomised delays, barrier-synchronised thread starts.
- Success criterion: the test fails reliably when a bug is present.
- Metric: "bug detection time" — how long until a known bug is caught.

**Testing for race-free correctness (proving absence):**

- Goal: demonstrate that no execution can violate an invariant.
- Tools: model checkers (TLA+, Spin), deterministic exhaustive exploration (Loom, CHESS), formal proofs.
- Success criterion: the checker verifies all reachable states without finding a counterexample.
- Metric: "state-space coverage" — what fraction of the model was explored.

**Complementary, not substitutes:**

- Stress testing scales to the full code but cannot cover all interleavings.
- Model checking covers all interleavings but only of the model, not the code.
- A mature codebase uses both.

**Example:**

- Jepsen (fault injection) discovered a Cassandra consistency bug.
- The fix was verified against a TLA+ model of the protocol.
- A regression test (stress + TSan) was added to the codebase.

**Why this matters:** Teams that only stress-test leave tail bugs in production. Teams that only model-check miss implementation errors. The mature answer is "both, with CI enforcing both".

---

### Q17. How do memory sanitisers interact with concurrency bugs?

**Answer:**

Several sanitisers are relevant to concurrent code; each catches a different class.

**TSan (ThreadSanitizer) — data races and lock-order violations.** Described above.

**ASan (AddressSanitizer) — memory errors that may be concurrency-induced.**

- Use-after-free: one thread frees memory while another reads it.
- Heap buffer overflow: a race on a counter leads to out-of-bounds write.
- Stack use-after-return: a stack variable from a thread is accessed by another after the thread exits.

**MSan (MemorySanitizer) — uninitialised reads.**

- Common pattern: one thread writes a field, another reads it, but the write happened under a lock and the read did not. MSan catches the "read before write is visible" as uninitialised.

**UBSan (UndefinedBehaviorSanitizer) — misuses that may stem from races.**

- Integer overflow on a shared counter.
- Null pointer dereference after a racy pointer swap.

**Combined workflow:**

- Compile separate CI jobs with TSan + UBSan, ASan + UBSan, MSan.
- Cannot combine TSan and ASan in the same build (they use conflicting memory layouts).
- Run full test suite under each sanitiser.

**GCC / Clang flags:**

```bash
clang++ -fsanitize=thread,undefined test.cpp    # TSan + UBSan
clang++ -fsanitize=address,undefined test.cpp   # ASan + UBSan
clang++ -fsanitize=memory,undefined test.cpp    # MSan + UBSan
```

**Why this matters:** Concurrency bugs often manifest as memory errors downstream. Running the full sanitiser suite in CI catches more bugs than TSan alone.

---

### Q18. How would you instrument a production service to catch concurrency issues without a full sanitiser?

**Answer:**

TSan has 5-15x overhead — too expensive for production. Lighter-weight instrumentation:

**1. Lock contention metrics**

Record, per lock:
- Acquisition count
- Total wait time
- Max wait time
- Number of contended acquisitions (non-fast-path)

```cpp
class InstrumentedMutex {
    std::mutex m_;
    std::atomic<uint64_t> contended_count_{0};
public:
    void lock() {
        if (!m_.try_lock()) {
            contended_count_.fetch_add(1, std::memory_order_relaxed);
            m_.lock();
        }
    }
    void unlock() { m_.unlock(); }
};
```

Expose metrics via Prometheus/OpenMetrics; alert on contention spikes.

**2. Deadlock watchdogs**

A dedicated thread periodically checks progress counters. If no counter advances within K seconds, dump all thread stacks and log.

**3. Assert invariants in hot paths**

Cheap invariant checks (e.g., "queue size is non-negative") run on every operation. Race conditions break invariants, which surface as assertion failures.

**4. `pthread_mutexattr_settype(PTHREAD_MUTEX_ERRORCHECK)`** — catches double-lock and unlock-without-lock at runtime with low overhead.

**5. Statistical sampling**

Record full lock-ordering traces for 0.1% of operations. Analyse offline for inversion patterns that could deadlock.

**6. Canary builds with sanitisers**

Deploy TSan-enabled builds to a small fraction of production (1%). Accept the performance penalty for the sanitisation benefit. Netflix and Google use this pattern.

**7. Periodic thread dumps**

On an interval, capture all thread stacks (low overhead in JVM, moderate in native code). Diff against expected patterns; unusual blocking patterns trigger alerts.

**Why this matters:** Production observability for concurrency is underdeveloped compared to other areas. A deliberate instrumentation strategy catches bugs before they cause outages.

---

### Q19. Explain how fuzzing can find concurrency bugs.

**Answer:**

**Concurrency fuzzing** generates inputs and/or schedules that exercise rare execution paths and interleavings.

**Input fuzzing:**

- Classic fuzzers (AFL, libFuzzer, honggfuzz) generate random inputs to maximise code coverage.
- For concurrent code, input fuzzing finds cases where the input triggers unusual control flow in concurrent paths.

**Schedule fuzzing:**

- Randomise thread interleavings via probabilistic schedulers (PCT — Probabilistic Concurrency Testing).
- PCT assigns each thread a priority and each yield point a preemption probability; shown empirically to find bugs with few iterations.

**Semantic fuzzing:**

- Generate random operation sequences (e.g., `insert`, `delete`, `lookup` on a map) and run them concurrently.
- Compare result against a sequential reference implementation.

**Structured fuzzing:**

- libFuzzer with custom mutators that generate valid protocol messages, then replay across threads.

**Tools:**

- **SKI** (Schedule-Guided Kernel Fuzzer) — schedule-fuzzing for the Linux kernel.
- **Maple** / **RaceFuzzer** — academic tools targeting race conditions.
- **Syzkaller** — Google's kernel fuzzer, extended to explore syscall races.

**Example — Syzkaller found hundreds of Linux kernel concurrency bugs** including race-condition CVEs in networking, filesystems, and memory management.

**Combination:** Input fuzzing + TSan is a particularly effective pairing — fuzzing expands reachability, TSan lowers the bar for what counts as a failure (any data race, even without visible effect).

**Why this matters:** Fuzzing has transformed security testing. The same techniques, applied to concurrency, are finding bugs that a decade of review missed.

---

### Q20. Walk through diagnosing a rare production concurrency bug end-to-end.

**Answer:**

**Scenario:** A production service returns occasional 500 errors ("stale cache value served"). Rate: ~0.01% of requests, only under peak load.

**Step 1 — Reproduce signal, not cause**

- Add structured logging: request ID, cache key, timestamp, served-value hash, underlying-store-value hash.
- After a day of production logging, confirm: served value is older than the stored value in 0.01% of cases.

**Step 2 — Narrow the window**

- Identify the code path: `Cache::get(key)`.
- Read the implementation. Cache is a `ConcurrentHashMap` wrapped by a "refresh" coroutine. The refresh path reads from the store and writes to the cache.
- Hypothesis: a racing `get` and refresh write leads to a stale read.

**Step 3 — Reproduce locally**

- Write a stress test: N concurrent `get` threads, M refresh threads, same key. Check that served values are monotonic (never older than previously served).
- Without instrumentation, the stress test passes.
- Add TSan: TSan reports a data race on the "last updated" timestamp (a plain `long` field, not atomic).

**Step 4 — Root cause**

- The refresh code writes `(value, timestamp)` as two separate stores.
- `get` reads `value` and `timestamp` independently.
- Torn read: `value` is the new value, `timestamp` is stale. The caller's freshness check passes, but a subsequent `get` with the stale timestamp also returns the old value.
- This is a publication-safety bug.

**Step 5 — Fix**

- Replace the pair with an atomic pointer to an immutable `(value, timestamp)` struct.
- Publish via release store; consume via acquire load.
- Re-run TSan; race is gone.

**Step 6 — Regression prevention**

- Add the stress test with TSan to CI.
- Add a property-based test: sequence of gets and refreshes must produce monotonic observed values.
- Write a postmortem documenting the publication-safety pattern and linking to the fix.

**Step 7 — Deploy and monitor**

- Canary to 1% of production.
- Monitor the original error metric — it drops to zero.
- Full rollout.

**Total time:** 2-3 days for diagnosis and fix. Without sanitisers, could have been weeks.

**Why this matters:** This workflow combines observability, reproduction, sanitisers, root-cause analysis, and regression prevention. Candidates who can walk through this end-to-end demonstrate production-grade concurrency debugging skill.
