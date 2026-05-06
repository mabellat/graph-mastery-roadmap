# Graph Algorithms Pattern Cheatsheet

> One-page quick reference for all 10 graph patterns in C++

---

## 1. Graph Representation

**Signal**: Building adjacency list/matrix, converting a problem into a graph

```cpp
// Adjacency list (unweighted)
vector<vector<int>> adj(n);
for (auto& e : edges) { adj[e[0]].push_back(e[1]); adj[e[1]].push_back(e[0]); }

// Adjacency list (weighted)
vector<vector<pair<int,int>>> adj(n);
for (auto& e : edges) { adj[e[0]].push_back({e[1], e[2]}); adj[e[1]].push_back({e[0], e[2]}); }
```

**Key Insight**: The hardest part is recognizing the implicit graph -- what are the nodes and edges?
**Mistakes**: Using matrix for sparse graphs | Forgetting both directions for undirected | 0-indexed vs 1-indexed

---

## 2. BFS (Breadth-First Search)

**Signal**: "Shortest path" (unweighted), "minimum steps", "nearest", level-order, multi-source spreading

```cpp
vector<int> dist(n, -1);
queue<int> q;
dist[src] = 0; q.push(src);
while (!q.empty()) {
    int u = q.front(); q.pop();
    for (int v : adj[u])
        if (dist[v] == -1) { dist[v] = dist[u] + 1; q.push(v); }
}
```

**Key Insight**: BFS guarantees shortest path in unweighted graphs. First visit = shortest distance.
**Mistakes**: Marking visited on pop (not push) | Not using multi-source for "spreading" problems | O(V+E)

---

## 3. DFS (Depth-First Search)

**Signal**: Connected components, "all paths", cycle detection, exhaustive exploration, flood fill

```cpp
// Recursive
void dfs(int u, vector<vector<int>>& adj, vector<bool>& vis) {
    vis[u] = true;
    for (int v : adj[u]) if (!vis[v]) dfs(v, adj, vis);
}

// Cycle detection (directed) -- 0=unvisited, 1=in-path, 2=done
bool hasCycle(int u, vector<vector<int>>& adj, vector<int>& state) {
    state[u] = 1;
    for (int v : adj[u]) {
        if (state[v] == 1) return true;
        if (state[v] == 0 && hasCycle(v, adj, state)) return true;
    }
    state[u] = 2; return false;
}
```

**Key Insight**: DFS naturally finds connected components. For directed cycle detection, use 3-state coloring.
**Mistakes**: Missing visited mark before recursion | Using 2-state for directed cycles | Stack overflow on large inputs | O(V+E)

---

## 4. Topological Sort

**Signal**: "Prerequisites", "dependencies", "ordering", DAG, "schedule"

```cpp
// Kahn's Algorithm (BFS-based)
vector<int> indeg(n, 0);
for (int u = 0; u < n; u++) for (int v : adj[u]) indeg[v]++;
queue<int> q;
for (int i = 0; i < n; i++) if (indeg[i] == 0) q.push(i);
vector<int> order;
while (!q.empty()) {
    int u = q.front(); q.pop();
    order.push_back(u);
    for (int v : adj[u]) if (--indeg[v] == 0) q.push(v);
}
// order.size() < n => cycle exists
```

**Key Insight**: Kahn's doubles as cycle detector -- if output < n nodes, there's a cycle.
**Mistakes**: Building graph in wrong direction | Not checking for cycles | O(V+E)

---

## 5. Union-Find (DSU)

**Signal**: "Connected", "group", "merge", dynamic connectivity, "are X and Y in same group?"

```cpp
class DSU {
    vector<int> p, r;
public:
    DSU(int n) : p(n), r(n, 0) { iota(p.begin(), p.end(), 0); }
    int find(int x) { return p[x] == x ? x : p[x] = find(p[x]); }
    bool unite(int x, int y) {
        int a = find(x), b = find(y);
        if (a == b) return false;
        if (r[a] < r[b]) swap(a, b);
        p[b] = a;
        if (r[a] == r[b]) r[a]++;
        return true;
    }
};
```

**Key Insight**: Near O(1) amortized with path compression + union by rank. Perfect for dynamic grouping.
**Mistakes**: Forgetting path compression | Using when static BFS/DFS suffices | O(alpha(n)) per op

---

## 6. Shortest Path (Weighted)

**Signal**: "Minimum cost", "cheapest", weighted edges, "shortest distance"

