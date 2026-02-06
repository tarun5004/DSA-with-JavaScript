# 📌 Loops in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Loop** = ek kaam ko **baar baar** karna jab tak condition true hai.

Real life example:
- Tum gym mein 10 push-ups karte ho → har push-up ek **iteration** hai
- Jab tak 10 nahi ho jaate, tum karte rehte ho → yeh **loop** hai
- 10 ho gaye? → loop **khatam**

### Types of Loops:
```
Loops
├── for          → jab pata ho kitni baar chalana hai
├── while        → jab pata nahi kitni baar, bas condition check karo
├── do...while   → kam se kam EK baar toh chale hi
├── for...of     → array/string ke elements pe loop
└── for...in     → object ke keys pe loop
```

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- Loop ke bina koi bhi DSA problem solve nahi hogi
- Pattern printing — har coding test mein aata hai
- Loop optimization pe questions aate hain

### Genpact / Rubico:
- Array traverse karna = loop
- String reverse karna = loop
- Nested loops se pattern problems (bohot common coding round question)

---

## 3️⃣ JavaScript Syntax & Example

### `for` Loop — Sabse Zyada Use Hone Wala
```javascript
// Syntax: for (initialize; condition; increment) { body }

for (let i = 1; i <= 5; i++) {
  console.log("Count:", i);
}
// Output: Count: 1, Count: 2, Count: 3, Count: 4, Count: 5
```

**Dry Run:**
| Iteration | i | Condition (i<=5) | Output | i after i++ |
|-----------|---|-----------------|--------|-------------|
| 1 | 1 | true | Count: 1 | 2 |
| 2 | 2 | true | Count: 2 | 3 |
| 3 | 3 | true | Count: 3 | 4 |
| 4 | 4 | true | Count: 4 | 5 |
| 5 | 5 | true | Count: 5 | 6 |
| 6 | 6 | false ❌ | STOP | — |

---

### `while` Loop — Jab Tak Condition True Hai
```javascript
let count = 1;

while (count <= 5) {
  console.log("Count:", count);
  count++;
}
```

**Dry Run:** Same output as `for` loop. Differences:
- `for` mein sab ek line mein (init, condition, increment)
- `while` mein alag-alag jagah likhte hain

---

### `do...while` Loop — Kam Se Kam Ek Baar Chalega
```javascript
let num = 10;

do {
  console.log("Num:", num); // Yeh EK baar chalega even though condition false hai
  num++;
} while (num < 5);
// Output: Num: 10 (sirf ek baar — condition check BAAD mein hota hai)
```

**`while` vs `do...while`:** 
```javascript
// while — pehle check, phir execute
let x = 10;
while (x < 5) {
  console.log(x); // ❌ KABHI nahi chalega
}

// do-while — pehle execute, phir check
let y = 10;
do {
  console.log(y); // ✅ EK baar chalega (10 print hoga)
} while (y < 5);
```

---

### `for...of` — Array/String ke Elements Pe
```javascript
let fruits = ["Apple", "Banana", "Mango"];

for (let fruit of fruits) {
  console.log(fruit);
}
// Output: Apple, Banana, Mango

// String pe bhi chalta hai!
let name = "Varun";
for (let char of name) {
  console.log(char);
}
// Output: V, a, r, u, n
```

---

### `for...in` — Object ke Keys Pe
```javascript
let student = { name: "Varun", age: 21, branch: "MCA" };

for (let key in student) {
  console.log(key + ": " + student[key]);
}
// Output:
// name: Varun
// age: 21
// branch: MCA
```

---

### Nested Loops (Loop ke Andar Loop)
```javascript
// Star pattern: Right-angled triangle
for (let i = 1; i <= 5; i++) {
  let row = "";
  for (let j = 1; j <= i; j++) {
    row += "* ";
  }
  console.log(row);
}
/*
Output:
*
* *
* * *
* * * *
* * * * *
*/
```

**Dry Run:**
| i | j runs | row | Output |
|---|--------|-----|--------|
| 1 | 1 time | "* " | * |
| 2 | 2 times | "* * " | * * |
| 3 | 3 times | "* * * " | * * * |
| 4 | 4 times | "* * * * " | * * * * |
| 5 | 5 times | "* * * * * " | * * * * * |

---

