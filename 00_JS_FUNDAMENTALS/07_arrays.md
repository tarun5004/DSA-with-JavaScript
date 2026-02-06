# 📌 Arrays in JavaScript (Basics)

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Array** = ek **train** jisme har **dabba (compartment)** mein ek value baithi hai, aur har dabbe ka ek **number** hai (index).

```
Index:   0       1        2       3
Array: ["Apple", "Banana", "Mango", "Grapes"]
```

- Pehle dabbe ka number **0** hota hai (zero-indexed)
- Kisi bhi dabbe ko seedha access kar sakte ho uske number se
- Array mein alag-alag type ki values rakh sakte ho (but ek type rakhna best practice hai)

---

## 2️⃣ Why This Topic Matters (Interview Angle)

### On-Campus:
- DSA ka **70% arrays pe based** hai
- Array manipulation — har coding test mein aata hai

### Genpact / Rubico:
- Array methods (push, pop, map, filter) — must know
- Array traversal aur modification — common tasks

---

## 3️⃣ JavaScript Syntax & Example

### Creating Arrays
```javascript
// Method 1: Array Literal (BEST ✅)
let fruits = ["Apple", "Banana", "Mango"];

// Method 2: new Array() (avoid karo)
let numbers = new Array(1, 2, 3);

// Empty array
let empty = [];

// Mixed types (possible but avoid karo)
let mixed = [1, "hello", true, null];
```

### Accessing Elements
```javascript
let fruits = ["Apple", "Banana", "Mango", "Grapes"];

console.log(fruits[0]);  // "Apple"   (pehla element)
console.log(fruits[2]);  // "Mango"   (teesra element)
console.log(fruits[fruits.length - 1]); // "Grapes" (last element)
console.log(fruits[10]); // undefined (exist nahi karta)
```

### Array Length
```javascript
let arr = [10, 20, 30, 40, 50];
console.log(arr.length); // 5
```

### Modifying Elements
```javascript
let colors = ["Red", "Green", "Blue"];
colors[1] = "Yellow"; // Green → Yellow
console.log(colors);  // ["Red", "Yellow", "Blue"]
```

---

### Important Array Methods

```javascript
let arr = [10, 20, 30];

// ===== ADD KARNA =====
arr.push(40);       // End mein add → [10, 20, 30, 40]
arr.unshift(5);     // Start mein add → [5, 10, 20, 30, 40]

// ===== REMOVE KARNA =====
arr.pop();          // End se remove → [5, 10, 20, 30]
arr.shift();        // Start se remove → [10, 20, 30]

// ===== FIND KARNA =====
console.log(arr.indexOf(20));    // 1 (index milega)
console.log(arr.includes(20));   // true (hai ya nahi)

// ===== SLICE (copy) vs SPLICE (modify) =====
let nums = [1, 2, 3, 4, 5];

// slice(start, end) — COPY karta hai, original safe
let sliced = nums.slice(1, 4);  // [2, 3, 4]
console.log(nums);              // [1, 2, 3, 4, 5] ← unchanged!

// splice(start, deleteCount, ...items) — MODIFY karta hai
nums.splice(2, 1);       // index 2 se 1 element hatao → [1, 2, 4, 5]
nums.splice(1, 0, 99);   // index 1 pe 99 add karo → [1, 99, 2, 4, 5]

// ===== OTHERS =====
let names = ["Varun", "Rahul", "Amit"];
console.log(names.join(", "));    // "Varun, Rahul, Amit"
console.log(names.reverse());     // ["Amit", "Rahul", "Varun"]

let a = [1, 2], b = [3, 4];
console.log(a.concat(b));         // [1, 2, 3, 4]
console.log([...a, ...b]);        // [1, 2, 3, 4] (spread operator)
```

**Methods Summary Table:**
| Method | Kaam | Returns | Original Change? |
|--------|------|---------|------------------|
| `push()` | End mein add | New length | ✅ Yes |
| `pop()` | End se remove | Removed item | ✅ Yes |
| `unshift()` | Start mein add | New length | ✅ Yes |
| `shift()` | Start se remove | Removed item | ✅ Yes |
| `slice()` | Copy/extract | New array | ❌ No |
| `splice()` | Add/remove anywhere | Removed items | ✅ Yes |
| `indexOf()` | Index find | Index / -1 | ❌ No |
| `includes()` | Check existence | true/false | ❌ No |
| `concat()` | Merge arrays | New array | ❌ No |
| `reverse()` | Reverse order | Same array | ✅ Yes |

