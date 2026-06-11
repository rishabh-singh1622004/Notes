# 156 - Find First Non-Repeating Element in Array

## Problem

Find the first element in an array that occurs exactly once.

**Example:**
- Input: `[9, 4, 9, 6, 7, 4]`
- Output: `6`

---

## Logic

1. Use a hash map to count the frequency of each element.
2. Traverse the array again from left to right.
3. The first element with frequency `1` is the answer.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int firstNonRepeating(int arr[], int n) {
    int freq[100001];
    memset(freq, 0, sizeof(freq));

    for (int i = 0; i < n; i++)
        freq[arr[i]]++;

    for (int i = 0; i < n; i++) {
        if (freq[arr[i]] == 1)
            return arr[i];
    }
    return -1;
}

int main() {
    int arr[] = {9, 4, 9, 6, 7, 4};
    int n = sizeof(arr) / sizeof(arr[0]);

    int result = firstNonRepeating(arr, n);

    if (result != -1)
        printf("First non-repeating element: %d\n", result);
    else
        printf("No non-repeating element found\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int firstNonRepeating(int arr[], int n) {
    unordered_map<int, int> freq;

    for (int i = 0; i < n; i++)
        freq[arr[i]]++;

    for (int i = 0; i < n; i++) {
        if (freq[arr[i]] == 1)
            return arr[i];
    }
    return -1;
}

int main() {
    int arr[] = {9, 4, 9, 6, 7, 4};
    int n = sizeof(arr) / sizeof(arr[0]);

    int result = firstNonRepeating(arr, n);

    if (result != -1)
        cout << "First non-repeating element: " << result << endl;
    else
        cout << "No non-repeating element found" << endl;

    return 0;
}
```

### Python

```python
from collections import Counter

def first_non_repeating(arr):
    freq = Counter(arr)

    for num in arr:
        if freq[num] == 1:
            return num
    return -1

arr = [9, 4, 9, 6, 7, 4]

result = first_non_repeating(arr)
if result != -1:
    print(f"First non-repeating element: {result}")
else:
    print("No non-repeating element found")
```

---

## Sample Output

```
First non-repeating element: 6
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| Best Case | O(n) | O(n) |
| Worst Case | O(n) | O(n) |

> Two passes over the array — first to build frequency map, second to find the answer.

---

[⬅ Back to Index](0-index.md)
