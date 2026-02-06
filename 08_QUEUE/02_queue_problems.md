# 📌 Queue Problems

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

Queue ke important problems — ye interviews mein baar baar aate hain! Stack ke saath combine karke bhi problems aate hain.

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **Queue using 2 Stacks** — #1 asked Queue design problem
- **Generate Binary Numbers** — creative Queue usage
- Queue + BFS pattern — Trees & Graphs mein zaroori basis

---

## 3️⃣ JavaScript Syntax & Example

### Problem 1: Queue Using Two Stacks ⭐⭐⭐
**Top interview question — Genpact, TCS sab mein aata hai!**
```javascript
class QueueUsingStacks {
  constructor() {
    this.stack1 = []; // For enqueue
    this.stack2 = []; // For dequeue
  }
  
  enqueue(val) {
    this.stack1.push(val);
  }
  
  dequeue() {
    // stack2 empty hai toh stack1 se transfer karo
    if (this.stack2.length === 0) {
      while (this.stack1.length > 0) {
        this.stack2.push(this.stack1.pop());
      }
    }
    
    if (this.stack2.length === 0) return "Queue Empty";
    return this.stack2.pop();
  }
  
  front() {
    if (this.stack2.length === 0) {
      while (this.stack1.length > 0) {
        this.stack2.push(this.stack1.pop());
      }
    }
    return this.stack2[this.stack2.length - 1];
  }
}

let q = new QueueUsingStacks();
q.enqueue(1);
q.enqueue(2);
q.enqueue(3);
console.log(q.dequeue()); // 1 ← FIFO!
console.log(q.dequeue()); // 2
q.enqueue(4);
console.log(q.dequeue()); // 3
```

**Dry Run:**
```
enqueue(1): stack1=[1], stack2=[]
enqueue(2): stack1=[1,2], stack2=[]
enqueue(3): stack1=[1,2,3], stack2=[]
dequeue():  transfer → stack1=[], stack2=[3,2,1]
            pop stack2 → 1 ✅ FIFO!
dequeue():  stack2=[3,2], pop → 2 ✅
```

**Amortized TC: O(1) per operation!**

---

### Problem 2: Generate Binary Numbers 1 to N
```javascript
function generateBinary(n) {
  let queue = [];
  let result = [];
  
  queue.push("1");
  
  for (let i = 0; i < n; i++) {
    let front = queue.shift();
    result.push(front);
    
    queue.push(front + "0");
    queue.push(front + "1");
  }
  
  return result;
}

console.log(generateBinary(5));
// ["1", "10", "11", "100", "101"]
```

**Dry Run (n=5):**
| Step | Dequeue | Enqueue | Queue | Result |
|------|---------|---------|-------|--------|
| 1 | "1" | "10","11" | ["10","11"] | ["1"] |
| 2 | "10" | "100","101" | ["11","100","101"] | ["1","10"] |
| 3 | "11" | "110","111" | ["100","101","110","111"] | ["1","10","11"] |
| 4 | "100" | — | ["101","110","111"] | ["1","10","11","100"] |
| 5 | "101" | — | ["110","111"] | ["1","10","11","100","101"] |

---

### Problem 3: First Non-Repeating Character in Stream
```javascript
function firstNonRepeating(stream) {
  let queue = [];
  let count = {};
  let result = [];
  
  for (let char of stream) {
    count[char] = (count[char] || 0) + 1;
    queue.push(char);
    
    // Front se repeating characters hata do
    while (queue.length > 0 && count[queue[0]] > 1) {
      queue.shift();
    }
    
    result.push(queue.length > 0 ? queue[0] : '#');
  }
  
  return result;
}

console.log(firstNonRepeating("aabcbd"));
// ['a', '#', 'b', 'b', 'c', 'd']
```

---

### Problem 4: Reverse First K Elements of Queue
```javascript
function reverseK(queue, k) {
  let stack = [];
  
  // Step 1: Pehle k elements stack mein daalo
  for (let i = 0; i < k; i++) {
    stack.push(queue.shift());
  }
  
  // Step 2: Stack se queue mein wapas (reversed)
  while (stack.length > 0) {
    queue.push(stack.pop());
  }
  
  // Step 3: Remaining elements aage se peeche shift karo
  for (let i = 0; i < queue.length - k; i++) {
    queue.push(queue.shift());
  }
  
  return queue;
}

console.log(reverseK([1, 2, 3, 4, 5], 3));
// [3, 2, 1, 4, 5]
```

---

## 4️⃣ Common Mistakes

### ❌ Queue using 2 Stacks mein har dequeue pe transfer karna
```javascript
// ❌ Har baar stack1 → stack2 transfer = O(n) har baar
// ✅ Sirf jab stack2 EMPTY ho tab transfer karo = Amortized O(1)
```

### ❌ Binary number generation mein string concatenation bhoolna
```javascript
// ❌ front + 0 → number addition ho jaayegi
// ✅ front + "0" → string concatenation (quotes zaruri! )
```

---

## 5️⃣ Interview Questions

**Q: (Genpact) Queue using 2 Stacks ka TC?**
> Amortized O(1) per operation. Har element sirf 2 baar move hota hai — stack1 se stack2 mein. N operations mein total 2N moves = O(1) per operation.

**Q: Generate Binary Numbers ka approach?**
> Queue use karo. "1" se start, har number ke liye +0 aur +1 karke queue mein daalo.

**Q: (TCS) Queue kab use karein?**
> Jab FIFO chahiye — BFS, scheduling, stream processing, buffer management.

---

## 6️⃣ Practice Problems
1. **Interleave** first half with second half of queue
2. **Implement Deque** (Double-ended Queue)
3. **Sliding Window Maximum** using Deque
4. **Circular Tour** (Petrol Pump problem)
5. **LRU Cache** using Queue + HashMap

---

## 7️⃣ MCQs

**Q1:** Queue using 2 Stacks ka amortized TC per operation?
- (A) O(n)  (B) O(1) ✅  (C) O(log n)  (D) O(n²)

**Q2:** Binary numbers generate karne mein kaunsa DS best hai?
- (A) Stack  (B) Queue ✅  (C) Array  (D) Linked List

**Q3:** Deque mein kahan se insert/delete hota hai?
- (A) Front only  (B) Rear only  (C) Both ends ✅  (D) Middle

**Q4:** First non-repeating character mein kitne DS use hue?
- (A) 1  (B) 2 ✅ (Queue + HashMap)  (C) 3  (D) 0

**Q5:** Queue mein 5 elements hain, first 3 reverse karne ke liye kaunsa DS chahiye?
- (A) Another Queue  (B) Stack ✅  (C) Array  (D) Tree

---

## 8️⃣ Quick Revision
```
✅ Queue using 2 Stacks — enqueue: stack1.push, dequeue: stack2 empty → transfer
✅ Binary Numbers — "1" se shuru, +0 +1 karke queue mein add
✅ First Non-Repeating — Queue + frequency map
✅ Reverse K — Stack lagao pehle k elements pe
✅ Amortized O(1) — total operations/n = O(1) average
```

> ⏭️ **Next:** [../09_LINKED_LIST/01_ll_intro.md](../09_LINKED_LIST/01_ll_intro.md) — Linked List seekho!
