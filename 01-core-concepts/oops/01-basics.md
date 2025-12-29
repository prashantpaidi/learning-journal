### 1. The Core Terminology
*   **Class:** The **Blueprint** or Template. It defines structure. (e.g., `Car`)
*   **Object:** The **Instance** or Real Thing created from the blueprint. (e.g., `myRedToyota`)
*   **Attribute:** Data/Variables inside the class (State).
*   **Method:** Functions inside the class (Behavior).

### 2. Basic Syntax
Don't forget the semicolon `;` at the end of the class definition!

```cpp
class MyClass {
private:
    int data;          // Hidden data

public:
    void setData(int d) { data = d; } // Setter
    int getData() const { return data; } // Getter
}; // <--- Semicolon is mandatory
```

### 3. Access Modifiers (Encapsulation)
*   **`private`**: Only the class itself can access these. (Default for classes).
*   **`public`**: Accessible from anywhere (`main`, other functions).
*   **`protected`**: Accessible by the class and its children (Derived classes).

> **Rule of Thumb:** Make variables `private` and functions `public` unless you have a specific reason not to.

### 4. Constructors & Destructors
Functions that manage the "Life and Death" of an object.

| Type | Syntax | When it runs | Purpose |
| :--- | :--- | :--- | :--- |
| **Constructor** | `ClassName()` | Object Creation | Initialize variables. |
| **Parameterized**| `ClassName(int x)` | Object Creation | Initialize with specific values. |
| **Destructor** | `~ClassName()` | Object Destruction | Release memory, close files. |

**Example:**
```cpp
class Hero {
public:
    Hero() { hp = 100; }        // Default
    Hero(int h) { hp = h; }     // Parameterized
    ~Hero() { cout << "Died"; } // Destructor
};
```

### 5. Memory Management (Stack vs Heap)

**Option A: The Stack (Preferred)**
*   **Syntax:** `Student s1;`
*   **Lifetime:** Auto-destroyed when the function ending `}` is reached.
*   **Use when:** You need a temporary object inside a function.

**Option B: The Heap (Dynamic)**
*   **Syntax:** `Student* s2 = new Student();`
*   **Lifetime:** Lives forever until you call `delete s2`.
*   **Use when:** Object must survive outside the function, or is very large.

### 6. Static Members
"One variable to rule them all."

*   **Instance Variable:** Every object has its own copy.
*   **Static Variable:** All objects share **one** single copy.
*   **Usage:** Counters, Configuration settings, Constants.

```cpp
class User {
public:
    static int userCount; // Shared
};
// Must initialize static members outside the class!
int User::userCount = 0;
```

### 7. The `const` Keyword
*   **Const Variables:** `const int x = 5;` (Cannot be changed).
*   **Const Methods:** `int getArea() const { ... }`
    *   This promises the compiler: "I will read the data, but I will NOT change it."
    *   **Always** use this for Getters.

### 8. The `this` Pointer
A special pointer that refers to the **current object**.
It is mostly used when a parameter name conflicts with a member name.

```cpp
class Box {
    int val;
    void setVal(int val) {
        this->val = val; // "this->val" is the class variable. "val" is the parameter.
    }
};
```

---

### 9. Quick Logic Patterns

**Pattern: The Setter with Validation**
Don't just assign values; check them first.
```cpp
void setAge(int age) {
    if (age > 0) {
        this->age = age;
    } else {
        cout << "Invalid Age";
    }
}
```

**Pattern: Method returning an Object**
Used for math or combining objects.
```cpp
Complex add(Complex c1, Complex c2) {
    Complex temp;
    temp.real = c1.real + c2.real;
    return temp; // Returns a COPY of the new object
}
```



