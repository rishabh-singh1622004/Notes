# Chapter 11 — Templates

## What are Templates?

Templates let you write **generic code** that works with **any data type**. Instead of writing separate functions for `int`, `double`, `string`, etc., you write it **once** using a template.

```mermaid
flowchart LR
    A["Template\nadd(T a, T b)"] --> B["add(int, int)"]
    A --> C["add(double, double)"]
    A --> D["add(string, string)"]
```

> **Think of it like:** A cookie cutter — one mold, many cookies of different flavors.

---

## 1. Function Templates

### Without Templates (Repetitive)

```cpp
int add(int a, int b) { return a + b; }
double add(double a, double b) { return a + b; }
// Need to write for every type!
```

### With Templates (One Function for All)

```cpp
#include <iostream>
using namespace std;

template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << add(3, 4) << endl;         // int → 7
    cout << add(3.5, 2.1) << endl;     // double → 5.6
    cout << add(string("Hello "), string("World")) << endl;  // string → Hello World

    return 0;
}
```

### Syntax

```cpp
template <typename T>   // or: template <class T>
T functionName(T param1, T param2) {
    // code
}
```

- `T` is a **placeholder** for any data type
- `typename` and `class` are interchangeable here
- The compiler **generates** the specific function when you call it

---

## 2. Multiple Template Parameters

```cpp
#include <iostream>
using namespace std;

template <typename T1, typename T2>
void display(T1 a, T2 b) {
    cout << "First: " << a << ", Second: " << b << endl;
}

int main() {
    display(42, "Hello");       // int, string
    display(3.14, 100);         // double, int
    display('A', true);         // char, bool

    return 0;
}
```

---

## 3. Function Template with Explicit Type

Sometimes you need to specify the type explicitly:

```cpp
#include <iostream>
using namespace std;

template <typename T>
T maxValue(T a, T b) {
    return (a > b) ? a : b;
}

int main() {
    cout << maxValue<int>(10, 20) << endl;         // 20
    cout << maxValue<double>(3.14, 2.71) << endl;   // 3.14
    cout << maxValue<char>('a', 'z') << endl;       // z

    return 0;
}
```

---

## 4. Class Templates

Templates can also be used with **classes**.

```cpp
#include <iostream>
using namespace std;

template <typename T>
class Box {
private:
    T value;

public:
    Box(T v) : value(v) {}

    T getValue() { return value; }

    void display() {
        cout << "Value: " << value << endl;
    }
};

int main() {
    Box<int> intBox(42);
    Box<double> doubleBox(3.14);
    Box<string> stringBox("Hello");

    intBox.display();      // Value: 42
    doubleBox.display();   // Value: 3.14
    stringBox.display();   // Value: Hello

    return 0;
}
```

---

## 5. Class Template with Multiple Parameters

```cpp
#include <iostream>
using namespace std;

template <typename K, typename V>
class Pair {
    K key;
    V value;

public:
    Pair(K k, V v) : key(k), value(v) {}

    void display() {
        cout << key << " : " << value << endl;
    }
};

int main() {
    Pair<string, int> age("Alice", 25);
    Pair<int, double> score(1, 98.5);

    age.display();     // Alice : 25
    score.display();   // 1 : 98.5

    return 0;
}
```

---

## 6. Non-Type Template Parameters

Templates can accept **constant values** (not just types).

```cpp
#include <iostream>
using namespace std;

template <typename T, int SIZE>
class Array {
    T arr[SIZE];

public:
    void set(int index, T value) {
        if (index >= 0 && index < SIZE) {
            arr[index] = value;
        }
    }

    T get(int index) {
        return arr[index];
    }

    int size() { return SIZE; }
};

int main() {
    Array<int, 5> numbers;
    for (int i = 0; i < numbers.size(); i++) {
        numbers.set(i, (i + 1) * 10);
    }

    for (int i = 0; i < numbers.size(); i++) {
        cout << numbers.get(i) << " ";
    }
    // Output: 10 20 30 40 50

    return 0;
}
```

---

## 7. Template Specialization

Provide a **custom implementation** for a specific type.

