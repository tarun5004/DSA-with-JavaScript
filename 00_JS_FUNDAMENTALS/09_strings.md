# 📌 Strings in JavaScript

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**String** = **characters ki mala** (garland of characters) — har character ka ek index hota hai, bilkul array jaisa.

```
Index:  0  1  2  3  4
String: V  a  r  u  n
```

- Strings **immutable** hain — ek baar bani toh change nahi hoti
- Naya string banati hai har operation mein (original safe rehta hai)

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- String manipulation — har coding test mein aata hai
- Palindrome, anagram, reverse — classic interview problems

### Genpact / Rubico:
- String methods pe MCQs fix aate hain
- String problems coding round mein common hain

---

## 3️⃣ JavaScript Syntax & Example

### Creating Strings
```javascript
let s1 = "Hello";          // Double quotes
let s2 = 'World';          // Single quotes
let s3 = `Hi ${s1}`;      // Template literal (backticks) ✅ BEST
```

### String Properties & Access
```javascript
let name = "Varun";

console.log(name.length);    // 5
console.log(name[0]);        // "V"
console.log(name[name.length - 1]); // "n" (last char)
console.log(name.charAt(2)); // "r"
```

### Important String Methods
```javascript
let str = "Hello World";

// Case change
console.log(str.toUpperCase());  // "HELLO WORLD"
console.log(str.toLowerCase());  // "hello world"

// Search
console.log(str.indexOf("World"));    // 6 (starting index)
console.log(str.includes("Hello"));   // true
console.log(str.startsWith("Hello")); // true
console.log(str.endsWith("World"));   // true

// Extract
console.log(str.slice(0, 5));     // "Hello" (start, end)
console.log(str.slice(-5));       // "World" (last 5)
console.log(str.substring(6));    // "World"

// Modify (new string return hoti hai!)
console.log(str.replace("World", "JS"));  // "Hello JS"
console.log(str.trim());         // extra spaces hata do
console.log(str.split(" "));     // ["Hello", "World"]
console.log(str.repeat(2));      // "Hello WorldHello World"

// Pad
console.log("5".padStart(3, "0")); // "005"
console.log("5".padEnd(3, "0"));   // "500"
```

**Methods Summary:**
| Method | Kaam | Returns |
|--------|------|---------|
| `toUpperCase()` | Sab uppercase | New string |
| `toLowerCase()` | Sab lowercase | New string |
| `indexOf(str)` | Position dhundho | Index / -1 |
| `includes(str)` | Hai ya nahi | true/false |
| `slice(start, end)` | Extract part | New string |
| `split(sep)` | String → Array | Array |
| `replace(old, new)` | Replace first match | New string |
| `trim()` | Leading/trailing spaces hatao | New string |
| `charAt(i)` | Character at index | Character |

### Template Literals (Super Useful!)
```javascript
let name = "Varun";
let age = 21;

// Purana tarika (concatenation)
console.log("My name is " + name + " and I am " + age);

// Naya tarika (template literal) ✅
console.log(`My name is ${name} and I am ${age}`);

// Multi-line string
let msg = `
  Hello ${name},
  Welcome to our platform!
  You are ${age} years old.
`;
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: String immutable hai — modify nahi ho sakti
```javascript
let str = "Hello";
str[0] = "J";          // ❌ Kuch nahi hoga — strings immutable hain!
console.log(str);       // "Hello" (unchanged!)

// ✅ Naya string banao
let newStr = "J" + str.slice(1); // "Jello"
```

### ❌ Mistake 2: `==` se string compare karna
```javascript
// ✅ Hamesha === use karo
console.log("5" === 5);   // false (correct check)
console.log("5" == 5);    // true (khatarnak!)
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: String reverse karo bina built-in method ke**
```javascript
function reverseStr(s) {
  let result = "";
  for (let i = s.length - 1; i >= 0; i--) {
    result += s[i];
  }
  return result;
}
// Ya: str.split("").reverse().join("")
```

### Company-focused:
**Q: (Rubico) Check if two strings are anagrams**
```javascript
function isAnagram(a, b) {
  return a.split("").sort().join("") === b.split("").sort().join("");
}
console.log(isAnagram("listen", "silent")); // true
```

---

## 6️⃣ Practice Problems

### Problem 1: Count vowels
```javascript
// String mein kitne vowels hain count karo
```
> 💡 Hint: "aeiouAEIOU".includes(char) check karo

### Problem 2: Capitalize first letter of each word
```javascript
// "hello world" → "Hello World"
```
> 💡 Hint: split(" "), loop, charAt(0).toUpperCase() + slice(1)

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** Strings JavaScript mein immutable hain?
- (A) Haan ✅
- (B) Nahi
- (C) Depend karta hai
- (D) Sirf const strings

**Q2:** `"hello".indexOf("xyz")` ka output?
- (A) 0
- (B) false
- (C) -1 ✅
- (D) undefined

**Q3:** `` `Hello ${2+3}` `` ka result kya hoga?
- (A) "Hello ${2+3}"
- (B) "Hello 5" ✅
- (C) Error
- (D) "Hello 2+3"

**Q4:** `"abc".split("")` ka output?
- (A) "abc"
- (B) ["a", "b", "c"] ✅
- (C) ["abc"]
- (D) Error

**Q5:** String ka last character kaise milega?
- (A) str[-1]
- (B) str[str.length] 
- (C) str[str.length - 1] ✅
- (D) str.last()

---

## 8️⃣ Quick Revision Summary

```
✅ String = characters ki mala (immutable)
✅ Access: str[0], str.charAt(0)
✅ Search: indexOf, includes, startsWith, endsWith
✅ Extract: slice, substring
✅ Modify: toUpperCase, toLowerCase, replace, trim
✅ Convert: split (str→arr), join (arr→str)
✅ Template literals: `Hello ${name}` (backticks)
✅ Strings immutable hain — modify nahi hoti, naya banti hai
```

---

> ⏭️ **Next:** [10_scope_hoisting.md](./10_scope_hoisting.md) — Scope & Hoisting seekho!
