# Using This Roadmap with Cursor

## What is Cursor?

Cursor is an AI-powered code editor (fork of VS Code) that can read your project files and follow custom rules. This roadmap includes 5 Cursor rules that turn it into a personalized graph algorithms tutor.

## Setup

1. **Open the folder**: File > Open Folder > select `graph-mastery-roadmap/`
2. The `.cursor/rules/` directory is auto-detected. The 5 rules activate based on context.

## The 5 AI Rules

### 1. Graph Tutor (`graph-tutor.mdc`) -- Always Active
Your Socratic tutor. It knows the 5-step graph problem-solving framework and will guide you without spoiling solutions.

**Try**: "I'm working on Number of Islands. Where do I start?"

### 2. Daily Coach (`graph-daily-coach.mdc`) -- Always Active
Manages your schedule. Reads `07-DAILY-SOLVE-SHEET.csv` to tell you what to solve today.

**Try**: "What should I solve today? I'm on Day 5."

### 3. Code Reviewer (`graph-code-review.mdc`) -- Active on .cpp Files
Reviews your C++ solutions for correctness, complexity, and C++ best practices.

**Try**: Open a solution file and ask "Review my solution."

### 4. Concept Explainer (`graph-explain-like-five.mdc`) -- Always Active
Explains graph concepts with analogies, ASCII art, and step-by-step traces.

**Try**: "Explain Dijkstra's algorithm with a small example."

### 5. Solution Files (`graph-solution-files.mdc`) -- Active in solutions/
Enforces naming conventions and file headers for your solution files.

**Try**: Create a new file in `solutions/` and it will guide the format.

## Daily Workflow with Cursor

### Morning (2 minutes)
```
You: "What should I solve today? I'm on Day 10."
Cursor: Shows today's problems with links, pattern, and difficulty.
```

### Solving (30-40 min per problem)
```
You: "I'm working on Rotting Oranges. I'm stuck."
Cursor: "What have you tried so far? What are the nodes and edges?"
You: "I built an adjacency list but I'm not sure about multi-source BFS."
Cursor: "Think about this: what if you push ALL rotten oranges into the queue at the start?"
```

### After Solving
```
You: Save to solutions/day10_rotting_oranges.cpp
Cursor: "Nice work! This reinforces multi-source BFS. Update your status in Google Sheets."
```

### Review
```
You: "Review my solution" (with file open)
Cursor: Checks correctness, complexity, C++ style, and compares to expected approach.
```

## Tips

- **Keep `02-PATTERN-CHEATSHEET.md` open** in a side tab for quick reference
- **Use the Agent mode** (Ctrl/Cmd + L) for longer conversations
- **Save solutions consistently** -- the file naming convention helps Cursor track your progress
- **Don't ask for answers directly** -- the tutor rule is designed to guide, not spoil
