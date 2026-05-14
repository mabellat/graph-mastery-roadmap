# Topological Sort + DP on DAGs

> Process nodes in dependency order so that when you compute a value for a node, all its dependencies are already done.

---

## Real-World Analogy

Getting dressed in the morning. You can't put shoes on before socks. You can't wear a jacket before a shirt. Topo sort gives you a valid dressing order. DP on top answers questions like "what's the longest chain of clothing I have to put on?"

---

## Kahn's Algorithm (BFS-based Topo Sort)

```cpp
// Step 1: Count indegrees
vector<int> indeg(n, 0);
for (int u = 0; u < n; u++)
    for (int v : adj[u])
        indeg[v]++;

// Step 2: Push all indegree-0 nodes
queue<int> q;
for (int i = 0; i < n; i++)
    if (indeg[i] == 0) q.push(i);

// Step 3: Process
vector<int> order;
while (!q.empty()) {
    int u = q.front(); q.pop();
    order.push_back(u);
    for (int v : adj[u])
        if (--indeg[v] == 0) q.push(v);
}

// Cycle detection
if (order.size() < n) {
    // CYCLE EXISTS — topo sort impossible
}
```

---

## Traced Example

### Graph

```
    0 --> 1 --> 3
    |     |
    v     v
    2 --> 4
```

### Step 1: Count Indegrees

| Node | 0 | 1 | 2 | 3 | 4 |
|------|---|---|---|---|---|
| Indeg| 0 | 1 | 1 | 1 | 2 |

### Step 2: Queue Starts With Indegree-0 Nodes

```
queue = [0]
```

### Step 3: Process

| Pop  | order           | Reduce indegree of        | Push to queue |
|------|-----------------|--------------------------|---------------|
| 0    | `[0]`           | 1 → 0, 2 → 0            | 1, 2          |
| 1    | `[0,1]`         | 3 → 0, 4 → 1            | 3             |
| 2    | `[0,1,2]`       | 4 → 0                   | 4             |
| 3    | `[0,1,2,3]`     | (no neighbors)           | —             |
| 4    | `[0,1,2,3,4]`   | (no neighbors)           | —             |

**Topo order**: `[0, 1, 2, 3, 4]`

`order.size() == 5 == n` → No cycle.

---

## Adding DP on Top

Once you have the topo order, you can compute things like **longest path**, **max value along any path**, or **count of paths**.

### Example: Longest Path in the DAG

Each edge has weight 1. What's the longest path starting from any node?

```cpp
vector<int> dp(n, 1);  // each node is a path of length 1

for (int u : order) {
    for (int v : adj[u]) {
        dp[v] = max(dp[v], dp[u] + 1);
    }
}

int longest = *max_element(dp.begin(), dp.end());
```

### Trace

Process in topo order `[0, 1, 2, 3, 4]`:

| Process node | Update            | dp                    |
|-------------|-------------------|-----------------------|
| start       | —                 | `[1, 1, 1, 1, 1]`    |
| 0           | dp[1]=max(1,2)=2, dp[2]=max(1,2)=2 | `[1, 2, 2, 1, 1]` |
| 1           | dp[3]=max(1,3)=3, dp[4]=max(1,3)=3 | `[1, 2, 2, 3, 3]` |
| 2           | dp[4]=max(3,3)=3  | `[1, 2, 2, 3, 3]`    |
| 3           | (no neighbors)    | `[1, 2, 2, 3, 3]`    |
| 4           | (no neighbors)    | `[1, 2, 2, 3, 3]`    |

**Longest path = 3** (path: 0 → 1 → 3 or 0 → 1 → 4)

---

## Why Topo Order Makes DP Work

When you process node `v`, every node that has an edge **into** `v` has already been processed. So `dp[v]` has all the information it needs from its predecessors. No need to revisit anything.

Without topo order, you might process `v` before its predecessors, and `dp[v]` would be wrong.

---

## Cycle Detection

If `order.size() < n`, some nodes never reached indegree 0. They're stuck in a cycle — each one is waiting on another. Topo sort is **impossible** on graphs with cycles.

This makes Kahn's algorithm a free cycle detector.

---

## When to Use

Signal words in problem statements:

- "Prerequisites" / "dependencies"
- "Ordering" / "schedule"
- "Can all courses be finished?" (cycle detection)
- "Minimum semesters" / "parallel tasks" (topo sort + level counting)
- "Longest/shortest path in a DAG" (topo sort + DP)
- "Maximum value along any path" (topo sort + DP)

---

## Backtracking DFS vs Topo Sort + DP

| | Backtracking DFS | Topo Sort + DP |
|---|---|---|
| **Goal** | Find ALL paths/solutions | Compute optimal value along paths |
| **Approach** | Explore every branch, undo, repeat | Process in order, accumulate |
| **Time** | Exponential (all paths) | O(V+E) |
| **Use when** | "enumerate", "list all" | "max/min", "count", "can it be done" |

---

## Complexity

- **Kahn's Topo Sort**: O(V + E) time, O(V) space
- **DP pass**: O(V + E) time (visit each edge once)
- **Total**: O(V + E)
