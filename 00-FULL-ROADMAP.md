# Graph Algorithms Mastery Roadmap

> 150 curated LeetCode problems | ~75 days | 2 new problems/day | C++

---

## Prerequisites

Before starting, you should be comfortable with:
- **C++ STL**: `vector`, `queue`, `stack`, `priority_queue`, `unordered_map`, `unordered_set`, `pair`, `tuple`
- **Recursion & backtracking** fundamentals
- **Tree traversals** (BFS/DFS on trees)
- **Basic complexity analysis** (Big-O notation)
- **Basic data structures**: arrays, hash maps, stacks, queues

---

## Graph Problem-Solving Framework

For every graph problem, follow these 5 steps:

### Step 1: Model the Graph
- What are the **nodes**? (cities, people, cells, states)
- What are the **edges**? (roads, friendships, adjacency, transitions)
- **Directed** or **undirected**?
- **Weighted** or **unweighted**?
- **Explicit** (given as edge list) or **implicit** (grid, state space)?

### Step 2: Choose the Traversal / Algorithm
| Situation | Algorithm |
|---|---|
| Shortest path, unweighted | BFS |
| Exhaustive search, all paths, connected components | DFS |
| Dependencies, ordering | Topological Sort |
| Dynamic connectivity, grouping | Union-Find |
| Shortest path, weighted (non-negative) | Dijkstra |
| Shortest path, negative weights | Bellman-Ford |
| All-pairs shortest path | Floyd-Warshall |
| Connect everything cheaply | MST (Kruskal/Prim) |
| Two-group partitioning | Bipartite Check |

### Step 3: Detect Constraints
- Cycles? (affects topo sort feasibility, DFS coloring)
- Negative weights? (rules out Dijkstra)
- DAG? (enables topo sort + DP)
- Grid? (implicit graph, 4/8 directions)
- Disconnected components? (may need to iterate all nodes)

### Step 4: Code the Solution
- Build the graph representation (adjacency list preferred for sparse graphs)
- Implement the chosen algorithm using the C++ template
- Handle edge cases upfront

### Step 5: Verify
- Empty graph (0 nodes, 0 edges)
- Single node
- Disconnected components
- Self-loops and parallel edges
- Large inputs (complexity check)

---

## Daily Study Ritual

| Block | Time | Activity |
|---|---|---|
| Warm-up | 10 min | Review yesterday's key insights |
| New Problem 1 | 30-40 min | Attempt solo, then study solution |
| New Problem 2 | 30-40 min | Attempt solo, then study solution |
| Review | 15-20 min | Re-solve 1 problem from 3+ days ago |
| Reflect | 5 min | Update tracker, note patterns learned |

**Total**: ~90-120 minutes/day

---

## Pattern Deep Dives

### Pattern 1: Graph Representation & Basics

**Concept**: Every graph problem starts with understanding how the graph is represented. The three main representations are adjacency list, adjacency matrix, and edge list. Most LeetCode problems use adjacency lists (sparse graphs) or implicit grids.

**When to use**: This isn't an "algorithm" pattern -- it's the foundation. You need this for every single graph problem.

**C++ Template -- Adjacency List**:
```cpp
// Unweighted
vector<vector<int>> adj(n);
for (auto& edge : edges) {
    adj[edge[0]].push_back(edge[1]);
    adj[edge[1]].push_back(edge[0]); // undirected
}

// Weighted
vector<vector<pair<int,int>>> adj(n); // {neighbor, weight}
for (auto& edge : edges) {
    adj[edge[0]].push_back({edge[1], edge[2]});
    adj[edge[1]].push_back({edge[0], edge[2]}); // undirected
}
```

**Key Insight**: The hardest part of most graph problems is recognizing that it IS a graph problem and identifying what the nodes and edges are.

**Common Mistakes**:
- Using adjacency matrix for sparse graphs (wastes O(V^2) space)
- Forgetting to add both directions for undirected graphs
- Off-by-one errors with 0-indexed vs 1-indexed nodes

---

### Pattern 2: BFS (Breadth-First Search)

**Concept**: BFS explores nodes level by level using a queue. It visits all neighbors of the current node before moving deeper. This guarantees finding the shortest path in unweighted graphs.

**When to use**: "Shortest path" in unweighted graph, "minimum steps", "nearest", "level-order", multi-source spreading (like rotting oranges).

**C++ Template**:
```cpp
int bfs(vector<vector<int>>& adj, int src, int dst) {
    int n = adj.size();
    vector<int> dist(n, -1);
    queue<int> q;
    dist[src] = 0;
    q.push(src);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        if (u == dst) return dist[u];
        for (int v : adj[u]) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.push(v);
            }
        }
    }
    return -1; // unreachable
}
```

**Multi-source BFS** (push all sources into queue initially):
```cpp
queue<int> q;
for (int src : sources) {
    dist[src] = 0;
    q.push(src);
}
// then standard BFS loop
```

**Key Insight**: BFS processes nodes in order of increasing distance. The first time you reach a node is the shortest path.

**Common Mistakes**:
- Marking visited when popping instead of when pushing (leads to duplicate entries)
- Forgetting to handle disconnected components
- Not using multi-source BFS when there are multiple starting points

**Complexity**: Time O(V+E), Space O(V)

---

### Pattern 3: DFS (Depth-First Search)

**Concept**: DFS explores as deep as possible along each branch before backtracking. It uses recursion (implicit stack) or an explicit stack. It's the go-to for exploring connected components, detecting cycles, and exhaustive path enumeration.

**When to use**: "Count connected components", "all paths", "cycle detection", "island counting", flood fill, any exhaustive exploration.

**C++ Template -- Recursive**:
```cpp
void dfs(vector<vector<int>>& adj, int u, vector<bool>& visited) {
    visited[u] = true;
    for (int v : adj[u]) {
        if (!visited[v]) {
            dfs(adj, v, visited);
        }
    }
}

// Count connected components
int countComponents(int n, vector<vector<int>>& adj) {
    vector<bool> visited(n, false);
    int count = 0;
    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            dfs(adj, i, visited);
            count++;
        }
    }
    return count;
}
```

**Cycle Detection (Directed Graph)**:
```cpp
// 0=unvisited, 1=in current path, 2=fully processed
bool hasCycle(vector<vector<int>>& adj, int u, vector<int>& state) {
    state[u] = 1;
    for (int v : adj[u]) {
        if (state[v] == 1) return true;  // back edge = cycle
        if (state[v] == 0 && hasCycle(adj, v, state)) return true;
    }
    state[u] = 2;
    return false;
}
```

