# Chapter 17 — Lambda & Modern C++ (C++11/14/17/20)

## What are Lambda Expressions?

A **lambda** is an **anonymous function** (a function without a name) that you can define right where you need it. Introduced in **C++11**.

```cpp
[capture](parameters) -> return_type {
    body
}
```

---

## 1. Basic Lambda

```cpp
#include <iostream>
using namespace std;

int main() {
    // Define and call a lambda
    auto greet = []() {
        cout << "Hello from a lambda!" << endl;
    };

    greet();   // Hello from a lambda!

    // Lambda with parameters
    auto add = [](int a, int b) {
        return a + b;
    };

    cout << add(3, 4) << endl;   // 7

    return 0;
}
```

---

## 2. Lambda Capture

Lambdas can **capture** (use) variables from the surrounding scope.

| Capture | Meaning |
|---------|---------|
| `[]` | Capture nothing |
| `[x]` | Capture `x` by **value** (copy) |
| `[&x]` | Capture `x` by **reference** |
| `[=]` | Capture **all** variables by value |
| `[&]` | Capture **all** variables by reference |
| `[=, &x]` | All by value, but `x` by reference |
| `[&, x]` | All by reference, but `x` by value |

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 10;
    int y = 20;

    // Capture by value (copy — can't modify x)
    auto byValue = [x]() {
        cout << "x = " << x << endl;
        // x = 50;  // ❌ Error — captured by value is const
    };

    // Capture by reference (can modify x)
    auto byRef = [&x]() {
        x = 50;
        cout << "x changed to " << x << endl;
    };

    // Capture all by value
    auto allByValue = [=]() {
        cout << x << " " << y << endl;
    };

    byValue();       // x = 10
    byRef();         // x changed to 50
    allByValue();    // 50 20

    return 0;
}
```

---

## 3. Lambda with `mutable`

By default, values captured by copy are `const`. Use `mutable` to modify them (the copy, not the original).

```cpp
int x = 10;

auto func = [x]() mutable {
    x = 100;   // modifies the local copy
    cout << "Inside: " << x << endl;   // 100
};

func();
cout << "Outside: " << x << endl;   // 10 (original unchanged)
```

---

## 4. Lambda with STL Algorithms

Lambdas shine when used with STL algorithms.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> nums = {5, 2, 8, 1, 9, 3};

    // Sort descending using lambda
    sort(nums.begin(), nums.end(), [](int a, int b) {
        return a > b;
    });
    // nums = {9, 8, 5, 3, 2, 1}

    // Print with for_each
    for_each(nums.begin(), nums.end(), [](int n) {
        cout << n << " ";
    });
    cout << endl;

    // Count elements greater than 4
    int count = count_if(nums.begin(), nums.end(), [](int n) {
        return n > 4;
    });
    cout << "Numbers > 4: " << count << endl;   // 3

    // Find first even number
    auto it = find_if(nums.begin(), nums.end(), [](int n) {
        return n % 2 == 0;
    });
    if (it != nums.end()) {
        cout << "First even: " << *it << endl;   // 8
    }

    return 0;
}
```

---

## 5. Generic Lambda (C++14)

Use `auto` for parameters — works with any type.

```cpp
auto print = [](auto value) {
    cout << value << endl;
};

print(42);         // int
print(3.14);       // double
print("Hello");    // string
```

---

## Modern C++ Features Overview

---

## 6. `auto` Type Deduction (C++11)

```cpp
auto x = 42;          // int
auto y = 3.14;        // double
auto name = "Alice";  // const char*
auto vec = vector<int>{1, 2, 3};

// With functions (C++14)
auto add(int a, int b) {
    return a + b;   // return type deduced
}
```

---

## 7. Range-Based `for` Loop (C++11)

```cpp
vector<int> nums = {1, 2, 3, 4, 5};

// By value (copy)
for (int n : nums) {
    cout << n << " ";
}

// By reference (no copy, can modify)
for (int &n : nums) {
    n *= 2;
}

// By const reference (no copy, read-only)
for (const auto &n : nums) {
    cout << n << " ";
}
```

---

## 8. `nullptr` (C++11)

Replaces `NULL` for null pointers.

```cpp
int *ptr = nullptr;   // C++11 way ✅
// int *ptr = NULL;   // Old C way
// int *ptr = 0;      // Even older way

if (ptr == nullptr) {
    cout << "Pointer is null" << endl;
}
```

> `nullptr` has type `nullptr_t` — it won't accidentally match `int` like `NULL` (which is just `0`).

---

## 9. Structured Bindings (C++17)

Unpack pairs, tuples, and structs into separate variables.

```cpp
#include <iostream>
#include <map>
#include <tuple>
using namespace std;

int main() {
    // With pair
    pair<string, int> student = {"Alice", 90};
    auto [name, score] = student;
    cout << name << ": " << score << endl;

    // With map iteration
    map<string, int> ages = {{"Alice", 25}, {"Bob", 30}};
    for (auto &[key, value] : ages) {
        cout << key << " → " << value << endl;
    }

    // With tuple
    tuple<string, int, double> data = {"Alice", 25, 3.8};
    auto [n, a, g] = data;
    cout << n << ", " << a << ", " << g << endl;

    return 0;
}
```

---

## 10. `std::optional` (C++17)

Represents a value that **might or might not exist** (instead of using special return values like `-1` or `nullptr`).

