# Part 1: Java Basics

### 1. Syntax & Program Structure
Java is a case-sensitive, strongly-typed language. Every line of code must live inside a **Class**.

```java
public class Main { // Class name must match File name
    public static void main(String[] args) { // Entry point of the program
        System.out.println("Hello, Java!"); // Statements end with a semicolon
    }
}
```

### 2. Data Types
Java has two categories of data types:
*   **Primitive Types:** Store simple values directly in memory.
    *   `int` (integer: 5), `double` (decimal: 5.99), `char` (single character: 'A'), `boolean` (true/false).
    *   Other types: `byte`, `short`, `long`, `float`.
*   **Reference Types:** Store references (addresses) to objects.
    *   `String`, `Arrays`, and any User-defined classes.

### 3. Variables
Variables are containers for storing data values.
*   **Declaration:** `int age;`
*   **Initialization:** `age = 25;`
*   **Naming Convention:** Use `camelCase` (e.g., `userAge`).

### 4. Operators
*   **Arithmetic:** `+`, `-`, `*`, `/`, `%` (modulo/remainder).
*   **Relational:** `==` (equal), `!=` (not equal), `>`, `<`, `>=`, `<=`.
*   **Logical:** `&&` (AND), `||` (OR), `!` (NOT).
*   **Assignment:** `=`, `+=`, `-=`, `++` (increment), `--` (decrement).

### 5. Control Flow
**Conditional Statements:**
*   `if-else`: Executes code based on a boolean condition.
*   `switch`: Chooses one of many code blocks to be executed (best for multiple discrete values).

**Loops:**
*   `for`: Used when you know how many times to repeat (standard: `for(int i=0; i<5; i++)`).
*   `while`: Used when you repeat until a condition is false.
*   `do-while`: Executes at least once before checking the condition.

---

# Part 2: Object-Oriented Programming (OOP)

OOP is the core philosophy of Java. It focuses on creating "Objects" that contain both **data** (fields) and **behavior** (methods).

### 1. Classes and Objects
*   **Class:** A blueprint for an object (e.g., a "Car" design).
*   **Object:** An instance of a class (e.g., "Your actual Toyota").
```java
class Car {
    String color; // Field
    void drive() { System.out.println("Moving..."); } // Method
}
Car myCar = new Car(); // 'myCar' is an object
```

### 2. Encapsulation (Data Hiding)
Restricting direct access to data to protect it from outside interference.
*   **How:** Use the `private` keyword for variables and provide **Getters and Setters**.
*   **Benefit:** Control how data is viewed or modified.

### 3. Inheritance (Reusability)
A mechanism where one class (child/subclass) acquires the properties and behaviors of another (parent/superclass).
*   **Keyword:** `extends`.
*   **Benefit:** Code reusability.
```java
class Animal { void eat() { ... } }
class Dog extends Animal { void bark() { ... } } // Dog gets eat() automatically
```

### 4. Polymorphism ("Many Forms")
Allows an object to take on many forms.
*   **Compile-time (Overloading):** Multiple methods with the same name but different parameters in the same class.
*   **Runtime (Overriding):** A child class provides a specific implementation of a method already defined in the parent class.
    *   *Annotation:* `@Override`.

### 5. Abstraction (Hiding Complexity)
Focusing on *what* an object does instead of *how* it does it.
*   **Abstract Class:** A class that cannot be instantiated and can have abstract methods (methods without a body).
*   **Interface:** A "contract" that a class must follow. It defines what methods a class *must* implement. (Keyword: `implements`).

---

### Summary Table for OOP
| Concept | Key Idea | Java Keyword |
| :--- | :--- | :--- |
| **Encapsulation** | Hide data, show methods | `private`, `public`, `getter/setter` |
| **Inheritance** | "Is-a" relationship | `extends` |
| **Polymorphism** | Same method, different behavior | `@Override`, `overloading` |
| **Abstraction** | Hide details, show essentials | `abstract`, `interface` |



---
---
---


# Deep Dive: Inheritance in Java

### 1. Definition
**Inheritance** is a mechanism in which one object (the Child) acquires all the properties and behaviors of a parent object (the Parent). 
*   **Purpose:** Code Reusability (write once, use in many subclasses) and Method Overriding.
*   **Keyword:** `extends`

### 2. The "IS-A" Relationship
Inheritance represents the **IS-A** relationship.
*   *Example:* A Dog **is an** Animal. A Car **is a** Vehicle. A Surgeon **is a** Doctor.
*   If "Class B IS-A Class A" makes sense, inheritance can be used.

### 3. Basic Syntax
```java
class Salary { // Superclass (Parent)
    float amount = 40000;
}

class Bonus extends Salary { // Subclass (Child)
    int extra = 10000;
}
```

### 4. Types of Inheritance in Java
Java supports three types of inheritance involving classes:

1.  **Single Inheritance:** One child class extends one parent class.
    *   `Class A -> Class B`
2.  **Multilevel Inheritance:** A child class acts as a parent for another child class.
    *   `Class A -> Class B -> Class C`
3.  **Hierarchical Inheritance:** Multiple child classes extend one parent class.
    *   `Class A -> Class B` AND `Class A -> Class C`

> **Note:** **Multiple Inheritance** (one child, two parents) is **NOT** supported in Java through classes (e.g., `class C extends A, B` is illegal) to avoid the "Diamond Problem" (ambiguity). However, it is possible through **Interfaces**.

### 5. The `super` Keyword
The `super` keyword is a reference variable used to refer to immediate parent class objects.
*   **To call parent constructor:** `super();` (Must be the first line in the child constructor).
*   **To call parent method:** `super.eat();`
*   **To access parent field:** `super.color;`

### 6. Method Overriding
When a child class provides a specific implementation for a method that is already provided by its parent class.
*   Rules: Same method name, same parameters, same return type.
*   Annotation: Use `@Override` to tell the compiler you are intentionally overriding.

```java
class Animal {
    void speak() { System.out.println("Animal makes a sound"); }
}

class Dog extends Animal {
    @Override
    void speak() { System.out.println("Dog barks"); }
}
```

### 7. What cannot be Inherited?
1.  **Private members:** Private fields and methods of the parent are not accessible to the child.
2.  **Constructors:** A child does not inherit the parent's constructor, but it **must call** it (implicitly or explicitly).
3.  **Final Classes:** If a class is declared `final`, it cannot be extended.
4.  **Static methods:** Static methods are hidden, not overridden.

### 8. Access Modifiers in Inheritance
*   **Public:** Visible to child classes everywhere.
*   **Protected:** Visible to child classes even if they are in different packages. (This is the "inheritance-friendly" modifier).
*   **Default:** Visible to child classes only within the same package.
*   **Private:** Never visible to child classes.

---

### Comparison Summary: Subclass vs. Superclass

| Feature | Superclass (Parent) | Subclass (Child) |
| :--- | :--- | :--- |
| **Definition** | The class whose features are inherited. | The class that inherits features. |
| **Keyword** | N/A | `extends` |
| **Accessibility** | Cannot access child members. | Can access all non-private parent members. |
| **Reusability** | It is the source of reuse. | It reuses the parent's code. |

---

### Pro-Tip for Spring Boot:
In Spring Boot, you will see inheritance constantly. For example, your custom repository will inherit from `JpaRepository`:
```java
public interface UserRepository extends JpaRepository<User, Long> {
    // You get save(), findById(), delete() for free via inheritance!
}
```
