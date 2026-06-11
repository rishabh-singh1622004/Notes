# 190 - Find Day of the Week for a Given Date

## Problem

Given a date (day, month, year), find the day of the week.

**Example:**
- Input: `15 08 1947`
- Output: `Friday`

---

## Logic (Zeller's / Tomohiko Sakamoto's Algorithm)

**Tomohiko Sakamoto's Algorithm** is a simple method:
1. Uses a precomputed offset table for each month.
2. Adjusts year for January and February.
3. Computes: `(year + year/4 - year/100 + year/400 + table[month-1] + day) % 7`
4. Result: 0 = Sunday, 1 = Monday, ..., 6 = Saturday.

---

## Code

### C

```c
#include <stdio.h>

const char *dayOfWeek(int day, int month, int year) {
    const char *days[] = {"Sunday", "Monday", "Tuesday", "Wednesday",
                          "Thursday", "Friday", "Saturday"};
    int t[] = {0, 3, 2, 5, 0, 3, 5, 1, 4, 6, 2, 4};

    if (month < 3)
        year--;

    int index = (year + year / 4 - year / 100 + year / 400 + t[month - 1] + day) % 7;
    return days[index];
}

int main() {
    int day, month, year;
    printf("Enter date (DD MM YYYY): ");
    scanf("%d %d %d", &day, &month, &year);

    printf("Day: %s\n", dayOfWeek(day, month, year));
    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

string dayOfWeek(int day, int month, int year) {
    string days[] = {"Sunday", "Monday", "Tuesday", "Wednesday",
                     "Thursday", "Friday", "Saturday"};
    int t[] = {0, 3, 2, 5, 0, 3, 5, 1, 4, 6, 2, 4};

    if (month < 3)
        year--;

    int index = (year + year / 4 - year / 100 + year / 400 + t[month - 1] + day) % 7;
    return days[index];
}

int main() {
    int day, month, year;
    cout << "Enter date (DD MM YYYY): ";
    cin >> day >> month >> year;

    cout << "Day: " << dayOfWeek(day, month, year) << endl;
    return 0;
}
```

### Python

```python
import datetime

day = int(input("Enter day: "))
month = int(input("Enter month: "))
year = int(input("Enter year: "))

days = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
d = datetime.date(year, month, day)
print(f"Day: {days[d.weekday()]}")
```

**Python (Without Library — Sakamoto's Algorithm):**

```python
def day_of_week(day, month, year):
    days = ["Sunday", "Monday", "Tuesday", "Wednesday",
            "Thursday", "Friday", "Saturday"]
    t = [0, 3, 2, 5, 0, 3, 5, 1, 4, 6, 2, 4]

    if month < 3:
        year -= 1

    index = (year + year // 4 - year // 100 + year // 400 + t[month - 1] + day) % 7
    return days[index]

day = int(input("Enter day: "))
month = int(input("Enter month: "))
year = int(input("Enter year: "))
print(f"Day: {day_of_week(day, month, year)}")
```

---

## Sample Output

```
Enter date (DD MM YYYY): 15 08 1947
Day: Friday

Enter date (DD MM YYYY): 01 01 2000
Day: Saturday

Enter date (DD MM YYYY): 11 06 2026
Day: Thursday
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](0-index.md)