```cpp
#include <iostream>
#include <optional>
using namespace std;

optional<int> findIndex(vector<int> &v, int target) {
    for (int i = 0; i < v.size(); i++) {
        if (v[i] == target) return i;
    }
    return nullopt;   // no value
}

int main() {
    vector<int> nums = {10, 20, 30, 40};

    auto result = findIndex(nums, 30);

    if (result.has_value()) {
        cout << "Found at index: " << result.value() << endl;
    } else {
        cout << "Not found!" << endl;
    }

    // Or use value_or for a default
    cout << findIndex(nums, 99).value_or(-1) << endl;   // -1

    return 0;
}
```

---

## 11. `enum class` — Scoped Enums (C++11)

Safer enums that don't leak names into the surrounding scope.

```cpp
#include <iostream>
using namespace std;

// Old enum (unscoped) — names leak
// enum Color { RED, GREEN, BLUE };

// New enum class (scoped) — names are contained
enum class Color { RED, GREEN, BLUE };
enum class Size { SMALL, MEDIUM, LARGE };

int main() {
    Color c = Color::RED;

    if (c == Color::RED) {
        cout << "Color is Red" << endl;
    }

    // int x = Color::RED;   // ❌ No implicit conversion to int
    int x = static_cast<int>(Color::RED);   // ✅ Explicit cast

    return 0;
}
```

---

## 12. `constexpr` — Compile-Time Computation (C++11/14)

Force computations to happen at **compile time**.

```cpp
#include <iostream>
using namespace std;

constexpr int factorial(int n) {
    return (n <= 1) ? 1 : n * factorial(n - 1);
}

constexpr int square(int x) {
    return x * x;
}

int main() {
    constexpr int result = factorial(5);   // computed at compile time!
    cout << "5! = " << result << endl;     // 120

    // Can be used where constants are needed
    int arr[square(3)];   // array of size 9

    return 0;
}
```

---

## 13. Move Semantics & `std::move` (C++11)

Instead of **copying** large objects, **move** them — transfer ownership of resources.

```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

int main() {
    string s1 = "Hello, World!";
    cout << "s1: " << s1 << endl;

    string s2 = move(s1);   // MOVE, not copy
    cout << "s2: " << s2 << endl;
    cout << "s1 after move: " << s1 << endl;   // empty!

    // Useful with vectors
    vector<string> v;
    string large = "A very large string...";
    v.push_back(move(large));   // avoids copying

    return 0;
}
```

> After `move`, the original object is in a **valid but unspecified state** (usually empty).

---

## 14. `std::initializer_list` (C++11)

Allow functions/constructors to accept `{...}` syntax.

```cpp
#include <iostream>
#include <initializer_list>
using namespace std;

int sum(initializer_list<int> numbers) {
    int total = 0;
    for (int n : numbers) {
        total += n;
    }
    return total;
}

int main() {
    cout << sum({1, 2, 3, 4, 5}) << endl;   // 15
    cout << sum({10, 20}) << endl;            // 30
    return 0;
}
```

---

## 15. `std::any`, `std::variant` (C++17)

### `std::any` — Hold any type

```cpp
#include <iostream>
#include <any>
using namespace std;

int main() {
    any value = 42;
    cout << any_cast<int>(value) << endl;   // 42

    value = string("Hello");
    cout << any_cast<string>(value) << endl;   // Hello

    value = 3.14;
    cout << any_cast<double>(value) << endl;   // 3.14

    return 0;
}
```

### `std::variant` — Type-safe union

```cpp
#include <iostream>
#include <variant>
using namespace std;

int main() {
    variant<int, double, string> data;

    data = 42;
    cout << get<int>(data) << endl;   // 42

    data = "Hello";
    cout << get<string>(data) << endl;   // Hello

    // Check which type is active
    cout << "Index: " << data.index() << endl;   // 2 (string)

    return 0;
}
```

---

## C++ Standards Timeline

```mermaid
timeline
    title C++ Evolution
    1998 : C++98 - First standard
    2003 : C++03 - Bug fixes
    2011 : C++11 - Major update (auto, lambda, move, smart ptrs)
    2014 : C++14 - Refinements (generic lambdas)
    2017 : C++17 - structured bindings, optional, variant
    2020 : C++20 - Concepts, ranges, coroutines, modules
    2023 : C++23 - Latest standard
```

---

## Summary of Key Modern Features

| Feature | Version | Description |
|---------|---------|-------------|
| `auto` | C++11 | Automatic type deduction |
| `nullptr` | C++11 | Type-safe null pointer |
| Lambda | C++11 | Anonymous functions |
| `enum class` | C++11 | Scoped enumerations |
| Smart Pointers | C++11 | `unique_ptr`, `shared_ptr` |
| Move Semantics | C++11 | Transfer instead of copy |
| `constexpr` | C++11 | Compile-time computation |
| Generic Lambda | C++14 | `auto` in lambda params |
| Structured Bindings | C++17 | `auto [a, b] = pair` |
| `std::optional` | C++17 | Maybe-value type |
| `std::variant` | C++17 | Type-safe union |
| `std::any` | C++17 | Hold any type |

---

## Practice Exercises

1. Write a lambda that takes a vector and returns the **sum of all even numbers**.
2. Use `std::optional` to write a function that **divides two numbers** but returns `nullopt` for division by zero.
3. Create a `vector<variant<int, double, string>>` and print each element with its type.
4. Use structured bindings to iterate over a `map` and print key-value pairs.
5. Write a `constexpr` function to compute the **nth Fibonacci number** at compile time.

---

[⬅️ Previous: Preprocessor & Macros](16_Preprocessor_and_Macros.md) | [Next: Multithreading Basics ➡️](18_Multithreading_Basics.md)
