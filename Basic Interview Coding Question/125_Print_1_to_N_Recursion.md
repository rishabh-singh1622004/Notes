# 125 – Print 1 to N Using Recursion (No Loop)

## Problem

Print numbers from 1 to N without using any loop — only recursion.

**Example:**
```
Input: 5
Output: 1 2 3 4 5
```

---

## Logic

1. **Base case:** If `n == 0`, return (do nothing).
2. **Recursive case:** First call `print1ToN(n - 1)`, then print `n`.
   - This ensures smaller numbers are printed first (recursion unwinds from 1 upward).

### How it works:

```
print1ToN(5)
  → print1ToN(4)
    → print1ToN(3)
      → print1ToN(2)
        → print1ToN(1)
          → print1ToN(0) → return
          print 1
        print 2
      print 3
    print 4
  print 5

Output: 1 2 3 4 5
```

---

## Code

### C

```c
#include <stdio.h>

void print1ToN(int n) {
    if (n == 0)
        return;
    print1ToN(n - 1);
    printf("%d ", n);
}

int main() {
    int n;
    printf("Enter N: ");
    scanf("%d", &n);
    print1ToN(n);
    printf("\n");
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

void print1ToN(int n) {
    if (n == 0)
        return;
    print1ToN(n - 1);
    cout << n << " ";
}

int main() {
    int n;
    cout << "Enter N: ";
    cin >> n;
    print1ToN(n);
    cout << endl;
    return 0;
}
```

### Python

```python
def print_1_to_n(n):
    if n == 0:
        return
    print_1_to_n(n - 1)
    print(n, end=" ")

n = int(input("Enter N: "))
print_1_to_n(n)
print()
```

---

## Sample Output

```
Enter N: 5
1 2 3 4 5
```

---

## Bonus: Print N to 1

Simply swap the order — print first, then recurse:

```python
def print_n_to_1(n):
    if n == 0:
        return
    print(n, end=" ")
    print_n_to_1(n - 1)
```

```
Output: 5 4 3 2 1
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n) — n recursive calls |
| Space | O(n) — recursion stack depth |
