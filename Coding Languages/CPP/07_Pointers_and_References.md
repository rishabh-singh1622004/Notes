# Chapter 07 — Pointers & References

## What is a Pointer?

A **pointer** is a variable that stores the **memory address** of another variable. Instead of holding a value like `5` or `'A'`, it holds an address like `0x7ffc3a`.

```mermaid
flowchart LR
    subgraph Memory
        A["Variable: age\nValue: 25\nAddress: 0x1000"]
        B["Pointer: ptr\nValue: 0x1000\nAddress: 0x2000"]
    end
    B -->|"points to"| A
```

---

## Why Use Pointers?

- **Efficient memory access** — work with data directly in memory
- **Dynamic memory allocation** — create memory at runtime (`new`, `delete`)
- **Pass by reference** — modify variables in functions without copying
- **Data structures** — linked lists, trees, graphs all rely on pointers

---

## 1. Declaring and Using Pointers

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 25;

    int *ptr = &age;   // ptr stores the ADDRESS of age

    cout << "Value of age:    " << age << endl;      // 25
    cout << "Address of age:  " << &age << endl;     // 0x... (some address)
    cout << "Value of ptr:    " << ptr << endl;      // same address as above
    cout << "Value at ptr:    " << *ptr << endl;     // 25 (dereferencing)

    return 0;
}
```

### Key Symbols

| Symbol | Name | Meaning |
|--------|------|---------|
| `*` | Dereference / Declaration | In declaration: "this is a pointer". In use: "value at this address" |
| `&` | Address-of | "Give me the memory address of this variable" |

---

## 2. Modifying Values Through Pointers

```cpp
#include <iostream>
using namespace std;

int main() {
    int num = 10;
    int *ptr = &num;

    cout << "Before: " << num << endl;   // 10

    *ptr = 50;   // change the value at the address

    cout << "After:  " << num << endl;   // 50

    return 0;
}
```

> Changing `*ptr` changes `num` because they point to the **same memory location**.

---

## 3. Pointer Arithmetic

Pointers can be incremented/decremented to move through memory.

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int *ptr = arr;   // points to first element

    cout << *ptr << endl;       // 10
    cout << *(ptr + 1) << endl; // 20
    cout << *(ptr + 2) << endl; // 30

    ptr++;   // move to next element
    cout << *ptr << endl;       // 20

    return 0;
}
```

```mermaid
flowchart LR
    subgraph "Array in Memory"
        A["arr[0]\n10"] --- B["arr[1]\n20"] --- C["arr[2]\n30"] --- D["arr[3]\n40"] --- E["arr[4]\n50"]
    end
    P["ptr"] -->|"ptr"| A
    P2["ptr+1"] -->|"ptr+1"| B
    P3["ptr+2"] -->|"ptr+2"| C
```

> When you add 1 to an `int*`, it moves **4 bytes** (the size of an int), not 1 byte.

---

## 4. Null Pointer

A pointer that **doesn't point to anything**. Always initialize pointers!

```cpp
#include <iostream>
using namespace std;

int main() {
    int *ptr = nullptr;   // C++11 way (recommended)
    // int *ptr = NULL;   // C way (also works)

    if (ptr == nullptr) {
        cout << "Pointer is null — not pointing to anything" << endl;
    }

    // DANGER: dereferencing a null pointer crashes the program!
    // cout << *ptr;  // ❌ CRASH — undefined behavior

    return 0;
}
```

> **Rule:** Always check if a pointer is `nullptr` before using it.

---

## 5. Pointers and Arrays

An array name is essentially a **pointer to its first element**.

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {10, 20, 30};

    // These are equivalent:
    cout << arr[0] << endl;     // 10
    cout << *arr << endl;       // 10

    cout << arr[1] << endl;     // 20
    cout << *(arr + 1) << endl; // 20

    cout << arr[2] << endl;     // 30
    cout << *(arr + 2) << endl; // 30

    return 0;
}
```

| Array Notation | Pointer Notation | Result |
|---------------|-----------------|--------|
| `arr[0]` | `*arr` | First element |
| `arr[1]` | `*(arr + 1)` | Second element |
| `arr[i]` | `*(arr + i)` | i-th element |

---

## 6. Pointers to Pointers (Double Pointers)

A pointer that stores the address of **another pointer**.

```cpp
#include <iostream>
using namespace std;

int main() {
    int value = 42;
    int *ptr = &value;
    int **pptr = &ptr;    // pointer to pointer

    cout << "value:   " << value << endl;    // 42
    cout << "*ptr:    " << *ptr << endl;     // 42
    cout << "**pptr:  " << **pptr << endl;   // 42

    return 0;
}
```

```mermaid
flowchart LR
    A["value\n42"] 
    B["ptr\n→ address of value"]
    C["pptr\n→ address of ptr"]
    C -->|"*pptr"| B -->|"*ptr"| A
```

---

## 7. Dynamic Memory Allocation (`new` and `delete`)

Allocate memory **at runtime** on the **heap**.

```cpp
#include <iostream>
using namespace std;

