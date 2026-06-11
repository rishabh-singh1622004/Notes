# Chapter 18 — Multithreading Basics

## What is Multithreading?

**Multithreading** means running **multiple tasks simultaneously** within one program. Each task runs in its own **thread**.

```mermaid
flowchart LR
    subgraph "Single Threaded"
        A1["Task A"] --> B1["Task B"] --> C1["Task C"]
    end
    subgraph "Multithreaded"
        A2["Task A"]
        B2["Task B"]
        C2["Task C"]
    end
```

> In single-threaded: tasks run one after another. In multithreaded: tasks run **at the same time**.

### Real-World Examples:
- A **web browser** downloads a file while you browse another page
- A **game** renders graphics, processes input, and plays audio simultaneously
- A **server** handles multiple client requests at once

---

## Why Multithreading?

| Benefit | Description |
|---------|-------------|
| **Performance** | Use multiple CPU cores |
| **Responsiveness** | UI stays responsive during heavy tasks |
| **Efficiency** | Don't waste time waiting for slow operations |

---

## 1. Creating a Thread

Use `<thread>` from the standard library (C++11).

```cpp
#include <iostream>
#include <thread>
using namespace std;

// Function to run in a separate thread
void sayHello() {
    cout << "Hello from thread!" << endl;
}

int main() {
    thread t(sayHello);   // create and start thread

    cout << "Hello from main!" << endl;

    t.join();   // wait for thread to finish

    return 0;
}
```

**Possible Output:**
```
Hello from main!
Hello from thread!
```

> The order may vary — threads run **concurrently**.

### Compile with threading support:
```bash
g++ -std=c++17 -pthread program.cpp -o program
```

---

## 2. `join()` vs `detach()`

| Method | Description |
|--------|-------------|
| `join()` | **Wait** for the thread to finish before continuing |
| `detach()` | Let the thread run **independently** (fire and forget) |

```cpp
#include <iostream>
#include <thread>
#include <chrono>
using namespace std;

void task(string name) {
    for (int i = 0; i < 3; i++) {
        cout << name << ": step " << i + 1 << endl;
        this_thread::sleep_for(chrono::milliseconds(500));
    }
}

int main() {
    thread t1(task, "Thread-1");
    thread t2(task, "Thread-2");

    t1.join();   // wait for t1 to finish
    t2.join();   // wait for t2 to finish

    cout << "Both threads finished!" << endl;
    return 0;
}
```

> **Important:** You MUST call either `join()` or `detach()` before the thread object is destroyed. Otherwise the program crashes!

---

## 3. Passing Arguments to Threads

```cpp
#include <iostream>
#include <thread>
using namespace std;

void printSum(int a, int b) {
    cout << "Sum: " << a + b << endl;
}

void modifyValue(int &x) {
    x = 100;
}

int main() {
    // Pass by value
    thread t1(printSum, 10, 20);
    t1.join();   // Sum: 30

    // Pass by reference — must use ref()
    int num = 5;
    thread t2(modifyValue, ref(num));
    t2.join();
    cout << "num = " << num << endl;   // 100

    return 0;
}
```

> Use `std::ref()` to pass by reference to threads.

---

## 4. Lambda with Threads

```cpp
#include <iostream>
#include <thread>
using namespace std;

int main() {
    int value = 42;

    thread t([&value]() {
        cout << "Value: " << value << endl;
        value = 100;
    });

    t.join();
    cout << "After thread: " << value << endl;   // 100

    return 0;
}
```

---

## 5. The Race Condition Problem

When multiple threads access **shared data** simultaneously, results can be unpredictable.

```cpp
#include <iostream>
#include <thread>
using namespace std;

int counter = 0;

void increment() {
    for (int i = 0; i < 100000; i++) {
        counter++;   // ❌ Not thread-safe!
    }
}

int main() {
    thread t1(increment);
    thread t2(increment);

    t1.join();
    t2.join();

    // Expected: 200000
    // Actual: some random number less than 200000!
    cout << "Counter: " << counter << endl;

    return 0;
}
```

### Why This Happens

`counter++` is not a single operation — it's three steps:
1. Read the current value
2. Add 1
3. Write the new value

Two threads can read the **same value** before either writes, causing lost updates.

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant M as counter (shared)
    participant T2 as Thread 2
    
    M->>M: counter = 0
    T1->>M: Read (0)
    T2->>M: Read (0)
    T1->>M: Write (1)
    T2->>M: Write (1)
    Note over M: Expected 2, got 1!
```

---

## 6. `mutex` — Mutual Exclusion (Fix Race Conditions)

A **mutex** ensures only **one thread** can access shared data at a time.

```cpp
#include <iostream>
#include <thread>
#include <mutex>
using namespace std;

int counter = 0;
mutex mtx;   // create a mutex

void increment() {
    for (int i = 0; i < 100000; i++) {
        mtx.lock();      // lock — only one thread can enter
        counter++;
        mtx.unlock();    // unlock — let other threads in
    }
}

int main() {
    thread t1(increment);
    thread t2(increment);

    t1.join();
    t2.join();

    cout << "Counter: " << counter << endl;   // 200000 ✅

    return 0;
}
```

---

## 7. `lock_guard` — Automatic Lock Management

`lock_guard` automatically locks on creation and unlocks when destroyed (RAII). Prevents forgetting to unlock.

```cpp
#include <iostream>
#include <thread>
#include <mutex>
using namespace std;

