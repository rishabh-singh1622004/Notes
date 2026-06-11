# Chapter 15 — Memory Management

## How Memory Works in C++

When your program runs, it uses different areas of memory:

```mermaid
flowchart TD
    subgraph "Program Memory Layout"
        A["Code Segment\n(your compiled code)"]
        B["Data Segment\n(global & static variables)"]
        C["Stack\n(local variables, function calls)\nAutomatic — managed by compiler"]
        D["Heap\n(dynamic memory)\nManual — managed by YOU"]
    end
    A --- B --- C --- D
```

| Area | What's Stored | Managed By |
|------|--------------|------------|
| **Stack** | Local variables, function params | Compiler (automatic) |
| **Heap** | Dynamically allocated memory | Programmer (`new` / `delete`) |
| **Data Segment** | Global & static variables | Compiler |

---

## Stack vs Heap

| Feature | Stack | Heap |
|---------|-------|------|
| Speed | Very fast | Slower |
| Size | Limited (typically 1-8 MB) | Large (depends on system RAM) |
| Management | Automatic | Manual (or smart pointers) |
| Lifetime | Until function returns | Until you `delete` it |
| Fragmentation | No | Possible |

```mermaid
flowchart LR
    subgraph "Stack"
        A["int x = 5; ← auto-removed\nwhen function ends"]
    end
    subgraph "Heap"
        B["int *p = new int(5);\n← stays until you\ncall delete p"]
    end
```

---

## 1. Dynamic Memory — `new` and `delete`

```cpp
#include <iostream>
using namespace std;

int main() {
    // Allocate on heap
    int *ptr = new int(42);
    cout << *ptr << endl;   // 42

    // Free the memory
    delete ptr;
    ptr = nullptr;   // good practice — avoid dangling pointer

    // Allocate array on heap
    int *arr = new int[5]{10, 20, 30, 40, 50};
    for (int i = 0; i < 5; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;

    delete[] arr;   // use delete[] for arrays!
    arr = nullptr;

    return 0;
}
```

---

## 2. Memory Problems

### Memory Leak
You allocate memory but **never free it**. The memory stays occupied until the program ends.

```cpp
void leak() {
    int *p = new int(100);
    // oops, forgot to delete p!
    // every call to leak() wastes 4 bytes forever
}
```

### Dangling Pointer
A pointer that points to **already-freed memory**.

```cpp
int *p = new int(42);
delete p;
// p still holds the old address — it's dangling!
cout << *p;   // ❌ Undefined behavior — crash or garbage
```

**Fix:** Set pointer to `nullptr` after deleting.

### Double Delete
Deleting the same memory twice — causes a crash.

```cpp
int *p = new int(42);
delete p;
delete p;   // ❌ Double delete — undefined behavior!
```

### Buffer Overflow
Writing beyond the allocated memory.

```cpp
int *arr = new int[3];
arr[5] = 100;   // ❌ Writing outside bounds — corrupts memory!
delete[] arr;
```

---

## 3. Smart Pointers (C++11)

Smart pointers **automatically manage memory** — they delete the memory when it's no longer needed. This prevents memory leaks.

Include `<memory>` to use smart pointers.

```mermaid
flowchart TD
    A["Smart Pointers"] --> B["unique_ptr\nSingle owner"]
    A --> C["shared_ptr\nMultiple owners"]
    A --> D["weak_ptr\nNon-owning observer"]
```

---

## 4. `unique_ptr` — Single Ownership

