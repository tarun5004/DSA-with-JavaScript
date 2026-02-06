# 📌 Linear Search

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Linear Search** = ek ek karke dekhna — **line mein** sabko check karo jab tak target na mil jaaye.

Real life: Tumhari class mein 40 bacche hain. Teacher bol rahi hai **"Varun kahan hai?"** — wo ek ek bench pe dekh rahi hai. Yahi **Linear Search** hai!

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- Sabse simple searching algorithm — base hai
- Unsorted data mein sirf yahi kaam karta hai
- Comparison: Linear vs Binary — interview mein poochha jaata hai

---

## 3️⃣ JavaScript Syntax & Example

```javascript
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) return i;  // Mil gaya!
  }
  return -1; // Nahi mila
}

console.log(linearSearch([4, 2, 7, 1, 9], 7)); // 2
console.log(linearSearch([4, 2, 7, 1, 9], 5)); // -1
```

**Dry Run: target = 7**
| i | arr[i] | arr[i] === 7? | Action |
|---|--------|---------------|--------|
| 0 | 4 | ❌ | Continue |
| 1 | 2 | ❌ | Continue |
| 2 | 7 | ✅ | Return 2 |

**Complexity:**
| Case | TC |
|------|-----|
| Best | O(1) — pehle hi mil gaya |
| Average | O(n/2) = O(n) |
| Worst | O(n) — last mein hai ya nahi hai |
| Space | O(1) |

---

## 4️⃣ Common Mistakes

### ❌ Return -1 bhoolna
```javascript
// ❌ Kuch return nahi kiya agar nahi mila → undefined
// ✅ return -1 at the end
```

---

## 5️⃣ Interview Questions

**Q: Linear Search kab use karte hain?**
> Jab data **unsorted** ho, ya array **chhota** ho, ya sirf ek baar search karna ho.

**Q: TC kya hai?**
> O(n) worst & average case.

---

## 6️⃣ Practice
1. Find **all occurrences** of target (return array of indices)
2. Find **minimum element** using linear search
3. Search in **2D array**

---

## 7️⃣ MCQs

**Q1:** Linear Search ka worst case TC?
- (A) O(1)  (B) O(log n)  (C) O(n) ✅  (D) O(n²)

**Q2:** Linear Search ke liye array sorted hona zaroori hai?
- (A) Haan  (B) Nahi ✅

**Q3:** 1000 elements mein worst case kitne comparisons?
- (A) 10  (B) 100  (C) 1000 ✅  (D) 500

**Q4:** Linear Search ka SC?
- (A) O(n)  (B) O(1) ✅  (C) O(log n)

**Q5:** Agar element nahi mila toh kya return karna chahiye?
- (A) null  (B) -1 ✅  (C) 0  (D) false

---

## 8️⃣ Quick Revision
```
✅ Linear Search = one by one check
✅ Works on unsorted data
✅ TC: O(n), SC: O(1)
✅ Simple but slow for large data
✅ Better option for sorted data → Binary Search
```

> ⏭️ **Next:** [02_binary_search.md](./02_binary_search.md) — Binary Search seekho!
