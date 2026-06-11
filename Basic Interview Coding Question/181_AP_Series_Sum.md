# 181 - Find the Sum of an AP Series

## Problem

Given the first term `a`, common difference `d`, and number of terms `n`, find the sum of the Arithmetic Progression (AP) series.

**Formula:**
- Nth term: `a + (n-1) * d`
- Sum: `n/2 * (2a + (n-1) * d)` or `n/2 * (first_term + last_term)`

**Example:**
- Input: `a = 1, d = 2, n = 5`
- Series: `1, 3, 5, 7, 9`
- Output: `Sum = 25`

---

## Logic

1. Use the direct formula: `Sum = n/2 * (2*a + (n-1)*d)`.
2. Optionally, print each term of the series.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int a, d, n;

    printf("Enter first term (a): ");
    scanf("%d", &a);
    printf("Enter common difference (d): ");
    scanf("%d", &d);
    printf("Enter number of terms (n): ");
    scanf("%d", &n);

    printf("AP Series: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", a + i * d);
    }

    double sum = (n / 2.0) * (2 * a + (n - 1) * d);
    printf("\nSum of AP = %.2f\n", sum);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int a, d, n;

    cout << "Enter first term (a): ";
    cin >> a;
    cout << "Enter common difference (d): ";
    cin >> d;
    cout << "Enter number of terms (n): ";
    cin >> n;

    cout << "AP Series: ";
    for (int i = 0; i < n; i++) {
        cout << a + i * d << " ";
    }

    double sum = (n / 2.0) * (2 * a + (n - 1) * d);
    cout << "\nSum of AP = " << sum << endl;

    return 0;
}
```

### Python

```python
a = int(input("Enter first term (a): "))
d = int(input("Enter common difference (d): "))
n = int(input("Enter number of terms (n): "))

series = [a + i * d for i in range(n)]
print("AP Series:", *series)

total = n / 2 * (2 * a + (n - 1) * d)
print(f"Sum of AP = {total}")
```

---

## Sample Output

```
Enter first term (a): 1
Enter common difference (d): 2
Enter number of terms (n): 5
AP Series: 1 3 5 7 9
Sum of AP = 25.00
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| Formula only | O(1) | O(1) |
| With printing series | O(n) | O(1) |

---

[⬅ Back to Index](0-index.md)
