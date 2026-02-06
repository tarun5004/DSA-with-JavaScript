# 📌 Data Types in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

Socho tumhare paas alag-alag tarah ke dabbe hain:
- Ek mein **numbers** hain (1, 2, 3...)
- Ek mein **naam** hai ("Varun", "Rahul")
- Ek mein **haan/nahi** hai (true/false)
- Ek **khali** hai (null, undefined)

JavaScript mein har value ka ek **type** hota hai — isse **Data Type** bolte hain.

### 2 Categories:
```
Data Types
├── Primitive (Basic) → Number, String, Boolean, Undefined, Null, BigInt, Symbol
└── Non-Primitive (Reference) → Object, Array, Function
```

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- `typeof` operator pe MCQs aate hain (TCS, Infosys)
- `null vs undefined` difference — HAR interview mein poochha jaata hai
- Type coercion (automatic conversion) pe tricky questions aate hain

### Genpact / Rubico:
- Coding round mein wrong data type use karna = bugs
- MCQ mein `typeof null` ka output poochha jaata hai (tricky!)
- `==` vs `===` directly data types pe based hai

---

## 3️⃣ JavaScript Syntax & Example

### Primitive Data Types

```javascript
// 1. Number — Saare numbers (integer + decimal)
let age = 21;
let price = 99.99;
let negative = -5;
console.log(typeof age);    // "number"

// 2. String — Text data (quotes mein)
let name = "Varun";
let greeting = 'Hello';
let template = `Hi ${name}`; // Template literal
console.log(typeof name);   // "string"

// 3. Boolean — Sirf true ya false
let isStudent = true;
let hasCar = false;
console.log(typeof isStudent); // "boolean"

// 4. Undefined — Declare kiya but value nahi di
let city;
console.log(city);           // undefined
console.log(typeof city);    // "undefined"

// 5. Null — Intentionally khali (jaanbujh ke empty)
let car = null;
console.log(car);            // null
console.log(typeof car);     // "object" ← JS ka bug! But yaad rakho

// 6. BigInt — Bohot bade numbers ke liye
let bigNum = 123456789012345678901234567890n;
console.log(typeof bigNum);  // "bigint"

// 7. Symbol — Unique identifier
let id = Symbol("id");
console.log(typeof id);      // "symbol"
```

**Dry Run — typeof:**
| Expression | typeof Result | Note |
|-----------|---------------|------|
| `typeof 42` | "number" | Integer |
| `typeof 3.14` | "number" | Decimal bhi number hai |
| `typeof "hello"` | "string" | Quotes mein = string |
| `typeof true` | "boolean" | true/false |
| `typeof undefined` | "undefined" | Value nahi di |
| `typeof null` | "object" | ⚠️ JS bug — actually null hai |
| `typeof {}` | "object" | Object |
| `typeof []` | "object" | Array bhi object hai! |
| `typeof function(){}` | "function" | Function |

---

### Non-Primitive (Reference) Types

```javascript
// Object — Key-value pairs
let student = {
  name: "Varun",
  age: 21,
  branch: "MCA"
};
console.log(student.name);  // "Varun"
console.log(typeof student); // "object"

// Array — Ordered list of values
let marks = [85, 90, 78, 92];
console.log(marks[0]);       // 85
console.log(typeof marks);   // "object" (array bhi object hai)

// Function — Reusable code block
function greet() {
  return "Hello!";
}
console.log(typeof greet);   // "function"
```

---

### Type Conversion (Automatic vs Manual)

```javascript
// ===== Implicit (Automatic) — JS khud karta hai =====
console.log("5" + 3);     // "53" (number → string, concatenation!)
console.log("5" - 3);     // 2   (string → number, subtraction!)
console.log(true + 1);    // 2   (true = 1)
console.log(false + 1);   // 1   (false = 0)
console.log("5" * "2");   // 10  (dono string → number)

// ===== Explicit (Manual) — Hum khud karte hain =====
let str = "123";
let num = Number(str);      // String → Number
console.log(num, typeof num); // 123 "number"

let n = 42;
let s = String(n);           // Number → String
console.log(s, typeof s);   // "42" "string"

let b = Boolean(0);          // Number → Boolean
console.log(b);              // false (0 = falsy)

let b2 = Boolean("hello");
console.log(b2);             // true (non-empty string = truthy)
```

**Dry Run — Type Coercion:**
| Expression | Result | Why |
|-----------|--------|-----|
| `"5" + 3` | `"53"` | `+` with string = concatenation |
| `"5" - 3` | `2` | `-` converts string to number |
| `true + 1` | `2` | `true` = 1 |
| `false + 0` | `0` | `false` = 0 |
| `"" + 0` | `"0"` | Empty string + number = string |
| `null + 1` | `1` | `null` = 0 in numeric context |
| `undefined + 1` | `NaN` | `undefined` = NaN in numeric |

