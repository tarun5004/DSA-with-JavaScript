# 📌 Operators in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Operator** = ek symbol jo kisi kaam ko karta hai values pe.

Jaise math mein `+`, `-`, `×`, `÷` hote hain — waise hi JavaScript mein bhi operators hain. Bas yahaan kuch extra operators bhi hain jo programming ke liye zaroori hain.

### Types of Operators:
```
Operators
├── Arithmetic    → +, -, *, /, %, **
├── Assignment    → =, +=, -=, *=, /=
├── Comparison    → ==, ===, !=, !==, >, <, >=, <=
├── Logical       → &&, ||, !
├── Unary         → ++, --, typeof
├── Ternary       → condition ? true : false
└── Bitwise       → &, |, ^ (advanced, baad mein)
```

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- `==` vs `===` — har MCQ paper mein hota hai
- Increment/Decrement (`i++` vs `++i`) — loop ke context mein poochha jaata hai
- Logical operators — conditions likhne ke liye must hai

### Genpact / Rubico:
- Tricky output questions operators pe based hote hain
- Short-circuit evaluation interview mein poochhi jaati hai
- Ternary operator coding round mein use hota hai

---

## 3️⃣ JavaScript Syntax & Example

### Arithmetic Operators
```javascript
let a = 10, b = 3;

console.log(a + b);   // 13  — Addition
console.log(a - b);   // 7   — Subtraction
console.log(a * b);   // 30  — Multiplication
console.log(a / b);   // 3.333... — Division
console.log(a % b);   // 1   — Modulus (remainder)
console.log(a ** b);  // 1000 — Exponent (10³)
```

**Dry Run:**
| Expression | Calculation | Result |
|-----------|-------------|--------|
| `10 + 3` | 10 + 3 | 13 |
| `10 - 3` | 10 - 3 | 7 |
| `10 * 3` | 10 × 3 | 30 |
| `10 / 3` | 10 ÷ 3 | 3.333... |
| `10 % 3` | 10 ÷ 3 remainder | 1 |
| `10 ** 3` | 10³ | 1000 |

---

### Assignment Operators
```javascript
let x = 10;    // Simple assignment

x += 5;  // x = x + 5  → x = 15
x -= 3;  // x = x - 3  → x = 12
x *= 2;  // x = x * 2  → x = 24
x /= 4;  // x = x / 4  → x = 6
x %= 4;  // x = x % 4  → x = 2
```

**Dry Run:**
| Step | Expression | x before | Calculation | x after |
|------|-----------|----------|-------------|---------|
| 1 | `x = 10` | — | — | 10 |
| 2 | `x += 5` | 10 | 10 + 5 | 15 |
| 3 | `x -= 3` | 15 | 15 - 3 | 12 |
| 4 | `x *= 2` | 12 | 12 × 2 | 24 |
| 5 | `x /= 4` | 24 | 24 ÷ 4 | 6 |
| 6 | `x %= 4` | 6 | 6 % 4 | 2 |

---

### Comparison Operators
```javascript
let a = 5;

// Loose equality (type convert karta hai)
console.log(a == "5");    // true  ← ⚠️ type convert!
console.log(a == 5);      // true

// Strict equality (type bhi check karta hai)
console.log(a === "5");   // false ← ✅ SAHI tarika
console.log(a === 5);     // true

// Not equal
console.log(a != "5");    // false (loose)
console.log(a !== "5");   // true  (strict) ✅

// Greater / Less
console.log(a > 3);       // true
console.log(a < 3);       // false
console.log(a >= 5);      // true
console.log(a <= 4);      // false
```

---

### Logical Operators
```javascript
let age = 20;
let hasID = true;

// AND (&&) — DONO true hone chahiye
console.log(age >= 18 && hasID);  // true

// OR (||) — Koi EK true ho toh kaafi
console.log(age >= 21 || hasID);  // true

// NOT (!) — Ulta kar deta hai
console.log(!hasID);              // false
console.log(!false);              // true
```

#### Short-Circuit Evaluation (Important for Interview!)
```javascript
// && — Pehla falsy milte hi ruk jaao
console.log(0 && "hello");       // 0 (pehla falsy = 0)
console.log(1 && "hello");       // "hello" (dono truthy, last value)

// || — Pehla truthy milte hi ruk jaao
console.log(0 || "hello");       // "hello" (pehla truthy)
console.log("hi" || "hello");    // "hi" (pehla truthy mil gaya)

// Practical use:
let username = null;
let displayName = username || "Guest";
console.log(displayName); // "Guest"
```

---

