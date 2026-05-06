# Reusable Mega-Prompt: Generate a Mastery Roadmap

Use this prompt (with any AI) to generate a similar mastery roadmap for a different topic.

---

## The Prompt

```
Create a complete [TOPIC] mastery roadmap for LeetCode interview prep.

### Requirements:
- **150 curated problems** from LeetCode
- **~75 days** at 2 new problems/day + 1-2 reviews
- **[LANGUAGE]** as the primary language
- **Minimal Hard problems** -- only include Hards that have high acceptance rates, are commonly asked in interviews, AND teach unique concepts not learnable from Mediums
- Target split: ~10 Easy / ~124 Medium / ~16 Hard

### Pattern Families:
Identify 8-12 sub-patterns within [TOPIC]. For each pattern:
1. Concept explanation (2-3 paragraphs)
2. When to use (signal words)
3. Code template (complete, compilable in [LANGUAGE])
4. Key insight (one sentence)
5. Common mistakes (2-3 bullets)
6. Time/Space complexity

### Files to Generate:

1. **00-FULL-ROADMAP.md**: Prerequisites, problem-solving framework, pattern deep dives, full problem list with links and insights, spaced repetition system
2. **01-PROBLEM-TRACKER.csv**: Columns: Problem, Pattern, Difficulty, Status, Link, Why This Problem, Key Insight
3. **02-PATTERN-CHEATSHEET.md**: One-page quick reference for all patterns
4. **07-DAILY-SOLVE-SHEET.csv**: Day, Phase, Pattern, Problem, Difficulty, Type (New/Review), Link, Status
5. **07-DAILY-SOLVE-SHEET.xlsx**: Pre-formatted Excel with dropdowns, color coding, clickable links (use openpyxl)
6. **Cursor rules** (.cursor/rules/): tutor, daily coach, code reviewer, explainer, solution file conventions
7. **README.md**, **04-REUSABLE-PROMPT.md**, **05-CURSOR-GUIDE.md**, **06-NEW-MACHINE-SETUP.md**, **08-DAILY-WORKFLOW-GUIDE.md**

### Daily Schedule Rules:
- 2 new problems per day
- 1-2 review problems per day (from 3+ days ago)
- Review-only days at Days 15, 30, 45, 60
- Problems ordered easy-to-hard within each pattern
- Phases: Foundation (Days 1-21), Core (22-49), Advanced (50-74), Mastery (75)

### Quality Criteria:
- All LeetCode links must use real problem slugs
- Every problem appears exactly once as "New"
- The xlsx has: dark headers, alternating rows, difficulty colors (green/yellow/red), type colors (blue/purple), status dropdown with conditional formatting, frozen header, auto-filter
- Cursor rules reference CSV for AI reading, xlsx for user progress tracking
```

---

## Customization Tips

- **More problems**: Increase to 200 and extend to 100 days
- **Faster pace**: 3 problems/day over 50 days
- **Multiple languages**: Generate cheatsheet templates in each language
- **Topic ideas**: Dynamic Programming, Trees, Binary Search, Sliding Window, Greedy, Backtracking, Tries, Segment Trees, SQL, System Design