**Key Insight**: DFS naturally partitions a graph into connected components. For cycle detection in directed graphs, use 3-state coloring (unvisited / in-path / done).

**Common Mistakes**:
- Forgetting to mark visited before recursive call (infinite loop)
- Using 2-state visited for cycle detection in directed graphs (needs 3 states)
- Stack overflow on large graphs (use iterative DFS or increase stack size)

**Complexity**: Time O(V+E), Space O(V) for visited + O(V) recursion stack

---

### Pattern 4: Topological Sort

**Concept**: A topological ordering of a DAG is a linear ordering of vertices such that for every directed edge (u, v), u appears before v. Two approaches: Kahn's algorithm (BFS with indegree counting) and DFS-based (reverse postorder).

**When to use**: "Prerequisites", "dependencies", "ordering", "schedule", anything involving a DAG where order matters.

**C++ Template -- Kahn's Algorithm (BFS)**:
```cpp
vector<int> topoSort(int n, vector<vector<int>>& adj) {
    vector<int> indegree(n, 0);
    for (int u = 0; u < n; u++)
        for (int v : adj[u])
            indegree[v]++;

    queue<int> q;
    for (int i = 0; i < n; i++)
        if (indegree[i] == 0) q.push(i);

    vector<int> order;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        order.push_back(u);
        for (int v : adj[u])
            if (--indegree[v] == 0) q.push(v);
    }
    // order.size() < n means cycle exists
    return order;
}
```

**Key Insight**: Kahn's algorithm doubles as a cycle detector -- if the result has fewer than n nodes, there's a cycle. This makes it perfect for "Course Schedule" type problems.

**Common Mistakes**:
- Building the graph in the wrong direction (prerequisites point TO the course, not FROM)
- Not detecting cycles (forgetting to check output size)
- Confusing topological sort with just sorting by indegree

**Complexity**: Time O(V+E), Space O(V+E)

---

### Pattern 5: Union-Find (Disjoint Set Union)

**Concept**: Union-Find maintains a collection of disjoint sets with two operations: `find` (which set does x belong to?) and `union` (merge two sets). With path compression and union by rank, both operations run in near-constant amortized time.

**When to use**: "Connected components", "grouping", "merging", "are X and Y connected?", dynamic connectivity, redundant edges.

**C++ Template**:
```cpp
class DSU {
    vector<int> parent, rank_;
public:
    DSU(int n) : parent(n), rank_(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]); // path compression
        return parent[x];
    }
    bool unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false; // already connected
        if (rank_[px] < rank_[py]) swap(px, py);
        parent[py] = px;
        if (rank_[px] == rank_[py]) rank_[px]++;
        return true;
    }
    bool connected(int x, int y) { return find(x) == find(y); }
};
```

**Key Insight**: Union-Find is the go-to when you need to dynamically merge groups and query connectivity. It's much simpler than running BFS/DFS repeatedly.

**Common Mistakes**:
- Forgetting path compression (degrades to O(n) per operation)
- Not using union by rank (unbalanced trees)
- Using Union-Find when a simple BFS/DFS on the static graph would suffice

**Complexity**: Time O(alpha(n)) per operation (nearly O(1)), Space O(n)

---

### Pattern 6: Shortest Path (Weighted Graphs)

**Concept**: Finding the shortest (minimum cost) path between nodes in a weighted graph. The choice of algorithm depends on the graph properties.

| Algorithm | When to Use | Complexity |
|---|---|---|
| Dijkstra | Non-negative weights, single source | O((V+E) log V) |
| Bellman-Ford | Negative weights, single source | O(V*E) |
| Floyd-Warshall | All pairs, small graphs | O(V^3) |
| 0-1 BFS | Weights are only 0 or 1 | O(V+E) |

**C++ Template -- Dijkstra**:
```cpp
vector<long long> dijkstra(int n, vector<vector<pair<int,int>>>& adj, int src) {
    vector<long long> dist(n, LLONG_MAX);
    priority_queue<pair<long long,int>, vector<pair<long long,int>>,
                   greater<pair<long long,int>>> pq;
    dist[src] = 0;
    pq.push({0, src});
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue; // stale entry
        for (auto [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;
}
```

**C++ Template -- Bellman-Ford**:
```cpp
vector<long long> bellmanFord(int n, vector<tuple<int,int,int>>& edges, int src) {
    vector<long long> dist(n, LLONG_MAX);
    dist[src] = 0;
    for (int i = 0; i < n - 1; i++) {
        for (auto& [u, v, w] : edges) {
            if (dist[u] != LLONG_MAX && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
            }
        }
    }
    return dist;
}
```

**Key Insight**: Dijkstra is a greedy BFS with a priority queue -- it always processes the closest unvisited node. The "stale entry" check (`if (d > dist[u]) continue`) is critical for correctness with lazy deletion.

**Common Mistakes**:
- Using Dijkstra with negative weights (produces wrong results)
- Forgetting the stale entry check in Dijkstra
- Using `int` instead of `long long` for distances (overflow on large graphs)
- Not using `greater<>` for min-heap (C++ priority_queue is max-heap by default)

---

### Pattern 7: Minimum Spanning Tree

**Concept**: An MST connects all vertices in an undirected weighted graph with minimum total edge weight. Two classic algorithms: Kruskal's (sort edges, add if no cycle via DSU) and Prim's (grow tree from a vertex using min-heap).

**When to use**: "Minimum cost to connect all", "minimum total weight to span", "cheapest network".

**C++ Template -- Kruskal's**:
```cpp
int kruskal(int n, vector<tuple<int,int,int>>& edges) { // {weight, u, v}
    sort(edges.begin(), edges.end());
    DSU dsu(n);
    int totalWeight = 0, edgesUsed = 0;
    for (auto& [w, u, v] : edges) {
        if (dsu.unite(u, v)) {
            totalWeight += w;
            if (++edgesUsed == n - 1) break;
        }
    }
    return edgesUsed == n - 1 ? totalWeight : -1; // -1 if not connected
}
```

