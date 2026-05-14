# Backtracking DFS

> Build a solution step by step, and when you hit a dead end or find an answer, undo the last step and try the next option.

---

## Real-World Analogy

You're in a maze with a ball of yarn. You walk forward, unrolling yarn as you go. When you hit a dead end, you follow the yarn back to the last fork and try a different path. When you find the exit, you write down the path. Then you go back and try other routes.

---

## The 3 Steps (Choose → Explore → Undo)

```cpp
void dfs(int node, int target, vector<vector<int>>& graph,
         vector<int>& path, vector<vector<int>>& result) {

    path.push_back(node);          // 1. CHOOSE: add this node

    if (node == target) {
        result.push_back(path);    //    GOAL: save a copy of the path
    } else {
        for (int next : graph[node]) {
            dfs(next, target, graph, path, result);  // 2. EXPLORE
        }
    }

    path.pop_back();               // 3. UNDO: backtrack
}
```

- **Choose** — add the current node to the path
- **Explore** — recurse into each neighbor
- **Undo** — pop the node off before returning (backtrack)

`path` is a single shared vector that grows and shrinks. When we hit the target, `result.push_back(path)` takes a **snapshot** (copy) of its current state.

---

## Traced Example

### Graph

```
    0 --> 1 --> 3
    |           ^
    +--> 2 -----+

graph = [[1,2], [3], [3], []]
target = 3
```

We want **all paths** from `0` to `3`.

### Recursion Tree

```
CALL dfs(0)
│  push 0 → path=[0]
│  0 ≠ 3 → explore neighbors [1, 2]
│
├── CALL dfs(1)
│   │  push 1 → path=[0,1]
│   │  1 ≠ 3 → explore neighbors [3]
│   │
│   └── CALL dfs(3)
│       │  push 3 → path=[0,1,3]
│       │  3 == 3  ★ SAVE [0,1,3]
│       │  pop 3  → path=[0,1]
│       └── RETURN
│   │
│   pop 1 → path=[0]
│   └── RETURN
│
├── CALL dfs(2)
│   │  push 2 → path=[0,2]
│   │  2 ≠ 3 → explore neighbors [3]
│   │
│   └── CALL dfs(3)
│       │  push 3 → path=[0,2,3]
│       │  3 == 3  ★ SAVE [0,2,3]
│       │  pop 3  → path=[0,2]
│       └── RETURN
│   │
│   pop 2 → path=[0]
│   └── RETURN
│
pop 0 → path=[]
└── RETURN
```

### Step-by-Step Table

| Step | Action       | path        | result                        |
|------|-------------|-------------|-------------------------------|
| 1    | push 0      | `[0]`       | `[]`                          |
| 2    | push 1      | `[0,1]`     | `[]`                          |
| 3    | push 3      | `[0,1,3]`   | `[]`                          |
| 4    | ★ HIT TARGET | `[0,1,3]`   | `[[0,1,3]]`                   |
| 5    | pop 3       | `[0,1]`     | `[[0,1,3]]`                   |
| 6    | pop 1       | `[0]`       | `[[0,1,3]]`                   |
| 7    | push 2      | `[0,2]`     | `[[0,1,3]]`                   |
| 8    | push 3      | `[0,2,3]`   | `[[0,1,3]]`                   |
| 9    | ★ HIT TARGET | `[0,2,3]`   | `[[0,1,3], [0,2,3]]`          |
| 10   | pop 3       | `[0,2]`     | `[[0,1,3], [0,2,3]]`          |
| 11   | pop 2       | `[0]`       | `[[0,1,3], [0,2,3]]`          |
| 12   | pop 0       | `[]`        | `[[0,1,3], [0,2,3]]`          |

**Final result**: `[[0,1,3], [0,2,3]]`

---

## Why No Visited Array in a DAG?

In a DAG (Directed Acyclic Graph), there are **no cycles**. You can never revisit a node on the same path, so there's no risk of infinite recursion. You skip the visited tracking entirely.

In a graph **with cycles**, you'd mark visited before recursing and unmark after:

```cpp
vis[node] = true;
// ... recurse ...
vis[node] = false;  // unmark for other paths
```

---

## When to Use Backtracking DFS

Signal words in problem statements:

- "Find **all** paths"
- "Enumerate every combination"
- "List all possible routes"
- "Return all valid configurations"

---

## Complexity

- **Time**: O(2^N × N) in worst case — exponential, because there can be exponentially many paths
- **Space**: O(N) for the recursion stack + path vector

This is expected. When a problem asks for "all paths", the output itself is exponential.
