# Graph Algorithms Mastery Roadmap

> 150 curated LeetCode problems | 75 days | 2 problems/day | C++ | AI-tutored with Cursor

Master graph algorithms for coding interviews with a structured, pattern-based approach.

## Stats

| Metric | Value |
|---|---|
| Total Problems | 150 |
| Duration | ~75 days |
| Pace | 2 new problems/day + reviews |
| Patterns | 10 |
| Language | C++ |
| Difficulty | 10 Easy / 124 Medium / 16 Hard |

## Files

| File | Description |
|---|---|
| `00-FULL-ROADMAP.md` | Complete guide: prerequisites, framework, pattern deep dives, all 150 problems |
| `01-PROBLEM-TRACKER.csv` | Master reference with problem details, status, links, and key insights |
| `02-PATTERN-CHEATSHEET.md` | One-page quick reference for all 10 patterns with C++ templates |
| `04-REUSABLE-PROMPT.md` | Mega-prompt to generate similar roadmaps for other topics |
| `05-CURSOR-GUIDE.md` | How to use this roadmap with Cursor IDE |
| `06-NEW-MACHINE-SETUP.md` | Setup instructions for a new machine |
| `07-DAILY-SOLVE-SHEET.csv` | Daily schedule (for Cursor AI / Notion import) |
| `07-DAILY-SOLVE-SHEET.xlsx` | **Primary daily driver** -- pre-formatted with dropdowns and color coding |
| `08-DAILY-WORKFLOW-GUIDE.md` | Step-by-step daily workflow with examples |
| `.cursor/rules/` | 5 Cursor AI rules (tutor, coach, reviewer, explainer, solution conventions) |
| `solutions/` | Your solution files go here |

## Quick Start

1. **Upload `07-DAILY-SOLVE-SHEET.xlsx` to Google Drive** -- open in Google Sheets. Everything is pre-formatted: dropdowns, color coding, clickable links, filters.
2. **Read `00-FULL-ROADMAP.md`** -- understand the 10 patterns and the problem-solving framework.
3. **Keep `02-PATTERN-CHEATSHEET.md` open** -- reference it while solving.
4. **Ask Cursor: "What should I solve today?"** -- the Daily Coach rule reads your schedule.
5. **Solve problems, save to `solutions/`**, update your status in Google Sheets.

## Google Sheets Setup

1. Upload `07-DAILY-SOLVE-SHEET.xlsx` to Google Drive
2. Open with Google Sheets -- all formatting is preserved automatically
3. Filter by Day to see today's problems
4. Use the Status dropdown to track progress (Not Started / In Progress / Solved / Need Review)
5. Links are clickable -- jump straight to LeetCode

## Notion Setup (Alternative)

Import `07-DAILY-SOLVE-SHEET.csv` as a Notion database. Add a Status column with select options: Not Started, In Progress, Solved, Need Review.

## Using with Cursor

Open this folder in Cursor. The `.cursor/rules/` directory contains 5 AI rules that activate automatically:

- **Graph Tutor**: Socratic guide that helps without spoiling solutions
- **Daily Coach**: Tells you what to solve today based on `07-DAILY-SOLVE-SHEET.csv`
- **Code Reviewer**: Reviews your C++ solutions for correctness and optimization
- **Concept Explainer**: Breaks down graph concepts with analogies and ASCII art
- **Solution Files**: Enforces naming conventions and headers for solution files

### Starter Prompts

- "What should I solve today?" (Day X)
- "I'm stuck on Number of Islands"
- "Explain Dijkstra's algorithm like I'm five"
- "Review my solution" (with a `.cpp` file open)
- "Compare BFS vs DFS for this problem"

## Setting Up on a New Machine

See `06-NEW-MACHINE-SETUP.md` for full instructions.

## 10 Graph Patterns

1. **Graph Representation** -- adjacency list/matrix, implicit graphs
2. **BFS** -- shortest path (unweighted), multi-source BFS
3. **DFS** -- components, cycles, backtracking
4. **Topological Sort** -- dependencies, DAG ordering
5. **Union-Find (DSU)** -- dynamic connectivity, grouping
6. **Shortest Path** -- Dijkstra, Bellman-Ford, Floyd-Warshall
7. **Minimum Spanning Tree** -- Kruskal's, Prim's
8. **Bipartite / Graph Coloring** -- 2-coloring, odd cycles
9. **Advanced DFS** -- Tarjan's bridges, Euler paths
10. **Grid / Implicit Graphs** -- flood fill, matrix BFS/DFS
