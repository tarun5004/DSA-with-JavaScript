# 📌 Stack Problems

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

Stack ke classic problems har interview mein aate hain. Yahan sabse important problems hain jo **Genpact, TCS, Infosys, Rubico** mein poochhe jaate hain!

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **Balanced Parentheses** — #1 most asked Stack problem!
- **Next Greater Element** — Amazon/Google level but simple sorts mein bhi pucha jaata hai
- **Min Stack** — O(1) mein minimum, design-based question
- Stack problems recursion ka pattern follow karte hain

---

## 3️⃣ JavaScript Syntax & Example

### Problem 1: Balanced Parentheses ⭐⭐⭐
```javascript
function isBalanced(str) {
  let stack = [];
  let map = { ')': '(', ']': '[', '}': '{' };
  
  for (let char of str) {
    if ('([{'.includes(char)) {
      stack.push(char);
    } else if (')]}' .includes(char)) {
      if (stack.length === 0 || stack.pop() !== map[char]) {
        return false;
      }
    }
  }
  
  return stack.length === 0;
}

console.log(isBalanced("({[]})")); // true
console.log(isBalanced("({)}")); // false
console.log(isBalanced("(((")); // false
```

**Dry Run: "({[]})"**
| Char | Action | Stack |
|------|--------|-------|
| ( | push | [(] |
| { | push | [(, {] |
| [ | push | [(, {, [] |
| ] | pop, match [ ✅ | [(, {] |
| } | pop, match { ✅ | [(] |
| ) | pop, match ( ✅ | [] |
| End | stack empty ✅ | **Balanced!** |

---

### Problem 2: Reverse String Using Stack
```javascript
function reverseString(str) {
  let stack = [];
  
  // Push all characters
  for (let char of str) {
    stack.push(char);
  }
  
  // Pop all to build reversed string
  let reversed = "";
  while (stack.length > 0) {
    reversed += stack.pop();
  }
  
  return reversed;
}

console.log(reverseString("hello")); // "olleh"
```

---

### Problem 3: Next Greater Element ⭐⭐⭐
**Har element ke liye uske right mein pehla bada element dhundho.**
```javascript
function nextGreater(arr) {
  let n = arr.length;
  let result = new Array(n).fill(-1);
  let stack = []; // indices store karo
  
  for (let i = 0; i < n; i++) {
    // Jab tak current > stack top, pop karo
    while (stack.length > 0 && arr[i] > arr[stack[stack.length - 1]]) {
      let idx = stack.pop();
      result[idx] = arr[i];
    }
    stack.push(i);
  }
  
  return result;
}

console.log(nextGreater([4, 5, 2, 10, 8]));
// [5, 10, 10, -1, -1]
```

**Dry Run: [4, 5, 2, 10, 8]**
| i | arr[i] | Stack (indices) | Popped | result |
|---|--------|----------------|--------|--------|
| 0 | 4 | [0] | — | [-1,-1,-1,-1,-1] |
| 1 | 5 | [1] | idx=0 (4<5) | [5,-1,-1,-1,-1] |
| 2 | 2 | [1,2] | — | [5,-1,-1,-1,-1] |
| 3 | 10 | [3] | idx=2(2<10), idx=1(5<10) | [5,10,10,-1,-1] |
| 4 | 8 | [3,4] | — | [5,10,10,-1,-1] |

---

### Problem 4: Min Stack (O(1) getMin) ⭐⭐⭐
```javascript
class MinStack {
  constructor() {
    this.stack = [];
    this.minStack = []; // minimum track karo
  }
  
  push(val) {
    this.stack.push(val);
    // Agar minStack empty hai ya naya val <= current min
    if (this.minStack.length === 0 || val <= this.minStack[this.minStack.length - 1]) {
      this.minStack.push(val);
    }
  }
  
  pop() {
    let val = this.stack.pop();
    if (val === this.minStack[this.minStack.length - 1]) {
      this.minStack.pop();
    }
    return val;
  }
  
  getMin() {
    return this.minStack[this.minStack.length - 1];
  }
}

let ms = new MinStack();
ms.push(5);  // min = 5
ms.push(3);  // min = 3
ms.push(7);  // min = 3
console.log(ms.getMin()); // 3
ms.pop();    // remove 7, min = 3
ms.pop();    // remove 3, min = 5
console.log(ms.getMin()); // 5
```

---

### Problem 5: Sort a Stack Using Recursion
```javascript
function sortStack(stack) {
  if (stack.length === 0) return;
  
  let temp = stack.pop();
  sortStack(stack);
  insertSorted(stack, temp);
}

function insertSorted(stack, val) {
  if (stack.length === 0 || stack[stack.length - 1] <= val) {
    stack.push(val);
    return;
  }
  
  let top = stack.pop();
  insertSorted(stack, val);
  stack.push(top);
}

let s = [34, 3, 31, 98, 92, 23];
sortStack(s);
console.log(s); // [3, 23, 31, 34, 92, 98]
```

---

## 4️⃣ Common Mistakes

### ❌ Balanced Parentheses — end mein stack check bhoolna
```javascript
// ❌ "(((" → sab push ho gaye, koi mismatch nahi mila
// Lekin stack empty nahi hai → UNBALANCED!
// ✅ Return stack.length === 0;
```

### ❌ Next Greater Element — value ki jagah index push karna bhoolna
```javascript
// ❌ stack.push(arr[i]) — fir result mein jagah kaise pata chalegi?
// ✅ stack.push(i) — index push karo!
```

---

## 5️⃣ Interview Questions

**Q: (Genpact) Balanced Parentheses ka approach?**
> Opening brackets push karo, closing brackets aaye toh pop karke match karo. End mein stack empty hona chahiye.

**Q: (TCS) Next Greater Element ka TC?**
> O(n) — har element sirf ek baar push aur ek baar pop hota hai!

**Q: Min Stack mein getMin O(1) kaise kaam karta hai?**
> Ek auxiliary stack rakhte hain jo current minimum track karta hai. Push pe agar naya element <= top toh minStack mein bhi push. Pop pe agar equal toh minStack se bhi pop.

---

## 6️⃣ Practice Problems
1. **Stock Span Problem** — kitne consecutive chote elements pehle the
2. **Postfix Expression Evaluation** — 2 3 + 4 * → 20
3. **Infix to Postfix** conversion
4. **Largest Rectangle in Histogram** — advanced stack problem
5. **Celebrity Problem** — kaun sabko jaanta hai lekin use koi nahi jaanta

---

## 7️⃣ MCQs

**Q1:** Balanced Parentheses check karne ka best DS?
- (A) Queue  (B) Array  (C) Stack ✅  (D) Tree

**Q2:** Next Greater Element ka TC?
- (A) O(n²)  (B) O(n) ✅  (C) O(n log n)  (D) O(log n)

**Q3:** Min Stack mein getMin ka TC?
- (A) O(n)  (B) O(log n)  (C) O(1) ✅  (D) O(n²)

**Q4:** "({[}])" balanced hai?
- (A) Yes  (B) No ✅  (C) Partially  (D) Depends

**Q5:** Stack se string reverse karna ka TC?
- (A) O(1)  (B) O(n) ✅  (C) O(n²)  (D) O(log n)

---

## 8️⃣ Quick Revision
```
✅ Balanced Parentheses: push opening, pop & match closing, end mein empty
✅ Reverse: push all → pop all
✅ Next Greater Element: stack of indices, pop when current > top, O(n)
✅ Min Stack: auxiliary min stack maintain karo, getMin O(1)
✅ Sort Stack: recursion + insertSorted helper
✅ Stack problems ka pattern: push → process → pop
```

> ⏭️ **Next:** [../08_QUEUE/01_queue_intro.md](../08_QUEUE/01_queue_intro.md) — Queue seekho!
