# 📌 Linked List — Introduction

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Linked List** = **Train ke dbbe!** 🚂 Har dabba (node) mein data hai aur **next dabbe ka address** hai.

Array mein sab continuous memory mein hota hai. Linked List mein nodes **kaheen bhi** memory mein ho sakte hain — sirf pointer/reference se connected hain!

**Node Structure:**
```
[Data | Next] → [Data | Next] → [Data | null]
  Head                              Tail
```

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **Har interview mein poocha jaata hai!** — TCS, Genpact, Infosys, Rubico
- Dynamic size — no fixed capacity
- Insertions/Deletions O(1) if position pata hai
- **Array vs Linked List** — classic comparison question

---

## 3️⃣ JavaScript Syntax & Example

### Node Class
```javascript
class Node {
  constructor(data) {
    this.data = data;
    this.next = null;
  }
}
```

### Linked List Class — Complete Implementation
```javascript
class LinkedList {
  constructor() {
    this.head = null;
    this.size = 0;
  }
  
  // =================== INSERT ===================
  
  // Insert at beginning — O(1)
  insertAtHead(data) {
    let newNode = new Node(data);
    newNode.next = this.head;
    this.head = newNode;
    this.size++;
  }
  
  // Insert at end — O(n)
  insertAtTail(data) {
    let newNode = new Node(data);
    if (!this.head) {
      this.head = newNode;
    } else {
      let current = this.head;
      while (current.next) {
        current = current.next;
      }
      current.next = newNode;
    }
    this.size++;
  }
  
  // Insert at position — O(n)
  insertAt(data, position) {
    if (position < 0 || position > this.size) return "Invalid position";
    if (position === 0) return this.insertAtHead(data);
    
    let newNode = new Node(data);
    let current = this.head;
    for (let i = 0; i < position - 1; i++) {
      current = current.next;
    }
    newNode.next = current.next;
    current.next = newNode;
    this.size++;
  }
  
  // =================== DELETE ===================
  
  // Delete from head — O(1)
  deleteHead() {
    if (!this.head) return "List is empty";
    let data = this.head.data;
    this.head = this.head.next;
    this.size--;
    return data;
  }
  
  // Delete by value — O(n)
  deleteByValue(data) {
    if (!this.head) return "List is empty";
    
    if (this.head.data === data) {
      this.head = this.head.next;
      this.size--;
      return;
    }
    
    let current = this.head;
    while (current.next && current.next.data !== data) {
      current = current.next;
    }
    
    if (current.next) {
      current.next = current.next.next;
      this.size--;
    }
  }
  
  // =================== SEARCH ===================
  
  search(data) {
    let current = this.head;
    let index = 0;
    while (current) {
      if (current.data === data) return index;
      current = current.next;
      index++;
    }
    return -1;
  }
  
  // =================== DISPLAY ===================
  
  print() {
    let current = this.head;
    let result = "";
    while (current) {
      result += current.data + " → ";
      current = current.next;
    }
    console.log(result + "null");
  }
}

// Usage
let ll = new LinkedList();
ll.insertAtTail(10);
ll.insertAtTail(20);
ll.insertAtTail(30);
ll.insertAtHead(5);
ll.print(); // 5 → 10 → 20 → 30 → null

ll.deleteByValue(20);
ll.print(); // 5 → 10 → 30 → null

console.log(ll.search(10)); // 1
console.log(ll.search(99)); // -1
```

**Complexity Summary:**
| Operation | TC |
|-----------|-----|
| Insert at Head | O(1) |
| Insert at Tail | O(n) — O(1) with tail pointer |
| Insert at Position | O(n) |
| Delete Head | O(1) |
| Delete by Value | O(n) |
| Search | O(n) |
| Access by Index | O(n) |

---

## 4️⃣ Common Mistakes

### ❌ null check bhoolna
```javascript
// ❌ current.next access karna bina null check
while (current.next) { // ✅ check karo pehle!
  current = current.next;
}
```

### ❌ Pointer update wrong order mein
```javascript
// ❌ GALAT ORDER: newNode ka next set karne se pehle current change kar diya
current.next = newNode;      // ❌ Link broken!
newNode.next = current.next; // ❌ Wrong — current.next already newNode

// ✅ SAHI ORDER:
newNode.next = current.next; // ✅ Pehle naya node link karo
current.next = newNode;      // ✅ Phir purana node update karo
```

---

## 5️⃣ Interview Questions

**Q: (TCS) Array vs Linked List?**
| Feature | Array | Linked List |
|---------|-------|-------------|
| Memory | Contiguous | Scattered |
| Size | Fixed (usually) | Dynamic |
| Access | O(1) random | O(n) sequential |
| Insert/Delete | O(n) shift | O(1) if position known |
| Cache | Friendly ✅ | Not friendly ❌ |
| Extra Space | No | Yes (pointers) |

**Q: Types of Linked List?**
> 1. **Singly** — each node → next
> 2. **Doubly** — each node → next + prev
> 3. **Circular** — last node → head

**Q: (Genpact) Linked List kab use karein?**
> Jab frequent insertions/deletions hain aur size pata nahi hai. Jab random access zaroori nahi hai.

---

## 6️⃣ Practice Problems
1. **Print Linked List** in reverse
2. Find **middle element** in one pass
3. Check if linked list is a **palindrome**
4. **Merge two sorted** linked lists
5. **Remove duplicates** from sorted linked list

---

## 7️⃣ MCQs

**Q1:** Singly Linked List ke node mein kya hota hai?
- (A) Only data  (B) Data + next pointer ✅  (C) Data + prev + next  (D) Only pointer

**Q2:** Head se insert karna ka TC?
- (A) O(n)  (B) O(1) ✅  (C) O(log n)  (D) O(n²)

**Q3:** Linked List mein random access ka TC?
- (A) O(1)  (B) O(n) ✅  (C) O(log n)  (D) O(n²)

**Q4:** Array over Linked List kab better hai?
- (A) Frequent insert/delete  (B) Random access needed ✅  (C) Dynamic size  (D) Memory limited

**Q5:** Circular Linked List mein last node kahan point karta hai?
- (A) null  (B) Head ✅  (C) Tail  (D) Middle

---

## 8️⃣ Quick Revision
```
✅ Linked List = nodes connected via pointers
✅ Node = { data, next }
✅ Insert at Head: O(1), Search: O(n)
✅ Array = random access O(1), LL = sequential O(n)
✅ Types: Singly, Doubly, Circular
✅ Pointer update ORDER matters — pehle naya link, phir purana update
✅ Dynamic size — no fixed capacity needed
```

> ⏭️ **Next:** [02_ll_operations.md](02_ll_operations.md) — Linked List ke advanced operations!
