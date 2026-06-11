# 176 - Check Leap Year

## Problem

Given a year, check whether it is a leap year or not.

**Example:**
- Input: `2024`
- Output: `2024 is a Leap Year`

**Rules:**
- A year is a leap year if it is divisible by 4.
- But if it is divisible by 100, it is NOT a leap year.
- However, if it is also divisible by 400, it IS a leap year.

---

## Logic

1. If the year is divisible by 400 → Leap Year.
2. Else if divisible by 100 → Not a Leap Year.
3. Else if divisible by 4 → Leap Year.
4. Else → Not a Leap Year.

---

## Code

### C

```c
#include <stdio.h>

int isLeapYear(int year) {
    if (year % 400 == 0) return 1;
    if (year % 100 == 0) return 0;
    if (year % 4 == 0) return 1;
    return 0;
}

int main() {
    int year;
    printf("Enter a year: ");
    scanf("%d", &year);

    if (isLeapYear(year))
        printf("%d is a Leap Year\n", year);
    else
        printf("%d is Not a Leap Year\n", year);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

bool isLeapYear(int year) {
    if (year % 400 == 0) return true;
    if (year % 100 == 0) return false;
    if (year % 4 == 0) return true;
    return false;
}

int main() {
    int year;
    cout << "Enter a year: ";
    cin >> year;

    if (isLeapYear(year))
        cout << year << " is a Leap Year" << endl;
    else
        cout << year << " is Not a Leap Year" << endl;

    return 0;
}
```

### Python

```python
def is_leap_year(year):
    if year % 400 == 0:
        return True
    if year % 100 == 0:
        return False
    if year % 4 == 0:
        return True
    return False

year = int(input("Enter a year: "))
if is_leap_year(year):
    print(f"{year} is a Leap Year")
else:
    print(f"{year} is Not a Leap Year")
```

---

## Sample Output

```
Enter a year: 2024
2024 is a Leap Year

Enter a year: 1900
1900 is Not a Leap Year

Enter a year: 2000
2000 is a Leap Year
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](0-index.md)
