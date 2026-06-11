# 041 - Print Multiplication Table

## Problem

Print the multiplication table of a given number.

**Example:**
- Input: `5`
- Output:
  ```
  5 x 1 = 5
  5 x 2 = 10
  ...
  5 x 10 = 50
  ```

---

## Logic

1. Take a number `n` as input.
2. Loop from 1 to 10.
3. Print `n × i` for each iteration.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    printf("Multiplication Table of %d:\n", n);
    for (int i = 1; i <= 10; i++) {
        printf("%d x %d = %d\n", n, i, n * i);
    }

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    cout << "Multiplication Table of " << n << ":" << endl;
    for (int i = 1; i <= 10; i++) {
        cout << n << " x " << i << " = " << n * i << endl;
    }

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

print(f"Multiplication Table of {n}:")
for i in range(1, 11):
    print(f"{n} x {i} = {n * i}")
```

---

## Sample Output

```
Enter a number: 5
Multiplication Table of 5:
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) — fixed 10 iterations | O(1) |

---

[⬅ Back to Index](README.md)
