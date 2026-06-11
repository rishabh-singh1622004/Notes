# 030 - Fibonacci Series

## Problem

Print the Fibonacci series up to `n` terms.  
Fibonacci: each number is the sum of the two preceding ones.  
`0, 1, 1, 2, 3, 5, 8, 13, 21, ...`

**Example:**
- Input: `8`
- Output: `0 1 1 2 3 5 8 13`

---

## Logic

1. Start with `a = 0` and `b = 1`.
2. Print `a`.
3. Compute next = `a + b`.
4. Shift: `a = b`, `b = next`.
5. Repeat for `n` terms.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n;
    printf("Enter number of terms: ");
    scanf("%d", &n);

    int a = 0, b = 1;

    printf("Fibonacci Series: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", a);
        int next = a + b;
        a = b;
        b = next;
    }
    printf("\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter number of terms: ";
    cin >> n;

    int a = 0, b = 1;

    cout << "Fibonacci Series: ";
    for (int i = 0; i < n; i++) {
        cout << a << " ";
        int next = a + b;
        a = b;
        b = next;
    }
    cout << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter number of terms: "))

a, b = 0, 1

print("Fibonacci Series:", end=" ")
for _ in range(n):
    print(a, end=" ")
    a, b = b, a + b
print()
```

---

## Sample Output

```
Enter number of terms: 8
Fibonacci Series: 0 1 1 2 3 5 8 13
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
