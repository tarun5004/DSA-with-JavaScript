# 📌 Stack — Introduction

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Stack** = **plates ka stack!** 🍽️ Last plate rakhte ho, wahi pehle uthate ho.

**LIFO — Last In, First Out**

Real life examples:
- Browser ka **Back button** — last visited page pehle aati hai
- **Undo (Ctrl+Z)** — last action pehle undo hota hai
- Kapde ke **pile** — upar se uthate ho

**Operations:**
| Operation | Meaning | TC |
|-----------|---------|-----|
| push(x) | Top pe daalo | O(1) |
| pop() | Top se nikalo | O(1) |
| peek/top() | Top dekho (nikalo mat) | O(1) |
| isEmpty() | Khali hai? | O(1) |

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **EVERY interview** mein Stack poocha jaata hai — TCS, Genpact, Infosys, Rubico
- Function calls internally Stack use karti hain (**Call Stack**)
- Recursion ka backbone Stack hai
- Problems: balanced parentheses, next greater element, stock span

---

## 3️⃣ JavaScript Syntax & Example

### Array-based Stack (Simple & Recommended)
```javascript
class Stack {
  constructor() {
    this.items = [];
  }
  
  push(element) {
    this.items.push(element);
  }
  
  pop() {
    if (this.isEmpty()) return "Stack Underflow";
    return this.items.pop();
  }
  
  peek() {
    if (this.isEmpty()) return "Stack is empty";
    return this.items[this.items.length - 1];
  }
  
  isEmpty() {
    return this.items.length === 0;
  }
  
  size() {
    return this.items.length;
  }
  
  print() {
    console.log(this.items.join(" → "));
  }
}

// Usage
let stack = new Stack();
stack.push(10);
stack.push(20);
stack.push(30);
stack.print();   // 10 → 20 → 30
console.log(stack.peek()); // 30
console.log(stack.pop());  // 30
console.log(stack.pop());  // 20
stack.print();   // 10
```

**Dry Run:**
```
push(10): [10]           ← top = 10
push(20): [10, 20]       ← top = 20
push(30): [10, 20, 30]   ← top = 30
peek():   30             (sirf dekho, nikalo mat)
pop():    30 removed     [10, 20] ← top = 20
pop():    20 removed     [10]     ← top = 10
```

### Using JavaScript Array Directly
```javascript
// JS array itself works as a stack!
let stack = [];
stack.push(1);    // [1]
stack.push(2);    // [1, 2]
stack.push(3);    // [1, 2, 3]
stack.pop();      // 3 removed → [1, 2]
stack[stack.length - 1]; // peek → 2
```

---

## 4️⃣ Common Mistakes

### ❌ Empty stack se pop karna (Underflow)
```javascript
// ❌ 
let val = stack.pop(); // empty stack → undefined

// ✅ Pehle check karo
if (!stack.isEmpty()) {
  let val = stack.pop();
}
```

### ❌ Stack overflow confuse karna
```javascript
// Stack Overflow = jab stack full ho jaaye (fixed size mein)
// JS arrays dynamic hain toh overflow nahi hota (memory limit tak)
// ❌ Stack Overflow aur Stack Underflow alag cheezein hain!
```

---

## 5️⃣ Interview Questions

**Q: Stack kya hai? LIFO explain karo.**
> Stack ek linear data structure hai jisme LIFO principle follow hota hai. Last element inserted pehle remove hota hai. Jaise plates ka pile.

**Q: (TCS) Stack ke real-world applications?**
> 1. Browser back button
> 2. Undo/Redo functionality
> 3. Function call stack
> 4. Expression evaluation (postfix/prefix)
> 5. Parentheses matching

**Q: Stack vs Array?**
| Feature | Stack | Array |
|---------|-------|-------|
| Access | Top only | Any index |
| Insert | Top only (push) | Any position |
| Remove | Top only (pop) | Any position |
| Principle | LIFO | Random Access |

**Q: Call Stack kya hai?**
> JS engine mein har function call ek frame ke roop mein stack pe push hoti hai. Function return hone pe pop hoti hai. Agar infinite recursion ho → **Stack Overflow**.

---

## 6️⃣ Practice Problems
1. **Reverse a string** using Stack
2. **Reverse an array** using Stack
3. Implement **two stacks** in one array
4. **Min Stack** — O(1) mein minimum element return karo
5. Design stack that supports **getMiddle()** in O(1)

---

## 7️⃣ MCQs

**Q1:** Stack ka principle kya hai?
- (A) FIFO  (B) LIFO ✅  (C) Random  (D) Priority

**Q2:** push() ka TC?
- (A) O(n)  (B) O(log n)  (C) O(1) ✅  (D) O(n²)

**Q3:** Stack underflow kab hota hai?
- (A) Stack full  (B) Stack empty se pop ✅  (C) Push karne pe  (D) Peek karne pe

**Q4:** Browser back button kaunsa DS use karta hai?
- (A) Queue  (B) Stack ✅  (C) Array  (D) Tree

**Q5:** Stack mein 5 elements hain, 3rd element access karna hai, min operations?
- (A) 1  (B) 2  (C) 3 ✅ (2 pop + peek)  (D) 5

---

## 8️⃣ Quick Revision
```
✅ Stack = LIFO — Last In, First Out
✅ Operations: push, pop, peek, isEmpty — sab O(1)
✅ JS mein array hi stack ki tarah kaam karta hai
✅ Real use: Undo, Back button, Function calls, Recursion
✅ Underflow = empty stack se pop
✅ Call Stack = JS engine ka function tracking mechanism
```

> ⏭️ **Next:** [02_stack_problems.md](02_stack_problems.md) — Stack ke classic problems solve karo!
