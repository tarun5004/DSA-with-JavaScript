# 📌 Recursion Problems — Solved

## Problem 1: Sum of Digits
```javascript
function sumOfDigits(n) {
  if (n === 0) return 0;
  return (n % 10) + sumOfDigits(Math.floor(n / 10));
}
console.log(sumOfDigits(1234)); // 10 (1+2+3+4)
// Dry Run: 1234→4+sumOfDigits(123)→4+3+sumOfDigits(12)→4+3+2+sumOfDigits(1)→4+3+2+1=10
```

## Problem 2: String Reverse
```javascript
function reverseStr(str) {
  if (str.length <= 1) return str;
  return reverseStr(str.slice(1)) + str[0];
}
console.log(reverseStr("hello")); // "olleh"
```

## Problem 3: Palindrome Check
```javascript
function isPalindrome(str, left = 0, right = str.length - 1) {
  if (left >= right) return true;
  if (str[left] !== str[right]) return false;
  return isPalindrome(str, left + 1, right - 1);
}
console.log(isPalindrome("racecar")); // true
```

## Problem 4: Power Set (All Subsets)
```javascript
function subsets(arr, index = 0, current = []) {
  if (index === arr.length) {
    console.log(current);
    return;
  }
  // Include current element
  subsets(arr, index + 1, [...current, arr[index]]);
  // Exclude current element
  subsets(arr, index + 1, current);
}
subsets([1, 2, 3]);
// [1,2,3], [1,2], [1,3], [1], [2,3], [2], [3], []
```

## Problem 5: Tower of Hanoi
```javascript
function towerOfHanoi(n, from = "A", to = "C", aux = "B") {
  if (n === 1) {
    console.log(`Move disk 1 from ${from} to ${to}`);
    return;
  }
  towerOfHanoi(n - 1, from, aux, to);
  console.log(`Move disk ${n} from ${from} to ${to}`);
  towerOfHanoi(n - 1, aux, to, from);
}
towerOfHanoi(3); // 7 moves for 3 disks (2ⁿ - 1)
```

## Problem 6: Binary Search (Recursive)
```javascript
function binarySearchRec(arr, target, left = 0, right = arr.length - 1) {
  if (left > right) return -1;
  let mid = Math.floor((left + right) / 2);
  if (arr[mid] === target) return mid;
  if (arr[mid] < target) return binarySearchRec(arr, target, mid + 1, right);
  return binarySearchRec(arr, target, left, mid - 1);
}
console.log(binarySearchRec([1,3,5,7,9], 7)); // 3
```

## 🏋️ Self Practice
1. **GCD** of two numbers using Euclidean algorithm
2. **Flatten** a nested array `[1,[2,[3,[4]]]]` → `[1,2,3,4]`
3. **Permutations** of a string
4. **Count paths** in a grid (m × n)

---

> ⏭️ **Next:** [../05_SEARCHING/01_linear_search.md](../05_SEARCHING/01_linear_search.md)
