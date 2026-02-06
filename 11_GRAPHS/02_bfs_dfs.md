# 📌 BFS & DFS — Graph Traversals

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**BFS (Breadth-First Search)** = **Level by level** explore karo. Pehle sab neighbors, phir unke neighbors.
→ **Queue** use hota hai.

**DFS (Depth-First Search)** = **Depth mein jao**, jitna ho sake deep jao, phir wapas aao.
→ **Stack / Recursion** use hota hai.

**Analogy:**
- **BFS** = Paani phailna — har direction mein ek saath
- **DFS** = Maze mein chalna — ek raaste pe pura jao, dead end aayein toh wapas

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **BFS** = Shortest path (unweighted)
- **DFS** = Cycle detection, connected components
- **Har graph/tree problem** inhi pe based hai
- **TCS/Infosys:** "BFS vs DFS explain karo" — guaranteed question!

---

## 3️⃣ JavaScript Syntax & Example

### Graph Setup
```javascript
class Graph {
  constructor() {
    this.adjacencyList = {};
  }
  
  addVertex(v) {
    if (!this.adjacencyList[v]) this.adjacencyList[v] = [];
  }
  
  addEdge(v1, v2) {
    this.adjacencyList[v1].push(v2);
    this.adjacencyList[v2].push(v1);
  }
}

let g = new Graph();
["A", "B", "C", "D", "E", "F"].forEach(v => g.addVertex(v));
g.addEdge("A", "B");
g.addEdge("A", "C");
g.addEdge("B", "D");
g.addEdge("C", "E");
g.addEdge("D", "E");
g.addEdge("D", "F");

/*
    A --- B
    |     |
    C     D --- F
     \   /
      E
*/
```

### BFS — Breadth-First Search ⭐⭐⭐
```javascript
function bfs(graph, start) {
  let visited = new Set();
  let queue = [start];
  let result = [];
  
  visited.add(start);
  
  while (queue.length > 0) {
    let vertex = queue.shift();
    result.push(vertex);
    
    for (let neighbor of graph.adjacencyList[vertex]) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        queue.push(neighbor);
      }
    }
  }
  
  return result;
}

console.log(bfs(g, "A"));
// ["A", "B", "C", "D", "E", "F"]
```

**Dry Run — BFS starting from A:**
| Step | Queue | Visited | Process | Add to Queue |
|------|-------|---------|---------|-------------|
| 1 | [A] | {A} | A | B, C |
| 2 | [B, C] | {A,B,C} | B | D |
| 3 | [C, D] | {A,B,C,D} | C | E |
| 4 | [D, E] | {A,B,C,D,E} | D | F |
| 5 | [E, F] | {A,B,C,D,E,F} | E | — |
| 6 | [F] | {A,B,C,D,E,F} | F | — |

**Result: A, B, C, D, E, F** ✅

---

### DFS — Depth-First Search ⭐⭐⭐

#### Recursive DFS
```javascript
function dfs(graph, start, visited = new Set()) {
  visited.add(start);
  let result = [start];
  
  for (let neighbor of graph.adjacencyList[start]) {
    if (!visited.has(neighbor)) {
      result = result.concat(dfs(graph, neighbor, visited));
    }
  }
  
  return result;
}

console.log(dfs(g, "A"));
// ["A", "B", "D", "E", "C", "F"]
```

#### Iterative DFS (Stack)
```javascript
function dfsIterative(graph, start) {
  let visited = new Set();
  let stack = [start];
  let result = [];
  
  while (stack.length > 0) {
    let vertex = stack.pop();
    
    if (!visited.has(vertex)) {
      visited.add(vertex);
      result.push(vertex);
      
      // Reverse order mein push karo (taki pehla neighbor pehle process ho)
      let neighbors = graph.adjacencyList[vertex];
      for (let i = neighbors.length - 1; i >= 0; i--) {
        if (!visited.has(neighbors[i])) {
          stack.push(neighbors[i]);
        }
      }
    }
  }
  
  return result;
}
```

