# 20 - Regular Expressions (Regex)

## What are Regular Expressions?

**Regular Expressions** (regex) are patterns used to **search, match, and manipulate text**. They are extremely powerful for text processing.

```python
import re

# Check if a string contains a phone number pattern
text = "Call me at 123-456-7890"
match = re.search(r"\d{3}-\d{3}-\d{4}", text)
if match:
    print(f"Found: {match.group()}")  # Found: 123-456-7890
```

---

## The `re` Module

Python's `re` module provides regex functions.

```python
import re
```

### Main Functions

| Function          | Description                                   | Returns             |
|-------------------|-----------------------------------------------|---------------------|
| `re.search()`     | Find **first** match anywhere in string       | Match object or None|
| `re.match()`      | Match at the **beginning** only               | Match object or None|
| `re.findall()`    | Find **all** matches                          | List of strings     |
| `re.finditer()`   | Find all matches as **iterator**              | Iterator of Match   |
| `re.sub()`        | **Replace** matches                           | New string          |
| `re.split()`      | **Split** string by pattern                   | List of strings     |
| `re.compile()`    | **Compile** pattern for reuse                 | Pattern object      |

---

## Basic Patterns

### Literal Characters

```python
import re

text = "Hello, World!"
print(re.search(r"World", text))   # <re.Match object; span=(7, 12), match='World'>
print(re.search(r"Python", text))  # None
```

### Special Characters (Metacharacters)

| Pattern | Meaning                        | Example Match           |
|---------|--------------------------------|-------------------------|
| `.`     | Any character (except newline) | `h.t` → "hat", "hot"   |
| `^`     | Start of string                | `^Hello` → "Hello..."  |
| `$`     | End of string                  | `end$` → "...end"      |
| `\d`    | Any digit (0-9)                | `\d\d` → "42"          |
| `\D`    | Any non-digit                  | `\D` → "a", "!"        |
| `\w`    | Word character (a-z, 0-9, _)  | `\w+` → "hello_123"    |
| `\W`    | Non-word character             | `\W` → " ", "!"        |
| `\s`    | Whitespace (space, tab, \n)    | `\s` → " ", "\t"       |
| `\S`    | Non-whitespace                 | `\S+` → "hello"        |
| `\b`    | Word boundary                  | `\bcat\b` → "cat"      |

```python
import re

text = "Order 42: Ship 3 items on 2026-06-11"

# \d — digits
print(re.findall(r"\d+", text))   # ['42', '3', '2026', '06', '11']

# \w — word characters
print(re.findall(r"\w+", text))   # ['Order', '42', 'Ship', '3', 'items', 'on', '2026', '06', '11']

# \s — whitespace
print(re.split(r"\s+", text))     # ['Order', '42:', 'Ship', '3', 'items', 'on', '2026-06-11']
```

---

## Quantifiers

Control **how many times** a pattern repeats.

| Quantifier | Meaning                  | Example                  |
|------------|--------------------------|--------------------------|
| `*`        | 0 or more                | `ab*c` → "ac", "abc", "abbc" |
| `+`        | 1 or more                | `ab+c` → "abc", "abbc"  |
| `?`        | 0 or 1 (optional)        | `colou?r` → "color", "colour" |
| `{n}`      | Exactly n times          | `\d{3}` → "123"         |
| `{n,}`     | n or more times          | `\d{2,}` → "12", "123"  |
| `{n,m}`    | Between n and m times    | `\d{2,4}` → "12", "1234"|

```python
import re

# Phone number patterns
text = "Call 123-456-7890 or 987-654-3210"
phones = re.findall(r"\d{3}-\d{3}-\d{4}", text)
print(phones)  # ['123-456-7890', '987-654-3210']

# Optional character
text = "color colour"
print(re.findall(r"colou?r", text))  # ['color', 'colour']

# One or more
text = "goood gooood god"
print(re.findall(r"go+d", text))  # ['goood', 'gooood', 'god']
```

---

## Character Classes

Match a **set of characters** using `[]`.

```python
import re

# [aeiou] — match any vowel
text = "Hello World"
vowels = re.findall(r"[aeiou]", text.lower())
print(vowels)  # ['e', 'o', 'o']

# [0-9] — same as \d
# [a-z] — lowercase letters
# [A-Z] — uppercase letters
# [a-zA-Z] — all letters
# [^abc] — NOT a, b, or c

text = "Python 3.12"
print(re.findall(r"[a-zA-Z]+", text))  # ['Python']
print(re.findall(r"[0-9.]+", text))    # ['3.12']
print(re.findall(r"[^a-zA-Z ]+", text))  # ['3.12']
```

---

## Groups and Capturing

Use `()` to capture parts of a match.

```python
import re

# Extract date parts
text = "Date: 2026-06-11"
match = re.search(r"(\d{4})-(\d{2})-(\d{2})", text)

if match:
    print(match.group())    # 2026-06-11 (full match)
    print(match.group(1))   # 2026 (year)
    print(match.group(2))   # 06   (month)
    print(match.group(3))   # 11   (day)
    print(match.groups())   # ('2026', '06', '11')
```

### Named Groups

```python
import re

text = "John is 25 years old"
match = re.search(r"(?P<name>\w+) is (?P<age>\d+)", text)

if match:
    print(match.group("name"))  # John
    print(match.group("age"))   # 25
```

