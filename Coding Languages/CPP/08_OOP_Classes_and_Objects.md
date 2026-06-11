# Chapter 08 — OOP: Classes & Objects

## What is Object-Oriented Programming (OOP)?

OOP is a programming style where you organize code around **objects** — things that combine **data** (attributes) and **behavior** (methods) together.

### Real-World Analogy

Think of a **Car**:
- **Attributes (Data):** color, brand, speed, fuel level
- **Behavior (Methods):** start(), accelerate(), brake(), honk()

A **Class** is the blueprint, and an **Object** is the actual car built from that blueprint.

```mermaid
flowchart LR
    subgraph "Class (Blueprint)"
        A["Car\n─────────\ncolor\nbrand\nspeed\n─────────\nstart()\naccelerate()\nbrake()"]
    end
    subgraph "Objects (Instances)"
        B["myCar\ncolor: Red\nbrand: Toyota\nspeed: 0"]
        C["yourCar\ncolor: Blue\nbrand: Honda\nspeed: 0"]
    end
    A -->|"creates"| B
    A -->|"creates"| C
```

---

## 4 Pillars of OOP

```mermaid
flowchart TD
    A["OOP"] --> B["Encapsulation\nWrap data & methods"]
    A --> C["Abstraction\nHide complexity"]
    A --> D["Inheritance\nReuse from parent"]
    A --> E["Polymorphism\nMany forms"]
```

We'll cover all four across this chapter and the next two.

---

## 1. Defining a Class

```cpp
#include <iostream>
using namespace std;

class Car {
public:
    // Attributes (member variables)
    string brand;
    string color;
    int speed;

    // Methods (member functions)
    void start() {
        cout << brand << " is starting..." << endl;
    }

    void accelerate() {
        speed += 10;
        cout << brand << " speed: " << speed << " km/h" << endl;
    }
};

int main() {
    // Create an object
    Car myCar;
    myCar.brand = "Toyota";
    myCar.color = "Red";
    myCar.speed = 0;

    myCar.start();        // Toyota is starting...
    myCar.accelerate();   // Toyota speed: 10 km/h
    myCar.accelerate();   // Toyota speed: 20 km/h

    return 0;
}
```

### Key Terms

| Term | Meaning |
|------|---------|
| **Class** | Blueprint/template for objects |
| **Object** | An instance of a class |
| **Attributes** | Variables inside a class (data) |
| **Methods** | Functions inside a class (behavior) |
| **Member** | Any attribute or method of a class |

---

## 2. Access Modifiers

Control **who can access** the members of a class.

| Modifier | Access |
|----------|--------|
| `public` | Accessible from **anywhere** |
| `private` | Accessible **only inside** the class |
| `protected` | Accessible inside the class and by **derived classes** |

```cpp
#include <iostream>
using namespace std;

class BankAccount {
private:
    double balance;    // can't access from outside

public:
    string owner;

    void setBalance(double amount) {
        if (amount >= 0) {
            balance = amount;
        }
    }

    double getBalance() {
        return balance;
    }
};

int main() {
    BankAccount acc;
    acc.owner = "Alice";
    // acc.balance = 1000;   // ❌ ERROR — private!

    acc.setBalance(1000);    // ✅ Use public method
    cout << acc.owner << "'s balance: $" << acc.getBalance() << endl;

    return 0;
}
```

> **Default access:** In a `class`, members are `private` by default. In a `struct`, they are `public` by default.

---

## 3. Constructors

A **constructor** is a special method that runs **automatically when an object is created**. It has the **same name as the class** and **no return type**.

### Default Constructor

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    string name;
    int age;

    // Constructor
    Student() {
        name = "Unknown";
        age = 0;
        cout << "Student created!" << endl;
    }
};

