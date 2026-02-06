# 📌 Linked List Operations & Problems

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

Linked List ke advanced operations aur classic interview problems — ye sab companies mein poochhe jaate hain. **Reverse, Cycle detect, Middle find** — ye teen sabse important hain!

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **Reverse Linked List** — #1 most asked LL problem! Har interview mein!
- **Detect Cycle** (Floyd's Algorithm) — medium level, impressive answer
- **Find Middle** — one-pass approach dikhao, interviewer khush
- Two Pointer technique LL mein bohot use hoti hai

---

## 3️⃣ JavaScript Syntax & Example

### Problem 1: Reverse a Linked List ⭐⭐⭐
**Sabse important! TCS/Genpact/Infosys sab mein poocha jaata hai.**
```javascript
class Node {
  constructor(data) {
    this.data = data;
    this.next = null;
  }
}

function reverseList(head) {
  let prev = null;
  let current = head;
  
  while (current !== null) {
    let nextTemp = current.next;  // next save karo
    current.next = prev;          // direction ulti karo
    prev = current;               // prev aage badhao
    current = nextTemp;            // current aage badhao
  }
  
  return prev; // prev is new head
}
```

**Dry Run: 1 → 2 → 3 → null**
| Step | prev | current | nextTemp | Action |
|------|------|---------|----------|--------|
| 1 | null | 1 | 2 | 1→null |
| 2 | 1 | 2 | 3 | 2→1 |
| 3 | 2 | 3 | null | 3→2 |
| End | 3 | null | — | 3→2→1→null ✅ |

**TC: O(n), SC: O(1)**

---

### Problem 2: Find Middle Element (One Pass) ⭐⭐⭐
**Slow-Fast Pointer Technique (Tortoise & Hare)**
```javascript
function findMiddle(head) {
  let slow = head;
  let fast = head;
  
  while (fast !== null && fast.next !== null) {
    slow = slow.next;        // 1 step
    fast = fast.next.next;   // 2 steps
  }
  
  return slow.data; // slow is at middle!
}
```

**Dry Run: 1 → 2 → 3 → 4 → 5**
| Step | slow | fast |
|------|------|------|
| Start | 1 | 1 |
| 1 | 2 | 3 |
| 2 | 3 | 5 |
| 3 | — | fast.next = null, STOP |

Middle = 3 ✅

**TC: O(n), SC: O(1)** — sirf 1 pass!

---

### Problem 3: Detect Cycle (Floyd's Algorithm) ⭐⭐⭐
```javascript
function hasCycle(head) {
  let slow = head;
  let fast = head;
  
  while (fast !== null && fast.next !== null) {
    slow = slow.next;
    fast = fast.next.next;
    
    if (slow === fast) return true; // Cycle hai!
  }
  
  return false; // No cycle
}
```

**Logic:** Slow 1 step, Fast 2 steps. Agar cycle hai toh dono zaroor milenge (jaise circular track pe race). Nahi hai toh fast null pe pahunch jaayega.

---

### Problem 4: Find Cycle Starting Point
```javascript
function cycleStart(head) {
  let slow = head, fast = head;
  
  // Step 1: Detect cycle
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) break;
  }
  
  if (!fast || !fast.next) return null; // No cycle
  
  // Step 2: Find starting point
  slow = head;
  while (slow !== fast) {
    slow = slow.next;
    fast = fast.next; // dono 1-1 step
  }
  
  return slow; // Cycle start node
}
```

---

### Problem 5: Merge Two Sorted Lists
```javascript
function mergeSorted(l1, l2) {
  let dummy = new Node(0);
  let current = dummy;
  
  while (l1 && l2) {
    if (l1.data <= l2.data) {
      current.next = l1;
      l1 = l1.next;
    } else {
      current.next = l2;
      l2 = l2.next;
    }
    current = current.next;
  }
  
  // Remaining nodes
  current.next = l1 || l2;
  
  return dummy.next;
}
```

**TC: O(n + m), SC: O(1)**

---

### Problem 6: Remove Nth Node from End
```javascript
function removeNthFromEnd(head, n) {
  let dummy = new Node(0);
  dummy.next = head;
  let fast = dummy, slow = dummy;
  
  // Fast ko n+1 steps aage bhejo
  for (let i = 0; i <= n; i++) {
    fast = fast.next;
  }
  
  // Ab dono saath chalo
  while (fast !== null) {
    slow = slow.next;
    fast = fast.next;
  }
  
  slow.next = slow.next.next; // Delete
  return dummy.next;
}
```

---

## 4️⃣ Common Mistakes

### ❌ Reverse mein nextTemp save karna bhoolna
```javascript
// ❌ current.next = prev → ab original next lost!
// ✅ PEHLE nextTemp = current.next save karo!
```

### ❌ Fast pointer mein null check bhoolna
```javascript
// ❌ fast.next.next → agar fast.next null hai toh crash!
// ✅ while (fast !== null && fast.next !== null)
```

---

## 5️⃣ Interview Questions

**Q: (TCS) Linked List reverse karo iteratively.**
> 3 pointers: prev, current, nextTemp. Har step mein direction ulti karo. TC: O(n), SC: O(1).

**Q: (Genpact) Middle element kaise find karoge ek pass mein?**
> Slow-Fast pointer technique. Slow 1 step, Fast 2 steps. Jab fast end pe, slow middle pe.

**Q: (Infosys) Cycle detect kaise karte hain?**
> Floyd's Algorithm — Tortoise & Hare. Slow 1 step, Fast 2 steps. Milte hain toh cycle hai.

**Q: Reverse karne ka recursive approach?**
```javascript
function reverseRecursive(head) {
  if (!head || !head.next) return head;
  let newHead = reverseRecursive(head.next);
  head.next.next = head;
  head.next = null;
  return newHead;
}
```

---

## 6️⃣ Practice Problems
1. Check if Linked List is **Palindrome**
2. **Intersection point** of two linked lists
3. **Remove duplicates** from sorted list
4. **Add two numbers** represented as linked lists
5. **Flatten a multilevel** doubly linked list
6. **Sort a linked list** using Merge Sort

---

## 7️⃣ MCQs

**Q1:** Linked List reverse karne ka TC?
- (A) O(n²)  (B) O(n) ✅  (C) O(log n)  (D) O(1)

**Q2:** Floyd's Cycle Detection mein fast pointer kitne steps chalta?
- (A) 1  (B) 2 ✅  (C) 3  (D) n

**Q3:** Middle find karne mein kitne passes lagenge (slow-fast)?
- (A) 2  (B) 1 ✅  (C) 3  (D) n

**Q4:** Merge two sorted lists ka TC?
- (A) O(n × m)  (B) O(n + m) ✅  (C) O(n log n)  (D) O(n²)

**Q5:** Reverse mein kitne extra pointers chahiye?
- (A) 1  (B) 2  (C) 3 ✅ (prev, current, nextTemp)  (D) 4

---

## 8️⃣ Quick Revision
```
✅ Reverse: prev=null, current=head, save nextTemp, flip, move forward
✅ Middle: slow(1 step) + fast(2 steps), jab fast end pe → slow = middle
✅ Cycle: Floyd's — slow & fast milte hain → cycle hai
✅ Cycle Start: meeting point ke baad, head se slow, meeting se fast, 1-1 step
✅ Merge Sorted: dummy node, compare & link, remaining attach
✅ Remove Nth from End: fast ko n steps aage, phir dono saath
✅ Two Pointer technique LL mein bohot powerful hai!
```

> ⏭️ **Next:** [../10_TREES/01_tree_intro.md](../10_TREES/01_tree_intro.md) — Trees seekho!