### Unary Operators (Increment / Decrement)
```javascript
let x = 5;

// Post-increment: pehle use karo, phir badhao
console.log(x++); // 5 (pehle 5 print, PHIR x = 6)
console.log(x);   // 6

// Pre-increment: pehle badhao, phir use karo
console.log(++x); // 7 (pehle x = 7, PHIR 7 print)

// Post-decrement
let y = 10;
console.log(y--); // 10 (pehle print, phir y = 9)
console.log(y);   // 9

// Pre-decrement
console.log(--y); // 8
```

**Dry Run — `i++` vs `++i`:**
| Step | Code | Value Used | Variable After |
|------|------|-----------|---------------|
| 1 | `let x = 5` | — | x = 5 |
| 2 | `x++` (post) | 5 printed | x = 6 |
| 3 | `++x` (pre) | 7 printed | x = 7 |
| 4 | `x--` (post) | 7 printed | x = 6 |
| 5 | `--x` (pre) | 5 printed | x = 5 |

---

### Ternary Operator (Short if-else)
```javascript
let age = 20;
let status = age >= 18 ? "Adult" : "Minor";
console.log(status); // "Adult"

// Same as:
// if (age >= 18) { status = "Adult"; } else { status = "Minor"; }
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: `=` vs `==` vs `===`
```javascript
// ❌ Assignment in condition
if (x = 5) { } // Yeh ASSIGN karta hai, compare nahi!

// ✅ Comparison
if (x === 5) { }
```

### ❌ Mistake 2: `i++` vs `++i` confusion
```javascript
let a = 5;
let b = a++; // b = 5, a = 6 (post: pehle assign, phir increment)
let c = ++a; // c = 7, a = 7 (pre: pehle increment, phir assign)
```

### ❌ Mistake 3: String + Number confusion
```javascript
console.log("5" + 3);    // "53" (concatenation!)
console.log("5" - 3);    // 2 (numeric conversion!)
// + ke saath string = concatenation, baaki operators = numeric
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: `==` aur `===` mein kya farak hai?**
> `==` type convert karta hai (loose), `===` type bhi match karta hai (strict). Hamesha `===` use karo.

### Medium:
**Q: Output batao:**
```javascript
console.log(1 + 2 + "3" + 4 + 5);
```
> `1+2=3` → `3+"3"="33"` → `"33"+4="334"` → `"334"+5="3345"`. Answer: `"3345"`

### Company-focused:
**Q: (Rubico) Short-circuit se default value kaise set karte hain?**
> `let name = input || "default"` — agar `input` falsy hai toh `"default"` use hoga
> Better: `let name = input ?? "default"` — Nullish coalescing (sirf null/undefined pe)

---

## 6️⃣ Practice Problems

### Problem 1: Even-Odd check using modulus
```javascript
// Number lo user se aur batao even hai ya odd
```
> 💡 Hint: `num % 2 === 0` toh even

### Problem 2: Age checker using ternary
```javascript
// Age lo aur ternary operator se "Adult" ya "Minor" print karo
```
> 💡 Hint: `age >= 18 ? "Adult" : "Minor"`

### Problem 3: Output predict karo
```javascript
let x = 5;
console.log(x++ + ++x);
```
> 💡 Hint: `x++` = 5 use, x becomes 6. `++x` = x becomes 7, 7 use. 5 + 7 = 12

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** `10 % 3` ka result kya hai?
- (A) 3
- (B) 3.33
- (C) 1 ✅
- (D) 0

**Q2:** `5 === "5"` ka output kya hai?
- (A) true
- (B) false ✅
- (C) undefined
- (D) Error

**Q3:** `console.log(0 || "hello")` ka output?
- (A) 0
- (B) true
- (C) "hello" ✅
- (D) false

**Q4:** `let x = 3; console.log(x++);` ka output?
- (A) 4
- (B) 3 ✅
- (C) undefined
- (D) Error

**Q5:** Ternary operator mein kitne operands hote hain?
- (A) 1
- (B) 2
- (C) 3 ✅
- (D) 4

---

## 8️⃣ Quick Revision Summary

```
✅ Arithmetic: +, -, *, /, %, **
✅ Assignment: =, +=, -=, *=, /=
✅ Comparison: == (loose), === (strict) → HAMESHA === use karo
✅ Logical: && (AND), || (OR), ! (NOT)
✅ i++ (post) = pehle use, phir badhao
✅ ++i (pre) = pehle badhao, phir use
✅ Ternary: condition ? true_val : false_val
✅ Short-circuit: || pehla truthy deta hai, && pehla falsy
✅ "5" + 3 = "53" but "5" - 3 = 2
```

---

> ⏭️ **Next:** [04_conditions.md](./04_conditions.md) — Conditional Statements seekho!
