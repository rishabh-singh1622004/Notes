# Chapter 09 — Inheritance & Polymorphism

## What is Inheritance?

Inheritance lets a new class (**child/derived**) **inherit** properties and methods from an existing class (**parent/base**). It promotes **code reuse**.

```mermaid
flowchart TD
    A["Animal (Base Class)\n──────────\nname, age\neat(), sleep()"] --> B["Dog (Derived Class)\n──────────\nbreed\nbark()"]
    A --> C["Cat (Derived Class)\n──────────\nindoor\nmeow()"]
```

> Dog and Cat get `name`, `age`, `eat()`, and `sleep()` from Animal **for free**.

---

## 1. Basic Inheritance

```cpp
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    string name;

    void eat() {
        cout << name << " is eating." << endl;
    }

    void sleep() {
        cout << name << " is sleeping." << endl;
    }
};

// Derived class — inherits from Animal
class Dog : public Animal {
public:
    void bark() {
        cout << name << " says: Woof!" << endl;
    }
};

int main() {
    Dog d;
    d.name = "Buddy";    // inherited from Animal
    d.eat();              // inherited from Animal
    d.sleep();            // inherited from Animal
    d.bark();             // Dog's own method

    return 0;
}
```

**Output:**
```
Buddy is eating.
Buddy is sleeping.
Buddy says: Woof!
```

---

## 2. Access Modifiers in Inheritance

### How Members are Inherited

| Base Class Member | `public` Inheritance | `protected` Inheritance | `private` Inheritance |
|-------------------|---------------------|------------------------|-----------------------|
| `public` | `public` | `protected` | `private` |
| `protected` | `protected` | `protected` | `private` |
| `private` | **Not accessible** | **Not accessible** | **Not accessible** |

```cpp
class Base {
public:
    int a;        // accessible everywhere
protected:
    int b;        // accessible in Base and derived classes
private:
    int c;        // accessible only in Base
};

class Derived : public Base {
public:
    void show() {
        cout << a << endl;  // ✅ OK — public
        cout << b << endl;  // ✅ OK — protected (accessible in derived)
        // cout << c;        // ❌ ERROR — private (not accessible)
    }
};
```

> **Most common:** Use `public` inheritance (`: public Base`).

---

## 3. Constructor in Inheritance

The **base class constructor** runs **before** the derived class constructor.

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    string name;

    Animal(string n) : name(n) {
        cout << "Animal constructor: " << name << endl;
    }
};

class Dog : public Animal {
public:
    string breed;

    // Call the base class constructor using initializer list
    Dog(string n, string b) : Animal(n), breed(b) {
        cout << "Dog constructor: " << breed << endl;
    }

    void display() {
        cout << name << " is a " << breed << endl;
    }
};

int main() {
    Dog d("Buddy", "Labrador");
    d.display();
    return 0;
}
```

**Output:**
```
Animal constructor: Buddy
Dog constructor: Labrador
Buddy is a Labrador
```

---

## 4. Types of Inheritance

```mermaid
flowchart TD
    subgraph "Single"
        A1["A"] --> B1["B"]
    end
    subgraph "Multilevel"
        A2["A"] --> B2["B"] --> C2["C"]
    end
    subgraph "Multiple"
        A3["A"] --> C3["C"]
        B3["B"] --> C3
    end
    subgraph "Hierarchical"
        A4["A"] --> B4["B"]
        A4 --> C4["C"]
        A4 --> D4["D"]
    end
    subgraph "Hybrid"
        A5["A"] --> B5["B"]
        A5 --> C5["C"]
        B5 --> D5["D"]
        C5 --> D5
    end
```

### Single Inheritance
```cpp
class A {};
class B : public A {};  // B inherits from A
```

### Multilevel Inheritance
```cpp
class A {};
class B : public A {};   // B inherits from A
class C : public B {};   // C inherits from B (and indirectly from A)
```

### Multiple Inheritance
```cpp
class A {};
class B {};
class C : public A, public B {};  // C inherits from both A and B
```

### Hierarchical Inheritance
```cpp
class Animal {};
class Dog : public Animal {};
class Cat : public Animal {};  // Both inherit from Animal
```

---

## 5. Multiple Inheritance

A class inherits from **two or more** base classes.

```cpp
#include <iostream>
using namespace std;

