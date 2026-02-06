# 📌 Dynamic Programming — Classic Problems

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

DP ke classic problems jo har interview mein aate hain. Ye problems samajh aaye toh DP ka concept pakka ho jaayega — **pattern pehchano, apply karo, done!**

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **0/1 Knapsack** — DP ka classic, har company mein poocha jaata hai
- **Coin Change** — minimum coins, count ways — variations zyada
- **Longest Common Subsequence (LCS)** — string DP ka foundation
- **House Robber** — easy to medium, TCS/Infosys mein frequent

---

## 3️⃣ JavaScript Syntax & Example

### Problem 1: 0/1 Knapsack ⭐⭐⭐
**Bag mein weight limit hai. Maximum value kaise bharoge?**
```javascript
function knapsack(weights, values, capacity) {
  let n = weights.length;
  
  // dp[i][w] = max value using first i items with capacity w
  let dp = Array.from({ length: n + 1 }, () => 
    new Array(capacity + 1).fill(0)
  );
  
  for (let i = 1; i <= n; i++) {
    for (let w = 0; w <= capacity; w++) {
      // Don't take item i
      dp[i][w] = dp[i - 1][w];
      
      // Take item i (if it fits)
      if (weights[i - 1] <= w) {
        dp[i][w] = Math.max(
          dp[i][w],
          dp[i - 1][w - weights[i - 1]] + values[i - 1]
        );
      }
    }
  }
  
  return dp[n][capacity];
}

let weights = [1, 3, 4, 5];
let values = [1, 4, 5, 7];
let capacity = 7;
console.log(knapsack(weights, values, capacity)); // 9 (items 2+3: weight 3+4=7, value 4+5=9)
```

**Logic:**
- Har item ke liye 2 choices: **lo ya mat lo**
- Lo → value add + remaining capacity mein baaki items
- Mat lo → previous items se best value
- **Max le lo!**

---

### Problem 2: Coin Change (Minimum Coins) ⭐⭐⭐
**Amount banane ke liye minimum kitne coins lagenge?**
```javascript
function coinChange(coins, amount) {
  let dp = new Array(amount + 1).fill(Infinity);
  dp[0] = 0; // 0 amount = 0 coins
  
  for (let i = 1; i <= amount; i++) {
    for (let coin of coins) {
      if (coin <= i && dp[i - coin] !== Infinity) {
        dp[i] = Math.min(dp[i], dp[i - coin] + 1);
      }
    }
  }
  
  return dp[amount] === Infinity ? -1 : dp[amount];
}

console.log(coinChange([1, 5, 10, 25], 30)); // 2 (25+5)
console.log(coinChange([2], 3)); // -1 (impossible)
```

**Dry Run: coins=[1,5,10], amount=11**
| dp[i] | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|-------|---|---|---|---|---|---|---|---|---|---|----|----|
| Value | 0 | 1 | 2 | 3 | 4 | 1 | 2 | 3 | 4 | 5 | 1 | 2 |

dp[11] = 2 (10 + 1) ✅

---

### Problem 3: House Robber ⭐⭐
**Adjacent houses nahi loot sakte. Max kitna loot sakte ho?**
```javascript
function houseRobber(houses) {
  let n = houses.length;
  if (n === 0) return 0;
  if (n === 1) return houses[0];
  
  let dp = new Array(n);
  dp[0] = houses[0];
  dp[1] = Math.max(houses[0], houses[1]);
  
  for (let i = 2; i < n; i++) {
    dp[i] = Math.max(
      dp[i - 1],            // Skip current house
      dp[i - 2] + houses[i] // Rob current + best from 2 ago
    );
  }
  
  return dp[n - 1];
}

console.log(houseRobber([2, 7, 9, 3, 1])); // 12 (2+9+1)
console.log(houseRobber([1, 2, 3, 1]));     // 4 (1+3)
```

**Space Optimized:**
```javascript
function houseRobberOpt(houses) {
  let prev2 = 0, prev1 = 0;
  
  for (let money of houses) {
    let current = Math.max(prev1, prev2 + money);
    prev2 = prev1;
    prev1 = current;
  }
  
  return prev1;
}
```

---

### Problem 4: Longest Common Subsequence (LCS) ⭐⭐⭐
**Do strings mein sabse lambi common subsequence dhundho.**
```javascript
function lcs(str1, str2) {
  let m = str1.length, n = str2.length;
  let dp = Array.from({ length: m + 1 }, () => 
    new Array(n + 1).fill(0)
  );
  
  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (str1[i - 1] === str2[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
      }
    }
  }
  
  return dp[m][n];
}

console.log(lcs("ABCBDAB", "BDCAB")); // 4 ("BCAB")
```

**Logic:**
- Characters match → diagonal + 1
- Don't match → max of (upar, left)

---

