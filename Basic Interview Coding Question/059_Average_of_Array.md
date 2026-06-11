# 059 - Average of Array Elements

## Problem

Find the average of all elements in an array.

**Example:**
- Input: `[10, 20, 30, 40, 50]`
- Output: `30.0`

---

## Logic

1. Find the sum of all elements.
2. Divide by the number of elements.
3. `Average = Sum / N`

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int n = sizeof(arr) / sizeof(arr[0]);
    int sum = 0;

    for (int i = 0; i < n; i++)
        sum += arr[i];

    float avg = (float)sum / n;
    printf("Average = %.2f\n", avg);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int n = sizeof(arr) / sizeof(arr[0]);
    int sum = 0;

    for (int i = 0; i < n; i++)
        sum += arr[i];

    float avg = (float)sum / n;
    cout << "Average = " << avg << endl;

    return 0;
}
```

### Python

```python
arr = [10, 20, 30, 40, 50]

avg = sum(arr) / len(arr)
print(f"Average = {avg}")
```

---

## Sample Output

```
Average = 30.00
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
