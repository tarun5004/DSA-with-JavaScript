# 📌 Tree Traversals

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Traversal** = tree ke har node ko visit karna. 4 tarike hain:

| Traversal | Order | Yaad kaise? |
|-----------|-------|-------------|
| **Inorder** | Left → Root → Right | **L**eft **N**ode **R**ight |
| **Preorder** | Root → Left → Right | **N**ode **L**eft **R**ight |
| **Postorder** | Left → Right → Root | **L**eft **R**ight **N**ode |
| **Level Order** | Level by level | BFS style |

```
        1
       / \
      2   3
     / \
    4   5
```

- **Inorder:** 4, 2, 5, 1, 3
- **Preorder:** 1, 2, 4, 5, 3
- **Postorder:** 4, 5, 2, 3, 1
- **Level Order:** 1, 2, 3, 4, 5

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **SABSE ZYADA** poochha jaane wala Tree topic!
- Inorder of BST = **sorted order** — ye ek line interview crack karti hai
- Preorder = **copy** tree, Postorder = **delete** tree
- Level order = **BFS** — Queue use hota hai!

---

## 3️⃣ JavaScript Syntax & Example

### Setup
```javascript
class TreeNode {
  constructor(data) {
    this.data = data;
    this.left = null;
    this.right = null;
  }
}

// Build tree
let root = new TreeNode(1);
root.left = new TreeNode(2);
root.right = new TreeNode(3);
root.left.left = new TreeNode(4);
root.left.right = new TreeNode(5);
```

### Inorder Traversal (Left → Root → Right)
```javascript
function inorder(root) {
  if (!root) return;
  inorder(root.left);
  process.stdout.write(root.data + " ");
  inorder(root.right);
}

// Output: 4 2 5 1 3
```

### Preorder Traversal (Root → Left → Right)
```javascript
function preorder(root) {
  if (!root) return;
  process.stdout.write(root.data + " ");
  preorder(root.left);
  preorder(root.right);
}

// Output: 1 2 4 5 3
```

### Postorder Traversal (Left → Right → Root)
```javascript
function postorder(root) {
  if (!root) return;
  postorder(root.left);
  postorder(root.right);
  process.stdout.write(root.data + " ");
}

// Output: 4 5 2 3 1
```

### Level Order Traversal (BFS) ⭐⭐⭐
```javascript
function levelOrder(root) {
  if (!root) return [];
  
  let queue = [root];
  let result = [];
  
  while (queue.length > 0) {
    let node = queue.shift();
    result.push(node.data);
    
    if (node.left) queue.push(node.left);
    if (node.right) queue.push(node.right);
  }
  
  return result;
}

console.log(levelOrder(root)); // [1, 2, 3, 4, 5]
```

### Level Order — Level by Level (2D Array)
```javascript
function levelOrderByLevel(root) {
  if (!root) return [];
  
  let queue = [root];
  let result = [];
  
  while (queue.length > 0) {
    let levelSize = queue.length;
    let currentLevel = [];
    
    for (let i = 0; i < levelSize; i++) {
      let node = queue.shift();
      currentLevel.push(node.data);
      
      if (node.left) queue.push(node.left);
      if (node.right) queue.push(node.right);
    }
    
    result.push(currentLevel);
  }
  
  return result;
}

console.log(levelOrderByLevel(root));
// [[1], [2, 3], [4, 5]]
```

**Dry Run — Level Order:**
```
Queue: [1]
  Dequeue 1, enqueue 2, 3 → result: [1]
Queue: [2, 3]
  Dequeue 2, enqueue 4, 5 → result: [1, 2]
  Dequeue 3, no children → result: [1, 2, 3]
Queue: [4, 5]
  Dequeue 4 → result: [1, 2, 3, 4]
  Dequeue 5 → result: [1, 2, 3, 4, 5]
Queue: [] → STOP ✅
```

---

### Iterative Inorder (Using Stack)
```javascript
function inorderIterative(root) {
  let stack = [];
  let current = root;
  let result = [];
  
  while (current || stack.length > 0) {
    // Go left as far as possible
    while (current) {
      stack.push(current);
      current = current.left;
    }
    
    current = stack.pop();
    result.push(current.data);
    current = current.right;
  }
  
  return result;
}
```

---

## 4️⃣ Common Mistakes

### ❌ Traversal order confuse karna
```
Yaad rakho:
IN-order    → I → beech mein Root   → L Root R
PRE-order   → PRE = pehle Root     → Root L R
POST-order  → POST = baad mein Root → L R Root
```

### ❌ Level order mein Stack use karna
```javascript
// ❌ Level order mein QUEUE chahiye, Stack nahi!
// Stack = DFS (depth), Queue = BFS (breadth/level)
```

---

## 5️⃣ Interview Questions

**Q: (TCS) Inorder traversal ka use kya hai?**
> BST ka inorder traversal **sorted order** deta hai. Verify karna ho ki tree BST hai → inorder check karo.

**Q: (Genpact) DFS vs BFS?**
| Feature | DFS (In/Pre/Post) | BFS (Level Order) |
|---------|-------------------|-------------------|
| DS used | Stack / Recursion | Queue |
| Memory | O(h) height | O(w) width |
| Use case | Path finding | Shortest path, level-wise |

**Q: Preorder se tree reconstruct ho sakta hai?**
> Akele nahi, lekin Preorder + Inorder se haan! Ya BST ke liye Preorder akele kaafi hai.

**Q: (Infosys) BFS Tree mein kaise kaam karta hai?**
> Queue mein root daalo. Dequeue karo, uske children enqueue karo. Repeat jab tak queue empty na ho.

---

## 6️⃣ Practice Problems
1. **Zigzag level order** traversal
2. **Right side view** of binary tree
3. **Left side view** of binary tree
4. **Maximum depth** of binary tree
5. Construct tree from **Inorder + Preorder**
6. **Boundary traversal** of binary tree
7. **Vertical order** traversal

---

## 7️⃣ MCQs

**Q1:** BST ka inorder traversal kya deta hai?
- (A) Random  (B) Sorted ✅  (C) Reverse  (D) Level-wise

**Q2:** Level order traversal mein kaunsa DS use hota hai?
- (A) Stack  (B) Queue ✅  (C) Array  (D) Linked List

**Q3:** Preorder mein pehle kya visit hota hai?
- (A) Left child  (B) Right child  (C) Root ✅  (D) Leaf

**Q4:** DFS traversals ke liye kaunsa DS use hota hai?
- (A) Queue  (B) Stack/Recursion ✅  (C) Heap  (D) Array

**Q5:** Tree: {1, 2, 3, 4, 5} ka postorder?
- (A) 1,2,4,5,3  (B) 4,5,2,3,1 ✅  (C) 4,2,5,1,3  (D) 1,2,3,4,5

---

## 8️⃣ Quick Revision
```
✅ Inorder: L-Root-R → BST mein sorted order
✅ Preorder: Root-L-R → tree copy/serialize
✅ Postorder: L-R-Root → tree delete
✅ Level Order: Queue-based BFS
✅ DFS uses Stack, BFS uses Queue
✅ All traversals: O(n) TC, O(h) or O(w) SC
✅ Trick: IN=beech, PRE=pehle, POST=baad mein (Root ki position)
```

> ⏭️ **Next:** [../11_GRAPHS/01_graph_intro.md](../11_GRAPHS/01_graph_intro.md) — Graphs seekho!