**C++ Template -- Prim's**:
```cpp
int prim(int n, vector<vector<pair<int,int>>>& adj) {
    vector<bool> inMST(n, false);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    pq.push({0, 0}); // {weight, node}
    int totalWeight = 0, edgesUsed = 0;
    while (!pq.empty() && edgesUsed < n) {
        auto [w, u] = pq.top(); pq.pop();
        if (inMST[u]) continue;
        inMST[u] = true;
        totalWeight += w;
        edgesUsed++;
        for (auto [v, wt] : adj[u])
            if (!inMST[v]) pq.push({wt, v});
    }
    return edgesUsed == n ? totalWeight : -1;
}
```

**Key Insight**: Kruskal's is edge-centric (sort edges, pick cheapest non-cyclic). Prim's is vertex-centric (grow from a node, pick cheapest frontier edge). For sparse graphs, Kruskal's is simpler; for dense graphs, Prim's with a min-heap is efficient.

**Common Mistakes**:
- Forgetting to check if the graph is connected (MST requires connectivity)
- Not sorting edges for Kruskal's
- Confusing MST with shortest path (MST minimizes total weight, not individual paths)

---

### Pattern 8: Bipartite / Graph Coloring

**Concept**: A graph is bipartite if its vertices can be divided into two disjoint sets such that every edge connects a vertex in one set to one in the other. Equivalently, it's 2-colorable. A graph is bipartite if and only if it contains no odd-length cycle.

**When to use**: "Divide into two groups", "two teams", "can we split", "odd cycle detection".

**C++ Template**:
```cpp
bool isBipartite(vector<vector<int>>& adj, int n) {
    vector<int> color(n, -1);
    for (int i = 0; i < n; i++) {
        if (color[i] != -1) continue;
        queue<int> q;
        q.push(i);
        color[i] = 0;
        while (!q.empty()) {
            int u = q.front(); q.pop();
            for (int v : adj[u]) {
                if (color[v] == -1) {
                    color[v] = 1 - color[u];
                    q.push(v);
                } else if (color[v] == color[u]) {
                    return false;
                }
            }
        }
    }
    return true;
}
```

**Key Insight**: Try to 2-color the graph with BFS/DFS. If you find a neighbor with the same color, it's not bipartite (odd cycle exists).

**Common Mistakes**:
- Forgetting to handle disconnected components (must check all nodes)
- Only checking one component and assuming the whole graph is bipartite

---

### Pattern 9: Advanced DFS (Tarjan's, Euler Paths)

**Concept**: Tarjan's algorithm finds bridges (edges whose removal disconnects the graph) and articulation points using DFS discovery times and low-link values. Euler paths visit every edge exactly once.

**When to use**: "Critical connections", "bridges", "articulation points", "visit every edge".

**C++ Template -- Tarjan's Bridges**:
```cpp
class TarjanBridges {
    int timer = 0;
    vector<int> disc, low;
    vector<vector<int>>& adj;
    vector<pair<int,int>> bridges;

    void dfs(int u, int parent) {
        disc[u] = low[u] = timer++;
        for (int v : adj[u]) {
            if (v == parent) continue;
            if (disc[v] == -1) {
                dfs(v, u);
                low[u] = min(low[u], low[v]);
                if (low[v] > disc[u])
                    bridges.push_back({u, v});
            } else {
                low[u] = min(low[u], disc[v]);
            }
        }
    }
public:
    TarjanBridges(vector<vector<int>>& adj, int n) : adj(adj), disc(n, -1), low(n) {
        for (int i = 0; i < n; i++)
            if (disc[i] == -1) dfs(i, -1);
    }
    vector<pair<int,int>> getBridges() { return bridges; }
};
```

**Key Insight**: A bridge (u, v) exists when `low[v] > disc[u]` -- meaning v cannot reach any ancestor of u through a back edge. The low-link value tracks the earliest reachable ancestor.

**Common Mistakes**:
- Not handling the parent edge correctly (skip parent, not all edges to parent)
- Confusing `low[v] > disc[u]` (bridge) with `low[v] >= disc[u]` (articulation point)
- For multigraphs, tracking parent by edge index instead of node

---

### Pattern 10: Grid / Implicit Graphs

**Concept**: Many graph problems are disguised as 2D grid problems. Each cell is a node, and adjacent cells (up/down/left/right) are edges. The key is recognizing the grid as a graph and applying BFS/DFS.

**When to use**: "Matrix", "grid", "island", "flood fill", "maze", 2D board problems.

**C++ Template**:
```cpp
int dx[] = {0, 0, 1, -1};
int dy[] = {1, -1, 0, 0};

void gridBFS(vector<vector<int>>& grid, int sr, int sc) {
    int m = grid.size(), n = grid[0].size();
    vector<vector<bool>> visited(m, vector<bool>(n, false));
    queue<pair<int,int>> q;
    q.push({sr, sc});
    visited[sr][sc] = true;
    while (!q.empty()) {
        auto [r, c] = q.front(); q.pop();
        for (int d = 0; d < 4; d++) {
            int nr = r + dx[d], nc = c + dy[d];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n
                && !visited[nr][nc] && grid[nr][nc] == 1) {
                visited[nr][nc] = true;
                q.push({nr, nc});
            }
        }
    }
}
```

**Key Insight**: Grid cells are nodes, adjacent cells are edges. Use `(row * cols + col)` to convert 2D coordinates to a 1D index for visited arrays or Union-Find.

**Common Mistakes**:
- Off-by-one in bounds checking
- Forgetting to mark visited before pushing (BFS) or before recursing (DFS)
- Using 8 directions when only 4 are needed (or vice versa)
- Modifying the input grid as "visited" when the original values are still needed

---

## Complete 150-Problem List

