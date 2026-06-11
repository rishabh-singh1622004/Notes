# 101 – Floyd's Triangle

## Problem

Print Floyd's Triangle for `n` rows — a right-angled triangle of consecutive natural numbers starting from 1.

**Example (n = 5):**
```
1
2  3
4  5  6
7  8  9  10
11 12 13 14 15
```

---

## Logic

1. Maintain a counter starting at `1`.
2. Outer loop runs from `1` to `n` (rows).
3. Inner loop runs from `1` to `i` — prints the counter value and increments it.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;
    int num = 1;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("%d\t", num);
            num++;
        }
        printf("\n");
    }

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n = 5;
    int num = 1;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            cout << num << "\t";
            num++;
        }
        cout << endl;
    }

    return 0;
}
```

### Python

```python
n = 5
num = 1

for i in range(1, n + 1):
    for j in range(1, i + 1):
        print(num, end="\t")
        num += 1
    print()
```

---

## Sample Output

```
1	
2	3	
4	5	6	
7	8	9	10	
11	12	13	14	15	
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n²) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
