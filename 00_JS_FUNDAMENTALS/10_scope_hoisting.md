# 📌 Scope & Hoisting in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

### Scope = Variable Ki Duniya 🌍
**Scope** = woh area jahan ek variable exist karta hai aur access ho sakta hai.

Socho: Tumhara school ID sirf **school ke andar** kaam karta hai — bahar nahi. Yehi **scope** hai!

### 3 Types of Scope:
```
Scope
├── Global Scope    → Poore program mein access
├── Function Scope  → Sirf function ke andar access
└── Block Scope     → Sirf { } ke andar access
```

### Hoisting = Upar Uthana ⬆️
JavaScript execute karne se pehle saare **declarations** ko mentally upar le jaata hai. Isko **hoisting** bolte hain.

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- Scope pe tricky output questions — har paper mein aate hain
- Hoisting pe MCQs — TCS, Infosys mein common

### Genpact / Rubico:
- `var` vs `let` vs `const` scope difference — must know
- TDZ (Temporal Dead Zone) — advanced question
- Closure samajhne ke liye scope samajhna zaroori hai

---

## 3️⃣ JavaScript Syntax & Example

### Global Scope
```javascript
let globalVar = "Main global hoon!";

function test() {
  console.log(globalVar); // ✅ Access hai!
}

test();                    // "Main global hoon!"
console.log(globalVar);    // ✅ "Main global hoon!"
```

### Function Scope
```javascript
function myFunc() {
  let localVar = "Main local hoon!";
  console.log(localVar); // ✅ Function ke andar access hai
}

myFunc();
// console.log(localVar); // ❌ ReferenceError — bahar access NAHI!
```

### Block Scope
```javascript
{
  let blockLet = "let wala";
  const blockConst = "const wala";
  var blockVar = "var wala";
}

// console.log(blockLet);   // ❌ Error — let block-scoped hai
// console.log(blockConst); // ❌ Error — const block-scoped hai
console.log(blockVar);      // ✅ "var wala" — var block-scoped NAHI hai!
```

**Dry Run — Scope Comparison:**
| Variable | Inside Block | Outside Block |
|----------|-------------|---------------|
| `var` | ✅ Access | ✅ Access (function-scoped) |
| `let` | ✅ Access | ❌ Error (block-scoped) |
| `const` | ✅ Access | ❌ Error (block-scoped) |

---

### Hoisting — `var`
```javascript
console.log(a); // undefined (hoisted but value nahi mili)
var a = 10;
console.log(a); // 10

// JavaScript internally aise dekhta hai:
// var a;           ← declaration hoist hua
// console.log(a);  ← undefined
// a = 10;          ← assignment apni jagah rahi
// console.log(a);  ← 10
```

### Hoisting — `let` & `const` (TDZ)
```javascript
// console.log(b); // ❌ ReferenceError (TDZ mein hai!)
let b = 20;
console.log(b); // 20

// TDZ = Temporal Dead Zone
// let/const hoist toh hote hain, lekin ACCESS nahi kar sakte
// jab tak declaration line execute na ho
```

**Dry Run — Hoisting:**
| Code | var | let/const |
|------|-----|-----------|
| Declare before use | ✅ Works | ✅ Works |
| Use before declare | `undefined` | ❌ ReferenceError (TDZ) |

### Function Hoisting
```javascript
// Function Declaration — POORA hoist hota hai
greet(); // ✅ "Hello!" — pehle call, baad mein define!
function greet() {
  console.log("Hello!");
}

// Function Expression — NAHI hoist hota
// sayHi(); // ❌ ReferenceError
const sayHi = function() {
  console.log("Hi!");
};
```

---

### Scope Chain
```javascript
let a = "global";

function outer() {
  let b = "outer";
  
  function inner() {
    let c = "inner";
    console.log(a); // ✅ "global" (scope chain se mila)
    console.log(b); // ✅ "outer"
    console.log(c); // ✅ "inner"
  }
  
  inner();
  // console.log(c); // ❌ Error — c inner ka hai
}

outer();
```
> **Scope Chain:** Inner → Outer → Global (andar se bahar dhundhta hai)

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: `var` ka unexpected behavior loops mein
```javascript
// ❌ var loop mein — sab 3 print honge!
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 3, 3, 3 ← GALAT!

// ✅ let use karo
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 0, 1, 2 ← SAHI!
```

### ❌ Mistake 2: Hoisting pe rely karna
```javascript
// ❌ Code confusing ho jaata hai
console.log(x); // undefined
var x = 5;

// ✅ Pehle declare karo
let x = 5;
console.log(x); // 5
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: Scope kya hai? Types batao.**
> Scope = variable ki visibility area. 3 types: Global, Function, Block.

### Medium:
**Q: TDZ (Temporal Dead Zone) kya hai?**
> `let`/`const` hoist hote hain but access nahi kar sakte jab tak declaration execute na ho. Is zone ko TDZ bolte hain. Access karne pe ReferenceError aata hai.

### Company-focused:
**Q: (Genpact) Output batao:**
```javascript
var a = 1;
function foo() {
  console.log(a); // ?
  var a = 2;
  console.log(a); // ?
}
foo();
```
> Answer: `undefined`, `2`. Function ke andar `var a` hoist hua (local scope mein), pehle `console.log` pe undefined mila, phir 2 assign hua.

---

## 6️⃣ Practice Problems

### Problem 1: Predict the output
```javascript
let x = 10;
function test() {
  console.log(x);
  let x = 20;
}
test();
```
> 💡 Hint: TDZ! Function ke andar `let x` hoist hua but access nahi ho sakta

### Problem 2: Fix the loop
```javascript
// Yeh code 0,1,2 print karna chahiye but nahi kar raha — fix karo
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
```
> 💡 Hint: `var` ko `let` mein badlo

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** `var` kaunse scope mein hota hai?
- (A) Block scope
- (B) Function scope ✅
- (C) No scope
- (D) Module scope

**Q2:** Hoisting mein `var` ki value kya milti hai?
- (A) null
- (B) undefined ✅
- (C) 0
- (D) Error

**Q3:** `let` ko use before declaration karne pe kya hoga?
- (A) undefined milega
- (B) ReferenceError ✅
- (C) null milega
- (D) Kuch nahi hoga

**Q4:** Function declaration hoist hota hai?
- (A) Haan, poora ✅
- (B) Sirf naam
- (C) Nahi
- (D) Partial

**Q5:** Scope chain kaunsi direction mein kaam karta hai?
- (A) Outer → Inner
- (B) Inner → Outer ✅
- (C) Random
- (D) Dono directions

---

## 8️⃣ Quick Revision Summary

```
✅ Scope = variable ki duniya (kahan access ho sakta hai)
✅ Global: poore program mein access
✅ Function: sirf function ke andar
✅ Block: sirf {} ke andar (let/const)
✅ var = function-scoped (block nahi)
✅ let/const = block-scoped
✅ Hoisting: declarations upar uth jaati hain
✅ var hoist → undefined milta hai
✅ let/const hoist → TDZ (ReferenceError)
✅ Function declarations poori hoist hoti hain
✅ Scope Chain: Inner → Outer → Global
```

---

> ⏭️ **Next:** [11_closures.md](./11_closures.md) — Closures seekho!
