# 118 – Fibonacci Using Recursion

## Problem

Print the Fibonacci series up to `n` terms using recursion.

**Fibonacci:** Each number is the sum of the two preceding numbers.
`0, 1, 1, 2, 3, 5, 8, 13, 21, ...`

**Example:**
```
Input: 7
Output: 0 1 1 2 3 5 8
```

---

## Logic

1. **Base case:** If `n == 0`, return `0`. If `n == 1`, return `1`.
2. **Recursive case:** Return `fib(n-1) + fib(n-2)`.
3. Call the function for each term from `0` to `n-1` and print.

### How it works:

```
fib(5)
= fib(4) + fib(3)
= (fib(3) + fib(2)) + (fib(2) + fib(1))
= ((fib(2) + fib(1)) + (fib(1) + fib(0))) + ((fib(1) + fib(0)) + 1)
= ((1 + 1) + (1 + 0)) + ((1 + 0) + 1)
= 5
```

---

## Code

### C

```c
#include <stdio.h>

int fibonacci(int n) {
    if (n == 0) return 0;
    if (n == 1) return 1;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    int n;
    printf("Enter number of terms: ");
    scanf("%d", &n);

    printf("Fibonacci series: ");
    for (int i = 0; i < n; i++)
        printf("%d ", fibonacci(i));
    printf("\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int fibonacci(int n) {
    if (n == 0) return 0;
    if (n == 1) return 1;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    int n;
    cout << "Enter number of terms: ";
    cin >> n;

    cout << "Fibonacci series: ";
    for (int i = 0; i < n; i++)
        cout << fibonacci(i) << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def fibonacci(n):
    if n == 0:
        return 0
    if n == 1:
        return 1
    return fibonacci(n - 1) + fibonacci(n - 2)

n = int(input("Enter number of terms: "))
print("Fibonacci series:", end=" ")
for i in range(n):
    print(fibonacci(i), end=" ")
print()
```

---

## Sample Output

```
Enter number of terms: 7
Fibonacci series: 0 1 1 2 3 5 8
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(2^n) — each call branches into two |
| Space | O(n) — max recursion stack depth |

> **Note:** This simple recursive approach has exponential time. For efficiency, use **memoization** or an **iterative** approach (see Problem 030).
