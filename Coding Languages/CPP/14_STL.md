# Chapter 14 — STL (Standard Template Library)

## What is STL?

The **Standard Template Library (STL)** is a collection of ready-to-use **containers**, **algorithms**, and **iterators** that save you from writing common data structures and algorithms from scratch.

```mermaid
flowchart TD
    A["STL"] --> B["Containers\n(store data)"]
    A --> C["Algorithms\n(process data)"]
    A --> D["Iterators\n(access data)"]
    B --> B1["vector, list, deque"]
    B --> B2["set, map, unordered_map"]
    B --> B3["stack, queue, priority_queue"]
    C --> C1["sort, find, count"]
    C --> C2["reverse, min, max"]
    D --> D1["begin(), end()"]
    D --> D2["auto it = v.begin()"]
```

---

## 1. `vector` — Dynamic Array

The most commonly used container. Like an array that **grows automatically**.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    // Create a vector
    vector<int> nums;

    // Add elements
    nums.push_back(10);
    nums.push_back(20);
    nums.push_back(30);

    // Access elements
    cout << "First: " << nums[0] << endl;      // 10
    cout << "Size: " << nums.size() << endl;    // 3

    // Loop through
    for (int n : nums) {
        cout << n << " ";
    }
    cout << endl;   // 10 20 30

    // Remove last element
    nums.pop_back();
    cout << "After pop: " << nums.size() << endl;  // 2

    return 0;
}
```

### Useful `vector` Methods

| Method | Description |
|--------|-------------|
| `push_back(val)` | Add element at end |
| `pop_back()` | Remove last element |
| `size()` | Number of elements |
| `empty()` | Check if empty |
| `clear()` | Remove all elements |
| `at(i)` | Access element (with bounds check) |
| `front()` | First element |
| `back()` | Last element |
| `insert(pos, val)` | Insert at position |
| `erase(pos)` | Remove at position |

### Initialize Vector

```cpp
vector<int> v1 = {1, 2, 3, 4, 5};
vector<int> v2(5, 0);      // {0, 0, 0, 0, 0}
vector<int> v3(v1);         // copy of v1
vector<string> names = {"Alice", "Bob"};
```

---

## 2. Iterators

Iterators are like **pointers** that let you traverse containers.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> nums = {10, 20, 30, 40, 50};

    // Using iterator
    vector<int>::iterator it;
    for (it = nums.begin(); it != nums.end(); it++) {
        cout << *it << " ";
    }
    cout << endl;

    // Using auto (easier)
    for (auto it = nums.begin(); it != nums.end(); it++) {
        cout << *it << " ";
    }
    cout << endl;

    return 0;
}
```

```mermaid
flowchart LR
    A["begin()"] --> B["10"] --> C["20"] --> D["30"] --> E["40"] --> F["50"] --> G["end()"]
```

> `begin()` points to first element. `end()` points **past** the last element.

---

## 3. `pair` — Store Two Values

```cpp
#include <iostream>
using namespace std;

int main() {
    pair<string, int> student = {"Alice", 90};

    cout << student.first << ": " << student.second << endl;
    // Alice: 90

    // Make pair
    auto p = make_pair("Bob", 85);
    cout << p.first << ": " << p.second << endl;

    return 0;
}
```

---

## 4. `map` — Key-Value Pairs (Sorted)

Like a dictionary — each **key** maps to a **value**. Keys are sorted.

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    map<string, int> ages;

    // Insert
    ages["Alice"] = 25;
    ages["Bob"] = 30;
    ages["Charlie"] = 28;
    ages.insert({"David", 22});

    // Access
    cout << "Alice is " << ages["Alice"] << " years old" << endl;

    // Check if key exists
    if (ages.find("Bob") != ages.end()) {
        cout << "Bob found!" << endl;
    }

    // Loop through all pairs
    for (auto &p : ages) {
        cout << p.first << " → " << p.second << endl;
    }

    // Size
    cout << "Total: " << ages.size() << endl;

    return 0;
}
```

**Output:**
```
Alice is 25 years old
Bob found!
Alice → 25
Bob → 30
Charlie → 28
David → 22
Total: 4
```

---

## 5. `unordered_map` — Key-Value Pairs (Faster, Unsorted)

Same as `map` but uses **hash table** — faster (`O(1)` average) but not sorted.

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {
    unordered_map<string, int> scores;

    scores["Alice"] = 95;
    scores["Bob"] = 87;
    scores["Charlie"] = 92;

    for (auto &p : scores) {
        cout << p.first << ": " << p.second << endl;
    }

    // Count occurrences of a key
    cout << "Alice exists: " << scores.count("Alice") << endl;   // 1

    // Erase
    scores.erase("Bob");

    return 0;
}
```

