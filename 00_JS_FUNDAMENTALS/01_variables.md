# 📌 Variables in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Variable** matlab ek **dabba** (container) jisme hum koi bhi cheez rakh sakte hain — number, naam, ya kuch bhi.

Jaise tumhare school bag mein alag-alag compartments hain — ek mein books, ek mein pencil, ek mein tiffin. Har compartment ka ek naam hai. Bas yehi **variable** hai programming mein!

```
Variable = Ek naam wala dabba jisme value store hoti hai
```

JavaScript mein **3 tarike** hain variable banane ke:

| Keyword | Kab Use Karo | Value Change? | Re-declare? |
|---------|-------------|---------------|-------------|
| `var` | ❌ Ab mat karo (purana hai) | ✅ Haan | ✅ Haan |
| `let` | ✅ Jab value change ho sakti hai | ✅ Haan | ❌ Nahi |
| `const` | ✅ Jab value fix hai | ❌ Nahi | ❌ Nahi |

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus Placements:
- Har interview mein **`var` vs `let` vs `const`** poochha jaata hai
- **Hoisting** pe MCQ aate hain TCS NQT, Infosys mein
- Scope-related tricky output questions Genpact mein aate hain

### Genpact / Rubico / Service-based:
- MCQ paper mein variable scope ke questions fix aate hain
- Coding round mein sahi variable use karna zaroori hai
- `const` vs `let` ka sahi use dikhana = good coding practice = interviewer impressed

---

## 3️⃣ JavaScript Syntax & Example

### `var` — The Old Way (Purana Tarika)
```javascript
var naam = "Varun";
console.log(naam); // Output: Varun

var naam = "Rahul"; // Re-declare allowed hai (bad practice!)
console.log(naam); // Output: Rahul
```

**Dry Run:**
| Line | Action | Memory | Console |
|------|--------|--------|---------|
| 1 | `var naam = "Varun"` | naam → "Varun" | — |
| 2 | `console.log(naam)` | naam → "Varun" | Varun |
| 3 | `var naam = "Rahul"` | naam → "Rahul" | — |
| 4 | `console.log(naam)` | naam → "Rahul" | Rahul |

---

### `let` — The Modern Way (Aaj Ka Tarika)
```javascript
let age = 21;
console.log(age); // Output: 21

age = 22;          // ✅ Value change — allowed!
console.log(age); // Output: 22

// let age = 25;   // ❌ ERROR — Re-declare not allowed!
```

**Dry Run:**
| Line | Action | Memory | Console |
|------|--------|--------|---------|
| 1 | `let age = 21` | age → 21 | — |
| 2 | `console.log(age)` | age → 21 | 21 |
| 3 | `age = 22` | age → 22 | — |
| 4 | `console.log(age)` | age → 22 | 22 |

---

### `const` — The Locked Box (Taala Lagaa Dabba)
```javascript
const PI = 3.14159;
console.log(PI);  // Output: 3.14159

// PI = 3.15;     // ❌ TypeError! const ki value CHANGE nahi hoti!
```

---

### Variable Naming Rules
```javascript
// ✅ VALID Names
let myName = "Varun";     // camelCase — BEST practice
let _private = true;       // underscore se start
let $price = 500;          // dollar sign se start
let age2 = 25;             // number beech/end mein OK

// ❌ INVALID Names
// let 2age = 25;          // Number se start — NOT allowed
// let my-name = "Varun";  // Hyphen — NOT allowed
// let my name = "Varun";  // Space — NOT allowed
// let class = "MCA";      // Reserved keyword — NOT allowed
```

---

### Declaration vs Initialization
```javascript
// Declaration — sirf dabba banaya
let city;
console.log(city); // undefined (khali dabba)

// Initialization — dabba + value
let country = "India";
console.log(country); // India

// Baad mein value dena
city = "Delhi";
console.log(city); // Delhi
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: `const` bina value ke
```javascript
// ❌ GALAT
const name;
name = "Varun"; // SyntaxError!

// ✅ SAHI
const name = "Varun";
```

### ❌ Mistake 2: `let` se dobara declare karna
```javascript
// ❌ GALAT
let x = 10;
let x = 20; // SyntaxError!

