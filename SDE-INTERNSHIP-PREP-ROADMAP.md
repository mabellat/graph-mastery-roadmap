# SDE Internship Preparation Roadmap (2026-2027)
## For MS CS @ USC | Targeting SDE1/SDE2 Internships | May 2026 - Jan 2027

---

## Table of Contents
1. [Interview Breakdown by Round](#1-interview-breakdown-by-round)
2. [DSA Topics & Study Order](#2-dsa-topics--study-order)
3. [System Design Preparation](#3-system-design-preparation)
4. [Behavioral Interview Prep](#4-behavioral-interview-prep)
5. [Projects & Resume](#5-projects--resume)
6. [Month-by-Month Timeline](#6-month-by-month-timeline)
7. [Company-Specific Prep](#7-company-specific-prep)
8. [Application Strategy](#8-application-strategy)
9. [Resources & References](#9-resources--references)

---

## 1. Interview Breakdown by Round

### SDE1 / Intern Interview (Typical Structure)
| Round | Duration | What's Tested |
|-------|----------|---------------|
| Online Assessment (OA) | 60-90 min | 2-3 LeetCode-style problems (Easy-Medium) |
| Coding Round 1 | 45-60 min | 1-2 algorithm problems, live coding |
| Coding Round 2 | 45-60 min | 1-2 algorithm problems, different patterns |
| Behavioral / Culture Fit | 30-45 min | STAR stories, teamwork, leadership |
| System Design (light) | 30-45 min | Basic design discussion (not always for interns) |

### SDE2 Interview (Additional Expectations)
- Deeper system design (full 45-60 min round)
- Expected to discuss tradeoffs, not just solve problems
- Questions about past project ownership and technical decisions
- Higher bar on code quality, edge cases, and optimization

### What Interviewers Actually Evaluate
- **Correctness:** Does your code work for all cases?
- **Communication:** Can you explain your thought process clearly?
- **Problem decomposition:** Can you break down a complex problem?
- **Tradeoff awareness:** Can you discuss time/space tradeoffs?
- **Coachability:** Can you take hints and adjust your approach?
- **Code quality:** Clean, readable, well-structured code

---

## 2. DSA Topics & Study Order

### Phase 1: Graphs (Current - July 2026)
You're already doing this with the 75-day graph mastery roadmap. Complete all 150 problems.

**Patterns to master:**
- Graph representation (adjacency list, matrix, edge list)
- BFS (single-source, multi-source, level-order, shortest path)
- DFS (connected components, cycle detection, backtracking)
- Topological Sort (Kahn's algorithm, DFS-based)
- Union-Find / Disjoint Set Union
- Shortest Path (Dijkstra, Bellman-Ford, Floyd-Warshall)
- Minimum Spanning Tree (Kruskal's, Prim's)
- Bipartite checking / Graph coloring
- Grid problems (islands, paths, flood fill)

### Phase 2: Arrays, Strings & Hashing (August 2026)
**Core patterns (50-60 problems):**
- Two Pointers (sorted arrays, palindromes)
- Sliding Window (fixed and variable size)
- Prefix Sum
- Hashing (frequency maps, two-sum patterns)
- String manipulation (anagrams, substrings)
- Sorting and custom comparators
- Kadane's algorithm (max subarray)

**Key problems:**
| Problem | Pattern |
|---------|---------|
| Two Sum (1) | Hashing |
| 3Sum (15) | Two Pointers |
| Longest Substring Without Repeating Characters (3) | Sliding Window |
| Minimum Window Substring (76) | Sliding Window |
| Group Anagrams (49) | Hashing |
| Product of Array Except Self (238) | Prefix |
| Merge Intervals (56) | Sorting |
| Trapping Rain Water (42) | Two Pointers |

**Resources:**
- NeetCode 150 list: https://neetcode.io/practice
- LeetCode study plans: https://leetcode.com/studyplan/
- "Grokking the Coding Interview" patterns: https://www.designgurus.io/course/grokking-the-coding-interview

### Phase 3: Trees & Heaps (September 2026)
**Core patterns (40-50 problems):**
- Binary Tree traversals (inorder, preorder, postorder, level-order)
- BST operations (search, insert, validate)
- Tree DFS (path sums, LCA, diameter)
- Heap / Priority Queue (top-k, merge k sorted)
- Trie (prefix matching, autocomplete)

**Key problems:**
| Problem | Pattern |
|---------|---------|
| Invert Binary Tree (226) | Tree DFS |
| Validate BST (98) | BST property |
| Lowest Common Ancestor (236) | Tree DFS |
| Binary Tree Level Order (102) | BFS |
| Serialize/Deserialize Tree (297) | Tree traversal |
| Kth Largest Element (215) | Heap |
| Merge K Sorted Lists (23) | Heap |
| Implement Trie (208) | Trie |

**Resources:**
- NeetCode Trees playlist: https://www.youtube.com/c/NeetCode
- "Blind 75" tree problems: https://leetcode.com/discuss/general-discussion/460599/blind-75-leetcode-questions

### Phase 4: Dynamic Programming (September - October 2026)
**Core patterns (50-60 problems):**
- 1D DP (climbing stairs, house robber, coin change)
- 2D DP (grid paths, longest common subsequence)
- Knapsack variants (0/1, unbounded, subset sum)
- String DP (edit distance, palindromes)
- Interval DP (burst balloons, matrix chain)
- State machine DP (buy/sell stock series)

**Key problems:**
| Problem | Pattern |
|---------|---------|
| Climbing Stairs (70) | 1D DP |
| House Robber (198) | 1D DP |
| Coin Change (322) | Unbounded Knapsack |
| Longest Increasing Subsequence (300) | 1D DP |
| Longest Common Subsequence (1143) | 2D DP |
| Edit Distance (72) | String DP |
| Partition Equal Subset Sum (416) | 0/1 Knapsack |
| Best Time to Buy and Sell Stock (121-series) | State Machine |

**Resources:**
- Aditya Verma DP playlist (YouTube): https://www.youtube.com/c/AdityaVermaTheProgrammer
- Striver's DP series: https://takeuforward.org/dynamic-programming/striver-dp-series/
- "Patterns for Coding Questions" by Fahim ul Haq

### Phase 5: Binary Search & Advanced (October 2026)
**Core patterns (20-30 problems):**
- Binary Search on sorted arrays
- Binary Search on answer (min/max optimization)
- Monotonic Stack (next greater element, histogram)
- Backtracking (permutations, combinations, subsets)
- Bit manipulation basics

**Key problems:**
| Problem | Pattern |
|---------|---------|
| Search in Rotated Sorted Array (33) | Binary Search |
| Koko Eating Bananas (875) | BS on Answer |
| Next Greater Element (496) | Monotonic Stack |
| Largest Rectangle in Histogram (84) | Monotonic Stack |
| Subsets (78) | Backtracking |
| Permutations (46) | Backtracking |
| N-Queens (51) | Backtracking |

**Total target: 300-400 problems across all topics by November.**

---

## 3. System Design Preparation

### For Interns / SDE1 (Lightweight Design)
You won't get a full system design round, but you may be asked:
- "How would you design a URL shortener?"
- "Design a basic chat application"
- "How would you build a rate limiter?"

**What to learn:**
- Client-server architecture basics
- REST API design
- Databases: SQL vs NoSQL, when to use each
- Caching basics (Redis, CDN)
- Load balancing concept
- Horizontal vs vertical scaling

### For SDE2 (Full System Design)
**Topics to study:**
| Topic | Example Problems |
|-------|-----------------|
| Scalability | URL shortener, TinyURL |
| Caching | Design a cache (LRU), CDN |
| Messaging | Design a notification system, chat |
| Storage | Design a key-value store |
| Search | Design a search autocomplete |
| Real-time | Design a live feed, collaborative editor |

### System Design Resources
| Resource | Type | Link |
|----------|------|------|
| "System Design Interview Vol 1" by Alex Xu | Book | https://www.amazon.com/System-Design-Interview-insiders-Second/dp/B08CMF2CQF |
| "System Design Interview Vol 2" by Alex Xu | Book | https://www.amazon.com/System-Design-Interview-Insiders-Guide/dp/1736049119 |
| ByteByteGo YouTube | Video | https://www.youtube.com/c/ByteByteGo |
| Grokking System Design | Course | https://www.designgurus.io/course/grokking-the-system-design-interview |
| System Design Primer (GitHub) | Free | https://github.com/donnemartin/system-design-primer |
| Gaurav Sen YouTube | Video | https://www.youtube.com/c/GauravSensei |

---

## 4. Behavioral Interview Prep

### Prepare 6-8 STAR Stories
**STAR = Situation, Task, Action, Result**

Cover these themes:
1. **Leadership:** A time you led a project or initiative
2. **Conflict resolution:** Disagreement with a teammate, how you resolved it
3. **Failure:** A time something went wrong and what you learned
4. **Ambiguity:** Working with unclear requirements
5. **Teamwork:** Collaborating on a difficult project
6. **Technical challenge:** A hard bug or system you debugged
7. **Time management:** Balancing multiple priorities
8. **Impact:** A time your work made a measurable difference

### Company-Specific Behavioral Focus
| Company | Focus Area |
|---------|------------|
| Amazon | 16 Leadership Principles (study ALL of them) |
| Google | "Googleyness" -- collaboration, intellectual humility |
| Meta | "Move fast," impact-driven, data-informed decisions |
| Apple | Attention to detail, craft, product thinking |
| Microsoft | Growth mindset, inclusivity, customer empathy |

### Behavioral Resources
| Resource | Link |
|----------|------|
| Amazon Leadership Principles | https://www.amazon.jobs/en/principles |
| STAR Method Guide | https://www.themuse.com/advice/star-interview-method |
| Dan Croitor YouTube (Amazon behavioral) | https://www.youtube.com/c/DanCroitor |
| "Cracking the Coding Interview" Ch. 6 | Behavioral section |

### Practice Tips
- **Say stories out loud** -- not just in your head
- **Time yourself** -- each story should be 2-3 minutes
- **Record yourself** and watch back
- **Do mock behavioral interviews** with friends or Pramp
- **Tailor stories per company** -- match their values

---

## 5. Projects & Resume

### What Makes a Strong Resume for Internships
- **2-3 substantial projects** (not just coursework)
- **Quantify impact** wherever possible ("reduced latency by 40%")
- **Tech stack variety** -- show you can learn
- **One deployed project** -- a live URL beats everything

### Project Ideas That Stand Out
| Project Type | Example | Why It's Good |
|-------------|---------|---------------|
| Full-stack web app | Task management with real-time updates | Shows end-to-end thinking |
| Systems project | Build a mini database or key-value store | Shows low-level understanding |
| Data pipeline | Real-time data processing with Kafka/Spark | Shows scale thinking |
| Open source contribution | Contribute to a popular repo | Shows collaboration |
| CLI tool / Developer tool | A useful dev productivity tool | Shows practical problem-solving |

### Resume Format Tips
- **One page only** (even with MS degree)
- **Education at top** (since you're a current student)
- **Skills section** with languages, frameworks, tools
- **Projects with bullet points:** What you built, what tech you used, what the result was
- Use action verbs: "Built," "Designed," "Implemented," "Optimized," "Reduced"

### Resume Resources
| Resource | Link |
|----------|------|
| Jake's Resume Template (LaTeX) | https://github.com/jakegut/resume |
| Overleaf Resume Templates | https://www.overleaf.com/latex/templates/tagged/cv |
| USC Viterbi Career Services | https://viterbicareers.usc.edu/ |

---

## 6. Month-by-Month Timeline

### May - July 2026: Foundation Phase
| Week | Focus | Goal |
|------|-------|------|
| May W3-4 | Graph roadmap (Days 8-20) | BFS/DFS mastery |
| Jun W1-2 | Graph roadmap (Days 21-35) | DFS, Topo Sort |
| Jun W3-4 | Graph roadmap (Days 36-50) | Union-Find, Shortest Path |
| Jul W1-2 | Graph roadmap (Days 51-65) | MST, Bipartite, Advanced |
| Jul W3-4 | Graph roadmap (Days 66-75) + review | Complete 150 graph problems |

**Side tasks:** Start 1 project, set up resume draft

### August 2026: Expand DSA
| Week | Focus | Goal |
|------|-------|------|
| Aug W1 | Arrays & Two Pointers | 15 problems |
| Aug W2 | Sliding Window & Prefix Sum | 15 problems |
| Aug W3 | Hashing & Strings | 15 problems |
| Aug W4 | Sorting, Binary Search intro | 15 problems |

**Side tasks:** Polish resume, start applying to early-bird postings, project #1 done

### September 2026: Trees + DP Start
| Week | Focus | Goal |
|------|-------|------|
| Sep W1 | Binary Tree traversals & BST | 15 problems |
| Sep W2 | Tree DFS, Heap, Priority Queue | 15 problems |
| Sep W3 | DP: 1D problems (stairs, robber, coins) | 15 problems |
| Sep W4 | DP: 2D problems (grid, LCS) | 15 problems |

**Side tasks:** System design basics (1 chapter/week of Alex Xu), applications open

### October 2026: DP + System Design + Behavioral
| Week | Focus | Goal |
|------|-------|------|
| Oct W1 | DP: Knapsack, String DP | 15 problems |
| Oct W2 | DP: Advanced (intervals, state machine) | 10 problems |
| Oct W3 | Binary Search, Monotonic Stack, Backtracking | 15 problems |
| Oct W4 | Mixed practice + system design | Timed practice sets |

**Side tasks:** Behavioral stories written and practiced, mock interviews begin (1x/week)

### November 2026: Interview Mode
| Week | Focus | Goal |
|------|-------|------|
| Nov W1 | Mock interviews (2x/week), mixed LC | Simulate real interviews |
| Nov W2 | Company-specific prep (tag problems on LC) | Target top 5 companies |
| Nov W3 | System design practice, weak area review | Fill gaps |
| Nov W4 | Light review, rest before interviews | Stay sharp, don't burn out |

**Side tasks:** Apply to 50-100+ companies, networking events at USC

### December 2026 - January 2027: Interview Season
- Active interviewing
- Continue light practice (1-2 problems/day)
- Post-interview reflection and adjustment
- Follow up with recruiters

---

## 7. Company-Specific Prep

### Google
- **Coding:** Medium-Hard LeetCode, emphasis on optimization and follow-ups
- **Behavioral:** "Googleyness" -- teamwork, humility, comfort with ambiguity
- **Style:** Interviewers want to see your thought process, not just the answer
- **Prep:** Practice thinking out loud while solving problems
- **Resource:** https://www.techinterviewhandbook.org/software-engineering-interview-guide/

### Amazon
- **Coding:** Medium LeetCode, clean working code preferred over optimal
- **Behavioral:** 16 Leadership Principles -- prepare 2 stories per principle
- **System Design:** OOD (Object-Oriented Design) common for SDE1
- **Prep:** Practice LP stories obsessively
- **Resource:** https://www.amazon.jobs/en/landing_pages/in-person-interview

### Meta (Facebook)
- **Coding:** Medium-Hard, fast-paced (2 problems in 45 min)
- **Behavioral:** "Move fast," impact, how you handle conflict
- **System Design:** Focus on scale and real-time systems
- **Prep:** Speed practice -- solve mediums in under 20 min
- **Resource:** https://www.metacareers.com/swe-prep-onsite/

### Microsoft
- **Coding:** Medium LeetCode, emphasis on clean code and communication
- **Behavioral:** Growth mindset, collaboration, inclusivity
- **System Design:** Practical, product-focused design
- **Prep:** Practice explaining tradeoffs clearly
- **Resource:** https://careers.microsoft.com/v2/global/en/hiring-tips

### Apple
- **Coding:** Medium-Hard, domain-specific questions possible
- **Behavioral:** Craft, attention to detail, product intuition
- **System Design:** Focus on real-world constraints and user experience
- **Prep:** Study the team you're applying to -- questions may be team-specific

---

## 8. Application Strategy

### Key Numbers
- Apply to **50-100+ companies** (success rate is ~15-20%)
- **70% of interns** at top companies receive return offers
- Start applying in **August-September** for Summer 2027 internships
- FAANG applications open **first** -- don't miss deadlines

### Where to Apply
**Tier 1 (FAANG+):** Google, Amazon, Meta, Apple, Microsoft, Netflix
**Tier 2 (Top Tech):** Uber, Stripe, Databricks, Palantir, Bloomberg, Coinbase, Roblox, LinkedIn, Airbnb, Snowflake, Confluent
**Tier 3 (Great Companies):** Salesforce, VMware, Intuit, Adobe, PayPal, Square, Twilio, Cloudflare, MongoDB, Elastic
**Tier 4 (Startups & Mid-size):** YC companies, Series B-D startups, local LA tech companies

### Application Channels
| Channel | Notes |
|---------|-------|
| Company career pages | Apply directly, earliest access |
| USC Handshake | University-exclusive postings |
| LinkedIn | Network + apply, follow recruiters |
| Referrals | Ask USC alumni, LinkedIn connections |
| USC Career Fairs | Attend every one (Fall is critical) |
| Blind / TeamBlind | Referral threads, salary info |

### Networking Tips
- Attend USC Viterbi career fairs and tech talks
- Join USC CS clubs and hackathons
- Connect with USC alumni at target companies on LinkedIn
- Message recruiters directly (keep it brief and professional)
- Contribute to open source for organic visibility

---

## 9. Resources & References

### Books
| Book | What It Covers |
|------|----------------|
| "Cracking the Coding Interview" by Gayle McDowell | DSA, behavioral, system design basics |
| "System Design Interview Vol 1 & 2" by Alex Xu | System design deep dives |
| "Elements of Programming Interviews" by Adnan Aziz | Advanced algorithm problems |
| "Designing Data-Intensive Applications" by Martin Kleppmann | Distributed systems (SDE2+) |

### Online Platforms
| Platform | Link | Use For |
|----------|------|---------|
| LeetCode | https://leetcode.com | Problem practice |
| NeetCode | https://neetcode.io | Curated lists + video explanations |
| Striver's A2Z Sheet | https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2/ | Structured DSA course |
| Grokking Coding Interview | https://www.designgurus.io | Pattern-based learning |
| Pramp | https://www.pramp.com | Free mock interviews |
| Interviewing.io | https://interviewing.io | Anonymous mock interviews |
| System Design Primer | https://github.com/donnemartin/system-design-primer | Free system design guide |

### YouTube Channels
| Channel | Best For |
|---------|----------|
| NeetCode | DSA problem walkthroughs |
| Striver (take U forward) | DSA in C++ |
| ByteByteGo | System design |
| Gaurav Sen | System design |
| Aditya Verma | Dynamic Programming |
| Dan Croitor | Amazon behavioral prep |
| Clément Mihailescu (AlgoExpert) | Interview tips & motivation |

### USC-Specific Resources
| Resource | Link |
|----------|------|
| Viterbi Career Services | https://viterbicareers.usc.edu/ |
| USC Handshake | https://usc.joinhandshake.com/ |
| USC CS Department Events | Check department mailing lists |
| USC ACM / Competitive Programming Club | Great for practice |

---

## Quick Reference: The 80/20 Rule

**80% of your prep time should go to:**
1. Solving LeetCode problems (300-400 total)
2. Practicing explaining solutions out loud
3. Behavioral STAR stories (6-8 well-practiced stories)

**20% goes to:**
1. System design basics
2. Resume polish
3. Networking and applications
4. Mock interviews

---

## Final Checklist Before Interview Season

- [ ] 300+ LeetCode problems solved across all patterns
- [ ] Can solve most Mediums in 20-25 min, most Hards in 35-40 min
- [ ] 6-8 behavioral STAR stories prepared and practiced out loud
- [ ] System design: can discuss 3-4 common designs with tradeoffs
- [ ] Resume polished, 1 page, with 2-3 strong projects
- [ ] 5+ mock interviews completed (coding + behavioral)
- [ ] Applied to 50+ companies
- [ ] Can explain thought process clearly while solving problems

---

*Generated: May 2026 | For: MS CS @ USC | Target: Summer 2027 SDE Internships*
*This is a living document -- update as you progress through each phase.*
