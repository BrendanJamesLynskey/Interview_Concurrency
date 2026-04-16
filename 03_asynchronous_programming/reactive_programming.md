# Reactive Programming — Interview Questions

**Subject:** Concurrency
**Topic:** Observables, backpressure, reactive streams, event-driven architecture
**Difficulty tiers:** Fundamentals / Intermediate / Advanced

---

## Fundamentals

### Q1. What is reactive programming?

**Answer:**

**Reactive programming** is a paradigm focused on asynchronous data streams and the propagation of change. Instead of pulling data (calling a function and waiting for a result), data is pushed to consumers as it becomes available.

**Core concept:** Everything is a stream of events over time. A mouse click, a network response, a sensor reading, a stock price update — all are streams that can be observed, filtered, transformed, and combined.

**Comparison:**

| Aspect | Imperative/Pull | Reactive/Push |
|--------|----------------|---------------|
| Data flow | Caller requests data | Data arrives when ready |
| Iteration | `for item in collection` | `stream.subscribe(on_next)` |
| Async handling | Callbacks or await | Stream operators |
| Composition | Sequential function calls | Operator pipelines |
| Backpressure | Built-in (caller controls pace) | Must be designed in |

**Python example using RxPY:**

```python
import reactivex as rx
from reactivex import operators as ops

# Create an observable stream
source = rx.of(1, 2, 3, 4, 5)

# Transform and subscribe
source.pipe(
    ops.filter(lambda x: x % 2 == 0),
    ops.map(lambda x: x * 10),
).subscribe(
    on_next=lambda x: print(f"Received: {x}"),
    on_error=lambda e: print(f"Error: {e}"),
    on_completed=lambda: print("Done"),
)
# Output: Received: 20, Received: 40, Done
```

---

### Q2. What is the Observer pattern and how does it relate to reactive programming?

**Answer:**

The **Observer pattern** (GoF) defines a one-to-many dependency between objects. When the subject (observable) changes state, all registered observers are notified.

**Reactive programming extends this:**

| Observer pattern | Reactive streams |
|-----------------|-----------------|
| `notify()` | `onNext(item)` |
| No completion signal | `onCompleted()` |
| No error signal | `onError(exception)` |
| No backpressure | `request(n)` for pull-based backpressure |
| Synchronous | Async with schedulers |

**Python Observer pattern (classic):**

```python
class EventEmitter:
    def __init__(self):
        self._listeners = {}

    def on(self, event, callback):
        self._listeners.setdefault(event, []).append(callback)

    def emit(self, event, *args):
        for callback in self._listeners.get(event, []):
            callback(*args)

emitter = EventEmitter()
emitter.on("data", lambda x: print(f"Received: {x}"))
emitter.on("data", lambda x: print(f"Also got: {x}"))
emitter.emit("data", 42)
```

**Reactive extension (RxPY):**

```python
from reactivex import Subject

subject = Subject()

# Multiple subscribers
subject.subscribe(lambda x: print(f"Observer 1: {x}"))
subject.subscribe(lambda x: print(f"Observer 2: {x}"))

subject.on_next(1)
subject.on_next(2)
subject.on_completed()
```

**The key difference:** Reactive streams add completion semantics, error handling, and composable operators (`map`, `filter`, `flatMap`, `merge`, `zip`, etc.) that make complex async data flows manageable.

---

### Q3. What are the key components of the Reactive Streams specification?

**Answer:**

The **Reactive Streams** specification (reactive-streams.org) defines four interfaces for non-blocking asynchronous stream processing with backpressure:

1. **Publisher:** Produces items. Can have multiple subscribers.
   ```java
   interface Publisher<T> {
       void subscribe(Subscriber<? super T> subscriber);
   }
   ```

2. **Subscriber:** Consumes items.
   ```java
   interface Subscriber<T> {
       void onSubscribe(Subscription subscription);
       void onNext(T item);
       void onError(Throwable throwable);
       void onComplete();
   }
   ```

3. **Subscription:** The link between Publisher and Subscriber. Controls backpressure.
   ```java
   interface Subscription {
       void request(long n);  // Request n items (backpressure)
       void cancel();
   }
   ```

4. **Processor:** Both Publisher and Subscriber (a processing stage in a pipeline).
   ```java
   interface Processor<T, R> extends Subscriber<T>, Publisher<R> {}
   ```

**The flow:**

```
1. subscriber.onSubscribe(subscription)     // Publisher sends subscription
2. subscription.request(10)                  // Subscriber requests 10 items
3. subscriber.onNext(item) × 10             // Publisher sends 10 items
4. subscription.request(5)                   // Subscriber requests 5 more
5. subscriber.onNext(item) × 5              // Publisher sends 5 items
6. subscriber.onComplete()                   // Publisher signals completion
   OR subscriber.onError(throwable)          // Publisher signals error
```

