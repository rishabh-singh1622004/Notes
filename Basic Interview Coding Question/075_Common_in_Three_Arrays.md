# 075 - Find Common Elements in Three Arrays

## Problem

Find elements that are present in all three sorted arrays.

**Example:**
- Input: `[1, 5, 10, 20]`, `[5, 10, 15, 25]`, `[5, 10, 20, 30]`
- Output: `[5, 10]`

---

## Logic

### For Sorted Arrays (Three Pointer Approach)
1. Use three pointers `i, j, k` — one for each array.
2. If all three elements are equal → add to result, move all pointers forward.
3. Otherwise, move the pointer of the smallest element forward.

### For Unsorted Arrays
Use a hash map to count. If count is 3 → common element.

---

## Code

### C

```c
#include <stdio.h>

void findCommon(int a[], int b[], int c[], int n1, int n2, int n3) {
    int i = 0, j = 0, k = 0;

    printf("Common elements: ");
    while (i < n1 && j < n2 && k < n3) {
        if (a[i] == b[j] && b[j] == c[k]) {
            printf("%d ", a[i]);
            i++; j++; k++;
        } else if (a[i] < b[j]) {
            i++;
        } else if (b[j] < c[k]) {
            j++;
        } else {
            k++;
        }
    }
    printf("\n");
}

int main() {
    int a[] = {1, 5, 10, 20};
    int b[] = {5, 10, 15, 25};
    int c[] = {5, 10, 20, 30};

    findCommon(a, b, c, 4, 4, 4);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <vector>
using namespace std;

vector<int> findCommon(int a[], int b[], int c[], int n1, int n2, int n3) {
    vector<int> result;
    int i = 0, j = 0, k = 0;

    while (i < n1 && j < n2 && k < n3) {
        if (a[i] == b[j] && b[j] == c[k]) {
            result.push_back(a[i]);
            i++; j++; k++;
        } else if (a[i] < b[j]) {
            i++;
        } else if (b[j] < c[k]) {
            j++;
        } else {
            k++;
        }
    }
    return result;
}

int main() {
    int a[] = {1, 5, 10, 20};
    int b[] = {5, 10, 15, 25};
    int c[] = {5, 10, 20, 30};

    vector<int> common = findCommon(a, b, c, 4, 4, 4);

    cout << "Common elements: ";
    for (int val : common)
        cout << val << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def find_common(a, b, c):
    return sorted(set(a) & set(b) & set(c))

a = [1, 5, 10, 20]
b = [5, 10, 15, 25]
c = [5, 10, 20, 30]

print("Common elements:", find_common(a, b, c))
```

---

## Sample Output

```
Common elements: 5 10
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| Three Pointer (Sorted) | O(n1 + n2 + n3) | O(1) |
| Hash Set (Unsorted) | O(n1 + n2 + n3) | O(n1 + n2 + n3) |

---

[⬅ Back to Index](README.md)
