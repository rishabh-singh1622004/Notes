# 184 - Area and Perimeter of Shapes

## Problem

Calculate the area and perimeter of common geometric shapes: Circle, Rectangle, Triangle, and Square.

**Formulas:**

| Shape | Area | Perimeter |
|-------|------|-----------|
| Circle | π × r² | 2 × π × r |
| Rectangle | l × w | 2 × (l + w) |
| Triangle | 0.5 × base × height | a + b + c |
| Square | side² | 4 × side |

---

## Logic

1. Ask the user to select a shape.
2. Take the required dimensions as input.
3. Apply the corresponding formula and display the result.

---

## Code

### C

```c
#include <stdio.h>
#define PI 3.14159265

int main() {
    int choice;
    printf("1. Circle\n2. Rectangle\n3. Triangle\n4. Square\n");
    printf("Choose a shape: ");
    scanf("%d", &choice);

    switch (choice) {
        case 1: {
            double r;
            printf("Enter radius: ");
            scanf("%lf", &r);
            printf("Area = %.2f\n", PI * r * r);
            printf("Perimeter = %.2f\n", 2 * PI * r);
            break;
        }
        case 2: {
            double l, w;
            printf("Enter length and width: ");
            scanf("%lf %lf", &l, &w);
            printf("Area = %.2f\n", l * w);
            printf("Perimeter = %.2f\n", 2 * (l + w));
            break;
        }
        case 3: {
            double base, height, a, b, c;
            printf("Enter base and height: ");
            scanf("%lf %lf", &base, &height);
            printf("Enter three sides: ");
            scanf("%lf %lf %lf", &a, &b, &c);
            printf("Area = %.2f\n", 0.5 * base * height);
            printf("Perimeter = %.2f\n", a + b + c);
            break;
        }
        case 4: {
            double side;
            printf("Enter side: ");
            scanf("%lf", &side);
            printf("Area = %.2f\n", side * side);
            printf("Perimeter = %.2f\n", 4 * side);
            break;
        }
        default:
            printf("Invalid choice\n");
    }

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <cmath>
using namespace std;

const double PI = 3.14159265;

int main() {
    int choice;
    cout << "1. Circle\n2. Rectangle\n3. Triangle\n4. Square\n";
    cout << "Choose a shape: ";
    cin >> choice;

    switch (choice) {
        case 1: {
            double r;
            cout << "Enter radius: ";
            cin >> r;
            cout << "Area = " << PI * r * r << endl;
            cout << "Perimeter = " << 2 * PI * r << endl;
            break;
        }
        case 2: {
            double l, w;
            cout << "Enter length and width: ";
            cin >> l >> w;
            cout << "Area = " << l * w << endl;
            cout << "Perimeter = " << 2 * (l + w) << endl;
            break;
        }
        case 3: {
            double base, height, a, b, c;
            cout << "Enter base and height: ";
            cin >> base >> height;
            cout << "Enter three sides: ";
            cin >> a >> b >> c;
            cout << "Area = " << 0.5 * base * height << endl;
            cout << "Perimeter = " << a + b + c << endl;
            break;
        }
        case 4: {
            double side;
            cout << "Enter side: ";
            cin >> side;
            cout << "Area = " << side * side << endl;
            cout << "Perimeter = " << 4 * side << endl;
            break;
        }
        default:
            cout << "Invalid choice" << endl;
    }

    return 0;
}
```

### Python

```python
import math

print("1. Circle\n2. Rectangle\n3. Triangle\n4. Square")
choice = int(input("Choose a shape: "))

if choice == 1:
    r = float(input("Enter radius: "))
    print(f"Area = {math.pi * r * r:.2f}")
    print(f"Perimeter = {2 * math.pi * r:.2f}")

elif choice == 2:
    l = float(input("Enter length: "))
    w = float(input("Enter width: "))
    print(f"Area = {l * w:.2f}")
    print(f"Perimeter = {2 * (l + w):.2f}")

elif choice == 3:
    base = float(input("Enter base: "))
    height = float(input("Enter height: "))
    a, b, c = map(float, input("Enter three sides: ").split())
    print(f"Area = {0.5 * base * height:.2f}")
    print(f"Perimeter = {a + b + c:.2f}")

elif choice == 4:
    side = float(input("Enter side: "))
    print(f"Area = {side * side:.2f}")
    print(f"Perimeter = {4 * side:.2f}")

else:
    print("Invalid choice")
```

---

## Sample Output

```
1. Circle
2. Rectangle
3. Triangle
4. Square
Choose a shape: 1
Enter radius: 7
Area = 153.94
Perimeter = 43.98

Choose a shape: 4
Enter side: 5
Area = 25.00
Perimeter = 20.00
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](0-index.md)
