# 📌 Closures in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Closure** = jab ek function **apne bahar ki variables ko yaad rakhta** hai, even after outer function khatam ho chuki ho.

Real life example:
- Tum school se pass out ho gaye (function khatam) 🎓
- Lekin tumhe apne teacher ka naam yaad hai (closure — memory mein hai!) 
- School khatam, lekin yaadein baaki 💭

```javascript
function school() {
  let teacher = "Sharma Ji"; // outer variable
  
  function student() {
    console.log("Mere teacher: " + teacher); // yaad hai! ← CLOSURE
  }
  
  return student;
}

let alumni = school(); // school() khatam ho gayi
alumni();              // "Mere teacher: Sharma Ji" ← still yaad hai!
```

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- Closure = **TOP 5 JavaScript interview questions** mein se ek
- Data privacy, module pattern — sab closures pe based

### Genpact / Rubico:
- Tricky output questions closures pe aate hain
- Counter without global variable — closure se
- `setTimeout` + loop = classic closure question

---

## 3️⃣ JavaScript Syntax & Example

### Basic Closure
```javascript
function outer() {
  let count = 0; // outer variable

  function inner() {
    count++;
    console.log("Count:", count);
  }

  return inner;
}

let counter = outer();
counter(); // Count: 1
counter(); // Count: 2
counter(); // Count: 3
// count variable private hai — bahar se access nahi ho sakta!
```

**Dry Run:**
| Call | count before | Action | count after | Output |
|------|-------------|--------|-------------|--------|
| 1 | 0 | count++ | 1 | Count: 1 |
| 2 | 1 | count++ | 2 | Count: 2 |
| 3 | 2 | count++ | 3 | Count: 3 |

---

### Private Variables Using Closures
```javascript
function bankAccount(initialBalance) {
  let balance = initialBalance; // PRIVATE — bahar se nahi dikh sakta!

  return {
    deposit(amount) {
      balance += amount;
      console.log(`Deposited: ₹${amount}. Balance: ₹${balance}`);
    },
    withdraw(amount) {
      if (amount > balance) {
        console.log("Insufficient funds!");
        return;
      }
      balance -= amount;
      console.log(`Withdrawn: ₹${amount}. Balance: ₹${balance}`);
    },
    getBalance() {
      return balance;
    }
  };
}

let myAccount = bankAccount(1000);
myAccount.deposit(500);   // Deposited: ₹500. Balance: ₹1500
myAccount.withdraw(200);  // Withdrawn: ₹200. Balance: ₹1300
console.log(myAccount.getBalance()); // 1300
// console.log(balance);  // ❌ Error — private hai!
```

---

### Classic Interview Problem — Loop + Closure
```javascript
// ❌ Problem: var ke saath
for (var i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i);
  }, 1000);
}
// Output: 3, 3, 3 ← GALAT! (var shared hai)

// ✅ Fix 1: let use karo (block scope)
for (let i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i);
  }, 1000);
}
// Output: 0, 1, 2 ← SAHI!

// ✅ Fix 2: IIFE se closure banao
for (var i = 0; i < 3; i++) {
  (function(j) {
    setTimeout(function() {
      console.log(j);
    }, 1000);
  })(i);
}
// Output: 0, 1, 2
```

---

### Function Factory Using Closure
```javascript
function multiplier(factor) {
  return function(number) {
    return number * factor;
  };
}

let double = multiplier(2);
let triple = multiplier(3);

console.log(double(5));  // 10 (5 × 2)
console.log(triple(5));  // 15 (5 × 3)
console.log(double(10)); // 20 (10 × 2)
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: Closure loop trap
```javascript
// ❌ var + loop + setTimeout = sab same value
// ✅ let use karo ya IIFE se closure banao (upar dekho)
```

### ❌ Mistake 2: Closure = memory leak sochna
```javascript
// Closure memory use karta hai (variables yaad rakhta hai)
// Lekin modern JS engines smart hain — GC handle karta hai
// Bas unnecessary closures mat banao
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: Closure kya hai?**
> Closure tab banta hai jab inner function outer function ki variables ko access karta hai — even after outer function return ho chuki ho.

### Medium:
**Q: Output batao:**
```javascript
function outer() {
  let x = 10;
  function inner() {
    console.log(x);
  }
  x = 20;
  return inner;
}
outer()();
```
> Answer: `20`. Closure **reference** store karta hai, value nahi. Jab inner execute hua, x already 20 tha.

### Company-focused:
**Q: (Rubico) Counter banao jo increment, decrement, reset kare — bina global variable ke.**
```javascript
function createCounter() {
  let count = 0;
  return {
    increment: () => ++count,
    decrement: () => --count,
    reset: () => count = 0,
    getCount: () => count
  };
}
```

---

## 6️⃣ Practice Problems

### Problem 1: Rate limiter
```javascript
// Function banao jo 3 baar se zyada call nahi ho sake
```
> 💡 Hint: Closure mein counter rakh ke limit check karo

### Problem 2: Once function
```javascript
// Function banao jo sirf EK baar execute ho — baad mein kuch na kare
```
> 💡 Hint: Boolean flag closure mein store karo

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** Closure kab banta hai?
- (A) Jab function define hota hai
- (B) Jab inner function outer variables access karta hai ✅
- (C) Jab loop chalta hai
- (D) Jab object banta hai

**Q2:** Closure kya store karta hai?
- (A) Value ki copy
- (B) Variable ka reference ✅
- (C) Function ka code
- (D) Memory address

**Q3:** `var` + loop + `setTimeout` mein problem kya hai?
- (A) Syntax Error
- (B) Sab iterations same value print karti hain ✅
- (C) Loop nahi chalta
- (D) setTimeout kaam nahi karta

**Q4:** Private variables banane ka tarika?
- (A) `private` keyword
- (B) Closures ✅
- (C) `#` symbol (only in classes)
- (D) Both B and C ✅

**Q5:** Closure mein outer function ka scope kab tak rehta hai?
- (A) Outer function khatam hone tak
- (B) Jab tak inner function exist karta hai ✅
- (C) 10 seconds
- (D) Browser close hone tak

---

## 8️⃣ Quick Revision Summary

```
✅ Closure = inner function remembers outer variables
✅ Even after outer function is done, variables yaad rehti hain
✅ Closure REFERENCE store karta hai, value nahi
✅ Use: Private variables, counters, factory functions
✅ var + loop + setTimeout = closure trap (let use karo)
✅ Memory mein tab tak rehta hai jab tak inner function exist kare
✅ Module pattern closures pe based hai
```

---

> ⏭️ **Next:** [12_async_basics.md](./12_async_basics.md) — Async Basics seekho!