### Pattern 1: Graph Representation & Basics (16 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 1 | [Find the Town Judge (997)](https://leetcode.com/problems/find-the-town-judge/) | Easy | Intro to indegree/outdegree concept | The judge has indegree n-1 and outdegree 0 |
| 2 | [Find Center of Star Graph (1791)](https://leetcode.com/problems/find-center-of-star-graph/) | Easy | Recognize star graph structure | The center appears in every edge |
| 3 | [Find if Path Exists in Graph (1971)](https://leetcode.com/problems/find-if-path-exists-in-graph/) | Easy | Basic graph traversal warmup | Build adj list then BFS/DFS from source |
| 4 | [Path Crossing (1496)](https://leetcode.com/problems/path-crossing/) | Easy | Track visited coordinates as graph nodes | Use a set of (x,y) pairs to detect revisits |
| 5 | [Destination City (1436)](https://leetcode.com/problems/destination-city/) | Easy | Indegree/outdegree in string graphs | Destination has indegree > 0 and outdegree 0 |
| 6 | [Clone Graph (133)](https://leetcode.com/problems/clone-graph/) | Medium | Deep copy a graph using traversal | Use a hash map from old node to new node during BFS/DFS |
| 7 | [Keys and Rooms (841)](https://leetcode.com/problems/keys-and-rooms/) | Medium | Reachability from a source | DFS/BFS from room 0; check if all rooms visited |
| 8 | [Graph Valid Tree (261)](https://leetcode.com/problems/graph-valid-tree/) | Medium | Tree = connected graph with n-1 edges, no cycles | Check edge count AND connectivity |
| 9 | [Number of Connected Components in an Undirected Graph (323)](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | Medium | Counting components with DFS/BFS/DSU | Each new unvisited node starts a new component |
| 10 | [Evaluate Division (399)](https://leetcode.com/problems/evaluate-division/) | Medium | Model equations as a weighted directed graph | a/b=k means edge a->b with weight k; query is path search with product of weights |
| 11 | [All Paths From Source to Target (797)](https://leetcode.com/problems/all-paths-from-source-to-target/) | Medium | Enumerate all paths in a DAG | Backtracking DFS; no visited needed since DAG has no cycles |
| 12 | [Find the Celebrity (277)](https://leetcode.com/problems/find-the-celebrity/) | Medium | Reduce candidates with directed edge queries | Eliminate non-celebrities in O(n) using pairwise comparison |
| 13 | [Node With Highest Edge Score (2374)](https://leetcode.com/problems/node-with-highest-edge-score/) | Medium | Sum of incoming edge labels | Track indegree sums; handle ties by smallest index |
| 14 | [Count the Number of Complete Components (2685)](https://leetcode.com/problems/count-the-number-of-complete-components/) | Medium | Identify cliques via component analysis | In a complete component with k nodes, every node has degree k-1 |
| 15 | [Maximum Total Importance of Roads (2285)](https://leetcode.com/problems/maximum-total-importance-of-roads/) | Medium | Greedy assignment based on degree | Assign higher values to higher-degree nodes |
| 16 | [Maximal Network Rank (1615)](https://leetcode.com/problems/maximal-network-rank/) | Medium | Pairwise degree analysis | Network rank = degree(a) + degree(b) - (1 if connected) |

### Pattern 2: BFS (22 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 17 | [Flood Fill (733)](https://leetcode.com/problems/flood-fill/) | Easy | Simplest grid BFS/DFS | BFS/DFS from starting pixel, change color if matching |
| 18 | [Nearest Exit from Entrance in Maze (1926)](https://leetcode.com/problems/nearest-exit-from-entrance-in-maze/) | Medium | BFS shortest path on grid | BFS from entrance; first boundary cell reached is the answer |
| 19 | [Rotting Oranges (994)](https://leetcode.com/problems/rotting-oranges/) | Medium | Multi-source BFS | Push ALL rotten oranges into queue first; BFS level = minutes |
| 20 | [01 Matrix (542)](https://leetcode.com/problems/01-matrix/) | Medium | Multi-source BFS from targets | Start BFS from all 0s simultaneously; distance propagates outward |
| 21 | [Shortest Path in Binary Matrix (1091)](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | Medium | BFS with 8 directions | Use 8-directional BFS; track distance per cell |
| 22 | [Open the Lock (752)](https://leetcode.com/problems/open-the-lock/) | Medium | BFS on implicit state graph | Each lock state is a node; turning a wheel is an edge |
| 23 | [Minimum Knight Moves (1197)](https://leetcode.com/problems/minimum-knight-moves/) | Medium | BFS on chess board | BFS with 8 knight move directions; exploit symmetry |
| 24 | [Snakes and Ladders (909)](https://leetcode.com/problems/snakes-and-ladders/) | Medium | BFS on board game graph | Flatten board to 1D; BFS from cell 1 |
| 25 | [Jump Game IV (1345)](https://leetcode.com/problems/jump-game-iv/) | Medium | BFS with value-based edges | Build graph of same-value indices; clear after processing to avoid TLE |
| 26 | [Shortest Bridge (934)](https://leetcode.com/problems/shortest-bridge/) | Medium | DFS to find island + BFS to expand | DFS marks first island; BFS expands it until reaching second island |
| 27 | [Walls and Gates (286)](https://leetcode.com/problems/walls-and-gates/) | Medium | Multi-source BFS from gates | Push all gates into queue; BFS fills shortest distances |
| 28 | [Minimum Genetic Mutation (433)](https://leetcode.com/problems/minimum-genetic-mutation/) | Medium | BFS on string transformation graph | Each gene is a node; single-char mutations are edges |
| 29 | [Map of Highest Peak (1765)](https://leetcode.com/problems/map-of-highest-peak/) | Medium | Multi-source BFS from water cells | Start BFS from all water cells; height = BFS level |
| 30 | [K Highest Ranked Items Within a Price Range (2146)](https://leetcode.com/problems/k-highest-ranked-items-within-a-price-range/) | Medium | BFS with custom sorting | BFS for shortest distance then sort by given criteria |
| 31 | [As Far from Land as Possible (1162)](https://leetcode.com/problems/as-far-from-land-as-possible/) | Medium | Multi-source BFS from land | BFS from all land cells; last cell reached is the answer |
| 32 | [Pacific Atlantic Water Flow (417)](https://leetcode.com/problems/pacific-atlantic-water-flow/) | Medium | Reverse BFS/DFS from ocean borders | BFS inward from each ocean; intersection gives cells flowing to both |
| 33 | [Detonate the Maximum Bombs (2101)](https://leetcode.com/problems/detonate-the-maximum-bombs/) | Medium | BFS/DFS on range-based directed graph | Build directed graph based on blast radius; find max reachable from any node |
| 34 | [Minimum Jumps to Reach Home (1654)](https://leetcode.com/problems/minimum-jumps-to-reach-home/) | Medium | BFS with state (position + direction) | State = (position, last_was_backward); prevents double backward |
| 35 | [Binary Tree Right Side View (199)](https://leetcode.com/problems/binary-tree-right-side-view/) | Medium | BFS level-order traversal | Last node at each BFS level is the right side view |
| 36 | [Even Odd Tree (1609)](https://leetcode.com/problems/even-odd-tree/) | Medium | BFS with level parity checks | Validate values at each level based on even/odd level rules |
| 37 | [Find the Safest Path in a Grid (2812)](https://leetcode.com/problems/find-the-safest-path-in-a-grid/) | Medium | Multi-source BFS + binary search | BFS from thieves for distances; binary search on safety factor |
| 38 | [Word Ladder (127)](https://leetcode.com/problems/word-ladder/) | Hard | BFS on word transformation graph | Each word is a node; single-letter changes are edges; BFS finds shortest chain |
| 39 | [Bus Routes (815)](https://leetcode.com/problems/bus-routes/) | Hard | BFS on abstract route graph | Nodes are bus routes (not stops); two routes connect if they share a stop |
| 40 | [Shortest Path to Get All Keys (864)](https://leetcode.com/problems/shortest-path-to-get-all-keys/) | Hard | BFS with bitmask state | State = (row, col, keys_bitmask); teaches state-space BFS |

### Pattern 3: DFS (24 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 41 | [Island Perimeter (463)](https://leetcode.com/problems/island-perimeter/) | Easy | Count exposed edges on a grid | Each land cell contributes 4 minus shared edges with neighbors |
| 42 | [Employee Importance (690)](https://leetcode.com/problems/employee-importance/) | Medium | DFS on tree-like hierarchy | DFS summing importance values through subordinate chain |
| 43 | [Number of Islands (200)](https://leetcode.com/problems/number-of-islands/) | Medium | THE classic grid DFS problem | Each DFS from unvisited land discovers one island |
| 44 | [Max Area of Island (695)](https://leetcode.com/problems/max-area-of-island/) | Medium | DFS counting component size | DFS returns size of connected land region; track maximum |
| 45 | [Surrounded Regions (130)](https://leetcode.com/problems/surrounded-regions/) | Medium | DFS from borders to find unsurrounded | DFS from border O's to mark safe; flip remaining O's to X |
| 46 | [Number of Provinces (547)](https://leetcode.com/problems/number-of-provinces/) | Medium | Connected components on adjacency matrix | Each new unvisited city starts a DFS for a new province |
| 47 | [Number of Enclaves (1020)](https://leetcode.com/problems/number-of-enclaves/) | Medium | DFS from borders, count remaining | Mark all land reachable from border; count unmarked land |
| 48 | [Count Sub Islands (1905)](https://leetcode.com/problems/count-sub-islands/) | Medium | DFS with cross-grid validation | DFS on grid2 island; it's a sub-island only if every cell exists in grid1 |
| 49 | [Reorder Routes to Make All Paths Lead to City Zero (1466)](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/) | Medium | DFS tracking edge direction | Build undirected adj list with direction flags; DFS from 0 counting wrong-way edges |
| 50 | [Path with Maximum Gold (1219)](https://leetcode.com/problems/path-with-maximum-gold/) | Medium | DFS backtracking on grid | Try starting from each gold cell; backtrack by restoring cell value |
| 51 | [Detect Cycles in 2D Grid (1559)](https://leetcode.com/problems/detect-cycles-in-2d-grid/) | Medium | DFS cycle detection on grid | Track parent cell; cycle exists if you revisit a same-char cell that isn't parent |
| 52 | [Number of Distinct Islands (694)](https://leetcode.com/problems/number-of-distinct-islands/) | Medium | DFS with shape hashing | Normalize island shape by recording relative coordinates; use set for uniqueness |
| 53 | [Time Needed to Inform All Employees (1376)](https://leetcode.com/problems/time-needed-to-inform-all-employees/) | Medium | DFS on tree computing max path sum | DFS from head; total time = max of all root-to-leaf inform times |
| 54 | [Minimum Number of Vertices to Reach All Nodes (1557)](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/) | Medium | Indegree analysis on DAG | Nodes with indegree 0 must be in the answer set |
| 55 | [Find Eventual Safe States (802)](https://leetcode.com/problems/find-eventual-safe-states/) | Medium | DFS cycle detection on directed graph | A node is safe iff it doesn't participate in any cycle; use 3-state coloring |
| 56 | [Loud and Rich (851)](https://leetcode.com/problems/loud-and-rich/) | Medium | DFS with memoization on DAG | For each person, DFS to find quietest among all richer people |
| 57 | [Nested List Weight Sum (339)](https://leetcode.com/problems/nested-list-weight-sum/) | Medium | DFS on recursive structure | DFS with depth parameter; multiply value by depth |
| 58 | [Number of Closed Islands (1254)](https://leetcode.com/problems/number-of-closed-islands/) | Medium | DFS with boundary checking | An island is closed if DFS never touches the border |
| 59 | [Word Search (79)](https://leetcode.com/problems/word-search/) | Medium | DFS backtracking on grid | DFS matching characters; backtrack by unmarking visited cells |
| 60 | [Battleships in a Board (419)](https://leetcode.com/problems/battleships-in-a-board/) | Medium | Count components without DFS | Count X's with no X above or to the left (one-pass O(1) space) |
| 61 | [Maximum Number of Fish in a Grid (2658)](https://leetcode.com/problems/maximum-number-of-fish-in-a-grid/) | Medium | DFS summing component values | DFS from each water cell; sum fish in connected region |
| 62 | [Find All Groups of Farmland (1992)](https://leetcode.com/problems/find-all-groups-of-farmland/) | Medium | DFS to find rectangular components | Each farmland group is a rectangle; find top-left and bottom-right corners |
| 63 | [Longest Increasing Path in a Matrix (329)](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) | Hard | DFS + memoization on grid | Cache longest path from each cell; strictly increasing means no cycles |
| 64 | [Making A Large Island (827)](https://leetcode.com/problems/making-a-large-island/) | Hard | DFS labeling + trying each flip | Label each island with ID and size; for each 0, sum unique neighboring island sizes |

### Pattern 4: Topological Sort (13 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 65 | [Verifying an Alien Dictionary (953)](https://leetcode.com/problems/verifying-an-alien-dictionary/) | Easy | Validate a given ordering | Map alien order to indices; compare adjacent words using mapped order |
| 66 | [Course Schedule (207)](https://leetcode.com/problems/course-schedule/) | Medium | THE classic topo sort problem | Cycle in prerequisite graph = impossible to finish |
| 67 | [Course Schedule II (210)](https://leetcode.com/problems/course-schedule-ii/) | Medium | Topo sort producing an ordering | Kahn's algorithm outputs a valid course order; empty if cycle |
| 68 | [Minimum Height Trees (310)](https://leetcode.com/problems/minimum-height-trees/) | Medium | Iterative leaf trimming | Repeatedly remove leaves (degree 1); last 1-2 nodes are MHT roots |
| 69 | [Parallel Courses (1136)](https://leetcode.com/problems/parallel-courses/) | Medium | Topo sort with level counting | BFS topo sort; number of BFS levels = minimum semesters |
| 70 | [Sequence Reconstruction (444)](https://leetcode.com/problems/sequence-reconstruction/) | Medium | Unique topological order | Topo sort is unique iff queue always has exactly 1 element |
| 71 | [Find All Possible Recipes from Given Supplies (2115)](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/) | Medium | Topo sort with mixed node types | Build dependency graph; supplies have indegree 0; processable recipes are reachable |
| 72 | [Course Schedule IV (1462)](https://leetcode.com/problems/course-schedule-iv/) | Medium | Transitive closure via topo sort | Process in topo order; propagate prerequisite sets |
| 73 | [All Ancestors of a Node in a Directed Graph (2192)](https://leetcode.com/problems/all-ancestors-of-a-node-in-a-directed-graph/) | Medium | Reverse BFS/DFS from each node | BFS in reverse graph or DFS from each node collecting ancestors |
| 74 | [Minimum Fuel Cost to Report to the Capital (2477)](https://leetcode.com/problems/minimum-fuel-cost-to-report-to-the-capital/) | Medium | DFS on tree with greedy grouping | DFS counting subtree sizes; fuel = ceil(subtree_size / seats) per edge |
| 75 | [All Paths from Source Lead to Destination (1059)](https://leetcode.com/problems/all-paths-from-source-lead-to-destination/) | Medium | DFS with cycle and terminal checks | All paths must end at destination with no cycles; 3-state DFS |
| 76 | [Alien Dictionary (269)](https://leetcode.com/problems/alien-dictionary/) | Hard | Derive order from sorted words then topo sort | Compare adjacent words to extract edges; topo sort gives character order |
| 77 | [Parallel Courses III (2050)](https://leetcode.com/problems/parallel-courses-iii/) | Hard | Topo sort + DP for critical path | Longest path in DAG via topo order; dp[v] = max(dp[u] + time[v]) |

### Pattern 5: Union-Find / DSU (15 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 78 | [Redundant Connection (684)](https://leetcode.com/problems/redundant-connection/) | Medium | Classic DSU cycle detection | Add edges one by one; first edge connecting already-connected nodes is redundant |
| 79 | [Most Stones Removed with Same Row or Column (947)](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) | Medium | Union by shared row/column | Stones sharing row/col form a component; removable = total - components |
| 80 | [Satisfiability of Equality Equations (990)](https://leetcode.com/problems/satisfiability-of-equality-equations/) | Medium | Union on equality then check inequality | Unite variables in == equations; then verify != pairs aren't in same set |
| 81 | [Accounts Merge (721)](https://leetcode.com/problems/accounts-merge/) | Medium | DSU to merge overlapping accounts | Union accounts sharing an email; collect all emails per root |
| 82 | [Smallest String With Swaps (1202)](https://leetcode.com/problems/smallest-string-with-swaps/) | Medium | DSU to find swap groups | Characters in same DSU component can be freely sorted among themselves |
| 83 | [Number of Operations to Make Network Connected (1319)](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) | Medium | Count components minus 1 | Need (components - 1) extra cables; possible only if edges >= n-1 |
| 84 | [Regions Cut By Slashes (959)](https://leetcode.com/problems/regions-cut-by-slashes/) | Medium | Upscale grid then count components | Scale each cell to 3x3; draw slashes as filled cells; count regions |
| 85 | [Earliest Moment When Everyone Become Friends (1101)](https://leetcode.com/problems/earliest-moment-when-everyone-become-friends/) | Medium | DSU with sorted timestamps | Sort by time; union friends; first moment with 1 component is the answer |
| 86 | [Lexicographically Smallest Equivalent String (1061)](https://leetcode.com/problems/lexicographically-smallest-equivalent-string/) | Medium | DSU always unioning to smaller char | When uniting, make the smaller character the root |
| 87 | [Count Unreachable Pairs of Nodes (2316)](https://leetcode.com/problems/count-unreachable-pairs-of-nodes-in-an-undirected-graph/) | Medium | DSU to get component sizes | Unreachable pairs = sum of (size_i * remaining_nodes) for each component |
| 88 | [Minimize Hamming Distance After Swap Operations (1722)](https://leetcode.com/problems/minimize-hamming-distance-after-swap-operations/) | Medium | DSU groups swappable indices | Indices in same component can be rearranged; count mismatches per group |
| 89 | [Longest Consecutive Sequence (128)](https://leetcode.com/problems/longest-consecutive-sequence/) | Medium | Union consecutive numbers | For each n, unite with n+1 if it exists; find largest component |
| 90 | [Graph Connectivity With Threshold (1627)](https://leetcode.com/problems/graph-connectivity-with-threshold/) | Medium | DSU with factor enumeration | Unite multiples of each number > threshold; answer queries via find |
| 91 | [Remove Max Number of Edges to Keep Graph Fully Traversable (1579)](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/) | Hard | Dual DSU for Alice and Bob | Process type-3 edges first (both use); then type-1/2; count unused edges |
| 92 | [Number of Islands II (305)](https://leetcode.com/problems/number-of-islands-ii/) | Hard | Online/streaming DSU on grid | Add land one by one; unite with existing neighbors; track component count |

### Pattern 6: Shortest Path (17 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 93 | [Network Delay Time (743)](https://leetcode.com/problems/network-delay-time/) | Medium | THE classic Dijkstra problem | Dijkstra from source; answer is max of all shortest distances |
| 94 | [Path With Minimum Effort (1631)](https://leetcode.com/problems/path-with-minimum-effort/) | Medium | Modified Dijkstra on grid | Dijkstra where edge weight = absolute height difference; minimize max edge |
| 95 | [Path with Maximum Probability (1514)](https://leetcode.com/problems/path-with-maximum-probability/) | Medium | Max-path Dijkstra variant | Use max-heap; multiply probabilities instead of adding distances |
| 96 | [Cheapest Flights Within K Stops (787)](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | Medium | Bellman-Ford with K iterations | Run Bellman-Ford for K+1 rounds; or BFS with distance pruning |
| 97 | [Find the City With the Smallest Number of Neighbors at a Threshold Distance (1334)](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) | Medium | Floyd-Warshall all-pairs | Floyd-Warshall then count reachable cities for each node |
| 98 | [Number of Ways to Arrive at Destination (1976)](https://leetcode.com/problems/number-of-ways-to-arrive-at-destination/) | Medium | Dijkstra + counting paths | Track count of shortest paths alongside distances; add when equal |
| 99 | [The Maze (490)](https://leetcode.com/problems/the-maze/) | Medium | BFS with rolling ball mechanic | Ball rolls until hitting wall; those stopping points are real neighbors |
| 100 | [The Maze II (505)](https://leetcode.com/problems/the-maze-ii/) | Medium | Dijkstra with rolling ball | Edge weight = distance rolled; Dijkstra finds minimum rolls to destination |
| 101 | [Shortest Path with Alternating Colors (1129)](https://leetcode.com/problems/shortest-path-with-alternating-colors/) | Medium | BFS with color state | State = (node, last_color); alternate red/blue edges |
| 102 | [Shortest Distance After Road Addition Queries (3243)](https://leetcode.com/problems/shortest-distance-after-road-addition-queries-i/) | Medium | Repeated BFS after edge additions | After each new road, re-run BFS; optimize with incremental approach |
| 103 | [Minimum Cost to Reach City With Discounts (2093)](https://leetcode.com/problems/minimum-cost-to-reach-city-with-discounts/) | Medium | Dijkstra with discount state | State = (city, discounts_remaining); edge cost halved when using discount |
| 104 | [Minimum Cost to Buy Apples (2473)](https://leetcode.com/problems/minimum-cost-to-buy-apples/) | Medium | Dijkstra from each city | Round-trip cost = 2 * dist[city] + apple_cost[city]; Dijkstra per start |
| 105 | [Number of Restricted Paths From First to Last Node (1786)](https://leetcode.com/problems/number-of-restricted-paths-from-first-to-last-node/) | Medium | Dijkstra + DFS/DP counting | Dijkstra for distances from last node; DFS with memo counts restricted paths |
| 106 | [Minimum Score of a Path Between Two Cities (2492)](https://leetcode.com/problems/minimum-score-of-a-path-between-two-cities/) | Medium | BFS/DFS to find min edge in component | Any path in the connected component can be used; find min edge weight |
| 107 | [Shortest Path in a Grid with Obstacles Elimination (1293)](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/) | Hard | BFS with obstacle budget state | State = (row, col, remaining_eliminations); BFS on 3D state space |
| 108 | [Design Graph With Shortest Path Calculator (2642)](https://leetcode.com/problems/design-graph-with-shortest-path-calculator/) | Hard | Dijkstra in a mutable graph design | Store adj list; run Dijkstra on each query; handle dynamic edge additions |
| 109 | [Minimum Obstacle Removal to Reach Corner (2290)](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/) | Hard | 0-1 BFS on grid | Empty cell = weight 0, obstacle = weight 1; use deque-based 0-1 BFS |

### Pattern 7: Minimum Spanning Tree (3 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 110 | [Min Cost to Connect All Points (1584)](https://leetcode.com/problems/min-cost-to-connect-all-points/) | Medium | THE classic MST problem on coordinate plane | Generate all pairwise edges; Kruskal's or Prim's finds MST |
| 111 | [Connecting Cities With Minimum Cost (1135)](https://leetcode.com/problems/connecting-cities-with-minimum-cost/) | Medium | Direct Kruskal's application | Sort edges by cost; add via DSU until connected |
| 112 | [Swim in Rising Water (778)](https://leetcode.com/problems/swim-in-rising-water/) | Hard | Binary search + BFS or modified Dijkstra/MST | Find minimum time t where a path exists from (0,0) to (n-1,n-1) with all cells <= t |

### Pattern 8: Bipartite / Graph Coloring (5 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 113 | [Is Graph Bipartite? (785)](https://leetcode.com/problems/is-graph-bipartite/) | Medium | THE classic bipartite check | BFS/DFS 2-coloring; conflict = not bipartite |
| 114 | [Possible Bipartition (886)](https://leetcode.com/problems/possible-bipartition/) | Medium | Bipartite check on dislike graph | Build graph from dislikes; check if 2-colorable |
| 115 | [Flower Planting With No Adjacent (1042)](https://leetcode.com/problems/flower-planting-with-no-adjacent/) | Medium | Greedy graph coloring with 4 colors | Degree <= 3 and 4 colors; greedily assign unused color |
| 116 | [Coloring A Border (1034)](https://leetcode.com/problems/coloring-a-border/) | Medium | BFS/DFS identifying border cells | A cell is on the component border if it touches a different color or grid edge |
| 117 | [Maximum Number of Accepted Invitations (1820)](https://leetcode.com/problems/maximum-number-of-accepted-invitations/) | Medium | Maximum bipartite matching (Hungarian) | Model as bipartite graph; find maximum matching with augmenting paths |

### Pattern 9: Advanced DFS (5 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 118 | [Minimum Time to Collect All Apples in a Tree (1443)](https://leetcode.com/problems/minimum-time-to-collect-all-apples-in-a-tree/) | Medium | DFS with subtree aggregation | DFS returns cost; add 2 for each child subtree that has apples |
| 119 | [Count Nodes With the Highest Score (2049)](https://leetcode.com/problems/count-nodes-with-the-highest-score/) | Medium | DFS computing subtree sizes | Score = product of component sizes when node removed; use subtree sizes |
| 120 | [Tree Diameter (1245)](https://leetcode.com/problems/tree-diameter/) | Medium | Two-DFS technique for diameter | DFS from any node to find farthest; DFS from there gives diameter |
| 121 | [Critical Connections in a Network (1192)](https://leetcode.com/problems/critical-connections-in-a-network/) | Hard | Tarjan's bridge-finding algorithm | Bridge exists where low[v] > disc[u]; the quintessential Tarjan's problem |
| 122 | [Reconstruct Itinerary (332)](https://leetcode.com/problems/reconstruct-itinerary/) | Hard | Euler path via Hierholzer's algorithm | Greedily visit smallest airport; insert into result when stuck (reverse at end) |

### Pattern 10: Grid / Implicit Graphs (18 problems)

| # | Problem | Difficulty | Why This Problem | Key Insight |
|---|---------|-----------|-----------------|-------------|
| 123 | [Matrix Cells in Distance Order (1030)](https://leetcode.com/problems/matrix-cells-in-distance-order/) | Easy | BFS-like distance ordering on grid | BFS from center or sort all cells by Manhattan distance |
| 124 | [Robot Return to Origin (657)](https://leetcode.com/problems/robot-return-to-origin/) | Easy | Track position on implicit grid | Count L/R and U/D; return if both cancel out |
| 125 | [Where Will the Ball Fall (1706)](https://leetcode.com/problems/where-will-the-ball-fall/) | Medium | Simulate path through grid | Ball moves diagonally; stuck if adjacent board forms a V |
| 126 | [Count Servers that Communicate (1267)](https://leetcode.com/problems/count-servers-that-communicate/) | Medium | Row/column counting on grid | A server communicates if its row or column has another server |
| 127 | [Shortest Path in a Hidden Grid (1778)](https://leetcode.com/problems/shortest-path-in-a-hidden-grid/) | Medium | DFS to explore + BFS for shortest path | DFS to discover the grid; then BFS from start to target |
| 128 | [Minimum Path Cost in a Grid (2304)](https://leetcode.com/problems/minimum-path-cost-in-a-grid/) | Medium | DP/Dijkstra on grid with move costs | dp[row][col] = min cost to reach cell; process row by row |
| 129 | [Check if There is a Valid Path in a Grid (1391)](https://leetcode.com/problems/check-if-there-is-a-valid-path-in-a-grid/) | Medium | BFS/DFS with directional pipe matching | Each cell type has specific openings; check if connected from (0,0) to (m-1,n-1) |
| 130 | [Maximum Star Sum of a Graph (2497)](https://leetcode.com/problems/maximum-star-sum-of-a-graph/) | Medium | Greedy neighbor selection | For each node, take top-k positive neighbor values |
| 131 | [Minimum Cost Homecoming of a Robot in a Grid (2087)](https://leetcode.com/problems/minimum-cost-homecoming-of-a-robot-in-a-grid/) | Medium | Greedy path on grid | Optimal path goes straight toward home; sum row and column costs |
| 132 | [Minesweeper (529)](https://leetcode.com/problems/minesweeper/) | Medium | DFS/BFS reveal with mine counting | Reveal empty cells recursively; stop expansion at numbered cells |
| 133 | [Check if Move is Legal (1958)](https://leetcode.com/problems/check-if-move-is-legal/) | Medium | 8-direction line checking on grid | Check all 8 directions for valid bracket (opposite-same-opposite color pattern) |
| 134 | [Knight Probability in Chessboard (688)](https://leetcode.com/problems/knight-probability-in-chessboard/) | Medium | DFS/DP on knight moves | dp[step][r][c] = probability of being at (r,c) after step moves |
| 135 | [Out of Boundary Paths (576)](https://leetcode.com/problems/out-of-boundary-paths/) | Medium | DFS/DP counting exit paths | dp[step][r][c] = ways to go out of bounds from (r,c) in remaining steps |
| 136 | [Delete Nodes And Return Forest (1110)](https://leetcode.com/problems/delete-nodes-and-return-forest/) | Medium | DFS with deletion logic | Post-order DFS; if node deleted, its children become new roots |
| 137 | [Minimum Path Sum (64)](https://leetcode.com/problems/minimum-path-sum/) | Medium | DP on grid as shortest path | dp[i][j] = min cost to reach (i,j); only move right or down |
| 138 | [Unique Paths (62)](https://leetcode.com/problems/unique-paths/) | Medium | Grid path counting with DP | dp[i][j] = dp[i-1][j] + dp[i][j-1]; classic grid DP |
| 139 | [Unique Paths II (63)](https://leetcode.com/problems/unique-paths-ii/) | Medium | Grid path counting with obstacles | Same as Unique Paths but set dp=0 for obstacle cells |
| 140 | [Word Search II (212)](https://leetcode.com/problems/word-search-ii/) | Hard | Trie + DFS on grid | Build Trie from words; DFS on grid matching Trie paths; prune explored branches |

---

## Spaced Repetition System

After solving a problem, review it on this schedule:

| Days After Solving | Action |
|---|---|
| +1 day | Quick review: can you describe the approach? |
| +3 days | Re-solve from scratch (time yourself) |
| +7 days | Re-solve; if easy, mark "Mastered" |
| +14 days | Final review; should be automatic by now |

### The 3-Strike Rule for Reviews
- **Strike 1**: Needed a hint -> schedule another review in 3 days
- **Strike 2**: Couldn't start -> re-study the pattern, re-solve in 2 days
- **Strike 3**: Failed again -> go back to the pattern cheatsheet, do 2 easier problems from that pattern first

### Review-Only Days
Days **15, 30, 45, 60** are dedicated review days. On these days:
1. Pull all problems marked "Need Review" in your tracker
2. Re-solve as many as possible
3. Update statuses
4. Identify weak patterns and plan extra practice

---

## Difficulty Distribution

| Difficulty | Count | Percentage |
|---|---|---|
| Easy | 10 | 6.7% |
| Medium | 124 | 82.7% |
| Hard | 16 | 10.7% |
| **Total** | **150** | **100%** |

### Hard Problem Policy
Every Hard problem in this roadmap was selected because it meets ALL of these criteria:
1. **High acceptance rate** on LeetCode (relative to other Hards)
2. **Commonly asked in interviews** at top tech companies
3. **Teaches a unique, important concept** that can't be learned from Medium problems alone

---

## Progress Milestones

| Day | Milestone | Patterns Covered |
|---|---|---|
| Day 15 | 30 problems solved | Graph Basics, BFS |
| Day 30 | 60 problems solved | + DFS, Topological Sort |
| Day 45 | 90 problems solved | + Union-Find, Shortest Path |
| Day 60 | 120 problems solved | + MST, Bipartite, Advanced DFS |
| Day 75 | 150 problems solved | + Grid/Implicit, all patterns mastered |
