# 071 - Find Pair with Given Sum (Two Sum)

## Problem

Find two numbers in an array that add up to a given target sum.

**Example:**
- Input: Array = `[2, 7, 11, 15]`, Target = `9`
- Output: `2 and 7`

---

## Logic

### Method 1: Brute Force
Check every pair `(i, j)` where `i < j`.

### Method 2: Hash Map (Efficient)
1. Traverse the array.
2. For each element, check if `target - element` exists in the hash map.
3. If yes → pair found.
4. If no → add current element to the hash map.

---

## Code

### C

```c
#include <stdio.h>

void twoSum(int arr[], int n, int target) {
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            if (arr[i] + arr[j] == target) {
                printf("Pair found: %d and %d\n", arr[i], arr[j]);
                return;
            }
        }
    }
    printf("No pair found\n");
}

int main() {
    int arr[] = {2, 7, 11, 15};
    int n = 4, target = 9;

    twoSum(arr, n, target);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

void twoSum(int arr[], int n, int target) {
    unordered_map<int, int> map;

    for (int i = 0; i < n; i++) {
        int complement = target - arr[i];
        if (map.find(complement) != map.end()) {
            cout << "Pair found: " << complement << " and " << arr[i] << endl;
            return;
        }
        map[arr[i]] = i;
    }
    cout << "No pair found" << endl;
}

int main() {
    int arr[] = {2, 7, 11, 15};
    int n = 4, target = 9;

    twoSum(arr, n, target);

    return 0;
}
```

### Python

```python
def two_sum(arr, target):
    seen = {}
    for num in arr:
        complement = target - num
        if complement in seen:
            return (complement, num)
        seen[num] = True
    return None

arr = [2, 7, 11, 15]
target = 9

result = two_sum(arr, target)
if result:
    print(f"Pair found: {result[0]} and {result[1]}")
else:
    print("No pair found")
```

---

## Sample Output

```
Pair found: 2 and 7
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| Brute Force | O(n²) | O(1) |
| Hash Map | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