int main() {
    Student s;   // Constructor is called automatically
    cout << s.name << ", " << s.age << endl;
    return 0;
}
```

**Output:**
```
Student created!
Unknown, 0
```

### Parameterized Constructor

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    string name;
    int age;

    // Parameterized constructor
    Student(string n, int a) {
        name = n;
        age = a;
    }

    void display() {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

int main() {
    Student s1("Alice", 20);
    Student s2("Bob", 22);

    s1.display();   // Name: Alice, Age: 20
    s2.display();   // Name: Bob, Age: 22

    return 0;
}
```

### Constructor with Initializer List

A more efficient way to initialize members:

```cpp
class Student {
public:
    string name;
    int age;

    // Using initializer list
    Student(string n, int a) : name(n), age(a) {}
};
```

---

## 4. Destructor

A **destructor** runs **automatically when an object is destroyed** (goes out of scope). Used to clean up resources.

```cpp
#include <iostream>
using namespace std;

class Demo {
public:
    string name;

    Demo(string n) : name(n) {
        cout << name << " created!" << endl;
    }

    ~Demo() {   // Destructor — name starts with ~
        cout << name << " destroyed!" << endl;
    }
};

int main() {
    Demo d1("Object1");
    Demo d2("Object2");

    cout << "--- End of main ---" << endl;
    return 0;
}
```

**Output:**
```
Object1 created!
Object2 created!
--- End of main ---
Object2 destroyed!
Object1 destroyed!
```

> Objects are destroyed in **reverse order** (last created, first destroyed — like a stack).

---

## 5. The `this` Pointer

`this` is a **pointer to the current object**. Used when parameter names conflict with member names.

```cpp
#include <iostream>
using namespace std;

class Person {
    string name;
    int age;

public:
    Person(string name, int age) {
        this->name = name;   // this->name is the member, name is the parameter
        this->age = age;
    }

    void display() {
        cout << "Name: " << this->name << ", Age: " << this->age << endl;
    }
};

int main() {
    Person p("Alice", 25);
    p.display();
    return 0;
}
```

---

## 6. Getters & Setters

Public methods to **safely access private data**.

```cpp
#include <iostream>
using namespace std;

class Temperature {
private:
    double celsius;

public:
    // Setter — with validation
    void setCelsius(double c) {
        if (c >= -273.15) {   // absolute zero check
            celsius = c;
        } else {
            cout << "Invalid temperature!" << endl;
        }
    }

    // Getter
    double getCelsius() {
        return celsius;
    }

    double getFahrenheit() {
        return celsius * 9.0 / 5.0 + 32;
    }
};

int main() {
    Temperature t;
    t.setCelsius(100);

    cout << "Celsius: " << t.getCelsius() << endl;        // 100
    cout << "Fahrenheit: " << t.getFahrenheit() << endl;   // 212

    t.setCelsius(-300);  // Invalid temperature!

    return 0;
}
```

---

## 7. Static Members

**Static** members belong to the **class**, not to any specific object. Shared by all objects.

### Static Variable

```cpp
#include <iostream>
using namespace std;

class Counter {
public:
    static int count;   // shared by all objects

    Counter() {
        count++;
    }
};

// Must define static variable outside the class
int Counter::count = 0;

int main() {
    Counter c1, c2, c3;
    cout << "Objects created: " << Counter::count << endl;  // 3
    return 0;
}
```

### Static Method

```cpp
class MathHelper {
public:
    static int square(int x) {
        return x * x;
    }
};

int main() {
    // Call without creating an object
    cout << MathHelper::square(5) << endl;  // 25
    return 0;
}
```

