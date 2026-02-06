# 📌 Dynamic Programming — Introduction

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Dynamic Programming (DP)** = **Yaad rakh ke solve karo!** Agar ek problem baar baar repeat ho rahi hai, toh uska answer **yaad rakh lo** (store karo) taaki dubara calculate na karna pade.

**Analogy:** Teacher ne pucha "5 + 3 = ?" Tune bola **8**. Phir pucha "5 + 3 + 2 = ?" Toh tu 5+3 dubara nahi karega — **yaad hai 8**, sirf 8 + 2 = 10!

**Two approaches:**
1. **Top-Down (Memoization)** — Recursion + caching (yaad rakhna)
2. **Bottom-Up (Tabulation)** — Chhote se bade, table fill karo

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **DP = Interview ka BOSS level!** 
- Companies like TCS, Infosys, Genpact mein basic DP zaroori
- Fibonacci, Climbing Stairs, Knapsack — classic problems
- DP samajh aaya toh **confidence level max!**
- 2 conditions for DP:
  1. **Overlapping Subproblems** — same problem baar baar
  2. **Optimal Substructure** — chhote problems se bada answer bane

---

## 3️⃣ JavaScript Syntax & Example

### Fibonacci — Without DP (Slow!)
```javascript
function fibSlow(n) {
  if (n <= 1) return n;
  return fibSlow(n - 1) + fibSlow(n - 2);
}

// fib(5) → 2^n calls = SLOW! O(2ⁿ)
```

**Problem:** fib(3) baar baar calculate hota hai!
```
fib(5)
├── fib(4)
│   ├── fib(3)        ← REPEAT!
│   │   ├── fib(2)    ← REPEAT!
│   │   └── fib(1)
│   └── fib(2)        ← REPEAT!
└── fib(3)            ← REPEAT!
    ├── fib(2)        ← REPEAT!
    └── fib(1)
```

---

### Approach 1: Top-Down (Memoization) ⭐
```javascript
function fibMemo(n, memo = {}) {
  if (n <= 1) return n;
  if (memo[n]) return memo[n]; // Already calculated? Return!
  
  memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
  return memo[n];
}

console.log(fibMemo(50)); // Instant! TC: O(n)
```

**Dry Run fib(5):**
```
fib(5) → check memo → not found
  fib(4) → not found
    fib(3) → not found
      fib(2) → not found
        fib(1) → 1
        fib(0) → 0
      memo[2] = 1
    fib(1) → 1
    memo[3] = 2
  fib(2) → memo[2] = 1 ✅ CACHED!
  memo[4] = 3
fib(3) → memo[3] = 2 ✅ CACHED!
memo[5] = 5

Only 5 unique calculations instead of 15! 
```

---

### Approach 2: Bottom-Up (Tabulation) ⭐⭐
```javascript
function fibTab(n) {
  if (n <= 1) return n;
  
  let dp = new Array(n + 1);
  dp[0] = 0;
  dp[1] = 1;
  
  for (let i = 2; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }
  
  return dp[n];
}

console.log(fibTab(50)); // TC: O(n), SC: O(n)
```

### Space Optimized
```javascript
function fibOptimized(n) {
  if (n <= 1) return n;
  
  let prev2 = 0, prev1 = 1;
  
  for (let i = 2; i <= n; i++) {
    let current = prev1 + prev2;
    prev2 = prev1;
    prev1 = current;
  }
  
  return prev1;
}

// TC: O(n), SC: O(1)!
```

---

### Climbing Stairs Problem ⭐⭐⭐
**"n stairs hain, 1 ya 2 steps le sakte ho. Kitne tarike hain?"**
```javascript
function climbStairs(n) {
  if (n <= 2) return n;
  
  let dp = new Array(n + 1);
  dp[1] = 1; // 1 stair = 1 way
  dp[2] = 2; // 2 stairs = 2 ways (1+1 or 2)
  
  for (let i = 3; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
    // Last step: 1 step from (i-1) OR 2 steps from (i-2)
  }
  
  return dp[n];
}

console.log(climbStairs(5)); // 8 ways
```

