# 159 - Find Symmetric Pairs in Array

## Problem

Given an array of pairs, find all symmetric pairs. A pair `(a, b)` is symmetric with `(b, a)`.

**Example:**
- Input: `[(1, 2), (3, 4), (2, 1), (5, 6), (4, 3)]`
- Output: `(1, 2) and (2, 1)`, `(3, 4) and (4, 3)`

---

## Logic

1. Use a hash map where the key is the second element and the value is the first element of each pair.
2. For each pair `(a, b)`:
   - Check if key `a` exists in the map and its value equals `b` → symmetric pair found.
   - Otherwise, store `b → a` in the map.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void findSymmetricPairs(int pairs[][2], int n) {
    // Using a simple hash table with direct mapping
    int map[1001];
    int hasKey[1001];
    memset(hasKey, 0, sizeof(hasKey));

    for (int i = 0; i < n; i++) {
        int a = pairs[i][0];
        int b = pairs[i][1];

        if (hasKey[a] && map[a] == b) {
            printf("(%d, %d) and (%d, %d)\n", b, a, a, b);
        } else {
            map[b] = a;
            hasKey[b] = 1;
        }
    }
}

int main() {
    int pairs[][2] = {{1, 2}, {3, 4}, {2, 1}, {5, 6}, {4, 3}};
    int n = sizeof(pairs) / sizeof(pairs[0]);

    findSymmetricPairs(pairs, n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

void findSymmetricPairs(int pairs[][2], int n) {
    unordered_map<int, int> mp;

    for (int i = 0; i < n; i++) {
        int a = pairs[i][0];
        int b = pairs[i][1];

        if (mp.find(a) != mp.end() && mp[a] == b) {
            cout << "(" << b << ", " << a << ") and (" << a << ", " << b << ")" << endl;
        } else {
            mp[b] = a;
        }
    }
}

int main() {
    int pairs[][2] = {{1, 2}, {3, 4}, {2, 1}, {5, 6}, {4, 3}};
    int n = sizeof(pairs) / sizeof(pairs[0]);

    findSymmetricPairs(pairs, n);

    return 0;
}
```

### Python

```python
def find_symmetric_pairs(pairs):
    seen = {}

    for a, b in pairs:
        if a in seen and seen[a] == b:
            print(f"({b}, {a}) and ({a}, {b})")
        else:
            seen[b] = a

pairs = [(1, 2), (3, 4), (2, 1), (5, 6), (4, 3)]
find_symmetric_pairs(pairs)
```

---

## Sample Output

```
(1, 2) and (2, 1)
(3, 4) and (4, 3)
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| Best Case | O(n) | O(n) |
| Worst Case | O(n) | O(n) |

> Single-pass solution using a hash map — much better than the brute force O(n²) approach.

---

[⬅ Back to Index](0-index.md)
