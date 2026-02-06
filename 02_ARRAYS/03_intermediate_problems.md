# 📌 Array — Intermediate Problems

## Yahan se difficulty BADHEGI — dhyan se padho! 🔥

### Problem 1: Kadane's Algorithm (Maximum Subarray Sum)
**Company Favourite: Genpact, TCS, Amazon**

```javascript
function maxSubarraySum(arr) {
  let maxSum = arr[0];
  let currentSum = arr[0];
  
  for (let i = 1; i < arr.length; i++) {
    currentSum = Math.max(arr[i], currentSum + arr[i]);
    maxSum = Math.max(maxSum, currentSum);
  }
  
  return maxSum;
}

console.log(maxSubarraySum([-2, 1, -3, 4, -1, 2, 1, -5, 4])); // 6 (subarray: [4,-1,2,1])
// Time: O(n), Space: O(1)
```

**Dry Run:**
| i | arr[i] | currentSum | maxSum |
|---|--------|-----------|--------|
| 0 | -2 | -2 | -2 |
| 1 | 1 | max(1, -2+1)=1 | max(-2,1)=1 |
| 2 | -3 | max(-3, 1-3)=-2 | 1 |
| 3 | 4 | max(4, -2+4)=4 | 4 |
| 4 | -1 | max(-1, 4-1)=3 | 4 |
| 5 | 2 | max(2, 3+2)=5 | 5 |
| 6 | 1 | max(1, 5+1)=6 | **6** ✅ |
| 7 | -5 | max(-5, 6-5)=1 | 6 |
| 8 | 4 | max(4, 1+4)=5 | 6 |

---

### Problem 2: Two Sum (Unsorted Array)
**Classic LeetCode Problem — Har Interview Mein!**

```javascript
// Brute Force — O(n²)
function twoSumBrute(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] + arr[j] === target) return [i, j];
    }
  }
  return [];
}

// Optimized — O(n) using Hash Map
function twoSum(arr, target) {
  let map = new Map();
  for (let i = 0; i < arr.length; i++) {
    let complement = target - arr[i];
    if (map.has(complement)) return [map.get(complement), i];
    map.set(arr[i], i);
  }
  return [];
}

console.log(twoSum([2, 7, 11, 15], 9)); // [0, 1]
// Time: O(n), Space: O(n)
```

---

### Problem 3: Sort 0s, 1s, 2s (Dutch National Flag)
**TCS NQT, Infosys Favourite**

```javascript
function sortColors(arr) {
  let low = 0, mid = 0, high = arr.length - 1;
  
  while (mid <= high) {
    if (arr[mid] === 0) {
      [arr[low], arr[mid]] = [arr[mid], arr[low]];
      low++; mid++;
    } else if (arr[mid] === 1) {
      mid++;
    } else {
      [arr[mid], arr[high]] = [arr[high], arr[mid]];
      high--;
    }
  }
  return arr;
}

console.log(sortColors([2, 0, 1, 2, 0, 1])); // [0, 0, 1, 1, 2, 2]
// Time: O(n), Space: O(1) — Single pass!
```

---

### Problem 4: Rotate Array by K positions
```javascript
function rotateRight(arr, k) {
  k = k % arr.length; // agar k > length
  
  reverse(arr, 0, arr.length - 1);  // pura reverse
  reverse(arr, 0, k - 1);           // pehle k elements reverse
  reverse(arr, k, arr.length - 1);  // baaki reverse
  
  return arr;
}

function reverse(arr, start, end) {
  while (start < end) {
    [arr[start], arr[end]] = [arr[end], arr[start]];
    start++; end--;
  }
}

console.log(rotateRight([1,2,3,4,5,6,7], 3)); // [5,6,7,1,2,3,4]
// Time: O(n), Space: O(1)
```

---

### Problem 5: Best Time to Buy and Sell Stock
**Amazon, Google, sabke interview mein!**

```javascript
function maxProfit(prices) {
  let minPrice = Infinity;
  let maxProfit = 0;
  
  for (let price of prices) {
    minPrice = Math.min(minPrice, price);
    maxProfit = Math.max(maxProfit, price - minPrice);
  }
  
  return maxProfit;
}

console.log(maxProfit([7, 1, 5, 3, 6, 4])); // 5 (buy at 1, sell at 6)
// Time: O(n), Space: O(1)
```

---

### Problem 6: Find Majority Element (> n/2 times)
**Moore's Voting Algorithm**

```javascript
function majorityElement(arr) {
  let candidate = arr[0], count = 1;
  
  // Phase 1: Find candidate
  for (let i = 1; i < arr.length; i++) {
    if (count === 0) {
      candidate = arr[i];
      count = 1;
    } else if (arr[i] === candidate) {
      count++;
    } else {
      count--;
    }
  }
  
  // Phase 2: Verify (optional — problem guarantees majority exists)
  return candidate;
}

console.log(majorityElement([2, 2, 1, 1, 2, 2, 2])); // 2
// Time: O(n), Space: O(1)
```

---

## 🏋️ Self Practice

1. **Intersection of two arrays** — common elements nikalo
2. **Union of two arrays** — sab unique elements
3. **Find all pairs with given sum** — not just first pair
4. **Maximum difference** — arr[j] - arr[i] jahan j > i
5. **Leaders in array** — element jo apne right side ke sab se bada ho

---

> ⏭️ **Next:** [04_mcq.md](./04_mcq.md) — Array MCQs for revision!