| | `map` | `unordered_map` |
|--|-------|-----------------|
| Order | Sorted by key | No order |
| Speed | O(log n) | O(1) average |
| Underlying | Red-black tree | Hash table |

---

## 6. `set` — Unique Sorted Elements

Stores **unique** values in **sorted** order.

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int> nums;

    nums.insert(30);
    nums.insert(10);
    nums.insert(20);
    nums.insert(10);   // duplicate — ignored!

    for (int n : nums) {
        cout << n << " ";
    }
    cout << endl;   // 10 20 30 (sorted, no duplicate)

    // Check if element exists
    if (nums.count(20)) {
        cout << "20 is in the set" << endl;
    }

    nums.erase(20);
    cout << "Size: " << nums.size() << endl;   // 2

    return 0;
}
```

> Use `unordered_set` for **faster** operations without sorting.

---

## 7. `stack` — LIFO (Last In, First Out)

```mermaid
flowchart TD
    A["push(30)"] --> B["30\n20\n10"]
    B --> C["pop() → 30"]
    C --> D["20\n10"]
```

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<int> s;

    s.push(10);
    s.push(20);
    s.push(30);

    cout << "Top: " << s.top() << endl;   // 30
    cout << "Size: " << s.size() << endl; // 3

    s.pop();   // removes 30
    cout << "Top after pop: " << s.top() << endl;  // 20

    while (!s.empty()) {
        cout << s.top() << " ";
        s.pop();
    }
    // Output: 20 10

    return 0;
}
```

---

## 8. `queue` — FIFO (First In, First Out)

```mermaid
flowchart LR
    A["Back\n(push)"] --> B["30 | 20 | 10"] --> C["Front\n(pop)"]
```

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    queue<string> q;

    q.push("Alice");
    q.push("Bob");
    q.push("Charlie");

    cout << "Front: " << q.front() << endl;   // Alice
    cout << "Back: " << q.back() << endl;     // Charlie

    q.pop();   // removes Alice
    cout << "Front after pop: " << q.front() << endl;  // Bob

    return 0;
}
```

---

## 9. `priority_queue` — Max Heap

Elements are always ordered by priority (max first by default).

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    // Max heap (default)
    priority_queue<int> maxPQ;
    maxPQ.push(30);
    maxPQ.push(10);
    maxPQ.push(50);
    maxPQ.push(20);

    cout << "Max: " << maxPQ.top() << endl;   // 50
    maxPQ.pop();
    cout << "Next max: " << maxPQ.top() << endl;  // 30

    // Min heap
    priority_queue<int, vector<int>, greater<int>> minPQ;
    minPQ.push(30);
    minPQ.push(10);
    minPQ.push(50);

    cout << "Min: " << minPQ.top() << endl;   // 10

    return 0;
}
```

---

## 10. `deque` — Double-Ended Queue

Insert/remove from **both ends**.

```cpp
#include <iostream>
#include <deque>
using namespace std;

int main() {
    deque<int> dq;

    dq.push_back(10);
    dq.push_back(20);
    dq.push_front(5);

    for (int n : dq) cout << n << " ";
    cout << endl;   // 5 10 20

    dq.pop_front();
    dq.pop_back();

    cout << "Remaining: " << dq[0] << endl;   // 10

    return 0;
}
```

---

## 11. `list` — Doubly Linked List

