# New Machine Setup

Get the graph mastery roadmap running on a new machine in 5 minutes.

## Prerequisites

Install these if not already present:

### 1. Git
```bash
# macOS
brew install git

# Ubuntu/Debian
sudo apt install git

# Windows
# Download from https://git-scm.com/downloads
```

### 2. Cursor IDE
Download from [cursor.com](https://cursor.com). Install and open.

### 3. C++ Compiler
```bash
# macOS (comes with Xcode command line tools)
xcode-select --install

# Ubuntu/Debian
sudo apt install g++

# Windows
# Install MinGW or use WSL
```

### 4. Python 3 + openpyxl (for regenerating xlsx)
```bash
pip3 install openpyxl
```

## Clone the Repository

```bash
cd ~/Desktop/Personal_upskill
git clone <your-repo-url> graph-mastery-roadmap
```

Or if copying manually, ensure you have ALL these files:

```
graph-mastery-roadmap/
  .cursor/rules/
    graph-tutor.mdc
    graph-daily-coach.mdc
    graph-code-review.mdc
    graph-explain-like-five.mdc
    graph-solution-files.mdc
  solutions/
    .gitkeep
    (your .cpp solution files)
  00-FULL-ROADMAP.md
  01-PROBLEM-TRACKER.csv
  02-PATTERN-CHEATSHEET.md
  04-REUSABLE-PROMPT.md
  05-CURSOR-GUIDE.md
  06-NEW-MACHINE-SETUP.md
  07-DAILY-SOLVE-SHEET.csv
  07-DAILY-SOLVE-SHEET.xlsx
  08-DAILY-WORKFLOW-GUIDE.md
  README.md
```

## Open in Cursor

1. Open Cursor
2. File > Open Folder > select `graph-mastery-roadmap/`
3. The `.cursor/rules/` are auto-detected

## Verify Everything Works

Run these 4 test prompts in Cursor chat:

1. **"What should I solve today? I'm on Day 1."**
   - Expected: Lists Find the Town Judge and Find Center of Star Graph with links

2. **"I'm stuck on Number of Islands."**
   - Expected: Socratic hints, not a direct solution

3. **"Explain BFS vs DFS."**
   - Expected: Side-by-side comparison with analogies

4. **"How many problems have I solved?"**
   - Expected: Reads tracker CSV and shows 0/150

## Sync Progress

Your progress lives in two places:
- `07-DAILY-SOLVE-SHEET.xlsx` (Google Sheets -- Status dropdown)
- `01-PROBLEM-TRACKER.csv` (local -- for Cursor AI to read)

To sync across machines:
1. Push solution files and updated CSVs to git
2. Keep the xlsx in Google Drive (always in sync)

## Troubleshooting

| Issue | Fix |
|---|---|
| Cursor rules not working | Check `.cursor/rules/` folder exists with 5 `.mdc` files |
| Coach doesn't know my schedule | Ensure `07-DAILY-SOLVE-SHEET.csv` is in the root folder |
| Can't compile C++ | Run `g++ --version` to verify compiler is installed |
| xlsx looks wrong | Re-run the xlsx generation script (see `04-REUSABLE-PROMPT.md`) |
