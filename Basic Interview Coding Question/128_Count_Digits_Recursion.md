# 128 – Count Digits Using Recursion

## Problem

Count the number of digits in a given number using recursion.

**Example:**
```
Input: 54321
Output: 5

Input: 7
Output: 1
```

---

## Logic

1. **Base case:** If `n == 0`, return `0`.
2. **Recursive case:** Return `1 + countDigits(n / 10)`.
   - Dividing by 10 removes the last digit, and we add 1 for each removed digit.

### How it works:

```
countDigits(54321)
= 1 + countDigits(5432)
= 1 + 1 + countDigits(543)
= 1 + 1 + 1 + countDigits(54)
= 1 + 1 + 1 + 1 + countDigits(5)
= 1 + 1 + 1 + 1 + 1 + countDigits(0)
= 1 + 1 + 1 + 1 + 1 + 0
= 5
```

---

## Code

### C

```c
#include <stdio.h>

int countDigits(int n) {
    if (n == 0)
        return 0;
    return 1 + countDigits(n / 10);
}

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    if (n == 0)
        printf("Number of digits = 1\n");
    else
        printf("Number of digits = %d\n", countDigits(n));

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int countDigits(int n) {
    if (n == 0)
        return 0;
    return 1 + countDigits(n / 10);
}

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    if (n == 0)
        cout << "Number of digits = 1" << endl;
    else
        cout << "Number of digits = " << countDigits(n) << endl;

    return 0;
}
```

### Python

```python
def count_digits(n):
    if n == 0:
        return 0
    return 1 + count_digits(n // 10)

n = int(input("Enter a number: "))

if n == 0:
    print("Number of digits = 1")
else:
    print(f"Number of digits = {count_digits(n)}")
```

---

## Sample Output

```
Enter a number: 54321
Number of digits = 5
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(d) — where d is the number of digits (i.e., O(log n)) |
| Space | O(d) — recursion stack depth |