```cpp
#include <iostream>
#include <list>
using namespace std;

int main() {
    list<int> lst = {10, 20, 30};

    lst.push_front(5);
    lst.push_back(40);

    for (int n : lst) cout << n << " ";
    cout << endl;   // 5 10 20 30 40

    lst.remove(20);   // remove by value

    for (int n : lst) cout << n << " ";
    cout << endl;   // 5 10 30 40

    return 0;
}
```

---

## 12. STL Algorithms (`<algorithm>`)

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> v = {5, 2, 8, 1, 9, 3};

    // Sort
    sort(v.begin(), v.end());
    // v = {1, 2, 3, 5, 8, 9}

    // Reverse
    reverse(v.begin(), v.end());
    // v = {9, 8, 5, 3, 2, 1}

    // Find
    auto it = find(v.begin(), v.end(), 5);
    if (it != v.end()) {
        cout << "Found 5 at index " << (it - v.begin()) << endl;
    }

    // Count
    vector<int> nums = {1, 2, 3, 2, 2, 4};
    cout << "Count of 2: " << count(nums.begin(), nums.end(), 2) << endl;   // 3

    // Min and Max
    cout << "Min: " << *min_element(v.begin(), v.end()) << endl;
    cout << "Max: " << *max_element(v.begin(), v.end()) << endl;

    // Accumulate (sum)
    // #include <numeric>
    // int sum = accumulate(v.begin(), v.end(), 0);

    return 0;
}
```

### Common Algorithms

| Algorithm | Description |
|-----------|-------------|
| `sort(begin, end)` | Sort ascending |
| `sort(begin, end, greater<int>())` | Sort descending |
| `reverse(begin, end)` | Reverse order |
| `find(begin, end, val)` | Find element |
| `count(begin, end, val)` | Count occurrences |
| `min_element(begin, end)` | Iterator to minimum |
| `max_element(begin, end)` | Iterator to maximum |
| `binary_search(begin, end, val)` | Check if exists (sorted) |
| `unique(begin, end)` | Remove consecutive duplicates |
| `next_permutation(begin, end)` | Next permutation |

---

## 13. Custom Sorting

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> v = {5, 2, 8, 1, 9};

    // Sort descending
    sort(v.begin(), v.end(), greater<int>());
    for (int n : v) cout << n << " ";
    cout << endl;   // 9 8 5 2 1

    // Custom comparator
    vector<string> names = {"Charlie", "Alice", "Bob"};
    sort(names.begin(), names.end(), [](string &a, string &b) {
        return a.length() < b.length();   // sort by length
    });

    for (string &s : names) cout << s << " ";
    cout << endl;   // Bob Alice Charlie

    return 0;
}
```

---

## Container Comparison

| Container | Order | Duplicates | Access | Use Case |
|-----------|-------|-----------|--------|----------|
| `vector` | Insertion | Yes | O(1) index | General purpose dynamic array |
| `list` | Insertion | Yes | O(n) | Frequent insert/delete in middle |
| `deque` | Insertion | Yes | O(1) index | Insert/delete at both ends |
| `set` | Sorted | No | O(log n) | Unique sorted elements |
| `map` | Sorted by key | No (keys) | O(log n) | Key-value lookup |
| `unordered_map` | None | No (keys) | O(1) avg | Fast key-value lookup |
| `stack` | LIFO | Yes | O(1) top | Undo, DFS |
| `queue` | FIFO | Yes | O(1) front | BFS, scheduling |
| `priority_queue` | By priority | Yes | O(1) top | Dijkstra, task scheduling |

---

## Practice Exercises

1. Use a `vector` to store 10 numbers and find the **second largest**.
2. Use a `map` to count the **frequency of each word** in a sentence.
3. Use a `stack` to check if a string of **parentheses is balanced** (e.g., `"(()())"` → valid).
4. Use a `set` to find all **unique elements** from two arrays.
5. Use `sort` with a custom comparator to sort a vector of **pairs by second value**.
6. Implement a **simple queue simulation** (like a line at a ticket counter) using `queue`.

---

[⬅️ Previous: File Handling](13_File_Handling.md) | [Next: Memory Management ➡️](15_Memory_Management.md)