**Ye Fibonacci jaisa hi hai!** dp[i] = dp[i-1] + dp[i-2]

---

### Comparison Table
| Approach | TC | SC | Style |
|----------|-----|-----|-------|
| Recursion (no DP) | O(2ⁿ) | O(n) stack | Brute force |
| Memoization (Top-Down) | O(n) | O(n) memo + stack | Recursion + cache |
| Tabulation (Bottom-Up) | O(n) | O(n) table | Loop + table |
| Space Optimized | O(n) | O(1) | Best! |

---

## 4️⃣ Common Mistakes

### ❌ DP ki zaroorat nahi hai wahan use karna
```javascript
// DP sirf tab kaam aata hai jab:
// 1. Overlapping Subproblems — same call baar baar
// 2. Optimal Substructure — chhote ka answer se bada bane
// ❌ Sorting, Searching — DP nahi chahiye
```

### ❌ Base case bhoolna
```javascript
// ❌ dp[0] ya dp[1] set nahi kiya → undefined results
// ✅ Hamesha base cases pehle set karo!
```

---

## 5️⃣ Interview Questions

**Q: (TCS) DP kya hai?**
> DP ek optimization technique hai jisme overlapping subproblems ko solve karke store kar lete hain, taaki dubara calculate na karna pade. Recursion + Memoization = DP.

**Q: Memoization vs Tabulation?**
| Feature | Memoization | Tabulation |
|---------|-------------|------------|
| Approach | Top-Down | Bottom-Up |
| Style | Recursive | Iterative |
| Table | On demand | All filled |
| Stack Overflow | Possible (deep recursion) | ❌ No |
| Easier to write | ✅ Usually | Sometimes |

**Q: (Genpact) Kaise pehchano ki DP lagega?**
> 1. Problem mein "minimum/maximum/count ways" poochha hai
> 2. Choices hain har step pe
> 3. Subproblems repeat ho rahe hain
> 4. "How many ways" type question

---

## 6️⃣ Practice Problems
1. **Fibonacci** — memoization & tabulation dono se
2. **Climbing Stairs** — 1 or 2 steps
3. **Min Cost Climbing Stairs** — cost associated with each step
4. **House Robber** — adjacent houses nahi loot sakte
5. **Coin Change** — minimum coins to make amount

---

## 7️⃣ MCQs

**Q1:** DP ke liye kya zaroori hai?
- (A) Greedy choice  (B) Overlapping Subproblems ✅  (C) Sorting  (D) Recursion only

**Q2:** Fibonacci without DP ka TC?
- (A) O(n)  (B) O(n²)  (C) O(2ⁿ) ✅  (D) O(log n)

**Q3:** Memoization kya hai?
- (A) Bottom-up  (B) Top-down with caching ✅  (C) Greedy  (D) Brute force

**Q4:** Tabulation kaunsa approach hai?
- (A) Top-Down  (B) Bottom-Up ✅  (C) Recursive  (D) Random

**Q5:** Climbing Stairs (n=4) ke kitne ways hain?
- (A) 3  (B) 4  (C) 5 ✅  (D) 8

---

## 8️⃣ Quick Revision
```
✅ DP = Overlapping Subproblems + Optimal Substructure
✅ Memoization = Top-Down (Recursion + Cache)
✅ Tabulation = Bottom-Up (Loop + Table)
✅ Space Optimize: sirf last 2 values rakh lo
✅ Fibonacci, Climbing Stairs = basic DP patterns
✅ "Min/Max/Count ways" → DP ka signal!
✅ Without DP: O(2ⁿ), With DP: O(n)
```

> ⏭️ **Next:** [02_dp_problems.md](02_dp_problems.md) — DP ke classic problems solve karo!
