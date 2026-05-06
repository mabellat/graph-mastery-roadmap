# Daily Workflow Guide

Your step-by-step daily process for the 75-day graph mastery roadmap.

---

## One-Time Setup

1. **Upload `07-DAILY-SOLVE-SHEET.xlsx` to Google Drive**
2. Open it in Google Sheets and bookmark it
3. Open `graph-mastery-roadmap/` folder in Cursor

---

## Full Day Walkthrough

### Step 1: Check Today's Problems (2 min)

Open Cursor chat and ask:
```
What should I solve today? I'm on Day 10.
```

The Daily Coach will show:
> **Day 10** | Phase: Foundation | Pattern: BFS
> - **New**: Rotting Oranges (994) - Medium | [link]
> - **New**: 01 Matrix (542) - Medium | [link]
> - **Review**: Flood Fill (733) - Easy | [link]

### Step 2: Open Google Sheets

Filter the xlsx by today's Day number. You'll see your problems with clickable links.

### Step 3: Solve New Problem 1 (30-40 min)

1. Click the LeetCode link
2. Read the problem. Spend 5 min thinking before coding.
3. Apply the 5-step framework:
   - Model the graph (nodes = cells, edges = adjacent cells)
   - Identify pattern (multi-source BFS for Rotting Oranges)
   - Check constraints (all rotten oranges are sources)
   - Code it
   - Verify edge cases
4. If stuck after 15 min, ask Cursor: *"I'm stuck on Rotting Oranges. I've built the graph but don't know where to start the BFS."*
5. Submit on LeetCode

### Step 4: Save Your Solution

Create `solutions/day10_rotting_oranges.cpp` with the header:
```cpp
/*
 * Problem: Rotting Oranges
 * LeetCode: 994
 * Pattern: BFS
 * Difficulty: Medium
 * Link: https://leetcode.com/problems/rotting-oranges/
 * Day: 10
 *
 * Approach: Multi-source BFS from all rotten oranges; level = minutes
 * Time: O(m*n)
 * Space: O(m*n)
 */
```

### Step 5: Solve New Problem 2 (30-40 min)

Repeat for the second problem.

### Step 6: Review Problem (15-20 min)

1. Open the review problem (Flood Fill from Day 9)
2. Try to re-solve from scratch without looking at your old solution
3. Time yourself -- aim for under 10 minutes for Easy, 20 for Medium
4. Score yourself:
   - **Solved clean**: Mark "Solved" in Google Sheets
   - **Needed a peek**: Mark "Need Review" -- you'll see it again
   - **Couldn't start**: Go back to the pattern cheatsheet, then retry tomorrow

### Step 7: Update Google Sheets (2 min)

In the xlsx Status column, pick from the dropdown:
- **Solved** (green) -- done, understood the pattern
- **In Progress** -- started but not finished
- **Need Review** (orange) -- solved but shaky, schedule another review
- **Not Started** (gray) -- haven't attempted yet

---

## First Day Walkthrough (Day 1)

1. Read `00-FULL-ROADMAP.md` sections: Prerequisites, Problem-Solving Framework, Pattern 1 (Graph Representation)
2. Open `02-PATTERN-CHEATSHEET.md` in a side tab
3. Solve: Find the Town Judge (997) - Easy
4. Solve: Find Center of Star Graph (1791) - Easy
5. These are warmups to get comfortable with the graph representation pattern
6. Save solutions, update Google Sheets

---

## Review Day Walkthrough (Days 15, 30, 45, 60)

No new problems. Focus entirely on reviews:

1. Open Google Sheets, filter for Status = "Need Review"
2. Also pull problems from 2+ weeks ago that you haven't reviewed
3. Re-solve each one from scratch
4. Apply the **3-Strike Rule**:
   - Strike 1: Needed a hint -> review again in 3 days
   - Strike 2: Couldn't start -> re-study the pattern, retry in 2 days
   - Strike 3: Failed again -> do 2 easier problems from that pattern first
5. Update statuses

---

## Quick Reference: Cursor Commands

| Stage | What to Ask Cursor |
|---|---|
| Planning | "What should I solve today? Day X" |
| Stuck | "I'm stuck on [problem]. I've tried [approach]." |
| Concept | "Explain [concept] with a small example" |
| Compare | "Compare BFS vs DFS for this problem" |
| Review | "Review my solution" (with .cpp open) |
| Progress | "How many problems have I solved?" |
| Pattern | "What pattern should I use for [problem description]?" |

---

## Weekly Rhythm

| Day | Activity |
|---|---|
| Mon-Fri | 2 new + 1-2 reviews (~90 min/day) |
| Sat | 2 new + catch up on any missed reviews |
| Sun | Light review day or rest |

---

## Tips

- **Don't spend more than 45 min on one problem** -- if stuck, study the solution, understand it, and mark "Need Review" to retry in 3 days
- **Pattern recognition > problem count** -- it's better to deeply understand 1 pattern than to rush through 5 problems
- **Review is non-negotiable** -- spaced repetition is what turns short-term memory into long-term mastery
- **Track your weak patterns** -- if you keep failing Union-Find problems, spend an extra day on that pattern
- **Celebrate milestones** -- Day 15 (30 problems), Day 30 (60 problems), Day 45 (90 problems), Day 60 (120 problems), Day 75 (150 problems!)