### `break` and `continue`
```javascript
// break — loop TODH do
for (let i = 1; i <= 10; i++) {
  if (i === 5) break;  // 5 pe ruk jaao
  console.log(i);
}
// Output: 1, 2, 3, 4

// continue — is iteration ko SKIP karo
for (let i = 1; i <= 5; i++) {
  if (i === 3) continue; // 3 ko skip karo
  console.log(i);
}
// Output: 1, 2, 4, 5
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: Infinite Loop!
```javascript
// ❌ KHATARNAK — yeh kabhi nahi rukega!
let i = 1;
while (i <= 5) {
  console.log(i);
  // i++ bhool gaye! → i hamesha 1 rahega → infinite loop
}

// ✅ SAHI
let i = 1;
while (i <= 5) {
  console.log(i);
  i++; // INCREMENT mat bhoolo!
}
```

### ❌ Mistake 2: Off-by-one error
```javascript
// ❌ 5 baar chalana tha, 4 baar chala
for (let i = 1; i < 5; i++) { } // 1,2,3,4 — only 4 times!

// ✅ SAHI — 5 baar chalao
for (let i = 1; i <= 5; i++) { } // 1,2,3,4,5 — 5 times ✅

// Ya phir 0-based:
for (let i = 0; i < 5; i++) { } // 0,1,2,3,4 — 5 times ✅
```

### ❌ Mistake 3: `for...in` array pe use karna
```javascript
// ❌ for...in array pe — index milta hai, value nahi
let arr = [10, 20, 30];
for (let i in arr) {
  console.log(i); // "0", "1", "2" — strings hain!
}

// ✅ for...of array pe — value milti hai
for (let val of arr) {
  console.log(val); // 10, 20, 30
}
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: `for` aur `while` mein kya farak hai?**
> `for` — jab pata ho kitni baar loop chalana hai
> `while` — jab condition-based hai, count pata nahi

### Medium:
**Q: Output batao:**
```javascript
for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (i === j) continue;
    console.log(i, j);
  }
}
```
> Answer: `0 1`, `0 2`, `1 0`, `1 2`, `2 0`, `2 1` (jab i===j toh skip)

### Company-focused:
**Q: (Genpact) Sum of digits of a number**
```javascript
let num = 1234;
let sum = 0;
while (num > 0) {
  sum += num % 10;  // last digit nikalo
  num = Math.floor(num / 10); // last digit hata do
}
console.log(sum); // 10 (1+2+3+4)
```

---

## 6️⃣ Practice Problems

### Problem 1: Multiplication Table
```javascript
// Kisi bhi number ka table print karo (1 se 10 tak)
```
> 💡 Hint: `for` loop mein `num * i` print karo

### Problem 2: Number pyramid
```javascript
// Input: 5
// Output:
//     1
//    1 2
//   1 2 3
//  1 2 3 4
// 1 2 3 4 5
```
> 💡 Hint: Nested loops — outer for rows, inner for spaces + numbers

### Problem 3: FizzBuzz (Classic Interview Question!)
```javascript
// 1 se 100 tak print karo:
// 3 ka multiple → "Fizz", 5 ka multiple → "Buzz", dono ka → "FizzBuzz"
```
> 💡 Hint: `i % 3 === 0`, `i % 5 === 0` conditions use karo

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** `do-while` loop minimum kitni baar chalega?
- (A) 0
- (B) 1 ✅
- (C) 2
- (D) Depend karta hai

**Q2:** `break` ka kaam kya hai?
- (A) Loop skip karna
- (B) Loop todna/khatam karna ✅
- (C) Loop repeat karna
- (D) Loop slow karna

**Q3:** Array pe values iterate karne ke liye kaunsa best hai?
- (A) for...in
- (B) for...of ✅
- (C) while
- (D) do-while

**Q4:** `for (let i = 0; i < 5; i++)` mein loop kitni baar chalega?
- (A) 4
- (B) 5 ✅
- (C) 6
- (D) Infinite

**Q5:** `continue` kya karta hai?
- (A) Loop todta hai
- (B) Current iteration skip karta hai ✅
- (C) Loop restart karta hai
- (D) Error deta hai

---

## 8️⃣ Quick Revision Summary

```
✅ for — fixed number of iterations
✅ while — condition-based, pehle check
✅ do-while — kam se kam 1 baar chalega
✅ for...of — array/string values ke liye
✅ for...in — object keys ke liye
✅ break — loop todna, continue — iteration skip
✅ Nested loop — pattern printing ke liye
✅ Infinite loop se bachho — increment bhoolna = crash!
✅ Off-by-one error se bachho — < vs <= samjho
```

---

> ⏭️ **Next:** [06_functions.md](./06_functions.md) — Functions seekho!