// ✅ SAHI
let x = 10;
x = 20; // Reassign karo, re-declare nahi
```

### ❌ Mistake 3: `var` use karna modern code mein
```javascript
// ❌ AVOID
var name = "Varun";

// ✅ BETTER
const name = "Varun"; // value fix hai toh const
let age = 21;          // value change hogi toh let
```

### ❌ Mistake 4: Bina declare kiye variable use karna
```javascript
// ❌ KHATARNAK
myVar = 100; // Global ban jaata hai — bugs ka raasta!

// ✅ SAHI
let myVar = 100;
```

### ❌ Mistake 5: Case sensitivity bhoolna
```javascript
let Name = "Varun";
let name = "Rahul";
// Yeh DONO alag variables hain! JS case-sensitive hai.
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: `var`, `let`, aur `const` mein kya difference hai?**
> `var` = function-scoped, re-declare allowed, hoisting mein undefined milta hai
> `let` = block-scoped, re-declare NOT allowed, TDZ mein rahta hai
> `const` = block-scoped, re-declare & reassign dono NOT allowed

### Medium:
**Q: Output batao:**
```javascript
console.log(a);
var a = 10;
console.log(b);
let b = 20;
```
> Answer: `undefined` phir `ReferenceError`. `var` hoist hota hai (value undefined), `let` TDZ mein hota hai.

### Company-focused (Genpact/Rubico):
**Q: Output batao:**
```javascript
var x = 10;
{
  let x = 20;
  console.log(x);
}
console.log(x);
```
> Answer: `20` phir `10`. `let` block-scoped hai, block ke andar apna `x` hai.

**Q: Kya `const` object ki properties change ho sakti hain?**
```javascript
const user = { name: "Varun" };
user.name = "Rahul";
console.log(user.name);
```
> Answer: `Rahul`. `const` reference lock karta hai, properties nahi.

---

## 6️⃣ Practice Problems

### Problem 1: Swap two variables without a third variable
```javascript
let a = 5, b = 10;
// a = 10, b = 5 banana hai — bina teesri variable ke
```
> 💡 Hint: Destructuring `[a, b] = [b, a]` ya arithmetic trick use karo

### Problem 2: Temperature converter
```javascript
// Celsius ko Fahrenheit mein convert karo
// Formula: F = (C × 9/5) + 32
// const use karo jahan zaroorat ho
```
> 💡 Hint: Formula ko directly variable mein store karo

### Problem 3: Predict output (bina run kiye)
```javascript
var a = 1;
let b = 2;
const c = 3;
a = 10;  // ?
b = 20;  // ?
c = 30;  // ?
```
> 💡 Hint: `const` reassign nahi hota — error aayega

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** JavaScript mein variable declare karne ke kitne keywords hain?
- (A) 1
- (B) 2
- (C) 3 ✅
- (D) 4

**Q2:** `const` variable ko declare karte waqt value dena zaroori hai?
- (A) Nahi
- (B) Haan ✅
- (C) Browser pe depend karta hai
- (D) Sirf Node.js mein

**Q3:** Kaunsa keyword block-scoped NAHI hai?
- (A) let
- (B) const
- (C) var ✅
- (D) Sab block-scoped hain

**Q4:** `let x;` ke baad `console.log(x)` ka output kya hoga?
- (A) null
- (B) 0
- (C) undefined ✅
- (D) Error

**Q5:** JavaScript mein naming convention kaunsa standard hai?
- (A) snake_case
- (B) camelCase ✅
- (C) PascalCase
- (D) kebab-case

---

## 8️⃣ Quick Revision Summary

```
✅ Variable = Naam wala dabba for storing values
✅ var    → Purana, function-scoped, AVOID karo
✅ let    → Modern, block-scoped, value change ho sakti hai
✅ const  → Modern, block-scoped, value FIXED hai
✅ Naming → camelCase use karo (myAge, firstName)
✅ const + object → properties change ho sakti hain
✅ Hamesha const se shuru karo → zaroorat pade toh let use karo
✅ var KABHI mat use karo modern code mein
```

---

> ⏭️ **Next:** [02_datatypes.md](./02_datatypes.md) — Data Types seekho!
