# 📌 Insertion Sort

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Insertion Sort** = Cards sort karna! Ek ek card uthao aur **sahi jagah INSERT** karo.

Soch: Tum taash (cards) khel rahe ho. Ek card uthate ho, apne haath mein sorted cards mein sahi jagah daal dete ho. **Sorted part badhta jaata hai, unsorted chhota hota jaata hai!**

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **Best sorting algo for small/nearly sorted data** — interview mein bolna!
- O(n) best case — sorted array pe sabse fast among simple sorts
- **Stable + In-place + Adaptive** — triple advantage!
- **Rubico/TCS:** Practical sorting questions mein frequently poocha jaata hai

---

## 3️⃣ JavaScript Syntax & Example

```javascript
function insertionSort(arr) {
  let n = arr.length;
  
  for (let i = 1; i < n; i++) {
    let key = arr[i];
    let j = i - 1;
    
    // Shift elements greater than key to the right
    while (j >= 0 && arr[j] > key) {
      arr[j + 1] = arr[j];
      j--;
    }
    
    arr[j + 1] = key;
  }
  return arr;
}

console.log(insertionSort([12, 11, 13, 5, 6]));
// [5, 6, 11, 12, 13]
```

**Dry Run: [12, 11, 13, 5, 6]**

| Step | key | Sorted Part | Action | Array |
|------|-----|-------------|--------|-------|
| i=1 | 11 | [12] | 12 > 11 → shift right, insert 11 at 0 | [**11, 12**, 13, 5, 6] |
| i=2 | 13 | [11, 12] | 12 < 13 → no shift, stay | [**11, 12, 13**, 5, 6] |
| i=3 | 5 | [11, 12, 13] | Sab shift right, insert 5 at 0 | [**5, 11, 12, 13**, 6] |
| i=4 | 6 | [5, 11, 12, 13] | 11,12,13 shift, insert 6 at 1 | [**5, 6, 11, 12, 13**] ✅ |

**Complexity:**
| Case | TC | Explanation |
|------|-----|-------------|
| Best (sorted) | O(n) | No shifting needed |
| Average | O(n²) | Half elements shift |
| Worst (reverse) | O(n²) | Every element shifts to start |
| Space | O(1) | In-place |

---

## 4️⃣ Common Mistakes

### ❌ Loop index 0 se start karna
```javascript
// ❌ for (let i = 0; ...) — 0th element already "sorted"
// ✅ for (let i = 1; ...) — 1 se start karo
```

### ❌ key backup lena bhoolna
```javascript
// ❌ Bina backup ke shift karte ho toh original value kho jaati hai
// ✅ let key = arr[i]; — PEHLE backup lo!
```

---

## 5️⃣ Interview Questions

**Q: (Infosys) 3 simple sorts mein kaunsa best hai?**
> **Insertion Sort!** Nearly sorted data pe O(n), stable, adaptive.

**Q: Adaptive sort kya hai?**
> Jo already sorted data pe faster kaam kare. Insertion Sort adaptive hai — O(n) best case.

**Q: All 3 Sorts Comparison:**
| Feature | Bubble | Selection | Insertion |
|---------|--------|-----------|-----------|
| Best TC | O(n)* | O(n²) | O(n) |
| Worst TC | O(n²) | O(n²) | O(n²) |
| Stable | ✅ | ❌ | ✅ |
| Adaptive | ✅* | ❌ | ✅ |
| Swaps | O(n²) | O(n) | O(n²) shifts |
| Best For | Teaching | Min swaps | Small/nearly sorted |

*Bubble Sort optimized version

---

## 6️⃣ Practice Problems
1. Sort array in **descending** order using Insertion Sort
2. **Count shifts** needed to sort the array
3. Use Insertion Sort for **sorting linked list**
4. **Binary Insertion Sort** — binary search se position dhundho

---

## 7️⃣ MCQs

**Q1:** Insertion Sort ka best case TC?
- (A) O(n²)  (B) O(n log n)  (C) O(n) ✅  (D) O(1)

**Q2:** Insertion Sort stable hai?
- (A) No  (B) Yes ✅  (C) Depends  (D) Sometimes

**Q3:** Kis case mein Insertion Sort sabse fast hai?
- (A) Reverse sorted  (B) Random  (C) Nearly sorted ✅  (D) All same

**Q4:** i=1 se start kyun karte hain?
- (A) Bug fix  (B) Single element already sorted ✅  (C) Style  (D) Speed

**Q5:** [3, 1, 2] pe i=1 ke baad array?
- (A) [1, 3, 2] ✅ (key=1, 3 shift, insert 1)  (B) [1, 2, 3]  (C) [2, 1, 3]  (D) [3, 2, 1]

---

## 8️⃣ Quick Revision
```
✅ Insertion Sort = card sort — pick & insert at correct position
✅ key backup → shift → insert
✅ Loop i = 1 se start (0th already sorted)
✅ TC: O(n) best, O(n²) worst
✅ SC: O(1), Stable: ✅, Adaptive: ✅
✅ Best for small/nearly sorted arrays
✅ Simple sorts mein BEST overall choice!
```

> ⏭️ **Next:** [../07_STACK/01_stack_intro.md](../07_STACK/01_stack_intro.md) — Stack seekho!
