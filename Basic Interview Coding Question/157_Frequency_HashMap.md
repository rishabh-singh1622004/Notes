# 157 - Count Frequency Using HashMap / Dictionary

## Problem

Count the frequency (number of occurrences) of each element in an array using a hash map.

**Example:**
- Input: `[1, 2, 2, 3, 3, 3]`
- Output: `1 → 1, 2 → 2, 3 → 3`

---

## Logic

1. Create an empty hash map.
2. Traverse the array.
3. For each element, increment its count in the hash map.
4. Print the hash map.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void countFrequency(int arr[], int n) {
    int visited[n];
    memset(visited, 0, sizeof(visited));

    for (int i = 0; i < n; i++) {
        if (visited[i])
            continue;

        int count = 1;
        for (int j = i + 1; j < n; j++) {
            if (arr[i] == arr[j]) {
                count++;
                visited[j] = 1;
            }
        }
        printf("%d → %d\n", arr[i], count);
    }
}

int main() {
    int arr[] = {1, 2, 2, 3, 3, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    countFrequency(arr, n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

void countFrequency(int arr[], int n) {
    unordered_map<int, int> freq;

    for (int i = 0; i < n; i++)
        freq[arr[i]]++;

    for (auto& pair : freq)
        cout << pair.first << " → " << pair.second << endl;
}

int main() {
    int arr[] = {1, 2, 2, 3, 3, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    countFrequency(arr, n);

    return 0;
}
```

### Python

```python
from collections import Counter

arr = [1, 2, 2, 3, 3, 3]

freq = Counter(arr)

for key, value in freq.items():
    print(f"{key} → {value}")
```

---

## Sample Output

```
1 → 1
2 → 2
3 → 3
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| C (Brute Force) | O(n²) | O(n) |
| C++ / Python (HashMap) | O(n) | O(n) |

> HashMap approach is optimal — single pass to build, single pass to print.

---

[⬅ Back to Index](0-index.md)
