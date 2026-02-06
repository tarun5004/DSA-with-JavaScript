# 📌 Space Complexity

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Space Complexity** = tumhara code kitni **memory** use karta hai?

Real life example:
- Tum exam de rahe ho. Tumhe rough work ke liye **ek page** chahiye → O(1) space
- Agar tumhe **har question ka answer alag page pe** likhna hai → O(n) space
- Agar tum **poori notebook** bhar dete ho → Zyada space!

```
Space Complexity = Input Space + Auxiliary (Extra) Space
```

> Interviews mein mostly **Auxiliary Space** poochha jaata hai — yaani extra memory jo algorithm use karta hai input ke alawa.

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- "In-place algorithm kya hai?" — yeh space complexity se related hai
- Time ke saath space bhi optimize karna padta hai

### Genpact / Rubico:
- "Kya tum bina extra array ke solve kar sakte ho?" — O(1) space maangta hai
- Space-time tradeoff samajhna zaroori hai

---

## 3️⃣ JavaScript Syntax & Example

### O(1) — Constant Space
```javascript
// Sirf fixed variables — input se farq nahi padta
function sum(arr) {
  let total = 0;        // 1 variable
  for (let i = 0; i < arr.length; i++) {
    total += arr[i];    // koi naya variable/array nahi bana
  }
  return total;
}
// Space: O(1) — sirf 'total' aur 'i' use hua (fixed)
```

---

### O(n) — Linear Space
```javascript
// Naya array banaya jiska size input pe depend karta hai
function doubleArray(arr) {
  let result = [];      // naya array — size = n
  for (let i = 0; i < arr.length; i++) {
    result.push(arr[i] * 2);
  }
  return result;
}
// Space: O(n) — result array ka size = input size
```

---

### O(n²) — Quadratic Space
```javascript
// 2D array (matrix) banana
function createMatrix(n) {
  let matrix = [];
  for (let i = 0; i < n; i++) {
    matrix[i] = [];
    for (let j = 0; j < n; j++) {
      matrix[i][j] = 0;
    }
  }
  return matrix;
}
// Space: O(n²) — n×n matrix
```

---

### Space Complexity in Recursion
```javascript
// Recursion call stack space use karta hai!
function factorial(n) {
  if (n === 0) return 1;
  return n * factorial(n - 1);
}
// factorial(5) → stack: 5 → 4 → 3 → 2 → 1 → 0
// Space: O(n) — n calls stack mein hain ek saath
```

---

### In-Place vs Out-of-Place

```javascript
// ===== IN-PLACE (O(1) extra space) ✅ =====
function reverseInPlace(arr) {
  let left = 0, right = arr.length - 1;
  while (left < right) {
    [arr[left], arr[right]] = [arr[right], arr[left]]; // swap
    left++;
    right--;
  }
  return arr; // SAME array modify kiya, naya nahi banaya
}
// Space: O(1) ← No extra array!

// ===== OUT-OF-PLACE (O(n) extra space) =====
function reverseOutOfPlace(arr) {
  let result = [];
  for (let i = arr.length - 1; i >= 0; i--) {
    result.push(arr[i]); // NAYA array banaya
  }
  return result;
}
// Space: O(n) ← Extra array of size n
```

---

### Space-Time Tradeoff

```javascript
// ===== Approach 1: O(n²) time, O(1) space =====
// Find pair with given sum — brute force
function findPairBrute(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] + arr[j] === target) return [arr[i], arr[j]];
    }
  }
  return null;
}
// Time: O(n²), Space: O(1) — koi extra DS nahi

// ===== Approach 2: O(n) time, O(n) space =====
// Find pair using Hash Set — optimized
function findPairHash(arr, target) {
  let seen = new Set();
  for (let num of arr) {
    let complement = target - num;
    if (seen.has(complement)) return [complement, num];
    seen.add(num);
  }
  return null;
}
// Time: O(n), Space: O(n) — Set extra space le raha hai
```

> **Tradeoff:** Zyada space use karke time bacha sakte ho, ya zyada time dekar space bacha sakte ho!

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: Input space count karna
```javascript
// ❌ "Array input hai toh O(n) space hai"
// ✅ Auxiliary space count karo — EXTRA memory jo algorithm use karta hai
```

### ❌ Mistake 2: Recursion ka stack space bhoolna
```javascript
// ❌ "Koi extra variable nahi hai toh O(1)"
// ✅ Recursion call stack bhi space hai!
function fib(n) { return n <= 1 ? n : fib(n-1) + fib(n-2); }
// Stack depth O(n) — space O(n) hai!
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: Space complexity kya hai?**
> Algorithm kitni extra memory use karta hai — auxiliary space.

### Medium:
**Q: In-place algorithm kya hai? Example do.**
> Jo algorithm O(1) extra space use kare. Example: In-place array reverse (two-pointer swap).

### Company-focused:
**Q: (TCS) Space-time tradeoff explain karo.**
> Sometimes hum extra memory (HashMap, Set) use karke time complexity kam kar sakte hain. Example: Two Sum problem — brute force O(n²) time O(1) space vs HashMap O(n) time O(n) space.

---

## 6️⃣ Practice Problems

### Problem 1: Space complexity batao
```javascript
function f(n) {
  let arr = new Array(n).fill(0);
  let sum = 0;
  for (let i = 0; i < n; i++) sum += arr[i];
  return sum;
}
```
> 💡 Hint: `new Array(n)` → O(?) space

### Problem 2: Optimize space
```javascript
// Is function ko O(1) space mein convert karo:
function duplicate(arr) {
  let copy = [...arr];
  copy.reverse();
  return copy;
}
```
> 💡 Hint: Two-pointer swap in original array

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** O(1) space ka matlab?
- (A) 1 byte memory
- (B) Constant extra space — input se farq nahi ✅
- (C) No memory
- (D) 1 variable

**Q2:** Recursion mein space complexity kahan se aati hai?
- (A) Variables se
- (B) Call stack se ✅
- (C) Return value se
- (D) Loop se

**Q3:** In-place algorithm ki space complexity kya hoti hai?
- (A) O(n)
- (B) O(n²)
- (C) O(1) ✅
- (D) O(log n)

**Q4:** `let arr = new Array(n)` ki space complexity?
- (A) O(1)
- (B) O(n) ✅
- (C) O(n²)
- (D) O(log n)

**Q5:** Space-time tradeoff mein kya hota hai?
- (A) Dono improve hote hain
- (B) Ek improve hota hai dusra sacrifice hota hai ✅
- (C) Koi farq nahi padta
- (D) Sirf time improve hota hai

---

## 8️⃣ Quick Revision Summary

```
✅ Space Complexity = extra memory algorithm use karta hai
✅ Auxiliary space consider karo (input ke alawa)
✅ O(1) = constant (fixed variables)
✅ O(n) = extra array/structure of size n
✅ O(n²) = 2D matrix
✅ Recursion = call stack space O(depth)
✅ In-place = O(1) extra space (modify original)
✅ Tradeoff: Zyada space → kam time ya vice versa
✅ Interview mein pehle solve karo, phir optimize karo
```

---

> ⏭️ **Next:** [../02_ARRAYS/01_arrays_intro.md](../02_ARRAYS/01_arrays_intro.md) — Arrays deep dive!