class Flyable {
public:
    void fly() { cout << "Flying!" << endl; }
};

class Swimmable {
public:
    void swim() { cout << "Swimming!" << endl; }
};

// Duck can fly AND swim
class Duck : public Flyable, public Swimmable {
public:
    void quack() { cout << "Quack!" << endl; }
};

int main() {
    Duck d;
    d.fly();     // from Flyable
    d.swim();    // from Swimmable
    d.quack();   // own method
    return 0;
}
```

---

## 6. The Diamond Problem

When two parent classes inherit from the same grandparent, the grandparent's members are inherited **twice** — causing ambiguity.

```mermaid
flowchart TD
    A["Animal"] --> B["Flyable"]
    A --> C["Swimmable"]
    B --> D["Duck"]
    C --> D
    style A fill:#ff9999
```

### Solution: Virtual Inheritance

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    string name;
    Animal() { cout << "Animal created" << endl; }
};

class Flyable : virtual public Animal {};   // virtual inheritance
class Swimmable : virtual public Animal {}; // virtual inheritance

class Duck : public Flyable, public Swimmable {};

int main() {
    Duck d;
    d.name = "Donald";   // No ambiguity now!
    cout << d.name << endl;
    return 0;
}
```

> `virtual` ensures only **one copy** of the base class is inherited.

---

## What is Polymorphism?

Polymorphism means **"many forms"**. The same function call can behave differently depending on the object.

```mermaid
flowchart TD
    A["Polymorphism"] --> B["Compile-time\n(Static)"]
    A --> C["Runtime\n(Dynamic)"]
    B --> B1["Function Overloading"]
    B --> B2["Operator Overloading"]
    C --> C1["Virtual Functions"]
    C --> C2["Function Overriding"]
```

---

## 7. Function Overriding

A derived class provides its **own version** of a function from the base class.

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    void speak() {
        cout << "Animal speaks!" << endl;
    }
};

class Dog : public Animal {
public:
    void speak() {   // overrides Animal's speak()
        cout << "Dog says: Woof!" << endl;
    }
};

class Cat : public Animal {
public:
    void speak() {   // overrides Animal's speak()
        cout << "Cat says: Meow!" << endl;
    }
};

int main() {
    Dog d;
    Cat c;

    d.speak();   // Dog says: Woof!
    c.speak();   // Cat says: Meow!

    return 0;
}
```

---

## 8. Virtual Functions (Runtime Polymorphism)

Without `virtual`, the function called depends on the **pointer/reference type**, not the actual object. With `virtual`, it depends on the **actual object**.

### Without `virtual` (Wrong Behavior)

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    void speak() { cout << "Animal speaks!" << endl; }
};

class Dog : public Animal {
public:
    void speak() { cout << "Woof!" << endl; }
};

int main() {
    Animal *ptr = new Dog();
    ptr->speak();   // Animal speaks! ← WRONG! We want Woof!
    delete ptr;
    return 0;
}
```

### With `virtual` (Correct Behavior)

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() { cout << "Animal speaks!" << endl; }
};

class Dog : public Animal {
public:
    void speak() override { cout << "Woof!" << endl; }
};

class Cat : public Animal {
public:
    void speak() override { cout << "Meow!" << endl; }
};

int main() {
    Animal *ptr;

    Dog d;
    Cat c;

    ptr = &d;
    ptr->speak();   // Woof! ✅

    ptr = &c;
    ptr->speak();   // Meow! ✅

    return 0;
}
```

> **`virtual`** enables **dynamic dispatch** — the correct function is chosen at runtime based on the actual object type.

> **`override`** (C++11) tells the compiler you intend to override — catches errors if the base function doesn't exist.

---

## 9. Virtual Destructor

If you use `virtual` functions, **always** make the destructor `virtual` too. Otherwise, the derived class destructor won't be called when deleting through a base pointer.

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual ~Base() {   // virtual destructor
        cout << "Base destroyed" << endl;
    }
};

class Derived : public Base {
public:
    ~Derived() {
        cout << "Derived destroyed" << endl;
    }
};

int main() {
    Base *ptr = new Derived();
    delete ptr;   // Both destructors are called correctly
    return 0;
}
```