### Non-Capturing Groups

```python
# (?:...) — group without capturing
text = "http://example.com https://google.com"
urls = re.findall(r"(?:https?://)\S+", text)
print(urls)  # ['http://example.com', 'https://google.com']
```

---

## Alternation (OR)

Use `|` for "or" pattern.

```python
import re

text = "I have a cat and a dog and a bird"
pets = re.findall(r"cat|dog|bird", text)
print(pets)  # ['cat', 'dog', 'bird']

# Match file extensions
files = "photo.jpg report.pdf image.png data.csv"
media = re.findall(r"\w+\.(?:jpg|png|gif)", files)
print(media)  # ['photo.jpg', 'image.png']
```

---

## Core `re` Functions in Detail

### `re.search()` — First Match

```python
import re

text = "My phone is 123-456-7890"
match = re.search(r"\d{3}-\d{3}-\d{4}", text)
if match:
    print(match.group())  # 123-456-7890
    print(match.start())  # 13 (start index)
    print(match.end())    # 25 (end index)
    print(match.span())   # (13, 25)
```

### `re.findall()` — All Matches

```python
text = "Emails: alice@gmail.com, bob@yahoo.com"
emails = re.findall(r"\w+@\w+\.\w+", text)
print(emails)  # ['alice@gmail.com', 'bob@yahoo.com']
```

### `re.sub()` — Search and Replace

```python
text = "My phone: 123-456-7890"
hidden = re.sub(r"\d", "*", text)
print(hidden)  # My phone: ***-***-****

# Replace with a function
def censor(match):
    return "*" * len(match.group())

text = "Passwords: secret123, admin456"
print(re.sub(r"\w+\d+", censor, text))
```

### `re.split()` — Split by Pattern

```python
text = "one, two;  three   four"
words = re.split(r"[,;\s]+", text)
print(words)  # ['one', 'two', 'three', 'four']
```

### `re.compile()` — Reusable Pattern

```python
email_pattern = re.compile(r"\w+@\w+\.\w+")

text1 = "Contact: alice@gmail.com"
text2 = "Send to bob@yahoo.com"

print(email_pattern.findall(text1))  # ['alice@gmail.com']
print(email_pattern.findall(text2))  # ['bob@yahoo.com']
```

---

## Flags

Modify how patterns are matched.

| Flag                | Shorthand | Meaning                      |
|---------------------|-----------|------------------------------|
| `re.IGNORECASE`     | `re.I`    | Case-insensitive matching    |
| `re.MULTILINE`      | `re.M`    | `^` and `$` match per line  |
| `re.DOTALL`         | `re.S`    | `.` matches newline too      |

```python
import re

# Case insensitive
print(re.findall(r"python", "Python PYTHON python", re.I))
# ['Python', 'PYTHON', 'python']

# Multiline
text = "Line 1\nLine 2\nLine 3"
print(re.findall(r"^Line \d", text, re.M))
# ['Line 1', 'Line 2', 'Line 3']
```

---

## Common Regex Patterns

```python
import re

# Email
email = r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}"

# Phone number (US)
phone = r"\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}"

# URL
url = r"https?://[^\s]+"

# IP Address
ip = r"\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b"

# Date (YYYY-MM-DD)
date = r"\d{4}-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12]\d|3[01])"

# Password (min 8 chars, 1 upper, 1 lower, 1 digit)
password = r"^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$"
```

---

## Practical Examples

### Validate Email

```python
import re

def is_valid_email(email):
    pattern = r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
    return bool(re.match(pattern, email))

print(is_valid_email("alice@gmail.com"))    # True
print(is_valid_email("invalid@"))           # False
print(is_valid_email("test@domain.co.uk"))  # True
```

### Extract All Numbers from Text

```python
text = "I bought 3 apples and 12 oranges for $5.99"
numbers = re.findall(r"\d+\.?\d*", text)
print(numbers)  # ['3', '12', '5.99']
```

### Clean Up Text

```python
text = "   Hello    World!   Extra    spaces!   "
clean = re.sub(r"\s+", " ", text).strip()
print(clean)  # "Hello World! Extra spaces!"
```

---

## Summary

| Concept          | Example                        | Description                    |
|------------------|--------------------------------|--------------------------------|
| `re.search()`    | `re.search(r"\d+", text)`     | Find first match               |
| `re.findall()`   | `re.findall(r"\d+", text)`    | Find all matches               |
| `re.sub()`       | `re.sub(r"\d", "*", text)`    | Replace matches                |
| `re.split()`     | `re.split(r"[,;]", text)`    | Split by pattern               |
| `.`              | Any character                  | `a.c` → "abc", "a1c"          |
| `\d`, `\w`, `\s` | Digit, word char, whitespace  | Character shortcuts            |
| `+`, `*`, `?`    | 1+, 0+, 0 or 1               | Quantifiers                    |
| `{n,m}`          | Between n and m               | Exact quantifier               |
| `[abc]`          | Character class               | Match a, b, or c               |
| `()`             | Capture group                  | Extract parts of match         |
| `\|`             | OR                            | `cat\|dog`                     |
| `^`, `$`         | Start, End of string          | Anchors                        |

---

**Previous:** [← 19 - Decorators](19_Decorators.md)
**Next:** [21 - Comprehensions and Advanced Collections →](21_Comprehensions_and_Collections.md)
