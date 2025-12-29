# Jest

### 1. The Anatomy of a Test
Every test file generally follows this structure:

```javascript
describe('Group Name', () => { 
  // 'describe' groups related tests (optional but recommended)

  test('description of what should happen', () => {
    // 1. Arrange / Act (Run your code)
    const result = myFunction();

    // 2. Assert (Check the result)
    expect(result).matcher(expectedValue);
  });
});
```
*   **Command to run:** `npm test`

---

### 2. Equality Matchers (The "Big Two")
This is the most important distinction in Jest.

| Matcher | Use Case | Implementation |
| :--- | :--- | :--- |
| **`.toBe(value)`** | **Primitives** (Numbers, Strings, Booleans). | Checks `===`. Checks exact memory reference. |
| **`.toEqual(value)`** | **Objects & Arrays**. | Checks **Deep Equality**. It recursively checks every field. |

**The "Gotcha":**
```javascript
expect({ a: 1 }).toBe({ a: 1 });    // FAILS (Different memory locations)
expect({ a: 1 }).toEqual({ a: 1 }); // PASSES (Same structure/values)
```

---

### 3. Boolean & "Fuzzy" Matching
Use these when you don't care about the *exact* value, but rather its "truthy" or "falsy" nature (useful for `if` statement logic).

*   **`.toBeTruthy()`**: Passes for `true`, `1`, `"text"`, `{}`, `[]`.
*   **`.toBeFalsy()`**: Passes for `false`, `0`, `""`, `null`, `undefined`, `NaN`.

*Specific checks:*
*   `.toBeNull()`
*   `.toBeUndefined()`

---

### 4. Arrays and Strings
Helpers to avoid writing manual logic loops.

**Arrays (Lists):**
*   **`.toContain(item)`**: Checks if `item` exists in the array.
*   **`.toHaveLength(number)`**: Checks `array.length`.

**Strings:**
*   **`.toMatch(/regex/)`**: Checks if a string matches a Regular Expression pattern.
*   **`.toMatch('substring')`**: Checks if a string contains a substring.

---

### 5. Modifiers
You can invert any matcher using **`.not`**.

```javascript
expect(1 + 1).not.toBe(3);          // PASS
expect(myArray).not.toContain(5);   // PASS (if 5 is missing)
```

https://replit.com/@prashantpaidi/Jest-Practice
