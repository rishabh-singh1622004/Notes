# 177 - Simple Calculator (Using Switch Case)

## Problem

Create a simple calculator that performs basic arithmetic operations (+, -, *, /) based on user input.

**Example:**
- Input: `10 + 5`
- Output: `Result: 15`

---

## Logic

1. Take two numbers and an operator as input.
2. Use switch-case (or if-else in Python) to perform the corresponding operation.
3. Handle division by zero.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    double a, b, result;
    char op;

    printf("Enter expression (e.g. 10 + 5): ");
    scanf("%lf %c %lf", &a, &op, &b);

    switch (op) {
        case '+': result = a + b; break;
        case '-': result = a - b; break;
        case '*': result = a * b; break;
        case '/':
            if (b == 0) {
                printf("Error: Division by zero\n");
                return 1;
            }
            result = a / b;
            break;
        default:
            printf("Invalid operator\n");
            return 1;
    }

    printf("Result: %.2f\n", result);
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    double a, b, result;
    char op;

    cout << "Enter expression (e.g. 10 + 5): ";
    cin >> a >> op >> b;

    switch (op) {
        case '+': result = a + b; break;
        case '-': result = a - b; break;
        case '*': result = a * b; break;
        case '/':
            if (b == 0) {
                cout << "Error: Division by zero" << endl;
                return 1;
            }
            result = a / b;
            break;
        default:
            cout << "Invalid operator" << endl;
            return 1;
    }

    cout << "Result: " << result << endl;
    return 0;
}
```

### Python

```python
def calculator(a, op, b):
    if op == '+':
        return a + b
    elif op == '-':
        return a - b
    elif op == '*':
        return a * b
    elif op == '/':
        if b == 0:
            return "Error: Division by zero"
        return a / b
    else:
        return "Invalid operator"

a = float(input("Enter first number: "))
op = input("Enter operator (+, -, *, /): ")
b = float(input("Enter second number: "))

print("Result:", calculator(a, op, b))
```

---

## Sample Output

```
Enter expression (e.g. 10 + 5): 10 + 5
Result: 15.00

Enter expression (e.g. 10 + 5): 20 / 4
Result: 5.00

Enter expression (e.g. 10 + 5): 10 / 0
Error: Division by zero
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](0-index.md)
