# 📌 Conditional Statements in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Condition** = ek sawaal jiska jawaab **haan ya nahi** mein ho.

Real life mein hum roz decisions lete hain:
- Agar **baarish ho rahi hai** → chata le jaa
- Agar **baarish nahi** → bina chate ke jaa

Programming mein bhi yahi hota hai — computer ko bolte hain: **"Agar yeh condition true hai toh yeh karo, warna woh karo."**

### Types:
```
Conditionals
├── if
├── if...else
├── if...else if...else
├── switch
└── Ternary operator (? :) → already covered in operators
```

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- Logic building ka base hai — bina iske koi bhi problem solve nahi hogi
- Coding tests mein har jagah conditions use hoti hain

### Genpact / Rubico:
- Grade calculator, eligibility check — common coding round questions
- `switch` vs `if-else` performance question interview mein aata hai

---

## 3️⃣ JavaScript Syntax & Example

### `if` Statement
```javascript
let age = 20;

if (age >= 18) {
  console.log("Tum adult ho! 🎉");
}
// Output: Tum adult ho! 🎉
```

**Dry Run:**
| Step | Check | Result | Action |
|------|-------|--------|--------|
| 1 | `age >= 18` → `20 >= 18` | true | Block execute hoga |
| 2 | `console.log(...)` | — | "Tum adult ho! 🎉" |

---

### `if...else`
```javascript
let marks = 30;

if (marks >= 33) {
  console.log("Pass ho gaye! ✅");
} else {
  console.log("Fail ho gaye! ❌");
}
// Output: Fail ho gaye! ❌
```

**Dry Run:**
| Step | Check | Result | Action |
|------|-------|--------|--------|
| 1 | `marks >= 33` → `30 >= 33` | false | else block chalega |
| 2 | `console.log("Fail...")` | — | "Fail ho gaye! ❌" |

---

### `if...else if...else` (Multiple Conditions)
```javascript
let marks = 75;

if (marks >= 90) {
  console.log("Grade: A+ 🌟");
} else if (marks >= 80) {
  console.log("Grade: A");
} else if (marks >= 70) {
  console.log("Grade: B");
} else if (marks >= 60) {
  console.log("Grade: C");
} else if (marks >= 33) {
  console.log("Grade: D (Pass)");
} else {
  console.log("Fail ❌");
}
// Output: Grade: B
```

**Dry Run:**
| Step | Check | Result | Next |
|------|-------|--------|------|
| 1 | `75 >= 90` | false | next check |
| 2 | `75 >= 80` | false | next check |
| 3 | `75 >= 70` | true ✅ | "Grade: B" print, STOP |

> Jab ek condition true ho jaati hai, baaki SKIP ho jaati hain!

---

### `switch` Statement
```javascript
let day = 3;

switch (day) {
  case 1:
    console.log("Monday");
    break;
  case 2:
    console.log("Tuesday");
    break;
  case 3:
    console.log("Wednesday");
    break;
  case 4:
    console.log("Thursday");
    break;
  case 5:
    console.log("Friday");
    break;
  default:
    console.log("Weekend!");
}
// Output: Wednesday
```

**Without `break` — Fall-through:**
```javascript
let x = 2;
switch (x) {
  case 1:
    console.log("One");
  case 2:
    console.log("Two");   // ✅ match
  case 3:
    console.log("Three"); // ⚠️ yeh bhi chalega! (no break)
  default:
    console.log("Default"); // ⚠️ yeh bhi chalega!
}
// Output: Two, Three, Default (SARE neeche wale chal gaye!)
```

> **Lesson:** `break` lagana BHOOLNA mat!

---

### Nested Conditions
```javascript
let age = 25;
let hasLicense = true;

if (age >= 18) {
  if (hasLicense) {
    console.log("Gaadi chala sakte ho! 🚗");
  } else {
    console.log("Pehle license banwao!");
  }
} else {
  console.log("Abhi chhote ho!");
}
// Output: Gaadi chala sakte ho! 🚗
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: `=` ki jagah `==` ya `===`
```javascript
// ❌ GALAT — yeh assignment hai, comparison nahi!
if (x = 5) { } // Hamesha true hoga!

// ✅ SAHI
if (x === 5) { }
```

### ❌ Mistake 2: `switch` mein `break` bhoolna
```javascript
// ❌ GALAT — sab cases chal jaayenge!
switch (color) {
  case "red": console.log("Red");
  case "blue": console.log("Blue");
}

// ✅ SAHI
switch (color) {
  case "red": console.log("Red"); break;
  case "blue": console.log("Blue"); break;
}
```

### ❌ Mistake 3: Else if ke baad condition bhoolna
```javascript
// ❌ GALAT
if (x > 10) { } else if { } // SyntaxError!

// ✅ SAHI
if (x > 10) { } else if (x > 5) { }
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: `if-else` aur `switch` mein kya farak hai?**
> `if-else` range-based conditions ke liye (>, <, >=)
> `switch` exact value matching ke liye
> Bohot saari exact values compare karni hain toh `switch` better hai

### Medium:
**Q: Output batao:**
```javascript
let x = 10;
if (x > 5)
  console.log("A");
  console.log("B");
```
> Answer: `A` aur `B` dono print honge! `B` wali line `if` ke andar nahi hai (curly braces nahi hain). Sirf ek line `if` ke saath attach hoti hai bina braces ke.

### Company-focused:
**Q: (TCS NQT) Leap year check karo**
```javascript
function isLeapYear(year) {
  if ((year % 4 === 0 && year % 100 !== 0) || year % 400 === 0) {
    return true;
  }
  return false;
}
```

---

## 6️⃣ Practice Problems

### Problem 1: Voting eligibility
```javascript
// Age lo aur batao vote de sakte hain ya nahi (18+)
```
> 💡 Hint: Simple `if-else` with `age >= 18`

### Problem 2: Calculator using switch
```javascript
// Do numbers aur operator (+, -, *, /) lo
// switch se result nikalo
```
> 💡 Hint: `switch(operator)` with cases for +, -, *, /

### Problem 3: Largest of 3 numbers
```javascript
// 3 numbers lo aur sabse bada batao
```
> 💡 Hint: Nested `if-else` ya `Math.max()` use karo

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** `if (0)` ka block chalega?
- (A) Haan
- (B) Nahi ✅
- (C) Error
- (D) Depend karta hai

> 0 falsy hai, toh condition false hogi.

**Q2:** `switch` mein `break` na lagane pe kya hoga?
- (A) Error
- (B) Sirf matching case chalega
- (C) Fall-through — neeche ke sab cases chalenge ✅
- (D) Kuch nahi hoga

**Q3:** Ternary operator kitne operands leta hai?
- (A) 1
- (B) 2
- (C) 3 ✅
- (D) 4

**Q4:** `switch` strict comparison use karta hai ya loose?
- (A) Loose (==)
- (B) Strict (===) ✅
- (C) Dono
- (D) Koi bhi nahi

**Q5:** Nested `if` matlab kya hai?
- (A) if ke andar if ✅
- (B) if ke baad if
- (C) Multiple else
- (D) switch ke andar if

---

## 8️⃣ Quick Revision Summary

```
✅ if — single condition check
✅ if-else — do raaste (true/false)
✅ if-else if-else — multiple conditions
✅ switch — exact value matching (=== use hota hai)
✅ break ZAROOR lagao switch mein
✅ Curly braces {} hamesha lagao (even for single line)
✅ = (assign), == (loose compare), === (strict compare)
✅ Ternary = shortcut for if-else
```

---

> ⏭️ **Next:** [05_loops.md](./05_loops.md) — Loops seekho!