**Dry Run — DFS (recursive) starting from A:**
```
dfs(A)
  → visit A
  → neighbor B → dfs(B)
    → visit B
    → neighbor D → dfs(D)
      → visit D
      → neighbor E → dfs(E)
        → visit E
        → neighbor C → dfs(C)
          → visit C → no unvisited
        ← return
      → neighbor F → dfs(F)
        → visit F → no unvisited
      ← return
    ← return
  ← return

DFS Order: A → B → D → E → C → F
```

---

### BFS for Shortest Path (Unweighted)
```javascript
function shortestPath(graph, start, end) {
  let visited = new Set([start]);
  let queue = [[start, [start]]]; // [vertex, path]
  
  while (queue.length > 0) {
    let [vertex, path] = queue.shift();
    
    if (vertex === end) return path;
    
    for (let neighbor of graph.adjacencyList[vertex]) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        queue.push([neighbor, [...path, neighbor]]);
      }
    }
  }
  
  return null; // No path
}

console.log(shortestPath(g, "A", "F"));
// ["A", "B", "D", "F"]
```

---

## 4️⃣ Common Mistakes

### ❌ Visited check bhoolna
```javascript
// ❌ Bina visited ke cycle mein INFINITE LOOP!
// ✅ HAMESHA visited.add() karo PEHLE ya check karo
```

### ❌ BFS mein Stack use karna
```javascript
// ❌ BFS = Queue (FIFO)
// ❌ DFS = Stack (LIFO)
// Confuse mat karo!
```

---

## 5️⃣ Interview Questions

**Q: (TCS) BFS vs DFS?**
| Feature | BFS | DFS |
|---------|-----|-----|
| DS | Queue | Stack/Recursion |
| Order | Level by level | Depth first |
| Shortest Path | ✅ Yes (unweighted) | ❌ No |
| Space | O(V) — width | O(V) — height |
| Cycle Detect | ✅ Yes | ✅ Yes |
| Use case | Shortest path, level | Cycle, connected, topological |

**Q: (Genpact) BFS se shortest path kaise?**
> Unweighted graph mein BFS naturally shortest path deta hai kyunki ye level by level explore karta hai. Pehla baar jab destination mile, wo shortest path hai.

**Q: TC & SC dono ka?**
> **Both BFS & DFS:** TC = O(V + E), SC = O(V)

---

## 6️⃣ Practice Problems
1. **Number of Islands** (2D grid BFS/DFS)
2. **Detect cycle** in undirected graph using DFS
3. **Connected components** count using DFS
4. **Shortest path** in unweighted graph using BFS
5. **Bipartite graph** check using BFS
6. **Clone a graph** — deep copy with DFS

---

## 7️⃣ MCQs

**Q1:** BFS kaunsa DS use karta hai?
- (A) Stack  (B) Queue ✅  (C) Array  (D) Tree

**Q2:** DFS kaunsa DS use karta hai?
- (A) Queue  (B) Stack/Recursion ✅  (C) Heap  (D) Deque

**Q3:** Shortest path (unweighted) ke liye kya use karein?
- (A) DFS  (B) BFS ✅  (C) Both  (D) Neither

**Q4:** BFS ka TC?
- (A) O(V)  (B) O(E)  (C) O(V + E) ✅  (D) O(V × E)

**Q5:** Cycle detection ke liye kya use karein?
- (A) Only BFS  (B) Only DFS  (C) Both can work ✅  (D) Neither

---

## 8️⃣ Quick Revision
```
✅ BFS = Queue, level by level, shortest path (unweighted)
✅ DFS = Stack/Recursion, depth first, backtrack
✅ DONO ka TC: O(V + E), SC: O(V)
✅ BFS → shortest path, DFS → cycle detect, connected components
✅ HAMESHA visited set use karo!
✅ BFS = paani phailna, DFS = maze mein chalna
```

> ⏭️ **Next:** [../12_DYNAMIC_PROGRAMMING/01_dp_intro.md](../12_DYNAMIC_PROGRAMMING/01_dp_intro.md) — Dynamic Programming seekho!
