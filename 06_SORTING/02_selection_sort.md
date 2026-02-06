# 📌 Selection Sort

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Selection Sort** = line mein sabse chhota dhundho, usse pehle rakh do. Repeat!

Soch: Teacher ne bola sabse chhote height wale ko line mein sabse aage khada karo. Phir baaki mein se sabse chhota dhundho, second position pe. Aur repeat karte jao — **SELECT the minimum, place it!**

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **Genpact/TCS:** "Bubble vs Selection Sort" — classic comparison!
- Minimum swaps — agar swap costly operation hai toh Selection Sort best hai
- Simple concept, interviews mein frequently poocha jaata hai
- **Not stable** — ye interview mein confuse karta hai!

---

## 3️⃣ JavaScript Syntax & Example

```javascript
function selectionSort(arr) {
  let n = arr.length;
  
  for (let i = 0; i < n - 1; i++) {
    let minIdx = i;
    
    // Find minimum in remaining unsorted part
    for (let j = i + 1; j < n; j++) {
      if (arr[j] < arr[minIdx]) {
        minIdx = j;
      }
    }
    
    // Swap minimum with current position
    if (minIdx !== i) {
      [arr[i], arr[minIdx]] = [arr[minIdx], arr[i]];
    }
  }
  return arr;
}

console.log(selectionSort([64, 25, 12, 22, 11]));
// [11, 12, 22, 25, 64]
```

**Dry Run: [64, 25, 12, 22, 11]**

| Pass | Unsorted Part | Min | MinIdx | Swap | Array After |
|------|--------------|-----|--------|------|-------------|
| 1 | [64, 25, 12, 22, 11] | 11 | 4 | 64↔11 | [**11**, 25, 12, 22, 64] |
| 2 | [25, 12, 22, 64] | 12 | 2 | 25↔12 | [11, **12**, 25, 22, 64] |
| 3 | [25, 22, 64] | 22 | 3 | 25↔22 | [11, 12, **22**, 25, 64] |
| 4 | [25, 64] | 25 | 3 | No swap | [11, 12, 22, **25**, **64**] |

✅ Sorted!

**Complexity:**
| Case | TC | Why |
|------|-----|-----|
| Best | O(n²) | Sorted hona se koi farak nahi |
| Average | O(n²) | Nested loops |
| Worst | O(n²) | Reverse sorted |
| Space | O(1) | In-place |
| Swaps | O(n) | Maximum n-1 swaps! |

---

## 4️⃣ Common Mistakes

### ❌ Minimum index update karna bhoolna
```javascript
// ❌ Value compare karke directly swap
// ✅ Index track karo, end mein swap karo
let minIdx = i;
for (let j = i + 1; j < n; j++) {
  if (arr[j] < arr[minIdx]) minIdx = j;  // INDEX update!
}
```

### ❌ Selection Sort ko stable maanna
```javascript
// ❌ Selection Sort STABLE NAHI hai!
// [4a, 3, 4b, 1] → [1, 3, 4b, 4a] — 4a aur 4b ka order badal gaya!
```

---

## 5️⃣ Interview Questions

**Q: Selection Sort stable hai?**
> ❌ Nahi! Non-adjacent swaps se equal elements ka order badal sakta hai.

**Q: (Genpact) Selection vs Bubble Sort?**
| Feature | Bubble | Selection |
|---------|--------|-----------|
| Swaps | O(n²) worst | O(n) max |
| Best TC | O(n) optimized | O(n²) always |
| Stable | ✅ Yes | ❌ No |
| Simple | ✅ | ✅ |

**Q: Kab use karein Selection Sort?**
> Jab **swap operation costly** ho (hardware level), kyunki maximum n-1 swaps hote hain.

---

## 6️⃣ Practice Problems
1. **Maximum element** ko last pe rakhne ke liye Selection Sort modify karo
2. Sort in **descending** order
3. Count **total comparisons** in Selection Sort
4. **Selection Sort on Strings** — alphabetical order

---

## 7️⃣ MCQs

**Q1:** Selection Sort ka best case TC?
- (A) O(n)  (B) O(n log n)  (C) O(n²) ✅  (D) O(1)

**Q2:** Selection Sort mein maximum swaps?
- (A) O(n²)  (B) O(n-1) ✅  (C) O(1)  (D) O(log n)

**Q3:** Selection Sort stable hai?
- (A) Yes  (B) No ✅  (C) Depends  (D) Always

**Q4:** Selection Sort ka SC?
- (A) O(n)  (B) O(1) ✅  (C) O(n²)  (D) O(log n)

**Q5:** [3, 1, 2] pe pehle pass ke baad array?
- (A) [1, 3, 2] ✅  (B) [1, 2, 3]  (C) [2, 1, 3]  (D) [3, 2, 1]

---

## 8️⃣ Quick Revision
```
✅ Selection Sort = minimum dhundho, sahi jagah rakh do
✅ Har pass mein ek element sorted position pe
✅ TC: ALWAYS O(n²) — best/average/worst
✅ SC: O(1), Stable: ❌ NO, In-place: ✅
✅ Maximum n-1 swaps — swap costly ho toh use karo
✅ Bubble se farak: kam swaps, lekin always O(n²)
```

> ⏭️ **Next:** [03_insertion_sort.md](03_insertion_sort.md) — Insertion Sort seekho!
