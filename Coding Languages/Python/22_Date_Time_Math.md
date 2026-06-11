# 22 - Date, Time, and Math

## Working with Dates and Times

Python's `datetime` module handles dates and times.

```python
from datetime import datetime, date, time, timedelta
```

---

## Getting Current Date and Time

```python
from datetime import datetime, date

# Current date and time
now = datetime.now()
print(now)  # 2026-06-11 14:30:45.123456

# Current date only
today = date.today()
print(today)  # 2026-06-11

# Access individual parts
print(now.year)      # 2026
print(now.month)     # 6
print(now.day)       # 11
print(now.hour)      # 14
print(now.minute)    # 30
print(now.second)    # 45
print(now.weekday()) # 3 (0=Monday, 6=Sunday)
```

---

## Creating Dates and Times

```python
from datetime import datetime, date, time

# Create a specific date
birthday = date(2000, 5, 15)
print(birthday)  # 2000-05-15

# Create a specific time
alarm = time(7, 30, 0)
print(alarm)  # 07:30:00

# Create datetime
event = datetime(2026, 12, 25, 10, 0, 0)
print(event)  # 2026-12-25 10:00:00
```

---

## Formatting Dates (`strftime`)

Convert a date to a **formatted string**.

```python
from datetime import datetime

now = datetime.now()

print(now.strftime("%d/%m/%Y"))       # 11/06/2026
print(now.strftime("%B %d, %Y"))      # June 11, 2026
print(now.strftime("%I:%M %p"))       # 02:30 PM
print(now.strftime("%A, %B %d"))      # Thursday, June 11
print(now.strftime("%Y-%m-%d %H:%M")) # 2026-06-11 14:30
```

### Common Format Codes

| Code | Meaning          | Example      |
|------|------------------|--------------|
| `%Y` | Year (4-digit)  | 2026         |
| `%y` | Year (2-digit)  | 26           |
| `%m` | Month (01-12)   | 06           |
| `%B` | Month name      | June         |
| `%b` | Month short     | Jun          |
| `%d` | Day (01-31)     | 11           |
| `%A` | Weekday name    | Thursday     |
| `%a` | Weekday short   | Thu          |
| `%H` | Hour (24h)      | 14           |
| `%I` | Hour (12h)      | 02           |
| `%M` | Minute          | 30           |
| `%S` | Second          | 45           |
| `%p` | AM/PM           | PM           |

---

## Parsing Strings to Dates (`strptime`)

Convert a **string to a date**.

```python
from datetime import datetime

date_str = "25-12-2026"
date_obj = datetime.strptime(date_str, "%d-%m-%Y")
print(date_obj)  # 2026-12-25 00:00:00

date_str2 = "June 11, 2026"
date_obj2 = datetime.strptime(date_str2, "%B %d, %Y")
print(date_obj2)  # 2026-06-11 00:00:00
```

> **Remember:** `strftime` = string **f**rom time, `strptime` = string **p**arse time

---

## Date Arithmetic with `timedelta`

```python
from datetime import datetime, timedelta

now = datetime.now()

# Add days
tomorrow = now + timedelta(days=1)
next_week = now + timedelta(weeks=1)
print(f"Tomorrow: {tomorrow.strftime('%Y-%m-%d')}")
print(f"Next week: {next_week.strftime('%Y-%m-%d')}")

# Subtract days
yesterday = now - timedelta(days=1)
print(f"Yesterday: {yesterday.strftime('%Y-%m-%d')}")

# Add hours, minutes
later = now + timedelta(hours=3, minutes=30)
print(f"3.5 hours later: {later.strftime('%H:%M')}")

# Difference between dates
birthday = datetime(2000, 5, 15)
age_days = (now - birthday).days
print(f"You are {age_days} days old")
print(f"That's about {age_days // 365} years")
```

### Comparing Dates

```python
from datetime import date

d1 = date(2026, 6, 11)
d2 = date(2026, 12, 25)

print(d1 < d2)   # True
print(d1 == d2)   # False
print(d2 - d1)    # 197 days, 0:00:00
```

---

## Working with Timestamps

```python
import time
from datetime import datetime

# Current timestamp (seconds since Jan 1, 1970)
timestamp = time.time()
print(timestamp)  # 1781366400.123

# Timestamp → datetime
dt = datetime.fromtimestamp(timestamp)
print(dt)

# datetime → timestamp
ts = datetime(2026, 6, 11).timestamp()
print(ts)
```

---

## The `math` Module

```python
import math
```

### Constants

```python
print(math.pi)    # 3.141592653589793
print(math.e)     # 2.718281828459045
print(math.inf)   # inf (infinity)
print(math.nan)   # nan (not a number)
```

### Basic Functions

```python
import math

# Rounding
print(math.ceil(3.1))    # 4  (round up)
print(math.floor(3.9))   # 3  (round down)
print(round(3.5))         # 4  (built-in round)
print(round(3.14159, 2))  # 3.14

# Absolute value
print(abs(-5))             # 5
print(math.fabs(-5.5))    # 5.5

# Power and roots
print(math.sqrt(144))     # 12.0
print(math.pow(2, 10))    # 1024.0
print(2 ** 10)             # 1024

# Logarithms
print(math.log(100, 10))  # 2.0  (log base 10)
print(math.log2(8))       # 3.0  (log base 2)
print(math.log10(1000))   # 3.0  (log base 10)
print(math.log(math.e))   # 1.0  (natural log)
```

