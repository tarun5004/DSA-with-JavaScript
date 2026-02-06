# 📌 Recursion — Introduction

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Recursion** = jab ek function **khud ko call** karta hai.

Real life example:
- Tum **Russian Doll (Matryoshka)** khol rahe ho 🪆
- Ek doll ke andar dusri, uske andar teesri...
- Jab sabse chhoti doll mil jaaye → **BASE CASE** (ruk jaao!)
- Phir wapas sab band karo → **RETURN** hote hue wapas aao

```
Recursion = Function calls itself + Has a base case to stop
```

### 2 Rules (KABHI mat bhoolo):
1. **Base Case** — Rukne ki condition (warna infinite loop!)
2. **Recursive Case** — Khud ko chhoti problem ke saath call karo

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- Factorial, Fibonacci — basic recursion questions
- Recursion se Trees, Graphs, DP sab solve hote hain

### Genpact / Rubico:
- "Recursion vs Iteration" — conceptual question
- Tower of Hanoi, Power calculation — coding round mein aata hai

---

## 3️⃣ JavaScript Syntax & Example

### Basic: Countdown
```javascript
function countdown(n) {
  if (n === 0) {        // BASE CASE — ruk jaao!
    console.log("Done!");
    return;
  }
  console.log(n);
  countdown(n - 1);     // RECURSIVE CALL — chhoti problem
}

countdown(5);
// 5, 4, 3, 2, 1, Done!
```

**Call Stack Visualization:**
```
countdown(5) → print 5 → countdown(4)
  countdown(4) → print 4 → countdown(3)
    countdown(3) → print 3 → countdown(2)
      countdown(2) → print 2 → countdown(1)
        countdown(1) → print 1 → countdown(0)
          countdown(0) → print "Done!" → RETURN
        ← return to countdown(1)
      ← return to countdown(2)
    ← return to countdown(3)
  ← return to countdown(4)
← return to countdown(5)
```

---

### Factorial
```javascript
function factorial(n) {
  if (n === 0 || n === 1) return 1;  // Base case
  return n * factorial(n - 1);        // Recursive case
}

console.log(factorial(5)); // 120
// 5! = 5 × 4! = 5 × 4 × 3! = 5 × 4 × 3 × 2 × 1 = 120
```

**Dry Run:**
```
factorial(5) = 5 × factorial(4)
             = 5 × 4 × factorial(3)
             = 5 × 4 × 3 × factorial(2)
             = 5 × 4 × 3 × 2 × factorial(1)
             = 5 × 4 × 3 × 2 × 1
             = 120
```

---

### Fibonacci
```javascript
// ❌ Basic recursion — O(2ⁿ) SLOW!
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}

// ✅ Memoized — O(n) FAST!
function fibMemo(n, memo = {}) {
  if (n in memo) return memo[n];
  if (n <= 1) return n;
  memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
  return memo[n];
}

console.log(fibMemo(10)); // 55
```

---

### Sum of Array using Recursion
```javascript
function sumArray(arr, i = 0) {
  if (i === arr.length) return 0;  // Base case
  return arr[i] + sumArray(arr, i + 1);
}

console.log(sumArray([1, 2, 3, 4, 5])); // 15
```

---

### Power Calculation
```javascript
// O(n) — Simple
function power(base, exp) {
  if (exp === 0) return 1;
  return base * power(base, exp - 1);
}

// O(log n) — Optimized (Fast Power)
function fastPower(base, exp) {
  if (exp === 0) return 1;
  let half = fastPower(base, Math.floor(exp / 2));
  if (exp % 2 === 0) return half * half;
  return base * half * half;
}

console.log(fastPower(2, 10)); // 1024
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: Base case bhoolna
```javascript
// ❌ INFINITE RECURSION — Stack Overflow!
function bad(n) {
  return n * bad(n - 1); // base case NAHI hai!
}
// ✅ Base case ZAROOR lagao!
```

### ❌ Mistake 2: Problem chhoti nahi ho rahi
```javascript
// ❌ Problem same size ki hai
function wrong(n) {
  if (n === 0) return 0;
  return wrong(n); // n change nahi hua! Infinite loop!
}
// ✅ n-1 karo taaki chhoti ho
```

---

## 5️⃣ Important Interview Questions

**Q: Recursion aur Iteration mein kya farak hai?**
> Recursion: function khud ko call karta hai, stack space use hota hai O(n)
> Iteration: loop use hota hai, O(1) space
> Recursion readable hai, iteration efficient hai

**Q: Stack Overflow kya hai?**
> Jab recursion ka base case nahi ho ya bohot deep recursion ho, toh call stack bhar jaata hai → Stack Overflow Error

**Q: Tail Recursion kya hai?**
> Jab recursive call function ki LAST line ho — kuch compilers ise optimize kar sakte hain.

---

## 6️⃣ Practice Problems
1. **Sum of digits** recursively (1234 → 10)
2. **String reverse** using recursion
3. **Check palindrome** recursively
4. **Count occurrences** of a character in string
5. **Tower of Hanoi** (3 disks)

> 💡 Hint: Har problem mein socho — base case kya hai? Chhoti problem kya hai?

---

## 7️⃣ MCQs

**Q1:** Recursion mein sabse zaroori kya hai?
- (A) Loop  (B) Base Case ✅  (C) Array  (D) Object

**Q2:** Factorial(0) ka value?
- (A) 0  (B) 1 ✅  (C) undefined  (D) Error

**Q3:** Basic Fibonacci recursion ka TC?
- (A) O(n)  (B) O(n²)  (C) O(2ⁿ) ✅  (D) O(log n)

**Q4:** Recursion mein extra space kahan se aata hai?
- (A) Variables  (B) Call Stack ✅  (C) Heap  (D) Cache

**Q5:** Stack Overflow kab hota hai?
- (A) Array bhar jaaye  (B) Too much recursion / no base case ✅

---

## 8️⃣ Quick Revision Summary
```
✅ Recursion = function calls itself
✅ Base Case ZAROOR chahiye (warna crash!)
✅ Problem har call mein chhoti honi chahiye
✅ Call Stack space use hota hai — O(n)
✅ Memoization se optimize karo (duplicate calls bachao)
✅ factorial(n) = n × factorial(n-1), base: n=0→1
✅ fib(n) = fib(n-1) + fib(n-2), base: n≤1→n
```

---

> ⏭️ **Next:** [02_recursion_problems.md](./02_recursion_problems.md)
