# 📌 Arrays — DSA Deep Dive

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

JS Fundamentals mein array basics seekh liye. Ab DSA mein **arrays ko weapon** banayenge!

Array = **contiguous memory blocks** — matlab saare elements ek ke baad ek memory mein baithe hain. Isliye index se seedha access karna **O(1)** hai.

```
Memory:  [100] [101] [102] [103] [104]
Array:   [ 10 ][ 20 ][ 30 ][ 40 ][ 50 ]
Index:     0     1     2     3     4
```

### DSA mein Array Operations:
| Operation | Time Complexity |
|-----------|----------------|
| Access by index | O(1) |
| Search (unsorted) | O(n) |
| Search (sorted) | O(log n) |
| Insert at end | O(1) |
| Insert at beginning | O(n) |
| Delete from end | O(1) |
| Delete from beginning | O(n) |

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- **70% DSA problems** arrays pe based hain
- Two pointer, sliding window — sab array techniques hain

### Genpact / Rubico:
- Array rotation, duplicate removal, max subarray — common problems
- Brute force se optimized solution — yeh transition dikhana padta hai

---

## 3️⃣ JavaScript Syntax & Example

### Array Techniques for DSA

#### Technique 1: Two Pointers
```javascript
// Sorted array mein pair find karo jiska sum = target
function twoSum(arr, target) {
  let left = 0, right = arr.length - 1;
  
  while (left < right) {
    let sum = arr[left] + arr[right];
    if (sum === target) return [arr[left], arr[right]];
    else if (sum < target) left++;
    else right--;
  }
  return null;
}

console.log(twoSum([1, 2, 3, 4, 6], 6)); // [2, 4]
// Time: O(n), Space: O(1)
```

**Dry Run (target = 6):**
| Step | left | right | arr[left] | arr[right] | sum | Action |
|------|------|-------|-----------|-----------|-----|--------|
| 1 | 0 | 4 | 1 | 6 | 7 | > target, right-- |
| 2 | 0 | 3 | 1 | 4 | 5 | < target, left++ |
| 3 | 1 | 3 | 2 | 4 | 6 | === target ✅ |

---

#### Technique 2: Sliding Window
```javascript
// Maximum sum subarray of size k
function maxSumSubarray(arr, k) {
  let maxSum = 0, windowSum = 0;
  
  // Pehli window ka sum nikalo
  for (let i = 0; i < k; i++) {
    windowSum += arr[i];
  }
  maxSum = windowSum;
  
  // Window slide karo
  for (let i = k; i < arr.length; i++) {
    windowSum += arr[i] - arr[i - k]; // naya add, purana hatao
    maxSum = Math.max(maxSum, windowSum);
  }
  
  return maxSum;
}

console.log(maxSumSubarray([2, 1, 5, 1, 3, 2], 3)); // 9 (5+1+3)
// Time: O(n), Space: O(1)
```

---

#### Technique 3: Frequency Count (HashMap)
```javascript
// Array mein har element kitni baar aaya
function countFrequency(arr) {
  let freq = {};
  for (let num of arr) {
    freq[num] = (freq[num] || 0) + 1;
  }
  return freq;
}

console.log(countFrequency([1, 2, 2, 3, 3, 3]));
// { '1': 1, '2': 2, '3': 3 }
```

---

#### Technique 4: Prefix Sum
```javascript
// Sum of elements from index i to j (multiple queries)
function buildPrefixSum(arr) {
  let prefix = [arr[0]];
  for (let i = 1; i < arr.length; i++) {
    prefix[i] = prefix[i - 1] + arr[i];
  }
  return prefix;
}

function rangeSum(prefix, i, j) {
  if (i === 0) return prefix[j];
  return prefix[j] - prefix[i - 1];
}

let arr = [1, 2, 3, 4, 5];
let prefix = buildPrefixSum(arr); // [1, 3, 6, 10, 15]
console.log(rangeSum(prefix, 1, 3)); // 9 (2+3+4)
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: Off-by-one in loops
```javascript
// ❌ Array bounds se bahar jaana
for (let i = 0; i <= arr.length; i++) // <= se out of bounds!
// ✅ 
for (let i = 0; i < arr.length; i++) // < correct hai
```

### ❌ Mistake 2: Brute force pe ruk jaana
```javascript
// ❌ Hamesha O(n²) solution dena
// ✅ Pehle brute force likho, phir optimize karo — yeh interviewer ko bhi dikhao
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: Array mein second largest element kaise nikaloge?**
> One pass mein — largest aur secondLargest track karo. O(n) time, O(1) space.

### Medium:
**Q: Array ko k positions rotate karo (right rotation).**
```javascript
function rotate(arr, k) {
  k = k % arr.length;
  reverse(arr, 0, arr.length - 1);
  reverse(arr, 0, k - 1);
  reverse(arr, k, arr.length - 1);
  return arr;
}
function reverse(arr, start, end) {
  while (start < end) {
    [arr[start], arr[end]] = [arr[end], arr[start]];
    start++; end--;
  }
}
```

### Company-focused:
**Q: (Rubico) Move all zeros to end while maintaining order.**
```javascript
function moveZeros(arr) {
  let j = 0;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      [arr[i], arr[j]] = [arr[j], arr[i]];
      j++;
    }
  }
  return arr;
}
// [0,1,0,3,12] → [1,3,12,0,0]
```

---

## 6️⃣ Practice Problems

### Problem 1: Find missing number (1 to n)
```javascript
// arr = [1, 2, 4, 5], n = 5 → Missing = 3
```
> 💡 Hint: Sum formula: n*(n+1)/2 - actual sum

### Problem 2: Check if array is sorted
```javascript
// Return true/false
```
> 💡 Hint: Loop mein check `arr[i] > arr[i+1]` toh false

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** Array mein index 0 pe access karna → Time complexity?
- (A) O(n)
- (B) O(1) ✅
- (C) O(log n)
- (D) O(n²)

**Q2:** Unsorted array mein search → Worst case?
- (A) O(1)
- (B) O(log n)
- (C) O(n) ✅
- (D) O(n²)

**Q3:** Two pointer technique kab use hoti hai?
- (A) Unsorted array
- (B) Sorted array ✅
- (C) Empty array
- (D) 2D array

**Q4:** Sliding window technique ka time complexity?
- (A) O(n²)
- (B) O(n) ✅
- (C) O(n³)
- (D) O(log n)

**Q5:** Array ke start mein insert karne ki complexity?
- (A) O(1)
- (B) O(n) ✅ (shifting needed)
- (C) O(log n)
- (D) O(n²)

---

## 8️⃣ Quick Revision Summary

```
✅ Array = contiguous memory, O(1) access
✅ Two Pointer = sorted array + pair problems → O(n)
✅ Sliding Window = subarray problems → O(n)
✅ Frequency Map = count occurrences → O(n)
✅ Prefix Sum = range sum queries → O(1) per query
✅ Brute force likho → phir optimize karo
✅ Interview mein approach explain karo, phir code likho
```

---

> ⏭️ **Next:** [02_basic_problems.md](./02_basic_problems.md) — Array basic problems solve karo!