### Problem 5: Longest Increasing Subsequence (LIS)
```javascript
function lis(arr) {
  let n = arr.length;
  let dp = new Array(n).fill(1); // Har element khud ek LIS hai
  
  for (let i = 1; i < n; i++) {
    for (let j = 0; j < i; j++) {
      if (arr[j] < arr[i]) {
        dp[i] = Math.max(dp[i], dp[j] + 1);
      }
    }
  }
  
  return Math.max(...dp);
}

console.log(lis([10, 22, 9, 33, 21, 50, 41, 60])); // 5 (10,22,33,50,60)
```

---

### Problem 6: Coin Change — Count Ways
```javascript
function coinChangeWays(coins, amount) {
  let dp = new Array(amount + 1).fill(0);
  dp[0] = 1; // 1 way to make 0
  
  for (let coin of coins) {
    for (let i = coin; i <= amount; i++) {
      dp[i] += dp[i - coin];
    }
  }
  
  return dp[amount];
}

console.log(coinChangeWays([1, 2, 5], 5)); // 4 ways
// {5}, {2+2+1}, {2+1+1+1}, {1+1+1+1+1}
```

---

## 4️⃣ Common Mistakes

### ❌ Knapsack mein item dubara use karna (0/1 vs Unbounded)
```javascript
// 0/1 Knapsack: har item sirf EK baar — dp[i-1][w-wt]
// Unbounded Knapsack: item baar baar — dp[i][w-wt]
// ❌ Confuse mat karo dono ko!
```

### ❌ Coin Change mein loop order galat
```javascript
// Count Ways mein: pehle coins ka loop, phir amount → combinations
// Agar amount pehle, coins baad → permutations ban jayenge!
```

---

## 5️⃣ Interview Questions

**Q: (TCS) 0/1 Knapsack explain karo.**
> N items hain har ek ka weight aur value hai. Bag ki capacity C. Maximum value pack karni hai. Har item ke liye 2 choices: lo ya chhodo. DP table bana ke solve karo. TC: O(n × C).

**Q: (Infosys) Coin Change aur Climbing Stairs mein relation?**
> Climbing Stairs with steps [1,2] = Coin Change count ways with coins [1,2]. Same pattern!

**Q: (Genpact) LCS ka TC?**
> O(m × n) jahan m aur n dono strings ki lengths hain.

**Q: DP problems mein pattern kaise dhundhe?**
> 1. State define karo (kya change ho raha hai?)
> 2. Choice define karo (kya options hain?)
> 3. Base case likho
> 4. Recurrence relation likho
> 5. Memoize ya tabulate karo

---

## 6️⃣ Practice Problems
1. **0/1 Knapsack** — weight + value optimization
2. **Coin Change** — minimum coins & count ways
3. **House Robber** — adjacent restriction
4. **LCS** — two strings ka common subsequence
5. **LIS** — longest increasing subsequence
6. **Edit Distance** — min operations (insert/delete/replace)
7. **Subset Sum** — kya subset ka sum target ke equal hai?
8. **Matrix Chain Multiplication** — minimum multiplications
9. **Partition Equal Subset Sum** — array ko 2 equal sum subsets mein divide
10. **Word Break** — kya string dictionary words se ban sakti hai?

---

## 7️⃣ MCQs

**Q1:** 0/1 Knapsack ka TC?
- (A) O(n)  (B) O(n × W) ✅  (C) O(2ⁿ)  (D) O(n²)

**Q2:** Coin Change (min coins) ka base case kya hai?
- (A) dp[0] = 1  (B) dp[0] = 0 ✅  (C) dp[1] = 0  (D) dp[n] = 0

**Q3:** House Robber mein choice kya hai?
- (A) Sort karo  (B) Rob or skip current ✅  (C) All rob  (D) Random

**Q4:** LCS ka TC?
- (A) O(n)  (B) O(m × n) ✅  (C) O(n²)  (D) O(2ⁿ)

**Q5:** "Count ways" type problem mein kya use hota hai?
- (A) Greedy  (B) DP ✅  (C) Sorting  (D) Binary Search

---

## 8️⃣ Quick Revision
```
✅ Knapsack: 2 choices (lo/chhodo), dp[i][w] = max value
✅ Coin Change (min): dp[i] = min(dp[i], dp[i-coin]+1)
✅ Coin Change (ways): dp[i] += dp[i-coin]
✅ House Robber: dp[i] = max(skip, rob+dp[i-2])
✅ LCS: match → diagonal+1, no match → max(up, left)
✅ LIS: dp[i] = max(dp[j]+1) where arr[j] < arr[i]
✅ Pattern: State → Choice → Base Case → Recurrence → Code
✅ Space optimize: agar sirf last 1-2 rows chahiye toh O(1) or O(n)
```

> 🎉 **CONGRATULATIONS!** Tumne poora DSA with JavaScript course complete kar liya!
> 
> Ab [../../README.md](../../README.md) mein jaake company-wise focus areas dekho aur practice karo!