**Output:**
```
Derived destroyed
Base destroyed
```

---

## 10. Pure Virtual Functions & Abstract Classes

A **pure virtual function** has no body — it forces derived classes to provide an implementation. A class with at least one pure virtual function is **abstract** and **cannot be instantiated**.

```cpp
#include <iostream>
using namespace std;

// Abstract class — can't create objects of this class
class Shape {
public:
    // Pure virtual function — MUST be overridden
    virtual double area() = 0;

    virtual void display() {
        cout << "Area = " << area() << endl;
    }

    virtual ~Shape() {}
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}

    double area() override {
        return 3.14159 * radius * radius;
    }
};

class Rectangle : public Shape {
    double length, width;
public:
    Rectangle(double l, double w) : length(l), width(w) {}

    double area() override {
        return length * width;
    }
};

int main() {
    // Shape s;  // ❌ ERROR — can't instantiate abstract class

    Circle c(5);
    Rectangle r(4, 6);

    Shape *shapes[] = {&c, &r};

    for (Shape *s : shapes) {
        s->display();
    }

    return 0;
}
```

**Output:**
```
Area = 78.5398
Area = 24
```

---

## 11. Using Base Class Pointers (Polymorphism in Action)

The real power of polymorphism: **one pointer type, many behaviors**.

```cpp
#include <iostream>
#include <vector>
using namespace std;

class Animal {
public:
    virtual void speak() = 0;
    virtual ~Animal() {}
};

class Dog : public Animal {
public:
    void speak() override { cout << "Woof!" << endl; }
};

class Cat : public Animal {
public:
    void speak() override { cout << "Meow!" << endl; }
};

class Cow : public Animal {
public:
    void speak() override { cout << "Moo!" << endl; }
};

int main() {
    vector<Animal*> animals;
    animals.push_back(new Dog());
    animals.push_back(new Cat());
    animals.push_back(new Cow());

    // Same function call — different behavior!
    for (Animal *a : animals) {
        a->speak();
    }

    // Clean up
    for (Animal *a : animals) {
        delete a;
    }

    return 0;
}
```

**Output:**
```
Woof!
Meow!
Moo!
```

---

## 12. `final` Keyword (C++11)

Prevents a class from being inherited or a method from being overridden.

```cpp
class Animal {
public:
    virtual void speak() final {   // cannot be overridden
        cout << "..." << endl;
    }
};

class FinalDog final : public Animal {   // cannot be inherited
    // ...
};

// class Puppy : public FinalDog {};  // ❌ ERROR — FinalDog is final
```

---

## Summary Table

| Concept | Description |
|---------|-------------|
| **Inheritance** | Child class reuses parent class code |
| **Function Overriding** | Child provides its own version of a parent's method |
| **`virtual`** | Enables runtime polymorphism |
| **`override`** | Declares intent to override (compiler checks) |
| **Pure Virtual (`= 0`)** | Forces derived classes to implement |
| **Abstract Class** | Has at least one pure virtual function; can't be instantiated |
| **Virtual Destructor** | Ensures proper cleanup with base pointers |
| **`final`** | Prevents further inheritance or overriding |

---

## Practice Exercises

1. Create a base class `Vehicle` with derived classes `Car`, `Bike`, and `Truck`. Override a `display()` method in each.
2. Create an abstract class `Shape` with pure virtual functions `area()` and `perimeter()`. Implement for `Circle`, `Rectangle`, and `Triangle`.
3. Demonstrate the **diamond problem** and solve it with `virtual` inheritance.
4. Create a **zoo simulation** using polymorphism — an array of `Animal*` pointers that each `speak()` differently.
5. Create a `Payment` base class with derived classes `CreditCard`, `PayPal`, and `Cash`, each with a different `processPayment()` method.

---

[⬅️ Previous: OOP — Classes & Objects](08_OOP_Classes_and_Objects.md) | [Next: Abstraction & Encapsulation ➡️](10_Abstraction_and_Encapsulation.md)