```cpp
#include <iostream>
using namespace std;

// General template
template <typename T>
void print(T value) {
    cout << "Value: " << value << endl;
}

// Specialization for bool
template <>
void print<bool>(bool value) {
    cout << "Boolean: " << (value ? "true" : "false") << endl;
}

int main() {
    print(42);        // Value: 42
    print(3.14);      // Value: 3.14
    print(true);      // Boolean: true  (uses specialization)
    print(false);     // Boolean: false (uses specialization)

    return 0;
}
```

---

## 8. Default Template Arguments

```cpp
#include <iostream>
using namespace std;

template <typename T = int, int SIZE = 10>
class Stack {
    T arr[SIZE];
    int top;

public:
    Stack() : top(-1) {}

    void push(T value) {
        if (top < SIZE - 1) {
            arr[++top] = value;
        } else {
            cout << "Stack overflow!" << endl;
        }
    }

    T pop() {
        if (top >= 0) {
            return arr[top--];
        }
        cout << "Stack underflow!" << endl;
        return T();
    }

    bool isEmpty() { return top == -1; }
};

int main() {
    Stack<> s1;               // uses defaults: int, size 10
    Stack<double, 5> s2;      // double, size 5

    s1.push(10);
    s1.push(20);
    cout << s1.pop() << endl;   // 20

    s2.push(3.14);
    cout << s2.pop() << endl;   // 3.14

    return 0;
}
```

---

## 9. Template with `static_assert` (C++11)

Add compile-time checks to your templates:

```cpp
#include <iostream>
#include <type_traits>
using namespace std;

template <typename T>
T divide(T a, T b) {
    static_assert(is_arithmetic<T>::value, "T must be a numeric type!");
    return a / b;
}

int main() {
    cout << divide(10, 3) << endl;       // 3
    cout << divide(10.0, 3.0) << endl;   // 3.33333

    // divide(string("a"), string("b"));  // ❌ Compile error: T must be numeric!

    return 0;
}
```

---

## 10. Variadic Templates (C++11)

Templates that accept a **variable number of arguments**.

```cpp
#include <iostream>
using namespace std;

// Base case
void print() {
    cout << endl;
}

// Recursive variadic template
template <typename T, typename... Args>
void print(T first, Args... rest) {
    cout << first << " ";
    print(rest...);   // recurse with remaining args
}

int main() {
    print(1, 2.5, "hello", 'A', true);
    // Output: 1 2.5 hello A 1

    return 0;
}
```

---

## How Templates Work Internally

```mermaid
flowchart TD
    A["You write:\ntemplate<typename T>\nT add(T a, T b)"] 
    B["You call:\nadd(3, 4)"]
    C["You call:\nadd(1.5, 2.5)"]
    D["Compiler generates:\nint add(int a, int b)"]
    E["Compiler generates:\ndouble add(double a, double b)"]
    A --> B
    A --> C
    B --> D
    C --> E
```

> Templates are a **compile-time** feature. The compiler generates a separate function/class for each type used. This is called **template instantiation**.

---

## Summary

| Feature | Description |
|---------|-------------|
| **Function Template** | One function for multiple types |
| **Class Template** | One class for multiple types |
| **Multiple Parameters** | `template <typename T1, typename T2>` |
| **Non-Type Parameters** | `template <typename T, int N>` |
| **Specialization** | Custom implementation for specific type |
| **Default Arguments** | `template <typename T = int>` |
| **Variadic Templates** | Variable number of template params |

---

## Practice Exercises

1. Write a **template function** `swap()` that swaps two values of any type.
2. Create a **template class `Stack`** with `push()`, `pop()`, and `peek()` methods.
3. Write a template function `findMax()` that finds the maximum element in an array of any type.
4. Create a template `Pair<K, V>` class and specialize `display()` for `Pair<string, int>`.
5. Write a variadic template function `sum()` that returns the sum of all arguments.

---

[⬅️ Previous: Abstraction & Encapsulation](10_Abstraction_and_Encapsulation.md) | [Next: Exception Handling ➡️](12_Exception_Handling.md)
