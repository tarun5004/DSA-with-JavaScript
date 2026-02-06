# 📌 Time Complexity (Big O Notation)

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Time Complexity** = tumhara code kitna **time lega** input badhne pe?

Real life example:
- Tumhe ek book mein naam dhundhna hai
  - **Page by page** dekhoge → Zyada time (Linear Search) → **O(n)**
  - Book sorted hai, **beech se kholo** → Kam time (Binary Search) → **O(log n)**
  - Tumhe pata hai page number → **Seedha kholo** → **O(1)**

**Big O** se hum measure karte hain ki input badhne pe performance kaise **girti** hai.

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- "Tumhare solution ka time complexity kya hai?" — HAR interview mein poochha jaata hai
- Brute force vs optimal solution decide karne ke liye zaroori

### Genpact / Rubico / TCS:
- MCQs mein time complexity poochhi jaati hai
- "Can you optimize this?" — complexity reduce karna seekhna padega
- Big O notation samajhna = coding round crack karna

---

## 3️⃣ JavaScript Syntax & Example

### O(1) — Constant Time ⚡
```javascript
// Input kitna bhi bada ho — time SAME rahega
function getFirst(arr) {
  return arr[0]; // Sirf ek operation!
}

getFirst([1, 2, 3]);           // 1 operation
getFirst([1, 2, 3, ...100000]); // PHIR BHI 1 operation!
```
> **Example:** Array mein kisi bhi index ko access karna → O(1)

---

### O(n) — Linear Time 📈
```javascript
// Input badhega → time bhi utna hi badhega
function printAll(arr) {
  for (let i = 0; i < arr.length; i++) {
    console.log(arr[i]); // n baar chalega
  }
}

// 5 elements → 5 operations
// 1000 elements → 1000 operations
// n elements → n operations → O(n)
```
> **Example:** Array mein kisi element ko dhundhna → O(n)

---

### O(n²) — Quadratic Time 📈📈
```javascript
// Nested loop — input badhne pe time BOHOT zyada badhega
function printPairs(arr) {
  for (let i = 0; i < arr.length; i++) {        // n baar
    for (let j = 0; j < arr.length; j++) {      // har baar n baar
      console.log(arr[i], arr[j]);
    }
  }
}

// 5 elements → 25 operations (5×5)
// 100 elements → 10,000 operations (100×100)
// n elements → n² operations → O(n²)
```
> **Example:** Bubble Sort, Selection Sort → O(n²)

---

### O(log n) — Logarithmic Time ⚡⚡
```javascript
// Har step mein input AADHA ho jaata hai
function binarySearch(arr, target) {
  let left = 0, right = arr.length - 1;
  
  while (left <= right) {
    let mid = Math.floor((left + right) / 2);
    
    if (arr[mid] === target) return mid;
    else if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  
  return -1;
}

// 1000 elements → ~10 operations (log₂ 1000 ≈ 10)
// 1,000,000 elements → ~20 operations!
```
> **Example:** Binary Search, balanced BST operations → O(log n)

---

### O(n log n) — Linearithmic Time
```javascript
// Sorting algorithms ka best case
let arr = [5, 3, 8, 1, 2];
arr.sort((a, b) => a - b); // JavaScript sort → O(n log n)
```
> **Example:** Merge Sort, Quick Sort (average case) → O(n log n)

---

### O(2ⁿ) — Exponential Time 💀
```javascript
// Fibonacci without memoization — BOHOT slow!
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}
// n = 40 pe bhi seconds lagenge!
```

---

### Complexity Comparison Table
```
Speed Ranking (Fast → Slow):

O(1) > O(log n) > O(n) > O(n log n) > O(n²) > O(2ⁿ) > O(n!)

n = 1000 ke liye:
O(1)       = 1 operation
O(log n)   = ~10 operations
O(n)       = 1,000 operations
O(n log n) = ~10,000 operations
O(n²)      = 1,000,000 operations
O(2ⁿ)      = ☠️ (computer hang)
```

---

### Rules To Find Time Complexity
```
Rule 1: Constants hatao           → O(2n) = O(n)
Rule 2: Lower terms hatao         → O(n² + n) = O(n²)
Rule 3: Loop = O(n)               → Single loop = O(n)
Rule 4: Nested loop = O(n²)       → Loop inside loop = O(n²)
Rule 5: Agar input half ho raha   → O(log n)
Rule 6: Best, Average, Worst      → Worst case consider karo
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: Constants count karna
```javascript
// ❌ "5 operations hain toh O(5n) hai"
// ✅ Constants hatao → O(5n) = O(n)
```

### ❌ Mistake 2: Best case bolna
```javascript
// ❌ "Best case O(1) hai"
// ✅ WORST CASE batao — interviewer worst case poochhta hai!
```

### ❌ Mistake 3: Space complexity bhoolna
```javascript
// Time ke saath SPACE bhi consider karo (next file mein detail)
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: Big O kya hai?**
> Algorithm ki efficiency measure karne ka tarika. Batata hai input badhne pe time kaise badhega.

### Medium:
**Q: Is code ki time complexity kya hai?**
```javascript
for (let i = 0; i < n; i++) {
  for (let j = i; j < n; j++) {
    console.log(i, j);
  }
}
```
> Answer: O(n²). Inner loop `i` se start hota hai but worst case mein approximately n × n/2 = O(n²)

### Company-focused:
**Q: (Genpact) O(n) aur O(n²) mein kya farak hai? Example do.**
> O(n): Single loop — linear search. O(n²): Nested loop — bubble sort. n=1000: O(n)=1000 ops, O(n²)=10,00,000 ops.

---

## 6️⃣ Practice Problems

### Problem 1: Time complexity batao
```javascript
function mystery(n) {
  for (let i = 1; i < n; i = i * 2) {
    console.log(i);
  }
}
```
> 💡 Hint: `i` double ho raha hai har baar → O(?)

### Problem 2: Compare two approaches
```javascript
// Approach 1: Nested loop se pair find karo with sum = target
// Approach 2: Hash map se pair find karo
// Dono ki complexity batao
```
> 💡 Hint: Loop in loop = O(n²), Hash Map = O(n)

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** O(1) ka matlab kya hai?
- (A) 1 second
- (B) Constant time — input se farq nahi padta ✅
- (C) 1 operation
- (D) Best case

**Q2:** Nested loop ki complexity kya hoti hai?
- (A) O(n)
- (B) O(n²) ✅
- (C) O(log n)
- (D) O(1)

**Q3:** Binary Search ki complexity kya hai?
- (A) O(n)
- (B) O(n²)
- (C) O(log n) ✅
- (D) O(1)

**Q4:** O(n² + n) simplify karne pe kya aayega?
- (A) O(n² + n)
- (B) O(n²) ✅
- (C) O(n)
- (D) O(2n²)

**Q5:** Sabse fast complexity kaunsi hai?
- (A) O(n)
- (B) O(n²)
- (C) O(log n)
- (D) O(1) ✅

---

## 8️⃣ Quick Revision Summary

```
✅ Time Complexity = code kitna time lega input badhne pe
✅ Big O = worst case measure
✅ O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ)
✅ Single loop = O(n)
✅ Nested loop = O(n²)
✅ Input half hota hai = O(log n)
✅ Constants aur lower terms hatao
✅ WORST case consider karo interviews mein
```

---

> ⏭️ **Next:** [02_space_complexity.md](./02_space_complexity.md) — Space Complexity seekho!
