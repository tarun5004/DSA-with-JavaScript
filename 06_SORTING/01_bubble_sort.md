# 📌 Bubble Sort

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Bubble Sort** = sabse bada element **bubble** ki tarah upar (end) chala jaata hai!

Soch: Paani mein sabse bada bubble upar aata hai na? Waise hi **har round mein sabse bada element apni jagah pahunch jaata hai** by swapping adjacent elements.

**Kaise kaam karta hai?**
1. Pehle se shuru karo, har pair ko compare karo
2. Agar left > right → swap karo
3. Ek round mein sabse bada end pe pahunch gaya
4. Repeat for remaining elements

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **TCS/Infosys/Genpact:** "Sorting algorithms explain karo" — Classic question!
- Bubble Sort sabse simple hai, concept clear karta hai
- Optimized version se "best case O(n)" — interview mein brownie points!
- Comparison-based, Stable, In-place sort

---

## 3️⃣ JavaScript Syntax & Example

### Basic Bubble Sort
```javascript
function bubbleSort(arr) {
  let n = arr.length;
  
  for (let i = 0; i < n - 1; i++) {
    for (let j = 0; j < n - 1 - i; j++) {
      if (arr[j] > arr[j + 1]) {
        // Swap
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }
  return arr;
}

console.log(bubbleSort([64, 34, 25, 12, 22, 11, 90]));
// [11, 12, 22, 25, 34, 64, 90]
```

### Optimized Bubble Sort (Early Exit)
```javascript
function bubbleSortOptimized(arr) {
  let n = arr.length;
  
  for (let i = 0; i < n - 1; i++) {
    let swapped = false;
    
    for (let j = 0; j < n - 1 - i; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
        swapped = true;
      }
    }
    
    // Agar koi swap nahi hua → array already sorted!
    if (!swapped) break;
  }
  return arr;
}

// Already sorted → O(n) mein khatam!
console.log(bubbleSortOptimized([1, 2, 3, 4, 5]));
```

**Dry Run: [5, 3, 8, 4, 2]**

**Pass 1:**
| j | Compare | Action | Array |
|---|---------|--------|-------|
| 0 | 5 > 3? ✅ | Swap | [3, 5, 8, 4, 2] |
| 1 | 5 > 8? ❌ | No swap | [3, 5, 8, 4, 2] |
| 2 | 8 > 4? ✅ | Swap | [3, 5, 4, 8, 2] |
| 3 | 8 > 2? ✅ | Swap | [3, 5, 4, 2, **8**] |

8 apni jagah pahunch gaya! ✅

**Pass 2:** [3, 4, 2, **5**, 8]
**Pass 3:** [3, 2, **4**, 5, 8]
**Pass 4:** [2, **3**, 4, 5, 8] ✅ Sorted!

**Complexity:**
| Case | TC | Why |
|------|-----|-----|
| Best (sorted) | O(n) | Optimized: 1 pass, no swaps → break |
| Average | O(n²) | Nested loops |
| Worst (reverse) | O(n²) | Maximum swaps |
| Space | O(1) | In-place sorting |

---

## 4️⃣ Common Mistakes

### ❌ Inner loop limit galat
```javascript
// ❌ j < n — unnecessary comparisons
for (let j = 0; j < n; j++)

// ✅ j < n - 1 - i — already sorted part skip karo
for (let j = 0; j < n - 1 - i; j++)
```

### ❌ Optimized version mein `swapped` flag bhoolna
```javascript
// ❌ Already sorted array pe bhi O(n²) lagega
// ✅ swapped flag se O(n) mein kaam ho jaata hai
```

---

## 5️⃣ Interview Questions

**Q: Bubble Sort stable hai?**
> ✅ Haan! Equal elements ka order maintain hota hai kyunki hum sirf `>` pe swap karte hain, `>=` pe nahi.

**Q: Best case kab O(n) hota hai?**
> Jab array **already sorted** ho aur optimized version use karein (swapped flag ke saath).

**Q: (TCS) Kab use karein Bubble Sort?**
> Small datasets, already nearly sorted data, ya jab stability zaroori ho.

---

## 6️⃣ Practice Problems
1. Sort array in **descending** order using Bubble Sort
2. Count total **swaps** needed
3. Sort **strings** alphabetically using Bubble Sort
4. Find **kth largest** element by stopping after k passes

---

## 7️⃣ MCQs

**Q1:** Bubble Sort ka worst case TC?
- (A) O(n)  (B) O(n log n)  (C) O(n²) ✅  (D) O(log n)

**Q2:** Optimized Bubble Sort ka best case TC?
- (A) O(n) ✅  (B) O(n²)  (C) O(n log n)  (D) O(1)

**Q3:** Bubble Sort stable hai?
- (A) Yes ✅  (B) No  (C) Depends  (D) Sometimes

**Q4:** Bubble Sort ka SC?
- (A) O(n)  (B) O(n²)  (C) O(1) ✅  (D) O(log n)

**Q5:** 5 elements ka array, maximum kitne passes lagenge?
- (A) 5  (B) 4 ✅ (n-1)  (C) 10  (D) 25

---

## 8️⃣ Quick Revision
```
✅ Bubble Sort = adjacent elements compare & swap
✅ Har pass mein sabse bada apni jagah
✅ Inner loop: j < n - 1 - i
✅ Optimized: swapped flag → best O(n)
✅ TC: O(n²) average/worst, O(n) best
✅ SC: O(1), Stable: ✅, In-place: ✅
```

> ⏭️ **Next:** [02_selection_sort.md](02_selection_sort.md) — Selection Sort seekho!
