# 📌 Functions in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Function** = ek **machine** jisme tum kuch **input** daalte ho, woh kaam karke **output** deti hai.

Real life example:
- **Juicer Machine** 🍊 → Fruits daalo (input), juice milega (output)
- Ek baar machine banao, baar baar use karo — yehi function hai!

### Kyun use karte hain?
```
1. Code Reusability — ek baar likho, baar baar use karo
2. Readability — code clean aur organized dikhta hai
3. DRY Principle — Don't Repeat Yourself
```

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- Functions ke bina ek bhi DSA problem solve nahi hogi
- Callback, recursion — sab functions pe based hai
- Arrow functions bohot poochhe jaate hain

### Genpact / Rubico:
- Function declaration vs expression — interview mein difference poochha jaata hai
- Higher-order functions — map, filter, reduce samajhne ke liye zaroori
- Arrow function syntax — modern JS interview must

---

## 3️⃣ JavaScript Syntax & Example

### 1. Function Declaration (Traditional Way)
```javascript
function greet(name) {
  return "Hello, " + name + "!";
}

console.log(greet("Varun")); // Hello, Varun!
console.log(greet("Rahul")); // Hello, Rahul!
```

**Dry Run:**
| Step | Call | Parameter `name` | Return Value | Console |
|------|------|-----------------|--------------|---------|
| 1 | `greet("Varun")` | "Varun" | "Hello, Varun!" | Hello, Varun! |
| 2 | `greet("Rahul")` | "Rahul" | "Hello, Rahul!" | Hello, Rahul! |

---

### 2. Function Expression (Variable mein store)
```javascript
const add = function(a, b) {
  return a + b;
};

console.log(add(5, 3)); // 8
```

---

### 3. Arrow Function (Modern JS — ES6) ⭐
```javascript
// Normal arrow function
const multiply = (a, b) => {
  return a * b;
};

// Short form — single expression
const square = (n) => n * n;

// Single parameter — parentheses optional
const double = n => n * 2;

console.log(multiply(4, 5)); // 20
console.log(square(6));       // 36
console.log(double(7));       // 14
```

---

### 4. Parameters & Arguments
```javascript
// Parameters — function definition mein
function add(a, b) { // a, b = parameters (placeholders)
  return a + b;
}

// Arguments — function call mein
add(5, 3); // 5, 3 = arguments (actual values)

// Default Parameters
function greet(name = "Guest") {
  return "Hello, " + name;
}
console.log(greet());        // Hello, Guest  (default use hua)
console.log(greet("Varun")); // Hello, Varun  (argument use hua)
```

---

### 5. Return Statement
```javascript
function add(a, b) {
  return a + b;    // value return karo
  console.log("Yeh kabhi nahi chalega!"); // return ke baad sab ignore!
}

// Bina return ke function
function sayHi() {
  console.log("Hi!");
  // koi return nahi → undefined return hoga
}

console.log(add(2, 3));   // 5
console.log(sayHi());     // Hi! phir undefined
```

---

### 6. Higher-Order Functions (Functions with Functions)
```javascript
// Function jo dusre function ko argument le
function operate(a, b, operation) {
  return operation(a, b);
}

const add = (x, y) => x + y;
const sub = (x, y) => x - y;

console.log(operate(10, 5, add)); // 15
console.log(operate(10, 5, sub)); // 5
```

---

### 7. Callback Function
```javascript
// Callback = function jo dusre function ko argument ke taur pe di jaaye

function processUser(name, callback) {
  console.log("Processing: " + name);
  callback(name);
}

processUser("Varun", function(n) {
  console.log("Welcome, " + n + "!");
});
// Processing: Varun
// Welcome, Varun!
```

---

### 8. IIFE (Immediately Invoked Function Expression)
```javascript
// Function jo turant execute ho jaaye
(function() {
  console.log("Main turant chala!");
})();
// Output: Main turant chala!

// Arrow IIFE
(() => {
  console.log("Arrow IIFE!");
})();
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: `return` bhoolna
```javascript
// ❌ GALAT — return nahi kiya
function add(a, b) {
  a + b; // value calculate hui but return nahi ki!
}
console.log(add(2, 3)); // undefined 😢