### Trigonometric Functions

```python
import math

angle = math.radians(45)  # convert degrees to radians

print(math.sin(angle))    # 0.7071... (sin 45°)
print(math.cos(angle))    # 0.7071... (cos 45°)
print(math.tan(angle))    # 1.0       (tan 45°)

# Convert radians to degrees
print(math.degrees(math.pi))  # 180.0
```

### Other Useful Functions

```python
import math

print(math.factorial(5))  # 120 (5!)
print(math.gcd(12, 18))   # 6   (greatest common divisor)
print(math.lcm(4, 6))     # 12  (least common multiple — Python 3.9+)
print(math.comb(5, 2))    # 10  (combinations: 5C2)
print(math.perm(5, 2))    # 20  (permutations: 5P2)
print(math.isnan(float("nan")))  # True
print(math.isinf(float("inf")))  # True
```

---

## The `random` Module

```python
import random
```

### Generating Random Numbers

```python
import random

# Random float between 0 and 1
print(random.random())            # 0.723...

# Random float in a range
print(random.uniform(1.0, 10.0))  # 7.234...

# Random integer in a range
print(random.randint(1, 100))     # 42

# Random integer in range (step)
print(random.randrange(0, 100, 5))  # 35 (multiple of 5)
```

### Random Selections

```python
import random

colors = ["red", "green", "blue", "yellow"]

# Pick one random item
print(random.choice(colors))   # green

# Pick multiple random items (with replacement)
print(random.choices(colors, k=3))  # ['red', 'red', 'blue']

# Pick multiple random items (without replacement)
print(random.sample(colors, k=2))   # ['blue', 'yellow']

# Shuffle a list in place
random.shuffle(colors)
print(colors)  # ['yellow', 'green', 'red', 'blue']
```

### Reproducible Randomness (Seed)

```python
import random

random.seed(42)          # set seed for reproducibility
print(random.randint(1, 100))  # always 82 with seed 42
print(random.randint(1, 100))  # always 15 with seed 42
```

---

## Practical Examples

### Days Until Birthday

```python
from datetime import date

birthday = date(2026, 12, 25)  # change to your birthday
today = date.today()
delta = birthday - today

if delta.days > 0:
    print(f"{delta.days} days until your birthday!")
elif delta.days == 0:
    print("Happy Birthday!")
else:
    print("Your birthday has passed this year.")
```

### Simple Stopwatch

```python
import time

input("Press Enter to start the stopwatch...")
start = time.time()

input("Press Enter to stop...")
end = time.time()

elapsed = end - start
print(f"Elapsed time: {elapsed:.2f} seconds")
```

### Random Password Generator

```python
import random
import string

def generate_password(length=12):
    chars = string.ascii_letters + string.digits + string.punctuation
    password = ''.join(random.choice(chars) for _ in range(length))
    return password

print(generate_password())     # e.g., "kP3!mN7@xQ2$"
print(generate_password(16))   # 16-char password
```

### Calculate Compound Interest

```python
import math

principal = 10000
rate = 0.08      # 8% annual rate
years = 5
n = 12           # compounded monthly

amount = principal * (1 + rate/n) ** (n * years)
interest = amount - principal

print(f"Principal: ${principal:,.2f}")
print(f"Amount after {years} years: ${amount:,.2f}")
print(f"Interest earned: ${interest:,.2f}")
```

---

## Summary

### datetime

| Operation          | Example                               | Description              |
|--------------------|---------------------------------------|--------------------------|
| Current time       | `datetime.now()`                      | Current date & time      |
| Current date       | `date.today()`                        | Today's date             |
| Format             | `dt.strftime("%Y-%m-%d")`            | Date → string            |
| Parse              | `datetime.strptime(s, fmt)`          | String → date            |
| Add time           | `dt + timedelta(days=7)`             | Date arithmetic          |
| Difference         | `d2 - d1`                            | Time between dates       |

### math

| Function           | Example                | Description              |
|--------------------|------------------------|--------------------------|
| `sqrt()`           | `math.sqrt(16)` → 4   | Square root              |
| `ceil() / floor()` | `math.ceil(3.1)` → 4  | Round up / down          |
| `factorial()`      | `math.factorial(5)` → 120 | n!                   |
| `gcd()`            | `math.gcd(12, 18)` → 6| Greatest common divisor  |
| `log()`            | `math.log(100, 10)` → 2 | Logarithm             |
| `sin/cos/tan()`    | `math.sin(angle)`      | Trigonometry             |

### random

| Function           | Example                      | Description              |
|--------------------|------------------------------|--------------------------|
| `random()`         | `random.random()`            | Float 0 to 1             |
| `randint(a, b)`    | `random.randint(1, 100)`     | Int in range             |
| `choice(seq)`      | `random.choice(list)`        | Pick one                 |
| `shuffle(list)`    | `random.shuffle(list)`       | Shuffle in place         |
| `sample(seq, k)`   | `random.sample(list, 3)`    | Pick k items             |

---

**Previous:** [← 21 - Comprehensions and Collections](21_Comprehensions_and_Collections.md)
**Next:** [23 - Virtual Environments and PIP →](23_Virtual_Environments_and_PIP.md)
