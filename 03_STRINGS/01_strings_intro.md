# 📌 Strings — DSA Deep Dive

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

Strings = characters ki **array** — lekin **immutable** (modify nahi hoti, naya banti hai).

DSA mein string problems bohot aate hain — palindrome, anagram, substring search, pattern matching — sab strings pe based hain.

### String DSA Operations:
| Operation | TC |
|-----------|-----|
| Access char at index | O(1) |
| Search substring | O(n×m) |
| Concatenation | O(n) |
| Compare two strings | O(n) |
| Reverse | O(n) |

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- Arrays ke baad **STRING** sabse zyada poochha jaata hai
- Genpact, Rubico, TCS mein palindrome, anagram — fix aata hai
- String manipulation = real job mein bhi daily use

---

## 3️⃣ JavaScript Syntax & Example

### Key String Concepts for DSA

#### 1. String as Character Array
```javascript
let str = "hello";
// String ko array mein convert karo
let arr = str.split("");    // ["h","e","l","l","o"]
let back = arr.join("");    // "hello"

// Loop through characters
for (let char of str) {
  console.log(char);
}
```

#### 2. Character Comparison
```javascript
// Characters compare hote hain ASCII se
console.log("a" < "b");    // true (97 < 98)
console.log("A" < "a");    // true (65 < 97)

// Character code
console.log("a".charCodeAt(0)); // 97
console.log(String.fromCharCode(97)); // "a"
```

#### 3. Building Strings Efficiently
```javascript
// ❌ SLOW — har + pe naya string banta hai
let result = "";
for (let i = 0; i < 10000; i++) {
  result += "a"; // O(n²) total!
}

// ✅ FAST — Array join
let parts = [];
for (let i = 0; i < 10000; i++) {
  parts.push("a");
}
let result2 = parts.join(""); // O(n)
```

---

## 4️⃣ Common Mistakes

### ❌ Strings immutable hain — in-place modify nahi hogi
```javascript
let s = "hello";
s[0] = "H"; // ❌ Kuch nahi hoga
// ✅ Naya string banao: "H" + s.slice(1)
```

### ❌ `==` se string compare karna
```javascript
// ✅ Hamesha === use karo
console.log("5" === 5); // false ← correct check
```

---

## 5️⃣ Important Interview Questions

**Q: String reverse kaise karoge?**
```javascript
// Method 1: Built-in
let rev = str.split("").reverse().join("");

// Method 2: Loop (interviewer yahi chahta hai)
function reverse(s) {
  let result = "";
  for (let i = s.length - 1; i >= 0; i--) {
    result += s[i];
  }
  return result;
}
```

**Q: Palindrome check karo.**
```javascript
function isPalindrome(s) {
  let left = 0, right = s.length - 1;
  while (left < right) {
    if (s[left] !== s[right]) return false;
    left++; right--;
  }
  return true;
}
// Time: O(n), Space: O(1)
```

---

## 6️⃣ Practice Problems
1. Count vowels and consonants
2. Check if two strings are anagrams
3. Find first non-repeating character
4. Remove all spaces from string

---

## 7️⃣ MCQs

**Q1:** JavaScript mein strings immutable hain?
- (A) Haan ✅  (B) Nahi

**Q2:** `"abc".split("")` → ?
- (A) "abc"  (B) ["a","b","c"] ✅  (C) Error

**Q3:** `"hello".indexOf("ll")` → ?
- (A) 1  (B) 2 ✅  (C) -1  (D) 3

**Q4:** String reverse ka TC?
- (A) O(1)  (B) O(n) ✅  (C) O(n²)

**Q5:** Palindrome check ka optimal SC?
- (A) O(n)  (B) O(1) ✅ (two pointer)

---

## 8️⃣ Quick Revision Summary

```
✅ Strings = immutable character array
✅ split("") → array, join("") → string
✅ Two pointer → palindrome check O(n) time O(1) space
✅ Character comparison → ASCII based
✅ String building → array + join method (efficient)
```

---

> ⏭️ **Next:** [02_string_problems.md](./02_string_problems.md)