Only **one** `unique_ptr` can own the object at a time. When it goes out of scope, memory is freed automatically.

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main() {
    // Create a unique_ptr
    unique_ptr<int> ptr = make_unique<int>(42);
    cout << *ptr << endl;   // 42

    // unique_ptr with array
    unique_ptr<int[]> arr = make_unique<int[]>(5);
    for (int i = 0; i < 5; i++) {
        arr[i] = (i + 1) * 10;
    }
    for (int i = 0; i < 5; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;   // 10 20 30 40 50

    // No need to delete! Automatically cleaned up.

    return 0;
}
```

### Transferring Ownership with `move`

```cpp
unique_ptr<int> p1 = make_unique<int>(100);

// unique_ptr<int> p2 = p1;   // ❌ ERROR — can't copy!
unique_ptr<int> p2 = move(p1); // ✅ Transfer ownership

// p1 is now nullptr
cout << *p2 << endl;   // 100
```

---

## 5. `shared_ptr` — Shared Ownership

Multiple `shared_ptr`s can point to the **same object**. The object is deleted when the **last** `shared_ptr` is destroyed.

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main() {
    shared_ptr<int> p1 = make_shared<int>(42);
    cout << "Value: " << *p1 << endl;
    cout << "Count: " << p1.use_count() << endl;   // 1

    {
        shared_ptr<int> p2 = p1;   // shared ownership
        cout << "Count: " << p1.use_count() << endl;   // 2
    }
    // p2 goes out of scope — count decreases

    cout << "Count: " << p1.use_count() << endl;   // 1
    // when p1 goes out of scope, memory is freed

    return 0;
}
```

```mermaid
flowchart LR
    A["p1"] -->|"owns"| C["int(42)\nref count: 2"]
    B["p2"] -->|"owns"| C
```

---

## 6. `weak_ptr` — Non-Owning Observer

A `weak_ptr` **observes** a `shared_ptr` without increasing the reference count. Useful to **break circular references**.

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main() {
    shared_ptr<int> sp = make_shared<int>(100);
    weak_ptr<int> wp = sp;   // observes sp

    cout << "Count: " << sp.use_count() << endl;   // 1 (weak_ptr doesn't count)

    // To use the value, lock() converts to shared_ptr
    if (auto locked = wp.lock()) {
        cout << "Value: " << *locked << endl;   // 100
    }

    sp.reset();   // free the memory

    if (wp.expired()) {
        cout << "Object has been deleted!" << endl;
    }

    return 0;
}
```

### Circular Reference Problem

```mermaid
flowchart LR
    A["Object A\nshared_ptr → B"] --> B["Object B\nshared_ptr → A"]
    B --> A
```

Both objects keep each other alive — **memory leak!** Fix: use `weak_ptr` for one of the references.

---

## 7. Smart Pointer Comparison

| Feature | `unique_ptr` | `shared_ptr` | `weak_ptr` |
|---------|-------------|-------------|-----------|
| Ownership | Single | Multiple | None |
| Copy | No | Yes | Yes |
| Move | Yes | Yes | Yes |
| Ref counting | No | Yes | No |
| Use case | Default choice | Shared resources | Break cycles |
| Overhead | Zero | Small (ref count) | Small |

---

## 8. Smart Pointers with Custom Classes

```cpp
#include <iostream>
#include <memory>
using namespace std;

class Player {
public:
    string name;

    Player(string n) : name(n) {
        cout << name << " created!" << endl;
    }

    ~Player() {
        cout << name << " destroyed!" << endl;
    }

    void greet() {
        cout << "Hi, I'm " << name << endl;
    }
};

int main() {
    {
        auto p = make_unique<Player>("Alice");
        p->greet();
    }
    // Alice is automatically destroyed here

    cout << "---" << endl;

    auto p1 = make_shared<Player>("Bob");
    {
        auto p2 = p1;   // shared
        p2->greet();
        cout << "Count: " << p1.use_count() << endl;  // 2
    }
    cout << "Count: " << p1.use_count() << endl;  // 1

    return 0;
}
```

**Output:**
```
Alice created!
Hi, I'm Alice
Alice destroyed!
---
Bob created!
Hi, I'm Bob
Count: 2
Count: 1
Bob destroyed!
```

---

## 9. When to Use What

```mermaid
flowchart TD
    A["Need dynamic memory?"] -->|"No"| B["Use stack variables"]
    A -->|"Yes"| C{"How many owners?"}
    C -->|"One"| D["unique_ptr ✅"]
    C -->|"Multiple"| E["shared_ptr"]
    C -->|"Observer only"| F["weak_ptr"]
```

### Rule of Thumb
1. **Prefer stack** variables when possible
2. If you need heap, use **`unique_ptr`** by default
3. Use **`shared_ptr`** only when ownership is truly shared
4. Use **`weak_ptr`** to break circular references
5. **Never use raw `new`/`delete`** in modern C++ (unless you have a specific reason)

---

## 10. RAII — Resource Acquisition Is Initialization

The C++ philosophy: **acquire resources in constructors, release in destructors**. Smart pointers are an example of RAII.

```cpp
class FileHandler {
    FILE *file;

public:
    FileHandler(const char *filename) {
        file = fopen(filename, "r");
        if (!file) throw runtime_error("Cannot open file");
    }

    ~FileHandler() {
        if (file) fclose(file);   // always cleaned up
    }
};
```

> Even if an exception occurs, the destructor runs and the file is closed. No leaks!

---

## Practice Exercises

1. Demonstrate a **memory leak** and then fix it with `delete`.
2. Rewrite the memory leak fix using **`unique_ptr`** instead of raw pointers.
3. Create a `shared_ptr` to a class and show the **reference count** changing.
4. Create two classes that reference each other — show the **circular reference problem** and fix it with `weak_ptr`.
5. Write a program that dynamically allocates an array of `Student` objects using `unique_ptr`.

---

[⬅️ Previous: STL](14_STL.md) | [Next: Preprocessor & Macros ➡️](16_Preprocessor_and_Macros.md)