> Static methods **cannot access non-static members** (they don't have a `this` pointer).

---

## 8. Copy Constructor

Creates a **new object as a copy** of an existing one.

```cpp
#include <iostream>
using namespace std;

class Box {
public:
    int length, width;

    // Parameterized constructor
    Box(int l, int w) : length(l), width(w) {}

    // Copy constructor
    Box(const Box &other) {
        length = other.length;
        width = other.width;
        cout << "Copy constructor called!" << endl;
    }

    void display() {
        cout << "Box: " << length << " x " << width << endl;
    }
};

int main() {
    Box b1(10, 5);
    Box b2 = b1;     // Copy constructor is called
    Box b3(b1);       // Also calls copy constructor

    b1.display();   // Box: 10 x 5
    b2.display();   // Box: 10 x 5

    return 0;
}
```

---

## 9. `struct` vs `class`

Both can have members and methods. The **only difference** is the default access modifier.

| Feature | `struct` | `class` |
|---------|----------|---------|
| Default access | `public` | `private` |
| Typically used for | Simple data grouping | Complex objects with behavior |

```cpp
struct Point {
    int x, y;   // public by default
};

class Circle {
    double radius;   // private by default
public:
    void setRadius(double r) { radius = r; }
};
```

---

## 10. Friend Functions & Friend Classes

A **friend** can access the `private` and `protected` members of a class.

### Friend Function

```cpp
#include <iostream>
using namespace std;

class Box {
    int width;

public:
    Box(int w) : width(w) {}

    // Declare a friend function
    friend void printWidth(Box b);
};

// Friend function — NOT a member of Box
void printWidth(Box b) {
    cout << "Width: " << b.width << endl;   // can access private member!
}

int main() {
    Box b(10);
    printWidth(b);   // Width: 10
    return 0;
}
```

---

## 11. Operator Overloading

You can **redefine how operators work** for your custom classes.

```cpp
#include <iostream>
using namespace std;

class Vector2D {
public:
    double x, y;

    Vector2D(double x = 0, double y = 0) : x(x), y(y) {}

    // Overload + operator
    Vector2D operator+(const Vector2D &other) {
        return Vector2D(x + other.x, y + other.y);
    }

    // Overload == operator
    bool operator==(const Vector2D &other) {
        return (x == other.x && y == other.y);
    }

    void display() {
        cout << "(" << x << ", " << y << ")" << endl;
    }
};

int main() {
    Vector2D v1(3, 4);
    Vector2D v2(1, 2);

    Vector2D v3 = v1 + v2;   // uses overloaded +
    v3.display();              // (4, 6)

    cout << (v1 == v2) << endl;   // 0 (false)

    return 0;
}
```

### Commonly Overloaded Operators

| Operator | Example |
|----------|---------|
| `+` `-` `*` `/` | Arithmetic |
| `==` `!=` `<` `>` | Comparison |
| `<<` `>>` | Stream insertion/extraction |
| `[]` | Array subscript |
| `()` | Function call |
| `++` `--` | Increment/Decrement |

---

## 12. Overloading `<<` (for `cout`)

```cpp
#include <iostream>
using namespace std;

class Point {
public:
    int x, y;
    Point(int x, int y) : x(x), y(y) {}

    // Friend function to overload <<
    friend ostream& operator<<(ostream &out, const Point &p) {
        out << "(" << p.x << ", " << p.y << ")";
        return out;
    }
};

int main() {
    Point p(3, 7);
    cout << "Point: " << p << endl;   // Point: (3, 7)
    return 0;
}
```

---

## Summary

```mermaid
flowchart TD
    A["Class"] --> B["Attributes\n(data members)"]
    A --> C["Methods\n(member functions)"]
    A --> D["Constructors\n& Destructors"]
    A --> E["Access Modifiers\npublic / private / protected"]
    A --> F["Static Members\nshared across objects"]
    A --> G["this Pointer\ncurrent object"]
    A --> H["Operator Overloading\ncustom operators"]
```

---

## Practice Exercises

1. Create a `Rectangle` class with `length` and `width`. Add methods to calculate area and perimeter.
2. Create a `Student` class with a constructor, and use `static` to count total students created.
3. Overload the `+` operator for a `Complex` class (complex numbers: `a + bi`).
4. Create a `BankAccount` class with `deposit()`, `withdraw()`, and `getBalance()` methods. Use private data.
5. Create a `Date` class with day, month, year and overload `<<` to print it as `DD/MM/YYYY`.

---

[⬅️ Previous: Pointers & References](07_Pointers_and_References.md) | [Next: Inheritance & Polymorphism ➡️](09_Inheritance_and_Polymorphism.md)