---

### Truthy & Falsy Values

```javascript
// ===== FALSY values (false jaisi) =====
// false, 0, -0, "", null, undefined, NaN
if (0) console.log("Nahi chalega");
if ("") console.log("Nahi chalega");
if (null) console.log("Nahi chalega");

// ===== TRUTHY values (true jaisi) =====
// Baaki sab kuch truthy hai!
if (1) console.log("Chalega!");          // ✅
if ("hello") console.log("Chalega!");    // ✅
if ([]) console.log("Chalega!");         // ✅ Empty array = truthy!
if ({}) console.log("Chalega!");         // ✅ Empty object = truthy!
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: `typeof null` ko `"null"` samajhna
```javascript
// ❌ GALAT assumption
console.log(typeof null); // "object" ← NOT "null"!

// ✅ Null check karne ka sahi tarika
let x = null;
console.log(x === null); // true
```

### ❌ Mistake 2: `==` use karna `===` ki jagah
```javascript
// ❌ == (loose equality) — type convert karta hai
console.log(5 == "5");   // true (KHATARNAK!)
console.log(0 == false); // true

// ✅ === (strict equality) — type bhi check karta hai
console.log(5 === "5");   // false ← SAHI comparison
console.log(0 === false); // false
```

### ❌ Mistake 3: `+` operator ke saath string confusion
```javascript
// ❌ Unexpected result
console.log(1 + 2 + "3"); // "33" (pehle 1+2=3, phir 3+"3"="33")

// ✅ Clear approach
console.log(String(1 + 2) + "3"); // "33" — intended
console.log(1 + 2 + Number("3")); // 6 — intended
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: JavaScript mein kitne primitive data types hain?**
> 7: Number, String, Boolean, Undefined, Null, BigInt, Symbol

**Q: `null` aur `undefined` mein kya farak hai?**
> `undefined` = variable declare kiya but value nahi di (JS automatically deta hai)
> `null` = programmer ne jaanbujh ke empty rakha hai

### Medium:
**Q: Output batao:**
```javascript
console.log(typeof typeof 42);
```
> Answer: `"string"`. `typeof 42` = `"number"` (string hai), `typeof "number"` = `"string"`

### Company-focused:
**Q: (Genpact) Output batao:**
```javascript
console.log(1 + "2" + 3);
```
> Answer: `"123"`. `1 + "2"` = `"12"`, `"12" + 3` = `"123"`. `+` mein string aaye toh concatenation.

---

## 6️⃣ Practice Problems

### Problem 1: Type Checker
```javascript
// Ek function banao jo kisi bhi value ka type return kare
// Null ke liye "null" return karna chahiye (not "object")
```
> 💡 Hint: Pehle `=== null` check karo, phir `typeof` use karo

### Problem 2: Falsy Counter
```javascript
// Ek array mein mixed values hain
// Count karo kitni falsy values hain
let arr = [0, "hello", "", null, undefined, 42, false, "0", NaN];
```
> 💡 Hint: Loop lagao, `if (!arr[i])` check karo

### Problem 3: Type Conversion Chain
```javascript
// Step by step output batao (pen paper pe dry run karo):
console.log("5" - - "3");
console.log("5" + - "3");
console.log(+"5" + +"3");
```
> 💡 Hint: Unary `+` aur `-` operators number mein convert karte hain

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** `typeof undefined` ka output kya hai?
- (A) "null"
- (B) "undefined" ✅
- (C) "object"
- (D) Error

**Q2:** `typeof null` ka output kya hai?
- (A) "null"
- (B) "undefined"
- (C) "object" ✅
- (D) "boolean"

**Q3:** `"5" + 3` ka result kya hoga?
- (A) 8
- (B) "53" ✅
- (C) 53
- (D) Error

**Q4:** Kaunsi value **truthy** hai?
- (A) 0
- (B) ""
- (C) null
- (D) "0" ✅

**Q5:** `typeof NaN` ka output kya hai?
- (A) "NaN"
- (B) "undefined"
- (C) "number" ✅
- (D) "null"

---

## 8️⃣ Quick Revision Summary

```
✅ 7 Primitive Types: Number, String, Boolean, Undefined, Null, BigInt, Symbol
✅ Reference Types: Object, Array, Function
✅ typeof null = "object" (JS ka purana bug)
✅ typeof NaN = "number" (haan, NaN bhi number hai!)
✅ "5" + 3 = "53" (string concatenation)
✅ "5" - 3 = 2 (numeric conversion)
✅ == loose equality, === strict equality → HAMESHA === use karo
✅ Falsy: false, 0, "", null, undefined, NaN
✅ Truthy: baaki sab (including [], {}, "0")
```

---

> ⏭️ **Next:** [03_operators.md](./03_operators.md) — Operators seekho!
