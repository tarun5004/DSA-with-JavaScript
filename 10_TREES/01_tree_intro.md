# 📌 Trees — Introduction

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Tree** = **family tree** jaise! Ek root (grandparent) hai, uske children hain, unke children hain. **Hierarchical structure!**

```
        1          ← Root
       / \
      2   3        ← Children of 1
     / \   \
    4   5   6      ← Leaves (no children)
```

**Key Terms:**
| Term | Meaning |
|------|---------|
| **Root** | Sabse upar wala node (1) |
| **Parent** | Upar wala (2 is parent of 4,5) |
| **Child** | Neeche wala (4,5 are children of 2) |
| **Leaf** | Jiska koi child nahi (4,5,6) |
| **Height** | Root se sabse door leaf tak ka distance |
| **Depth** | Root se us node tak ka distance |
| **Subtree** | Kisi bhi node ko root maanke uska tree |

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **Binary Tree & BST** — EVERY company mein poochha jaata hai
- **Traversals** — inorder, preorder, postorder, level-order
- DOM (HTML structure) ek tree hai!
- File system ek tree hai!
- **Genpact/TCS:** BST search O(log n) vs Array O(n)

---

## 3️⃣ JavaScript Syntax & Example

### Binary Tree Node
```javascript
class TreeNode {
  constructor(data) {
    this.data = data;
    this.left = null;
    this.right = null;
  }
}
```

### Build a Tree
```javascript
let root = new TreeNode(1);
root.left = new TreeNode(2);
root.right = new TreeNode(3);
root.left.left = new TreeNode(4);
root.left.right = new TreeNode(5);
root.right.right = new TreeNode(6);

/*
        1
       / \
      2   3
     / \   \
    4   5   6
*/
```

### Binary Search Tree (BST)
**Left < Root < Right**
```javascript
class BST {
  constructor() {
    this.root = null;
  }
  
  insert(data) {
    let newNode = new TreeNode(data);
    if (!this.root) {
      this.root = newNode;
      return;
    }
    
    let current = this.root;
    while (true) {
      if (data < current.data) {
        if (!current.left) { current.left = newNode; return; }
        current = current.left;
      } else {
        if (!current.right) { current.right = newNode; return; }
        current = current.right;
      }
    }
  }
  
  search(data) {
    let current = this.root;
    while (current) {
      if (data === current.data) return true;
      if (data < current.data) current = current.left;
      else current = current.right;
    }
    return false;
  }
}

let bst = new BST();
bst.insert(50);
bst.insert(30);
bst.insert(70);
bst.insert(20);
bst.insert(40);
bst.insert(60);
bst.insert(80);

/*
        50
       /  \
      30   70
     / \   / \
    20 40 60 80
*/

console.log(bst.search(40)); // true
console.log(bst.search(55)); // false
```

**BST Operations:**
| Operation | Average TC | Worst TC (skewed) |
|-----------|-----------|-------------------|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

---

### Height of Tree
```javascript
function height(root) {
  if (!root) return -1; // -1 for edges, 0 for nodes
  
  let leftHeight = height(root.left);
  let rightHeight = height(root.right);
  
  return Math.max(leftHeight, rightHeight) + 1;
}

console.log(height(root)); // 2
```

### Count Nodes
```javascript
function countNodes(root) {
  if (!root) return 0;
  return 1 + countNodes(root.left) + countNodes(root.right);
}
```

---

## 4️⃣ Common Mistakes

### ❌ BST aur Binary Tree confuse karna
```javascript
// Binary Tree: Koi bhi arrangement, koi rule nahi
// BST: LEFT < ROOT < RIGHT — strict rule!
```

### ❌ null base case bhoolna recursion mein
```javascript
// ❌ function fn(root) { return root.left... } — null pe crash!
// ✅ function fn(root) { if (!root) return ...; }
```

---

## 5️⃣ Interview Questions

**Q: (TCS) Binary Tree vs BST?**
| Feature | Binary Tree | BST |
|---------|-------------|-----|
| Rule | Max 2 children | Left < Root < Right |
| Search | O(n) | O(log n) average |
| Sorted order | ❌ | ✅ (inorder = sorted) |

**Q: BST ka worst case kab aata hai?**
> Jab tree **skewed** ho (sab ek taraf) — basically linked list ban jaata hai. Solution: **Balanced BST** (AVL, Red-Black).

**Q: (Genpact) Tree kahan use hota hai real life mein?**
> 1. File system (folders/files)
> 2. HTML DOM
> 3. Database indexing (B-Tree)
> 4. Autocomplete (Trie)
> 5. Decision trees (ML)

---

## 6️⃣ Practice Problems
1. Find **maximum** element in Binary Tree
2. Check if tree is **BST** or not
3. Find **Lowest Common Ancestor (LCA)**
4. **Mirror/Invert** a binary tree
5. Check if two trees are **identical**

---

## 7️⃣ MCQs

**Q1:** BST mein inorder traversal kya deta hai?
- (A) Random order  (B) Sorted order ✅  (C) Reverse order  (D) Level order

**Q2:** BST search ka average TC?
- (A) O(n)  (B) O(log n) ✅  (C) O(n²)  (D) O(1)

**Q3:** Leaf node kya hai?
- (A) Root  (B) Jiska koi child nahi ✅  (C) Jiska ek child  (D) Middle

**Q4:** Binary Tree mein max children per node?
- (A) 1  (B) 2 ✅  (C) 3  (D) Unlimited

**Q5:** Complete Binary Tree mein n=7 nodes toh height?
- (A) 7  (B) 3  (C) 2 ✅ (log₂(7) ≈ 2)  (D) 1

---

## 8️⃣ Quick Revision
```
✅ Tree = Hierarchical, non-linear data structure
✅ Binary Tree = max 2 children per node
✅ BST = Left < Root < Right
✅ BST Search/Insert: O(log n) average, O(n) worst
✅ Height = max(leftH, rightH) + 1
✅ Leaf = no children, Root = top node
✅ Inorder of BST = sorted order!
```

> ⏭️ **Next:** [02_tree_traversals.md](02_tree_traversals.md) — Tree Traversals seekho!
