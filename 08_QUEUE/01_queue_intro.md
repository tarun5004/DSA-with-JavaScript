# 📌 Queue — Introduction

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Queue** = **Line mein khade hona!** Pehle aaye, pehle jaaye.

**FIFO — First In, First Out**

Real life examples:
- **Ticket counter** — pehle aaye pehle ticket mile
- **Printer** — pehle bheja document pehle print hoga
- **WhatsApp messages** — order mein aate hain

**Operations:**
| Operation | Meaning | TC |
|-----------|---------|-----|
| enqueue(x) | Queue ke end mein daalo | O(1) |
| dequeue() | Front se nikalo | O(1)* |
| front/peek() | Front element dekho | O(1) |
| isEmpty() | Khali hai? | O(1) |

*Array mein dequeue O(n) hai kyunki shift karna padta hai. Linked List mein O(1).

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **BFS** (Breadth-First Search) Queue se hota hai — Tree & Graph mein zaroori!
- **TCS/Infosys:** Stack vs Queue — classic comparison
- Circular Queue, Priority Queue — advanced variations
- OS mein **Process Scheduling** Queue use karta hai

---

## 3️⃣ JavaScript Syntax & Example

### Array-based Queue
```javascript
class Queue {
  constructor() {
    this.items = [];
  }
  
  enqueue(element) {
    this.items.push(element);
  }
  
  dequeue() {
    if (this.isEmpty()) return "Queue Underflow";
    return this.items.shift();  // O(n) — shift karna padta hai
  }
  
  front() {
    if (this.isEmpty()) return "Queue is empty";
    return this.items[0];
  }
  
  isEmpty() {
    return this.items.length === 0;
  }
  
  size() {
    return this.items.length;
  }
  
  print() {
    console.log(this.items.join(" ← "));
  }
}

let q = new Queue();
q.enqueue(10);
q.enqueue(20);
q.enqueue(30);
q.print();             // 10 ← 20 ← 30
console.log(q.front()); // 10
console.log(q.dequeue()); // 10
q.print();             // 20 ← 30
```

### Optimized Queue (Object-based, O(1) dequeue)
```javascript
class OptimizedQueue {
  constructor() {
    this.items = {};
    this.head = 0;
    this.tail = 0;
  }
  
  enqueue(element) {
    this.items[this.tail] = element;
    this.tail++;
  }
  
  dequeue() {
    if (this.isEmpty()) return "Queue Underflow";
    let item = this.items[this.head];
    delete this.items[this.head];
    this.head++;
    return item;
  }
  
  front() {
    return this.items[this.head];
  }
  
  isEmpty() {
    return this.tail === this.head;
  }
  
  size() {
    return this.tail - this.head;
  }
}

let oq = new OptimizedQueue();
oq.enqueue("A");
oq.enqueue("B");
oq.enqueue("C");
console.log(oq.dequeue()); // "A" — O(1)!
console.log(oq.front());   // "B"
```

**Dry Run:**
```
enqueue(10): [10]           ← front = 10
enqueue(20): [10, 20]       ← front = 10
enqueue(30): [10, 20, 30]   ← front = 10
dequeue():   10 removed     [20, 30] ← front = 20
dequeue():   20 removed     [30]     ← front = 30
```

---

### Circular Queue
```javascript
class CircularQueue {
  constructor(capacity) {
    this.items = new Array(capacity);
    this.capacity = capacity;
    this.front = -1;
    this.rear = -1;
    this.count = 0;
  }
  
  enqueue(element) {
    if (this.isFull()) return "Queue is Full";
    if (this.isEmpty()) this.front = 0;
    this.rear = (this.rear + 1) % this.capacity;
    this.items[this.rear] = element;
    this.count++;
  }
  
  dequeue() {
    if (this.isEmpty()) return "Queue is Empty";
    let item = this.items[this.front];
    if (this.front === this.rear) {
      this.front = -1;
      this.rear = -1;
    } else {
      this.front = (this.front + 1) % this.capacity;
    }
    this.count--;
    return item;
  }
  
  isFull() { return this.count === this.capacity; }
  isEmpty() { return this.count === 0; }
}
```

---

## 4️⃣ Common Mistakes

### ❌ Array shift() ka TC O(1) maanna
```javascript
// ❌ arr.shift() → O(n) hai! Sab elements shift hote hain!
// ✅ Object-based queue use karo for O(1) dequeue
```

### ❌ Stack aur Queue confuse karna
```javascript
// Stack: push + pop (same end) → LIFO
// Queue: push + shift (opposite ends) → FIFO
```

---

## 5️⃣ Interview Questions

**Q: (TCS) Stack vs Queue?**
| Feature | Stack | Queue |
|---------|-------|-------|
| Principle | LIFO | FIFO |
| Insert | push (top) | enqueue (rear) |
| Remove | pop (top) | dequeue (front) |
| Example | Undo, Back | Printer, BFS |
| Ends used | One end | Two ends |

**Q: Circular Queue kyun use karte hain?**
> Normal queue mein dequeue ke baad front space waste hota hai. Circular queue mein rear wrap around karke peeche ki jagah use karta hai. Memory efficient!

**Q: (Infosys) Queue kahan use hota hai?**
> 1. BFS traversal
> 2. Printer queue
> 3. CPU scheduling (Round Robin)
> 4. Message queues (RabbitMQ, etc.)

---

## 6️⃣ Practice Problems
1. **Implement Queue using two Stacks** ⭐
2. **Implement Stack using two Queues**
3. **Generate Binary Numbers** 1 to n using Queue
4. **First non-repeating character** in a stream

---

## 7️⃣ MCQs

**Q1:** Queue ka principle?
- (A) LIFO  (B) FIFO ✅  (C) Random  (D) Priority

**Q2:** Array-based dequeue ka TC?
- (A) O(1)  (B) O(n) ✅  (C) O(log n)  (D) O(n²)

**Q3:** BFS kaunsa DS use karta hai?
- (A) Stack  (B) Queue ✅  (C) Array  (D) Tree

**Q4:** Circular Queue ka faayda?
- (A) Faster  (B) No space waste ✅  (C) Simpler  (D) Smaller

**Q5:** Queue mein insert kahan hota hai?
- (A) Front  (B) Middle  (C) Rear ✅  (D) Anywhere

---

## 8️⃣ Quick Revision
```
✅ Queue = FIFO — First In, First Out
✅ enqueue (rear) + dequeue (front)
✅ Array shift() → O(n), Object-based → O(1)
✅ Circular Queue → no space waste
✅ Use cases: BFS, Printer, CPU Scheduling
✅ Stack = LIFO, Queue = FIFO — confuse mat hona!
```

> ⏭️ **Next:** [02_queue_problems.md](02_queue_problems.md) — Queue ke problems solve karo!