int main() {
    // Allocate a single integer on the heap
    int *ptr = new int;
    *ptr = 42;
    cout << *ptr << endl;   // 42
    delete ptr;              // free the memory

    // Allocate an array on the heap
    int size = 5;
    int *arr = new int[size];

    for (int i = 0; i < size; i++) {
        arr[i] = (i + 1) * 10;
    }

    for (int i = 0; i < size; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;   // 10 20 30 40 50

    delete[] arr;   // free array memory (use delete[] for arrays!)

    return 0;
}
```

| Action | Syntax |
|--------|--------|
| Allocate single variable | `int *p = new int;` |
| Allocate with value | `int *p = new int(42);` |
| Allocate array | `int *p = new int[size];` |
| Free single variable | `delete p;` |
| Free array | `delete[] p;` |

> **Important:** Always `delete` what you `new`. Forgetting causes **memory leaks**.

---

## 8. What is a Reference?

A **reference** is an **alias** (another name) for an existing variable. Unlike a pointer, a reference:
- Cannot be null
- Cannot be reassigned to refer to a different variable
- Does not need `*` to access the value

```cpp
#include <iostream>
using namespace std;

int main() {
    int original = 100;
    int &ref = original;   // ref is an alias for original

    cout << "original: " << original << endl;   // 100
    cout << "ref:      " << ref << endl;         // 100

    ref = 200;   // modifying ref modifies original
    cout << "original: " << original << endl;   // 200

    return 0;
}
```

---

## 9. Pointer vs Reference

| Feature | Pointer | Reference |
|---------|---------|-----------|
| Declaration | `int *ptr = &x;` | `int &ref = x;` |
| Can be null? | Yes | No |
| Can be reassigned? | Yes | No |
| Access value | `*ptr` | `ref` (directly) |
| Has own address? | Yes | No (shares address) |
| Can point to nothing? | Yes (`nullptr`) | No (must be initialized) |

```mermaid
flowchart LR
    subgraph Pointer
        A1["ptr"] -->|"stores address"| B1["x = 10"]
    end
    subgraph Reference
        A2["ref"] ---|"IS the same as"| B2["x = 10"]
    end
```

---

## 10. Passing Pointers to Functions

```cpp
#include <iostream>
using namespace std;

void doubleValue(int *ptr) {
    *ptr = *ptr * 2;
}

void swapValues(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    int num = 10;
    doubleValue(&num);
    cout << "Doubled: " << num << endl;   // 20

    int x = 5, y = 10;
    swapValues(&x, &y);
    cout << "x=" << x << ", y=" << y << endl;   // x=10, y=5

    return 0;
}
```

---

## 11. Function Returning a Pointer

```cpp
#include <iostream>
using namespace std;

int* createArray(int size) {
    int *arr = new int[size];
    for (int i = 0; i < size; i++) {
        arr[i] = i * 10;
    }
    return arr;
}

int main() {
    int *myArr = createArray(5);

    for (int i = 0; i < 5; i++) {
        cout << myArr[i] << " ";
    }
    cout << endl;   // 0 10 20 30 40

    delete[] myArr;   // Don't forget to free!
    return 0;
}
```

> **Warning:** Never return a pointer to a local variable — it's destroyed when the function ends!

```cpp
// ❌ BAD — dangling pointer
int* bad() {
    int x = 10;
    return &x;   // x is destroyed after function ends!
}
```

---

## 12. `const` with Pointers

| Syntax | Meaning |
|--------|---------|
| `const int *ptr` | Value is constant (can't change `*ptr`) |
| `int *const ptr` | Pointer is constant (can't change `ptr`) |
| `const int *const ptr` | Both value and pointer are constant |

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 20;

    // 1. Pointer to constant — can't change value
    const int *ptr1 = &a;
    // *ptr1 = 50;  // ❌ ERROR
    ptr1 = &b;      // ✅ OK — can point to different address

    // 2. Constant pointer — can't change pointer
    int *const ptr2 = &a;
    *ptr2 = 50;     // ✅ OK — can change value
    // ptr2 = &b;   // ❌ ERROR — can't change pointer

    // 3. Constant pointer to constant — can't change either
    const int *const ptr3 = &a;
    // *ptr3 = 50;  // ❌ ERROR
    // ptr3 = &b;   // ❌ ERROR

    return 0;
}
```

### Easy Way to Remember

Read **right to left**:
- `const int *ptr` → ptr is a pointer to a **const int** → value is const
- `int *const ptr` → ptr is a **const pointer** to an int → pointer is const

---

## 13. `void` Pointer

A generic pointer that can point to **any data type**. You must cast it before dereferencing.

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 10;
    double y = 3.14;

    void *ptr;

    ptr = &x;
    cout << "int: " << *(static_cast<int*>(ptr)) << endl;     // 10

    ptr = &y;
    cout << "double: " << *(static_cast<double*>(ptr)) << endl; // 3.14

    return 0;
}
```

---

## Summary

```mermaid
flowchart TD
    A["Pointers & References"] --> B["Pointers"]
    A --> C["References"]
    B --> B1["Stores address"]
    B --> B2["Can be null"]
    B --> B3["Can be reassigned"]
    B --> B4["Used for dynamic memory"]
    C --> C1["Alias for variable"]
    C --> C2["Cannot be null"]
    C --> C3["Cannot be reassigned"]
    C --> C4["Cleaner syntax"]
```

---

## Practice Exercises

1. Write a program to **swap two numbers** using pointers.
2. Create a **dynamic array**, fill it with user input, and print the **reverse**.
3. Write a function that takes an **array and its size** via pointers and returns the sum.
4. Demonstrate the difference between **pointer to const** and **const pointer**.
5. Write a program to **copy one string to another** using pointers (without `strcpy`).

---

[⬅️ Previous: Arrays & Strings](06_Arrays_and_Strings.md) | [Next: OOP — Classes & Objects ➡️](08_OOP_Classes_and_Objects.md)