// ✅ SAHI
function add(a, b) {
  return a + b;
}
```

### ❌ Mistake 2: Function call mein `()` bhoolna
```javascript
function greet() { return "Hello!"; }

console.log(greet);    // [Function: greet] ← function reference print hua!
console.log(greet());  // "Hello!" ← function CALL hua ✅
```

### ❌ Mistake 3: Arrow function mein `this` confusion
```javascript
// Arrow functions ka apna `this` nahi hota — parent ka use karta hai
// Regular functions ka apna `this` hota hai
// Abhi deep mein mat jaao — yaad rakho difference hai
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: Function Declaration aur Function Expression mein kya farak hai?**
> Declaration: `function add() {}` — hoisted hota hai (upar call kar sakte ho)
> Expression: `const add = function() {}` — hoisted NAHI hota

```javascript
// Declaration — pehle call, baad mein define ✅
console.log(add(2,3)); // 5
function add(a,b) { return a+b; }

// Expression — pehle call = ❌ Error
console.log(mul(2,3)); // ReferenceError!
const mul = function(a,b) { return a*b; };
```

### Medium:
**Q: What is a Pure Function?**
> Same input → hamesha same output, koi side effect nahi
```javascript
// Pure ✅
const add = (a, b) => a + b;

// Impure ❌
let total = 0;
const addToTotal = (n) => { total += n; return total; };
```

### Company-focused:
**Q: (Rubico) Rest parameters kya hote hain?**
```javascript
function sum(...numbers) {
  return numbers.reduce((acc, num) => acc + num, 0);
}
console.log(sum(1, 2, 3, 4)); // 10
```

---

## 6️⃣ Practice Problems

### Problem 1: Factorial using function
```javascript
// function factorial(n) — n! return karo
// 5! = 5 × 4 × 3 × 2 × 1 = 120
```
> 💡 Hint: Loop lagao ya recursion use karo

### Problem 2: Palindrome checker
```javascript
// function isPalindrome(str) — returns true/false
// "madam" → true, "hello" → false
```
> 💡 Hint: String reverse karo aur compare karo

### Problem 3: Arrow function converter
```javascript
// Neeche di gayi functions ko arrow functions mein convert karo:
function square(n) { return n * n; }
function isEven(n) { return n % 2 === 0; }
function greet(name) { return "Hi " + name; }
```
> 💡 Hint: `const square = n => n * n;`

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** Function bina `return` ke kya return karta hai?
- (A) null
- (B) 0
- (C) undefined ✅
- (D) Error

**Q2:** Arrow function ka syntax kaunsa sahi hai?
- (A) `(a, b) -> a + b`
- (B) `(a, b) => a + b` ✅
- (C) `(a, b) >> a + b`
- (D) `(a, b) := a + b`

**Q3:** Function declaration hoisted hota hai?
- (A) Haan ✅
- (B) Nahi
- (C) Sirf strict mode mein
- (D) Sirf Node.js mein

**Q4:** Callback function kya hai?
- (A) Function jo error throw kare
- (B) Function jo dusre function ko argument ke taur pe mila ho ✅
- (C) Function jo loop mein chale
- (D) Function jo class ke andar ho

**Q5:** `const f = () => {};` mein `f()` kya return karega?
- (A) null
- (B) undefined ✅
- (C) 0
- (D) Empty object

---

## 8️⃣ Quick Revision Summary

```
✅ Function = reusable code block (machine)
✅ Declaration: function name() {} — hoisted
✅ Expression: const name = function() {} — NOT hoisted
✅ Arrow: const name = () => {} — short, modern
✅ Parameters = placeholders, Arguments = actual values
✅ return — value wapas bhejo (warna undefined)
✅ Default params: function(name = "Guest")
✅ Higher-order function = function jo function le ya return kare
✅ Callback = function as argument
✅ Pure function = same input → same output, no side effects
```

---

> ⏭️ **Next:** [07_arrays.md](./07_arrays.md) — Arrays seekho!