**Implementations:**
- **Java:** Project Reactor (Spring WebFlux), RxJava, Java 9 `Flow` API
- **JavaScript:** RxJS
- **Python:** RxPY
- **.NET:** System.Reactive (Rx.NET)

---

### Q4. What is an Observable and how does it differ from a Promise/Future?

**Answer:**

| Aspect | Promise/Future | Observable |
|--------|---------------|------------|
| Values | Exactly one | Zero to infinite |
| Execution | Eager (starts immediately) | Lazy (starts on subscribe) |
| Cancellation | Limited | Unsubscribe at any time |
| Replay | Cannot be re-consumed | Can be replayed or shared |
| Operators | `.then()`, `.map()` | `map`, `filter`, `flatMap`, `merge`, `debounce`, `buffer`, etc. |

**Promise — single value:**

```javascript
const promise = fetch('/api/user/1');
// Starts immediately, resolves once
const user = await promise;
```

**Observable — stream of values:**

```javascript
import { interval } from 'rxjs';
import { map, filter, take } from 'rxjs/operators';

// Emits 0, 1, 2, ... every second
const stream = interval(1000).pipe(
    filter(n => n % 2 === 0),
    map(n => n * 10),
    take(5)
);

// Nothing happens until subscribe
const subscription = stream.subscribe(val => console.log(val));
// Output: 0, 20, 40, 60, 80 (one every 2 seconds)

// Cancel at any time
subscription.unsubscribe();
```

**Python comparison:**

```python
import asyncio
import reactivex as rx
from reactivex import operators as ops

# Future — single async value
async def get_user():
    return await fetch_user(1)

# Observable — stream of values
rx.interval(1.0).pipe(
    ops.filter(lambda n: n % 2 == 0),
    ops.map(lambda n: n * 10),
    ops.take(5),
).subscribe(lambda x: print(x))
```

---

### Q5. Explain hot vs cold observables.

**Answer:**

**Cold observable:** Creates a new data source for each subscriber. Each subscriber gets the complete sequence from the beginning. Like a DVD — each viewer gets the full movie.

**Hot observable:** Shares a single data source among all subscribers. Subscribers only receive items emitted after they subscribe. Like a live broadcast — you see what is happening now, not what happened before you tuned in.

| Aspect | Cold | Hot |
|--------|------|-----|
| Data source | Created per subscriber | Shared |
| Start | When subscribed | Independently |
| Missed items | None (starts from beginning) | Yes (items before subscription are lost) |
| Examples | HTTP request, file read, database query | Mouse events, WebSocket, stock ticker |

**JavaScript examples:**

```javascript
import { Observable, Subject } from 'rxjs';

// COLD: each subscriber triggers a new HTTP request
const cold$ = new Observable(subscriber => {
    fetch('/api/data')
        .then(r => r.json())
        .then(data => {
            subscriber.next(data);
            subscriber.complete();
        });
});

cold$.subscribe(data => console.log('Sub 1:', data));  // Request 1
cold$.subscribe(data => console.log('Sub 2:', data));  // Request 2 (separate!)

// HOT: all subscribers share the same stream
const hot$ = new Subject();
hot$.subscribe(val => console.log('Sub A:', val));
hot$.next(1);  // Sub A receives 1
hot$.subscribe(val => console.log('Sub B:', val));
hot$.next(2);  // Both Sub A and Sub B receive 2
// Sub B missed the value 1
```

**Converting cold to hot:** Use `share()`, `publish()`, or `multicast()` operators.

```javascript
import { interval } from 'rxjs';
import { share, take } from 'rxjs/operators';

const shared$ = interval(1000).pipe(take(5), share());
shared$.subscribe(v => console.log('A:', v));
setTimeout(() => shared$.subscribe(v => console.log('B:', v)), 2500);
// B subscribes late, misses first 2 values
```

---

## Intermediate

### Q6. What is backpressure and why is it essential in reactive systems?

**Answer:**

**Backpressure** is the mechanism by which a slow consumer signals a fast producer to slow down. Without it, a fast producer overwhelms a slow consumer, causing:

1. **Unbounded buffering:** Memory grows without limit until OOM
2. **Increased latency:** Items wait in ever-growing buffers
3. **Cascading failures:** One slow component overwhelms the entire system

**Backpressure strategies:**

| Strategy | Description | When to use |
|----------|-------------|-------------|
| **Buffer** | Accumulate items in a bounded buffer | Absorb temporary bursts |
| **Drop** | Drop newest or oldest items | Real-time data where stale data is useless |
| **Throttle/Sample** | Emit only the latest item per time window | UI updates, sensor data |
| **Request-based (pull)** | Consumer requests N items at a time | Reactive Streams |
| **Block** | Block the producer (bounded queue) | Thread-based systems |

**Java Reactor with backpressure:**

