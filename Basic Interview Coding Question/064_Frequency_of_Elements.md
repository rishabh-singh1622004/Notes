# 064 - Find Frequency of Each Element

## Problem

Find how many times each element appears in an array.

**Example:**
- Input: `[1, 2, 2, 3, 3, 3, 4]`
- Output: `1→1, 2→2, 3→3, 4→1`

---

## Logic

1. Use a frequency array (for small range) or a hash map.
2. Loop through the array and count each element.
3. Print elements with their counts.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int arr[] = {1, 2, 2, 3, 3, 3, 4};
    int n = sizeof(arr) / sizeof(arr[0]);
    int visited[7];

    for (int i = 0; i < n; i++)
        visited[i] = 0;

    printf("Element | Frequency\n");
    for (int i = 0; i < n; i++) {
        if (visited[i] == 1)
            continue;

        int count = 1;
        for (int j = i + 1; j < n; j++) {
            if (arr[i] == arr[j]) {
                count++;
                visited[j] = 1;
            }
        }
        printf("%7d | %d\n", arr[i], count);
    }

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    int arr[] = {1, 2, 2, 3, 3, 3, 4};
    int n = sizeof(arr) / sizeof(arr[0]);

    map<int, int> freq;
    for (int i = 0; i < n; i++)
        freq[arr[i]]++;

    cout << "Element | Frequency" << endl;
    for (auto &p : freq)
        cout << "  " << p.first << "     | " << p.second << endl;

    return 0;
}
```

### Python

```python
arr = [1, 2, 2, 3, 3, 3, 4]

freq = {}
for num in arr:
    freq[num] = freq.get(num, 0) + 1

print("Element | Frequency")
for key, val in freq.items():
    print(f"  {key}     | {val}")
```

---

## Sample Output

```
Element | Frequency
  1     | 1
  2     | 2
  3     | 3
  4     | 1
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| C (Brute Force) | O(n²) | O(n) |
| C++ / Python (HashMap) | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
