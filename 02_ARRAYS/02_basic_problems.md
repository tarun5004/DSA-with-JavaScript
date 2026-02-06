# 📌 Array — Basic Problems

## Problems with Full Solutions & Dry Runs

### Problem 1: Find the Largest Element
```javascript
function findLargest(arr) {
  let max = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] > max) max = arr[i];
  }
  return max;
}
console.log(findLargest([3, 7, 2, 9, 1])); // 9
// Time: O(n), Space: O(1)
```

**Dry Run:** arr = [3, 7, 2, 9, 1]
| i | arr[i] | max | Update? |
|---|--------|-----|---------|
| 0 | 3 | 3 | Initial |
| 1 | 7 | 7 | ✅ 7>3 |
| 2 | 2 | 7 | ❌ |
| 3 | 9 | 9 | ✅ 9>7 |
| 4 | 1 | 9 | ❌ |
**Answer: 9**

---

### Problem 2: Second Largest Element
```javascript
function secondLargest(arr) {
  let first = -Infinity, second = -Infinity;
  for (let num of arr) {
    if (num > first) {
      second = first;
      first = num;
    } else if (num > second && num !== first) {
      second = num;
    }
  }
  return second === -Infinity ? -1 : second;
}
console.log(secondLargest([5, 2, 8, 1, 8])); // 5
// Time: O(n), Space: O(1)
```

---

### Problem 3: Reverse an Array (In-place)
```javascript
function reverseArray(arr) {
  let left = 0, right = arr.length - 1;
  while (left < right) {
    [arr[left], arr[right]] = [arr[right], arr[left]];
    left++;
    right--;
  }
  return arr;
}
console.log(reverseArray([1, 2, 3, 4, 5])); // [5, 4, 3, 2, 1]
// Time: O(n), Space: O(1)
```

---

### Problem 4: Check if Array is Sorted
```javascript
function isSorted(arr) {
  for (let i = 0; i < arr.length - 1; i++) {
    if (arr[i] > arr[i + 1]) return false;
  }
  return true;
}
console.log(isSorted([1, 2, 3, 4])); // true
console.log(isSorted([1, 3, 2, 4])); // false
// Time: O(n), Space: O(1)
```

---

### Problem 5: Remove Duplicates from Sorted Array
```javascript
function removeDuplicates(arr) {
  if (arr.length === 0) return 0;
  let j = 0;
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] !== arr[j]) {
      j++;
      arr[j] = arr[i];
    }
  }
  return j + 1; // unique elements count
}
let arr = [1, 1, 2, 2, 3, 4, 4];
let count = removeDuplicates(arr);
console.log(arr.slice(0, count)); // [1, 2, 3, 4]
// Time: O(n), Space: O(1)
```

---

### Problem 6: Move Zeros to End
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
console.log(moveZeros([0, 1, 0, 3, 12])); // [1, 3, 12, 0, 0]
// Time: O(n), Space: O(1)
```

---

### Problem 7: Find Missing Number (1 to n)
```javascript
function missingNumber(arr, n) {
  let expectedSum = n * (n + 1) / 2;
  let actualSum = arr.reduce((acc, num) => acc + num, 0);
  return expectedSum - actualSum;
}
console.log(missingNumber([1, 2, 4, 5], 5)); // 3
// Time: O(n), Space: O(1)
```

---

### Problem 8: Left Rotate Array by 1
```javascript
function leftRotateByOne(arr) {
  let first = arr[0];
  for (let i = 0; i < arr.length - 1; i++) {
    arr[i] = arr[i + 1];
  }
  arr[arr.length - 1] = first;
  return arr;
}
console.log(leftRotateByOne([1, 2, 3, 4, 5])); // [2, 3, 4, 5, 1]
// Time: O(n), Space: O(1)
```

---

## 🏋️ Self Practice (Khud Karo — Solutions Mat Dekho)

1. Find the **sum** and **average** of array elements
2. Find the **smallest** element
3. Count **even and odd** numbers
4. **Right rotate** by 1 position
5. Find if a **target element exists** (Linear Search)

> 💡 Har problem ko pehle **brute force** mein solve karo, phir **optimize** karo!

---

> ⏭️ **Next:** [03_intermediate_problems.md](./03_intermediate_problems.md)