```cpp
// Dijkstra (non-negative weights)
vector<long long> dist(n, LLONG_MAX);
priority_queue<pair<long long,int>, vector<pair<long long,int>>, greater<>> pq;
dist[src] = 0; pq.push({0, src});
while (!pq.empty()) {
    auto [d, u] = pq.top(); pq.pop();
    if (d > dist[u]) continue;
    for (auto [v, w] : adj[u])
        if (dist[u] + w < dist[v]) { dist[v] = dist[u] + w; pq.push({dist[v], v}); }
}
```

**Key Insight**: Dijkstra = greedy BFS with priority queue. The `if (d > dist[u]) continue` is critical.
**Mistakes**: Using with negative weights | Forgetting stale-entry check | Using int (overflow) | Default max-heap

| Algorithm | When | Time |
|---|---|---|
| Dijkstra | Non-negative weights | O((V+E) log V) |
| Bellman-Ford | Negative weights | O(V*E) |
| Floyd-Warshall | All pairs, small V | O(V^3) |
| 0-1 BFS | Weights 0 or 1 only | O(V+E) |

---

## 7. Minimum Spanning Tree

**Signal**: "Minimum cost to connect all", "cheapest network"

```cpp
// Kruskal's: sort edges, add with DSU
sort(edges.begin(), edges.end()); // {weight, u, v}
DSU dsu(n); int total = 0;
for (auto& [w, u, v] : edges)
    if (dsu.unite(u, v)) total += w;
```

**Key Insight**: Kruskal = sort edges + DSU. Prim = grow from vertex + min-heap. MST != shortest paths.
**Mistakes**: Forgetting connectivity check | Not sorting for Kruskal's | O(E log E)

---

## 8. Bipartite / Graph Coloring

**Signal**: "Two groups", "divide into two sets", "two teams", odd cycle

```cpp
vector<int> color(n, -1);
bool bipartite = true;
for (int i = 0; i < n && bipartite; i++) {
    if (color[i] != -1) continue;
    queue<int> q; q.push(i); color[i] = 0;
    while (!q.empty() && bipartite) {
        int u = q.front(); q.pop();
        for (int v : adj[u]) {
            if (color[v] == -1) { color[v] = 1 - color[u]; q.push(v); }
            else if (color[v] == color[u]) bipartite = false;
        }
    }
}
```

**Key Insight**: Bipartite iff no odd-length cycle. 2-color with BFS; conflict = not bipartite.
**Mistakes**: Forgetting disconnected components | O(V+E)

---

## 9. Advanced DFS (Tarjan's)

**Signal**: "Bridges", "critical connections", "articulation points", "strongly connected components"

```cpp
int timer = 0;
vector<int> disc(n, -1), low(n);
vector<pair<int,int>> bridges;
function<void(int, int)> dfs = [&](int u, int par) {
    disc[u] = low[u] = timer++;
    for (int v : adj[u]) {
        if (v == par) continue;
        if (disc[v] == -1) { dfs(v, u); low[u] = min(low[u], low[v]);
            if (low[v] > disc[u]) bridges.push_back({u, v}); }
        else low[u] = min(low[u], disc[v]);
    }
};
for (int i = 0; i < n; i++) if (disc[i] == -1) dfs(i, -1);
```

**Key Insight**: Bridge at edge (u,v) when `low[v] > disc[u]` -- v can't reach above u via back edges.
**Mistakes**: Parent handling (skip parent, not all edges) | low[v] > disc[u] (bridge) vs >= (articulation) | O(V+E)

---

## 10. Grid / Implicit Graphs

**Signal**: 2D matrix, "island", "maze", grid traversal, 4/8 directions

```cpp
int dx[] = {0,0,1,-1}, dy[] = {1,-1,0,0};
auto valid = [&](int r, int c) { return r >= 0 && r < m && c >= 0 && c < n; };

// Grid BFS
queue<pair<int,int>> q;
q.push({sr, sc}); visited[sr][sc] = true;
while (!q.empty()) {
    auto [r, c] = q.front(); q.pop();
    for (int d = 0; d < 4; d++) {
        int nr = r+dx[d], nc = c+dy[d];
        if (valid(nr, nc) && !visited[nr][nc] && grid[nr][nc] == 1)
            { visited[nr][nc] = true; q.push({nr, nc}); }
    }
}
```

**Key Insight**: Grid cells = nodes, adjacent cells = edges. Flatten to 1D with `row * cols + col` for DSU.
**Mistakes**: Off-by-one bounds | Marking visited too late | Using 8 dirs when only 4 needed | O(M*N)