---

### Looping Through Arrays
```javascript
let marks = [85, 90, 78, 92, 88];

// 1. for loop
for (let i = 0; i < marks.length; i++) {
  console.log(`Index ${i}: ${marks[i]}`);
}

// 2. for...of (values)
for (let mark of marks) {
  console.log(mark);
}

// 3. forEach method
marks.forEach((mark, index) => {
  console.log(`${index}: ${mark}`);
});
```

---

## 4️⃣ Common Mistakes

### ❌ Mistake 1: Index out of bounds
```javascript
let arr = [10, 20, 30];
console.log(arr[5]); // undefined (error nahi aayega, but galat value!)
```

### ❌ Mistake 2: `slice` aur `splice` confuse karna
```javascript
// slice → COPY karta hai (safe)
// splice → MODIFY karta hai (khatarnak!)
```

### ❌ Mistake 3: Array length se confused hona
```javascript
let arr = [10, 20, 30];
// Length = 3, but last index = 2 (0, 1, 2)
// arr[3] → undefined! arr[arr.length - 1] → 30 (last element)
```

---

## 5️⃣ Important Interview Questions

### Easy:
**Q: Array ke last element ko kaise access karte hain?**
> `arr[arr.length - 1]` ya `arr.at(-1)` (ES2022)

### Medium:
**Q: `slice` aur `splice` mein kya farak hai?**
> `slice` = copy, original unchanged. `splice` = modify original.

### Company-focused:
**Q: (TCS) Array se duplicates kaise remove karte hain?**
```javascript
let arr = [1, 2, 2, 3, 3, 4];
let unique = [...new Set(arr)];
console.log(unique); // [1, 2, 3, 4]
```

---

## 6️⃣ Practice Problems

### Problem 1: Find the maximum element
```javascript
// Array mein sabse bada number find karo
let arr = [23, 56, 12, 89, 34];
```
> 💡 Hint: Loop lagao ya `Math.max(...arr)` use karo

### Problem 2: Reverse an array (without .reverse())
```javascript
// Array ko ulta karo manually
```
> 💡 Hint: Two pointer approach — start aur end swap karo

### Problem 3: Count occurrences
```javascript
// Array mein koi value kitni baar aayi hai, count karo
let arr = [1, 2, 3, 2, 1, 2, 4];
// 2 kitni baar aaya?
```
> 💡 Hint: Loop + counter variable

---

## 7️⃣ MCQs (Concept Clarity)

**Q1:** JavaScript mein array ka first index kya hota hai?
- (A) 1
- (B) 0 ✅
- (C) -1
- (D) Depend karta hai

**Q2:** `[1,2,3].push(4)` ka return value kya hai?
- (A) [1,2,3,4]
- (B) 4 ✅ (new length)
- (C) undefined
- (D) true

**Q3:** Kaunsa method original array CHANGE nahi karta?
- (A) push()
- (B) splice()
- (C) slice() ✅
- (D) reverse()

**Q4:** `typeof []` ka output kya hai?
- (A) "array"
- (B) "object" ✅
- (C) "list"
- (D) "Array"

**Q5:** Array destructuring kya hai?
```javascript
let [a, b] = [10, 20];
```
- (A) a = [10, 20], b = undefined
- (B) a = 10, b = 20 ✅
- (C) Error
- (D) a = 20, b = 10

---

## 8️⃣ Quick Revision Summary

```
✅ Array = ordered collection of values (zero-indexed)
✅ Create: let arr = [1, 2, 3]
✅ Access: arr[0], arr[arr.length - 1]
✅ Add: push (end), unshift (start)
✅ Remove: pop (end), shift (start)
✅ slice = safe copy, splice = modify original
✅ Loop: for, for...of, forEach
✅ typeof [] = "object"
✅ Spread: [...arr1, ...arr2] for merge
✅ Remove duplicates: [...new Set(arr)]
```

---

> ⏭️ **Next:** [08_objects.md](./08_objects.md) — Objects seekho!
