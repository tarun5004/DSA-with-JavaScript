# 📌 Graphs — Introduction

## 1️⃣ Simple Explanation (Baccha Samajh Ke)

**Graph** = **Cities aur roads ka network!** 🗺️

Cities = **Nodes/Vertices**, Roads = **Edges**

```
    A --- B
    |     |
    C --- D --- E
```

Tree ek special graph hai (no cycles, connected). Graph mein **cycles** ho sakte hain, **disconnected** ho sakta hai!

**Types:**
| Type | Example |
|------|---------|
| **Undirected** | Facebook friendship (dono taraf) |
| **Directed** | Instagram follow (ek taraf) |
| **Weighted** | Google Maps (distance wale roads) |
| **Unweighted** | Simple connections |

---

## 2️⃣ Why This Topic Matters (Interview Angle)

- **BFS & DFS** — fundamental graph traversals
- Social networks, Google Maps, routing — sab Graph based!
- **TCS/Infosys:** "Graph represent kaise karoge?" — basic question
- **Rubico:** BFS shortest path problems
- Advanced: Dijkstra, Topological Sort — senior levels pe

---

## 3️⃣ JavaScript Syntax & Example

### Graph Representation

#### 1. Adjacency List (Most Common)
```javascript
class Graph {
  constructor() {
    this.adjacencyList = {};
  }
  
  addVertex(vertex) {
    if (!this.adjacencyList[vertex]) {
      this.adjacencyList[vertex] = [];
    }
  }
  
  addEdge(v1, v2) {
    // Undirected graph — dono taraf add karo
    this.adjacencyList[v1].push(v2);
    this.adjacencyList[v2].push(v1);
  }
  
  addDirectedEdge(from, to) {
    // Directed graph — ek taraf
    this.adjacencyList[from].push(to);
  }
  
  print() {
    for (let vertex in this.adjacencyList) {
      console.log(`${vertex} → ${this.adjacencyList[vertex].join(", ")}`);
    }
  }
}

let g = new Graph();
g.addVertex("A");
g.addVertex("B");
g.addVertex("C");
g.addVertex("D");
g.addEdge("A", "B");
g.addEdge("A", "C");
g.addEdge("B", "D");
g.addEdge("C", "D");
g.print();
// A → B, C
// B → A, D
// C → A, D
// D → B, C
```

#### 2. Adjacency Matrix
```javascript
// For n vertices, n×n matrix
// matrix[i][j] = 1 means edge from i to j

let matrix = [
  //  A  B  C  D
  [0, 1, 1, 0], // A
  [1, 0, 0, 1], // B
  [1, 0, 0, 1], // C
  [0, 1, 1, 0], // D
];
```

**List vs Matrix:**
| Feature | Adjacency List | Adjacency Matrix |
|---------|---------------|-----------------|
| Space | O(V + E) | O(V²) |
| Edge check | O(V) | O(1) |
| Add edge | O(1) | O(1) |
| Best for | Sparse graphs | Dense graphs |
| **Interview mein** | ✅ Preferred | Less common |

---

### Key Graph Terms
```
Vertices (V): Nodes (A, B, C, D)
Edges (E): Connections (A-B, B-D, etc.)
Degree: Kitne edges connected hain
Path: A → B → D (sequence of vertices)
Cycle: A → B → D → C → A (wapas aa gaye!)
Connected: Har node reachable hai
```

---

## 4️⃣ Common Mistakes

### ❌ Undirected graph mein ek taraf edge add karna
```javascript
// ❌ Sirf g.addEdge("A", "B") mein A→B add kiya
// ✅ B→A bhi add karo (undirected hai!)
this.adjacencyList[v1].push(v2);
this.adjacencyList[v2].push(v1); // DONO taraf!
```

### ❌ Visited check bhoolna
```javascript
// ❌ Bina visited ke cycle mein infinite loop!
// ✅ HAMESHA visited set/array use karo
```

---

## 5️⃣ Interview Questions

**Q: (TCS) Graph represent kaise karoge?**
> Adjacency List — Object/Map use karo jismein har vertex ki ek array of neighbors ho. Space efficient for sparse graphs: O(V + E).

**Q: Tree vs Graph?**
| Feature | Tree | Graph |
|---------|------|-------|
| Cycles | ❌ No | ✅ Possible |
| Root | ✅ Has root | ❌ No root |
| Edges | n-1 edges | Any number |
| Connected | Always | Not always |
| Hierarchy | ✅ Yes | ❌ Not necessarily |

**Q: (Genpact) Directed vs Undirected?**
> Directed: edges ki direction hai (Instagram follow). Undirected: dono taraf (Facebook friendship).

---

## 6️⃣ Practice Problems
1. **Find if path exists** between two nodes
2. **Count connected components**
3. **Detect cycle** in undirected graph
4. Build graph from **edge list**
5. Find **degree** of each vertex

---

## 7️⃣ MCQs

**Q1:** Graph mein V=5, maximum edges undirected?
- (A) 5  (B) 10 ✅ (V×(V-1)/2)  (C) 25  (D) 20

**Q2:** Adjacency List ka space complexity?
- (A) O(V²)  (B) O(V + E) ✅  (C) O(E²)  (D) O(V)

**Q3:** Tree ek special case hai graph ka?
- (A) Yes ✅  (B) No  (C) Sometimes  (D) Depends

**Q4:** Directed graph mein in-degree kya hai?
- (A) Outgoing edges  (B) Incoming edges ✅  (C) Total edges  (D) Self loops

**Q5:** Social network (Facebook) kaunsa graph hai?
- (A) Directed  (B) Undirected ✅  (C) Weighted  (D) Tree

---

## 8️⃣ Quick Revision
```
✅ Graph = Vertices + Edges (nodes + connections)
✅ Undirected = dono taraf, Directed = ek taraf
✅ Adjacency List = Object { vertex: [neighbors] } — O(V+E)
✅ Adjacency Matrix = 2D array — O(V²)
✅ Sparse graphs → List, Dense graphs → Matrix
✅ Tree = connected acyclic graph
✅ ALWAYS use visited to avoid infinite loops!
```

> ⏭️ **Next:** [02_bfs_dfs.md](02_bfs_dfs.md) — BFS & DFS seekho!