```java
Flux.range(1, 1000)
    .onBackpressureBuffer(100)      // Buffer up to 100 items
    .onBackpressureDrop(item ->     // Drop if buffer full
        System.out.println("Dropped: " + item))
    .subscribe(new BaseSubscriber<Integer>() {
        @Override
        protected void hookOnSubscribe(Subscription s) {
            request(10);  // Request 10 items initially
        }
        @Override
        protected void hookOnNext(Integer value) {
            process(value);
            request(1);   // Request 1 more after processing
        }
    });
```

**Python with RxPY backpressure:**

```python
import reactivex as rx
from reactivex import operators as ops

# Buffer strategy
rx.interval(0.001).pipe(  # Fast producer: 1000 items/sec
    ops.buffer_with_count(100),  # Batch into groups of 100
    ops.map(lambda batch: sum(batch)),
).subscribe(lambda x: print(x))

# Throttle strategy
rx.interval(0.001).pipe(
    ops.throttle_first(1.0),  # Only first item per second
).subscribe(lambda x: print(x))

# Sample strategy
rx.interval(0.001).pipe(
    ops.sample(1.0),  # Latest item each second
).subscribe(lambda x: print(x))
```

---

### Q7. Explain the difference between `map`, `flatMap`, and `switchMap` in reactive programming.

**Answer:**

**`map`:** Transforms each item synchronously. One input produces one output.

**`flatMap` (mergeMap):** Transforms each item into an Observable, then flattens (merges) all inner Observables into a single stream. One input can produce many outputs. All inner Observables run concurrently.

**`switchMap`:** Like `flatMap`, but cancels the previous inner Observable when a new one starts. Only the latest inner Observable is active.

**JavaScript examples:**

```javascript
import { of, interval } from 'rxjs';
import { map, mergeMap, switchMap, take, delay } from 'rxjs/operators';

// map: 1 -> 1 transformation
of(1, 2, 3).pipe(
    map(x => x * 10)
).subscribe(x => console.log(x));
// Output: 10, 20, 30

// flatMap (mergeMap): 1 -> many, all concurrent
of(1, 2, 3).pipe(
    mergeMap(x => interval(100).pipe(take(3), map(i => `${x}-${i}`)))
).subscribe(x => console.log(x));
// Output: interleaved results from all three inner streams

// switchMap: 1 -> many, cancel previous on new emission
// Use case: search-as-you-type (cancel previous search on new keystroke)
searchInput$.pipe(
    switchMap(query => fetch(`/search?q=${query}`))
).subscribe(results => displayResults(results));
// Only shows results for the latest query
```

**When to use each:**

| Operator | Use case |
|----------|----------|
| `map` | Synchronous transformation (double, format, extract field) |
| `flatMap` | Concurrent async operations where all results matter (parallel API calls) |
| `switchMap` | Only the latest matters (autocomplete, route navigation) |
| `concatMap` | Sequential async operations (must complete in order) |
| `exhaustMap` | Ignore new items while the current one is processing (prevent double-submit) |

---

### Q8. What is an event-driven architecture?

**Answer:**

An **event-driven architecture** (EDA) structures a system around the production, detection, and consumption of events. Components communicate by emitting and reacting to events rather than calling each other directly.

**Components:**
1. **Event producers:** Emit events when something happens (user action, state change, timer)
2. **Event channel/bus:** Transports events from producers to consumers (message queue, event stream)
3. **Event consumers:** React to events by executing business logic
4. **Event store (optional):** Persists events for replay and audit

**Patterns:**

| Pattern | Description | Example |
|---------|-------------|---------|
| **Event notification** | Emit event; consumers query for details | "OrderPlaced" event, consumer fetches order details |
| **Event-carried state transfer** | Event contains all necessary data | "OrderPlaced" event with full order data |
| **Event sourcing** | Store all events as the source of truth | Reconstruct state by replaying events |
| **CQRS** | Separate read and write models, connected by events | Write to event store, project to read-optimised views |

**Python event-driven example:**

```python
import asyncio
from collections import defaultdict

class EventBus:
    def __init__(self):
        self._handlers = defaultdict(list)

    def subscribe(self, event_type, handler):
        self._handlers[event_type].append(handler)

    async def publish(self, event_type, data):
        for handler in self._handlers[event_type]:
            if asyncio.iscoroutinefunction(handler):
                await handler(data)
            else:
                handler(data)

bus = EventBus()

async def on_order_placed(order):
    print(f"Sending confirmation email for order {order['id']}")

async def on_order_placed_inventory(order):
    print(f"Updating inventory for order {order['id']}")

bus.subscribe("order.placed", on_order_placed)
bus.subscribe("order.placed", on_order_placed_inventory)

async def main():
    await bus.publish("order.placed", {"id": 123, "items": ["widget"]})

asyncio.run(main())
```

**Benefits:**
- **Loose coupling:** Producers and consumers are independent
- **Scalability:** Consumers can be scaled independently
- **Extensibility:** New consumers can be added without modifying producers

**Trade-offs:**
- **Eventual consistency:** Events are processed asynchronously
- **Debugging complexity:** Tracing an event through multiple consumers is harder than following a synchronous call chain
- **Ordering:** Events may arrive out of order; consumers must handle this

