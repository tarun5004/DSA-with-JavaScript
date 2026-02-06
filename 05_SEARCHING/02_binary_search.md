# 📌 Binary Search

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Binary Search** = **sorted array** mein beech se kholo, aadha hata do, phir repeat!

Real life: Dictionary mein word dhundhna. "M" se start hone wala word chahiye → dictionary beech se kholo. Agar "M" pehle aata hai toh aadhi book hata do. **Har baar AADHA data eliminate!**

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **SABSE IMPORTANT** searching algorithm — har interview mein!
- O(log n) — 1 billion mein sirf ~30 steps!
- Variations: lower bound, upper bound, rotated array — advanced questions

---

## 3️⃣ JavaScript Syntax & Example

### Iterative Binary Search
```javascript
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

console.log(binarySearch([1, 3, 5, 7, 9, 11, 13], 7)); // 3
```

**Dry Run: target = 7, arr = [1, 3, 5, 7, 9, 11, 13]**
| Step | left | right | mid | arr[mid] | Compare | Action |
|------|------|-------|-----|----------|---------|--------|
| 1 | 0 | 6 | 3 | 7 | 7 === 7 | ✅ Found at index 3! |

**Dry Run: target = 9**
| Step | left | right | mid | arr[mid] | Action |
|------|------|-------|-----|----------|--------|
| 1 | 0 | 6 | 3 | 7 | 7 < 9 → left = 4 |
| 2 | 4 | 6 | 5 | 11 | 11 > 9 → right = 4 |
| 3 | 4 | 4 | 4 | 9 | ✅ Found! |

**Complexity:**
| Case | TC |
|------|-----|
| Best | O(1) — beech mein mil gaya |
| Average & Worst | O(log n) — har step mein half |
| Space | O(1) iterative, O(log n) recursive |

---

### Recursive Binary Search
```javascript
function binarySearchRec(arr, target, left = 0, right = arr.length - 1) {
  if (left > right) return -1;
  
  let mid = Math.floor((left + right) / 2);
  if (arr[mid] === target) return mid;
  if (arr[mid] < target) return binarySearchRec(arr, target, mid + 1, right);
  return binarySearchRec(arr, target, left, mid - 1);
}
```

---

### Lower Bound & Upper Bound
```javascript
// Lower Bound — pehla index jahan arr[i] >= target
function lowerBound(arr, target) {
  let left = 0, right = arr.length;
  while (left < right) {
    let mid = Math.floor((left + right) / 2);
    if (arr[mid] < target) left = mid + 1;
    else right = mid;
  }
  return left;
}

// Upper Bound — pehla index jahan arr[i] > target
function upperBound(arr, target) {
  let left = 0, right = arr.length;
  while (left < right) {
    let mid = Math.floor((left + right) / 2);
    if (arr[mid] <= target) left = mid + 1;
    else right = mid;
  }
  return left;
}

let arr = [1, 2, 2, 2, 3, 4];
console.log(lowerBound(arr, 2)); // 1 (pehla 2)
console.log(upperBound(arr, 2)); // 4 (2 ke baad pehla)
// Count of 2 = upperBound - lowerBound = 4 - 1 = 3
```

---

### Search in Rotated Sorted Array
**Classic Interview Problem!**
```javascript
function searchRotated(arr, target) {
  let left = 0, right = arr.length - 1;
  
  while (left <= right) {
    let mid = Math.floor((left + right) / 2);
    if (arr[mid] === target) return mid;
    
    // Left half sorted
    if (arr[left] <= arr[mid]) {
      if (target >= arr[left] && target < arr[mid]) right = mid - 1;
      else left = mid + 1;
    }
    // Right half sorted
    else {
      if (target > arr[mid] && target <= arr[right]) left = mid + 1;
      else right = mid - 1;
    }
  }
  return -1;
}

console.log(searchRotated([4, 5, 6, 7, 0, 1, 2], 0)); // 4
```

---

## 4️⃣ Common Mistakes

### ❌ Unsorted array pe Binary Search lagana
```javascript
// ❌ Binary Search sirf SORTED array pe kaam karta hai!
// Pehle sort karo ya Linear Search use karo
```

### ❌ `left <= right` mein `=` bhoolna
```javascript
// ❌ while (left < right) — ek element miss ho sakta hai!
// ✅ while (left <= right)
```

---

## 5️⃣ Interview Questions

**Q: Binary Search kab use karte hain?**
> Jab data **sorted** ho. TC: O(log n).

**Q: n = 1,000,000 mein kitne steps lagenge?**
> log₂(1,000,000) ≈ 20 steps. Sirf 20 comparisons!

**Q: (Genpact) Linear vs Binary Search?**
| Feature | Linear | Binary |
|---------|--------|--------|
| Sorted needed? | ❌ No | ✅ Yes |
| TC | O(n) | O(log n) |
| Best for | Small/unsorted | Large/sorted |

---

## 6️⃣ Practice Problems
1. Find **square root** of a number using Binary Search
2. Find **first and last** occurrence of element
3. Find **peak element** in array
4. Find **minimum in rotated sorted array**

---

## 7️⃣ MCQs

**Q1:** Binary Search ka TC?
- (A) O(n)  (B) O(log n) ✅  (C) O(n²)  (D) O(1)

**Q2:** Binary Search ke liye kya zaroori hai?
- (A) Large array  (B) Sorted array ✅  (C) Unique elements  (D) Numbers only

**Q3:** 1024 elements mein worst case comparisons?
- (A) 1024  (B) 512  (C) 10 ✅ (log₂ 1024)  (D) 100

**Q4:** Binary Search ka SC (iterative)?
- (A) O(n)  (B) O(1) ✅  (C) O(log n)  (D) O(n²)

**Q5:** `left = mid + 1` kyun karte hain `left = mid` ki jagah?
- (A) Speed  (B) Infinite loop se bachne ke liye ✅  (C) Style  (D) Koi reason nahi

---

## 8️⃣ Quick Revision
```
✅ Binary Search = half karo, half karo, jab tak mile
✅ SIRF sorted array pe kaam karta hai
✅ TC: O(log n), SC: O(1) iterative
✅ while (left <= right) — equal sign ZAROORI
✅ mid = Math.floor((left + right) / 2)
✅ Variations: lower bound, upper bound, rotated array
✅ 1 billion mein ~30 comparisons!
```

> ⏭️ **Next:** [../06_SORTING/01_bubble_sort.md](../06_SORTING/01_bubble_sort.md) — Sorting seekho!