int counter = 0;
mutex mtx;

void increment() {
    for (int i = 0; i < 100000; i++) {
        lock_guard<mutex> guard(mtx);   // auto lock
        counter++;
        // auto unlock when guard goes out of scope
    }
}

int main() {
    thread t1(increment);
    thread t2(increment);
    t1.join();
    t2.join();

    cout << "Counter: " << counter << endl;   // 200000

    return 0;
}
```

> **Always prefer `lock_guard`** (or `unique_lock`) over manual `lock()`/`unlock()`.

---

## 8. `unique_lock` — More Flexible Locking

Like `lock_guard` but allows manual unlock/re-lock and deferred locking.

```cpp
#include <mutex>
using namespace std;

mutex mtx;

void task() {
    unique_lock<mutex> lock(mtx);   // lock immediately

    // ... critical section ...

    lock.unlock();   // unlock early if needed

    // ... non-critical work ...

    lock.lock();     // re-lock if needed

    // auto unlock when destroyed
}
```

---

## 9. `atomic` — Lock-Free Thread Safety

For simple variables, use `atomic` instead of mutex — it's faster.

```cpp
#include <iostream>
#include <thread>
#include <atomic>
using namespace std;

atomic<int> counter(0);   // thread-safe integer

void increment() {
    for (int i = 0; i < 100000; i++) {
        counter++;   // atomic — thread-safe without mutex!
    }
}

int main() {
    thread t1(increment);
    thread t2(increment);
    t1.join();
    t2.join();

    cout << "Counter: " << counter << endl;   // 200000 ✅

    return 0;
}
```

---

## 10. `condition_variable` — Thread Communication

Let one thread **wait** for a signal from another thread.

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
using namespace std;

mutex mtx;
condition_variable cv;
bool ready = false;

void worker() {
    unique_lock<mutex> lock(mtx);
    cv.wait(lock, [] { return ready; });   // wait until ready is true
    cout << "Worker: received signal, starting work!" << endl;
}

int main() {
    thread t(worker);

    cout << "Main: preparing data..." << endl;
    this_thread::sleep_for(chrono::seconds(1));

    {
        lock_guard<mutex> lock(mtx);
        ready = true;
    }
    cv.notify_one();   // signal the worker thread

    t.join();
    return 0;
}
```

**Output:**
```
Main: preparing data...
Worker: received signal, starting work!
```

---

## 11. `async` and `future` — Easy Parallelism

`async` runs a function **asynchronously** and returns a `future` that holds the result.

```cpp
#include <iostream>
#include <future>
using namespace std;

int heavyComputation(int x) {
    // Simulate heavy work
    this_thread::sleep_for(chrono::seconds(2));
    return x * x;
}

int main() {
    // Start async task
    future<int> result = async(launch::async, heavyComputation, 10);

    cout << "Doing other work while computing..." << endl;

    // Get the result (waits if not ready yet)
    cout << "Result: " << result.get() << endl;   // 100

    return 0;
}
```

### Multiple Async Tasks

```cpp
auto f1 = async(launch::async, heavyComputation, 5);
auto f2 = async(launch::async, heavyComputation, 10);
auto f3 = async(launch::async, heavyComputation, 15);

// All run in parallel!
cout << f1.get() << endl;   // 25
cout << f2.get() << endl;   // 100
cout << f3.get() << endl;   // 225
```

---

## 12. Thread Safety Summary

```mermaid
flowchart TD
    A["Shared Data?"] -->|"No"| B["No protection needed"]
    A -->|"Yes"| C{"Simple variable?"}
    C -->|"Yes"| D["Use atomic"]
    C -->|"No"| E{"Need to wait\nfor signal?"}
    E -->|"No"| F["Use mutex + lock_guard"]
    E -->|"Yes"| G["Use condition_variable"]
```

---

## Deadlock Warning

**Deadlock** occurs when two threads wait for each other forever.

```
Thread 1: locks A, waiting for B
Thread 2: locks B, waiting for A
→ Both stuck forever!
```

### How to Avoid:
1. Always lock mutexes in the **same order**
2. Use `std::lock()` to lock multiple mutexes at once
3. Use `lock_guard` / `unique_lock` for automatic management
4. Avoid holding locks longer than necessary

---

## Summary

| Concept | Header | Purpose |
|---------|--------|---------|
| `thread` | `<thread>` | Create threads |
| `mutex` | `<mutex>` | Mutual exclusion |
| `lock_guard` | `<mutex>` | Automatic lock/unlock |
| `unique_lock` | `<mutex>` | Flexible locking |
| `atomic` | `<atomic>` | Lock-free thread safety |
| `condition_variable` | `<condition_variable>` | Thread signaling |
| `async` / `future` | `<future>` | Easy parallel tasks |
| `this_thread::sleep_for()` | `<thread>` | Pause current thread |

---

## Practice Exercises

1. Create **two threads** that print numbers 1-10 (one odd, one even) in order.
2. Write a multithreaded program that calculates the **sum of a large array** by splitting it across threads.
3. Create a **producer-consumer** problem using `mutex` and `condition_variable`.
4. Use `async` and `future` to download (simulate) 3 files in parallel and print when each is done.
5. Demonstrate a **deadlock** situation and then fix it.

---

[⬅️ Previous: Lambda & Modern C++](17_Lambda_and_Modern_CPP.md) | [Back to Index ⬅️](README.md)