---

### Q9. What is event sourcing?

**Answer:**

**Event sourcing** stores the state of an application as a sequence of immutable events rather than as mutable current state. The current state is derived by replaying events from the beginning (or from a snapshot).

**Traditional CRUD:**
```
UPDATE accounts SET balance = 950 WHERE id = 1;
-- Previous balance is lost
```

**Event sourcing:**
```
Event 1: AccountOpened(id=1, balance=1000)
Event 2: MoneyWithdrawn(id=1, amount=50)
Event 3: MoneyDeposited(id=1, amount=200)
-- Current balance: replay events -> 1000 - 50 + 200 = 1150
-- Complete audit trail preserved
```

**Python implementation:**

```python
from dataclasses import dataclass
from typing import List

@dataclass
class Event:
    pass

@dataclass
class AccountOpened(Event):
    account_id: int
    initial_balance: float

@dataclass
class MoneyDeposited(Event):
    account_id: int
    amount: float

@dataclass
class MoneyWithdrawn(Event):
    account_id: int
    amount: float

class Account:
    def __init__(self):
        self.balance = 0
        self._events: List[Event] = []

    def apply(self, event: Event):
        if isinstance(event, AccountOpened):
            self.balance = event.initial_balance
        elif isinstance(event, MoneyDeposited):
            self.balance += event.amount
        elif isinstance(event, MoneyWithdrawn):
            self.balance -= event.amount
        self._events.append(event)

    @classmethod
    def from_events(cls, events: List[Event]) -> 'Account':
        account = cls()
        for event in events:
            account.apply(event)
        return account

# Replay events to reconstruct state
events = [
    AccountOpened(1, 1000),
    MoneyWithdrawn(1, 50),
    MoneyDeposited(1, 200),
]
account = Account.from_events(events)
print(account.balance)  # 1150
```

**Benefits:** Complete audit trail, temporal queries ("what was the balance on Tuesday?"), debugging (replay events to reproduce bugs), event-driven integration.

**Trade-offs:** More complex, eventual consistency, event schema evolution is hard, replay can be slow (mitigated by snapshots).

---

### Q10. How does the Reactor pattern work?

**Answer:**

The **Reactor pattern** (Doug Schmidt) is the foundation of event-driven servers. It demultiplexes I/O events and dispatches them to the appropriate handlers.

**Components:**

1. **Reactor (event loop):** Waits for events using an I/O multiplexer (`select`/`epoll`/`kqueue`).
2. **Demultiplexer:** The OS mechanism that waits for I/O readiness on multiple handles.
3. **Event handlers:** Callbacks registered for specific handles/events.
4. **Handles:** File descriptors, sockets, or other I/O resources.

**Flow:**

```
1. Register handlers for socket events
2. Loop:
   a. Call epoll_wait() — blocks until events arrive
   b. For each ready event:
      - Look up the registered handler
      - Call the handler (must be non-blocking!)
3. Repeat
```

**Python implementation:**

```python
import selectors
import socket

class Reactor:
    def __init__(self):
        self._selector = selectors.DefaultSelector()

    def register(self, sock, events, callback):
        self._selector.register(sock, events, callback)

    def unregister(self, sock):
        self._selector.unregister(sock)

    def run(self):
        while True:
            events = self._selector.select()
            for key, mask in events:
                callback = key.data
                callback(key.fileobj, mask)

def accept_handler(server_sock, mask):
    conn, addr = server_sock.accept()
    conn.setblocking(False)
    reactor.register(conn, selectors.EVENT_READ, read_handler)

def read_handler(conn, mask):
    data = conn.recv(1024)
    if data:
        conn.sendall(data)  # Echo
    else:
        reactor.unregister(conn)
        conn.close()

reactor = Reactor()
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(('0.0.0.0', 8080))
server.listen(100)
server.setblocking(False)
reactor.register(server, selectors.EVENT_READ, accept_handler)
reactor.run()
```

**Single-threaded Reactor limitations:**
- CPU-bound handlers block the entire loop
- Cannot utilise multiple cores

**Multi-threaded Reactor (Proactor pattern):**
- One reactor thread for I/O events
- Worker threads for CPU-bound handlers
- Or: one reactor per core (e.g., Netty's EventLoopGroup)

---

## Advanced

### Q11. Compare Project Reactor (Flux/Mono) with Java's CompletableFuture.

**Answer:**

| Aspect | CompletableFuture | Reactor (Flux/Mono) |
|--------|-------------------|---------------------|
| Values | Single | Mono: 0-1, Flux: 0-N |
| Execution | Eager | Lazy (nothing until subscribe) |
| Backpressure | None | Built-in (Reactive Streams) |
| Operators | Limited (thenApply, thenCombine) | Rich (100+ operators) |
| Threading | ForkJoinPool by default | Schedulers (elastic, parallel, single) |
| Error handling | exceptionally(), handle() | onErrorResume, retry, onErrorMap |
| Cancellation | cancel() (best effort) | Disposable.dispose() |

**Reactor example:**

```java
Flux<String> flux = Flux.just("a", "b", "c", "d", "e")
    .filter(s -> !s.equals("c"))
    .map(String::toUpperCase)
    .flatMap(s -> Mono.just(s)
        .delayElement(Duration.ofMillis(100)))
    .doOnNext(s -> System.out.println("Processing: " + s))
    .subscribeOn(Schedulers.parallel());

// Nothing happens until subscribe!
flux.subscribe(
    item -> System.out.println("Received: " + item),
    error -> System.err.println("Error: " + error),
    () -> System.out.println("Complete")
);
```

**When to use Reactor over CompletableFuture:**
1. Streaming data (multiple values over time)
2. Backpressure is needed
3. Complex async pipelines with retry, timeout, error recovery
4. Spring WebFlux (built on Reactor)

**When CompletableFuture is sufficient:**
1. Single async result
2. Simple composition (thenApply, thenCombine)
3. No backpressure needed

---

### Q12. How does RxJS handle memory leaks with subscriptions?

**Answer:**

In RxJS, every `subscribe()` creates a **Subscription** that allocates resources (event listeners, timers, open connections). If not unsubscribed, these resources leak.

**Common leak scenarios:**

```javascript
// LEAK: subscribing in a component that is destroyed
class MyComponent {
    ngOnInit() {
        // This subscription lives forever!
        interval(1000).subscribe(val => this.update(val));
    }
}

// FIX 1: Unsubscribe in ngOnDestroy
class MyComponent {
    subscription: Subscription;
    
    ngOnInit() {
        this.subscription = interval(1000).subscribe(val => this.update(val));
    }
    ngOnDestroy() {
        this.subscription.unsubscribe();
    }
}

// FIX 2: Use takeUntil with a destroy$ subject
class MyComponent {
    destroy$ = new Subject<void>();
    
    ngOnInit() {
        interval(1000).pipe(
            takeUntil(this.destroy$)
        ).subscribe(val => this.update(val));
    }
    ngOnDestroy() {
        this.destroy$.next();
        this.destroy$.complete();
    }
}

// FIX 3: Use the async pipe (Angular)
// In template: {{ data$ | async }}
// Automatically subscribes and unsubscribes
```

**Best practices:**
1. Always unsubscribe when the consumer is destroyed
2. Use operators that auto-complete: `take(n)`, `first()`, `takeUntil(destroy$)`
3. Prefer the `async` pipe in Angular templates
4. Use `share()` or `shareReplay()` to avoid duplicate subscriptions

---

### Q13. What is the difference between `Subject`, `BehaviorSubject`, `ReplaySubject`, and `AsyncSubject`?

**Answer:**

All are **hot observables** that act as both observer and observable. They differ in what they emit to late subscribers.

| Type | Late subscriber receives | Use case |
|------|------------------------|----------|
| `Subject` | Only future items | Generic event bus |
| `BehaviorSubject` | Last emitted item + future | Current state (must have initial value) |
| `ReplaySubject(n)` | Last N items + future | Cache recent history |
| `AsyncSubject` | Only the last item (on complete) | Async computation result |

**JavaScript examples:**

```javascript
import { Subject, BehaviorSubject, ReplaySubject, AsyncSubject } from 'rxjs';

// Subject: late subscriber misses earlier items
const subject = new Subject();
subject.next(1);
subject.next(2);
subject.subscribe(v => console.log('Late:', v));
subject.next(3);
// Output: Late: 3

// BehaviorSubject: late subscriber gets current value
const behavior = new BehaviorSubject(0);  // Initial value: 0
behavior.next(1);
behavior.next(2);
behavior.subscribe(v => console.log('Late:', v));
behavior.next(3);
// Output: Late: 2, Late: 3

// ReplaySubject(2): late subscriber gets last 2 items
const replay = new ReplaySubject(2);
replay.next(1);
replay.next(2);
replay.next(3);
replay.subscribe(v => console.log('Late:', v));
replay.next(4);
// Output: Late: 2, Late: 3, Late: 4

// AsyncSubject: late subscriber gets only final value
const async$ = new AsyncSubject();
async$.next(1);
async$.next(2);
async$.subscribe(v => console.log('Late:', v));
async$.next(3);
async$.complete();
// Output: Late: 3 (only after complete)
```

---

### Q14. How do you handle errors in reactive streams?

**Answer:**

Error handling in reactive streams follows specific rules:

1. **An error terminates the stream.** After `onError()`, no more items are emitted.
2. **Errors propagate downstream.** An error in the pipeline flows to the subscriber's error handler.
3. **Recovery operators** can catch errors and substitute alternative behaviour.

**Error handling operators:**

| Operator | Behaviour |
|----------|-----------|
| `catchError(fn)` / `onErrorResume` | Replace error with fallback observable |
| `retry(n)` | Re-subscribe up to n times on error |
| `retryWhen(fn)` | Re-subscribe with custom delay/backoff logic |
| `onErrorReturn(value)` | Replace error with a default value |
| `timeout(duration)` | Error if no item within duration |

**JavaScript examples:**

```javascript
import { of, throwError, timer } from 'rxjs';
import { mergeMap, retry, catchError, timeout } from 'rxjs/operators';

// Retry with exponential backoff
fetchData$.pipe(
    retry({
        count: 3,
        delay: (error, retryCount) => timer(Math.pow(2, retryCount) * 1000)
    }),
    catchError(err => {
        console.error('All retries failed:', err);
        return of(fallbackData);  // Fallback
    })
).subscribe(data => console.log(data));

// Timeout
fetchData$.pipe(
    timeout(5000),
    catchError(err => {
        if (err.name === 'TimeoutError') {
            return of(cachedData);
        }
        throw err;  // Re-throw other errors
    })
).subscribe(data => console.log(data));
```

**Python (RxPY) error handling:**

```python
import reactivex as rx
from reactivex import operators as ops

rx.of(1, 2, 3).pipe(
    ops.map(lambda x: 10 / (x - 2)),  # Throws on x=2
    ops.catch(lambda err, src: rx.of(-1)),  # Fallback value
).subscribe(
    on_next=lambda x: print(f"Value: {x}"),
    on_error=lambda e: print(f"Error: {e}"),
    on_completed=lambda: print("Done"),
)
# Output: Value: -10.0, Value: -1, Done
```

**Reactor (Java) error handling:**

```java
Flux.range(1, 5)
    .map(i -> {
        if (i == 3) throw new RuntimeException("Boom");
        return i;
    })
    .onErrorResume(e -> Flux.just(99, 100))   // Continue with fallback
    .retry(2)                                   // Retry twice before fallback
    .subscribe(System.out::println);
```

---

### Q15. What is the Saga pattern and how does it relate to reactive/event-driven systems?

**Answer:**

The **Saga pattern** manages distributed transactions across multiple services without two-phase commit. Each step has a compensating action that undoes its effect if a later step fails.

**Two coordination approaches:**

1. **Choreography:** Each service listens for events and publishes its own events. No central coordinator. Simpler but harder to trace.

2. **Orchestration:** A central saga orchestrator sends commands to each service and handles responses. More complex but easier to reason about.

**Choreography example:**

```
OrderService: publishes "OrderCreated"
    └─ PaymentService: listens, charges card, publishes "PaymentCompleted"
        └─ InventoryService: listens, reserves stock, publishes "StockReserved"
            └─ ShippingService: listens, schedules shipment

If PaymentService fails:
    └─ PaymentService: publishes "PaymentFailed"
        └─ OrderService: listens, cancels order (compensating action)
```

**Python orchestration example:**

```python
import asyncio

class OrderSaga:
    def __init__(self, order):
        self.order = order
        self.compensations = []

    async def execute(self):
        try:
            # Step 1: Reserve inventory
            await self.reserve_inventory()
            self.compensations.append(self.release_inventory)

            # Step 2: Charge payment
            await self.charge_payment()
            self.compensations.append(self.refund_payment)

            # Step 3: Schedule shipment
            await self.schedule_shipment()
            
            return {"status": "success"}

        except Exception as e:
            # Compensate in reverse order
            for compensation in reversed(self.compensations):
                try:
                    await compensation()
                except Exception as comp_error:
                    print(f"Compensation failed: {comp_error}")
            return {"status": "failed", "error": str(e)}

    async def reserve_inventory(self):
        print(f"Reserving inventory for order {self.order['id']}")

    async def release_inventory(self):
        print(f"Releasing inventory for order {self.order['id']}")

    async def charge_payment(self):
        print(f"Charging payment for order {self.order['id']}")

    async def refund_payment(self):
        print(f"Refunding payment for order {self.order['id']}")

    async def schedule_shipment(self):
        print(f"Scheduling shipment for order {self.order['id']}")
```

**Connection to reactive systems:** Sagas are naturally expressed as event streams. Each step publishes an event; the next step subscribes to it. Failure events trigger compensating event chains.

---

### Q16. How does Akka Streams implement backpressure differently from RxJava?

**Answer:**

**Akka Streams** (Scala/Java) implements the Reactive Streams specification with **async boundaries** and **fused stages**:

1. **Fused stages:** Adjacent stages within a single async boundary run synchronously (no async handoff). This eliminates the per-element overhead of async signalling.

2. **Async boundaries:** The `async` combinator introduces a buffer and async signalling between stages. Backpressure crosses async boundaries via the Reactive Streams `request(n)` protocol.

3. **Materialisation:** Akka Streams are blueprints. Running (materialising) a stream creates the actual processing pipeline. The same blueprint can be materialised multiple times.

**RxJava** uses a simpler model:

1. **Synchronous by default:** Operators run on the subscriber's thread unless `subscribeOn` / `observeOn` is used.
2. **Observable vs Flowable:** `Observable` has no backpressure. `Flowable` implements Reactive Streams with `request(n)`.
3. **Buffer/drop strategies:** When backpressure is needed, you choose a strategy (`BUFFER`, `DROP`, `LATEST`, `ERROR`).

**Key differences:**

| Aspect | Akka Streams | RxJava |
|--------|-------------|--------|
| Backpressure | Always present (Reactive Streams) | Only with Flowable, not Observable |
| Stage fusion | Automatic within async boundaries | Not fused |
| Graph DSL | Rich (fan-in, fan-out, cycles) | Linear pipelines primarily |
| Error handling | Supervision strategies | onError operators |
| Materialisation | Explicit (returns materialised values) | Implicit (returns Disposable) |

---

### Q17. What is CQRS (Command Query Responsibility Segregation) and how does it relate to event-driven systems?

**Answer:**

**CQRS** separates the read model (queries) from the write model (commands). Instead of a single data model for both reads and writes, you maintain separate models optimised for each purpose.

**Without CQRS:**
```
Client -> [API] -> [Single Database Model] -> read/write
```

**With CQRS:**
```
Client -> [Command API] -> [Write Model] --events--> [Read Model] <- [Query API] <- Client
```

**Connection to event-driven architecture:**

1. **Events bridge write and read models.** When a command is processed, the write model emits an event. Event handlers project these events into the read model.

2. **Event sourcing + CQRS** is a natural combination: the event store is the write model; projections derived from events are the read models.

3. **Eventual consistency:** The read model is updated asynchronously via events, so it may lag behind the write model.

**Python example:**

```python
from dataclasses import dataclass
from typing import List, Dict

# Write side: event-sourced
@dataclass
class OrderPlaced:
    order_id: str
    customer_id: str
    items: List[str]

class OrderWriteModel:
    def __init__(self):
        self.events = []

    def place_order(self, order_id, customer_id, items):
        event = OrderPlaced(order_id, customer_id, items)
        self.events.append(event)
        return event

# Read side: denormalized for fast queries
class OrderReadModel:
    def __init__(self):
        self.orders_by_customer: Dict[str, List] = {}

    def handle_order_placed(self, event: OrderPlaced):
        self.orders_by_customer.setdefault(event.customer_id, []).append({
            "order_id": event.order_id,
            "items": event.items,
        })

    def get_orders_for_customer(self, customer_id):
        return self.orders_by_customer.get(customer_id, [])

# Wire them together
write_model = OrderWriteModel()
read_model = OrderReadModel()

event = write_model.place_order("ord-1", "cust-42", ["widget", "gadget"])
read_model.handle_order_placed(event)  # Project event to read model

orders = read_model.get_orders_for_customer("cust-42")
```

**Benefits:**
- Read and write models can be scaled independently
- Read models can be denormalized for fast queries
- Multiple read models for different query patterns
- Write model can use event sourcing for auditability

**Trade-offs:**
- Increased complexity (two models to maintain)
- Eventual consistency (reads may be stale)
- Event schema evolution must be handled carefully

---

### Q18. How do you implement circuit breaker patterns in reactive systems?

**Answer:**

A **circuit breaker** prevents a failing service from being called repeatedly, giving it time to recover. It has three states:

1. **Closed (normal):** Requests pass through. Failures are counted.
2. **Open (tripped):** Requests are immediately rejected without calling the service. After a timeout, transitions to half-open.
3. **Half-open (testing):** A limited number of requests pass through. If they succeed, go to closed. If they fail, go back to open.

**Python implementation:**

```python
import asyncio
import time
from enum import Enum

class State(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitBreaker:
    def __init__(self, failure_threshold=5, recovery_timeout=30, half_open_max=3):
        self.state = State.CLOSED
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.half_open_max = half_open_max
        self.last_failure_time = 0
        self.half_open_count = 0

    async def call(self, func, *args, **kwargs):
        if self.state == State.OPEN:
            if time.monotonic() - self.last_failure_time > self.recovery_timeout:
                self.state = State.HALF_OPEN
                self.half_open_count = 0
            else:
                raise CircuitOpenError("Circuit is open")

        if self.state == State.HALF_OPEN:
            self.half_open_count += 1
            if self.half_open_count > self.half_open_max:
                raise CircuitOpenError("Half-open limit reached")

        try:
            result = await func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise

    def _on_success(self):
        self.failure_count = 0
        self.state = State.CLOSED

    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.monotonic()
        if self.failure_count >= self.failure_threshold:
            self.state = State.OPEN

class CircuitOpenError(Exception):
    pass
```

**Reactive integration (RxJS):**

```javascript
import { defer, timer, throwError, of } from 'rxjs';
import { retry, catchError, switchMap } from 'rxjs/operators';

function withCircuitBreaker(requestFn, maxRetries = 3, resetTime = 30000) {
    let failures = 0;
    let circuitOpen = false;
    let lastFailure = 0;

    return defer(() => {
        if (circuitOpen && Date.now() - lastFailure < resetTime) {
            return throwError(() => new Error('Circuit open'));
        }
        circuitOpen = false;

        return requestFn().pipe(
            retry(maxRetries),
            catchError(err => {
                failures++;
                lastFailure = Date.now();
                if (failures >= maxRetries) circuitOpen = true;
                return throwError(() => err);
            })
        );
    });
}
```

---

### Q19. What is the Proactor pattern and how does it differ from Reactor?

**Answer:**

Both patterns handle asynchronous I/O, but they differ in who initiates the I/O operation:

| Aspect | Reactor | Proactor |
|--------|---------|----------|
| I/O initiation | Application initiates non-blocking I/O when notified of readiness | Application submits async I/O request; OS performs it |
| Notification | "Socket is ready for reading" | "Read completed; here's the data" |
| Buffer management | Application allocates buffer and calls read() | Application provides buffer; OS fills it |
| OS support | `epoll`, `kqueue`, `poll` | IOCP (Windows), `io_uring` (Linux) |
| Efficiency | Two operations: poll + read | One operation: async read completes |

**Reactor pattern flow:**
```
1. epoll_wait() -> "socket 5 is readable"
2. read(socket_5, buffer, size) -> data in buffer
3. Process data
```

**Proactor pattern flow:**
```
1. Submit: async_read(socket_5, buffer, size)
2. ... do other work ...
3. Completion notification: "read on socket 5 completed, 1024 bytes in buffer"
4. Process data
```

**Linux `io_uring` enables true Proactor on Linux:**

```c
// Submit async read
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_read(sqe, fd, buffer, size, 0);
io_uring_submit(&ring);

// Wait for completion
struct io_uring_cqe *cqe;
io_uring_wait_cqe(&ring, &cqe);
// cqe->res contains bytes read
// buffer already contains the data
io_uring_cqe_seen(&ring, cqe);
```

**Boost.Asio supports both patterns** and can use IOCP on Windows and `epoll`/`io_uring` on Linux.

---

### Q20. How do you test reactive/event-driven systems?

**Answer:**

Testing reactive systems presents unique challenges: asynchronous execution, timing dependencies, and non-deterministic ordering.

**Strategies:**

**1. Virtual time / test schedulers:**

```javascript
import { TestScheduler } from 'rxjs/testing';

const scheduler = new TestScheduler((actual, expected) => {
    expect(actual).toEqual(expected);
});

scheduler.run(({ hot, expectObservable }) => {
    // Marble diagram: - = time, a/b/c = values, | = complete
    const source = hot('  --a--b--c--|');
    const expected = '    --a-----c--|';
    
    const result = source.pipe(
        filter(v => v !== 'b')
    );
    
    expectObservable(result).toBe(expected);
});
```

**2. Marble testing (RxJS):**

```javascript
// Input:    --1--2--3--4--5--|
// filter:   --1-----3-----5--|
// map(*10): --10----30----50-|
```

**3. Python async testing:**

```python
import asyncio
import pytest

@pytest.mark.asyncio
async def test_event_processing():
    bus = EventBus()
    results = []
    
    async def handler(data):
        results.append(data)
    
    bus.subscribe("test", handler)
    await bus.publish("test", {"key": "value"})
    
    assert len(results) == 1
    assert results[0]["key"] == "value"
```

**4. Deterministic testing for event-driven systems:**

```python
class TestEventLoop:
    """Deterministic event loop for testing."""
    def __init__(self):
        self._time = 0
        self._scheduled = []  # (time, callback)

    def schedule(self, delay, callback):
        self._scheduled.append((self._time + delay, callback))
        self._scheduled.sort()

    def advance(self, amount):
        target = self._time + amount
        while self._scheduled and self._scheduled[0][0] <= target:
            time, callback = self._scheduled.pop(0)
            self._time = time
            callback()
        self._time = target
```

**5. Property-based testing for concurrent correctness:**

```python
from hypothesis import given, strategies as st
import threading

@given(st.lists(st.integers(), min_size=1))
def test_concurrent_queue_preserves_all_items(items):
    q = queue.Queue()
    results = []
    lock = threading.Lock()

    def producer():
        for item in items:
            q.put(item)

    def consumer():
        for _ in items:
            val = q.get()
            with lock:
                results.append(val)

    p = threading.Thread(target=producer)
    c = threading.Thread(target=consumer)
    p.start(); c.start()
    p.join(); c.join()

    assert sorted(results) == sorted(items)
```

**Key testing principles:**
- Use virtual/test schedulers to control time
- Test with marble diagrams for stream transformations
- Use deterministic event loops to remove non-determinism
- Property-based testing to explore edge cases
- Stress testing with many concurrent producers/consumers
