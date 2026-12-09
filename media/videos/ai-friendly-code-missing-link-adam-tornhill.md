---
type: media
title: 'AI-Friendly Code: The Missing Link for Speed with Quality'
media_type: video
date: '2026-11-04'
video_id: ciRTdOIhNCc
speaker: Adam Tornhill
conference: GOTO Copenhagen 2026
duration: '44:42'
source_kind: mcp:put_page
ingested_via: mcp:put_page
ingested_at: '2026-12-09T08:28:13.411Z'
trust_tier: agent_written
tags:
  - agentic-coding
  - behavioral-code-analysis
  - code-quality
  - legacy-refactoring
  - statistics
---

## VIDEO OVERVIEW

**Speaker:** Adam Tornhill (Behavioral Code Analysis expert, author)  
**Conference:** GOTO Copenhagen 2026  
**Topic:** How to build AI-friendly code that maintains quality at speed  
**Key Premise:** Code quality is a business problem, not just a technical one. AI agents expose this problem acutely.

---

## PART 1: THE AI CODING PARADOX

### Personal Context: 40 Years of Programming

**Adam's Background:**
- 40 years programming (celebrating anniversary in 2027)
- **September 2025:** Wrote last line of code by hand
- **Since then:** 100% agentic development
- **Result:** Produced more software in past 12 months than in decades prior

### The Core Paradox

**Claim:** Developing software with agents is **significantly harder than writing code manually.**

**Question:** If it's harder, why do it?

**Answer:** The business case is overwhelming.

---

## KEY STATISTICS: SPEED VS. QUALITY

### Statistic #1: Initial Speed Boost

**Finding:** Teams experience **2-3X faster task completion** (tracked by Adam's team)

**Example:** Tasks that took X hours now take X/2.5 to X/3 hours

**Benefit:** Enables previously impossible features

---

### Statistic #2: The Quality Problem (41% More Defects)

**Study:** Research from late 2025 on real production data  
**Finding:** Developers with AI coding tools produce **41% more defects**

**The Equation:**
- Speed: +2-3X faster
- Quality: -41% defects (gets worse)

**This is a problem.** ❌

---

### Statistic #3: The Velocity Cliff (200% → Negative)

**Study:** 1,000+ open-source projects, 2-month tracking

**Timeline:**
- **Week 1-2:** Velocity up **200%** (amazing!)
- **Week 2-4:** Velocity gains plateau
- **Week 5-8:** Fully canceled out and then **becomes negative**
- **At 2 months:** Projects **slower** with AI than pre-AI

**Root Cause:** Massive increase in **accidental code complexity**

**AI Problem:** Writes code it cannot safely modify itself (self-harm mode)

---

### Statistic #4: Code Health Matters (10X Speed Difference)

**Study:** "Code Red: The Business Impact of Code Quality" (pre-AI, still relevant)

**Finding:** Healthy code is **up to 10X faster** to modify

**Comparison:**
- Working on healthy code (green): Fast
- Working on unhealthy code (red technical debt): 10X slower

**For the same task complexity and codebase size.**

---

### Statistic #5: Defect Risk with Healthy Code (15X Safer)

**Finding:** Healthy code reduces defect risk by **up to 15X**

**Why:** Easier to change, safer changes = fewer bugs

---

## PART 2: CODE HEALTH & AI SENSITIVITY

### The Code Health Scale: 1.0 to 10.0

**Scale:**
- **10.0:** Perfect code (AI-friendly)
- **9.5+:** Sweet spot for AI agents (goal)
- **9.0:** Readable by humans (but AI already 60% defect risk)
- **Below 9.0:** Risky, increasingly unmanageable
- **Average codebase:** **5.15** (alarmingly low)

### Statistic #6: AI Sensitivity to Code Quality (60% Defect Risk at 9.0)

**Study:** "Code for Machines" paper by Adam's team

**Dataset:** Competitive programming (automated tests = clear pass/fail)

**Finding:** **AI is MORE sensitive to code quality than humans**

**Key Numbers:**
- Code health 9.0 (good for humans) → AI defect risk already +60%
- Code health 9.5-10.0 needed to keep AI defect risk in check
- **Humans can work at 9.0; AI needs 9.5+**

**Graph relationship:** As code health decreases, AI break rate (bug rate) climbs steeply

---

## PART 3: PRODUCTION DATA — THE AI WHIPLASH

### Statistic #7: AI Whiplash Report (Real Production Data, Summer 2026)

**Source:** Telemetry from real production systems

**Bugs:** Up **54%**

**Incidents:** Up **242%** (over 2.4X increase)

**Translation:** We got the 3X speed boost. But we also got 2.4X more incidents.

**Conclusion:** This is **not** what anyone intended.

---

## PART 4: WHY AI GENERATES UNHEALTHY CODE

### Real Example: C++ Payment Validation Code

**What AI Generated (Unhealthy Code):**

1. **Lack of Modularity** — Single function does too much
2. **Deep Nested Logic** — Multiple levels of nested if statements
   - Research: Deep nesting responsible for ~20% of programming mistakes
3. **No Error Handling** — C++ exceptions leak resources
4. **Catch-All Clause** — Silently swallows exceptions (catastrophic)

**Verdict:** AI frequently generates unhealthy code that **AI itself cannot safely iterate on** (self-enforcing death march)

---

### The Illusion of Instant Software

**LinkedIn Reality:** "Built a Linux clone in Visual Basic over voice while taking a bath. No prior coding experience."

**The True Problem:** Building first version = never the hard part

**Cost Distribution:**
- First release: 5% of total project cost
- **Maintenance (95% of costs): Everything else**

**AI Struggles:** With the 95%, not the initial 5%

---

### Statistic #8: Alibaba Maintenance Study (6-Month Simulation)

**Finding:** "The consequences of past decisions accumulate."

**AI Performance:**
- **Early:** Works well for isolated tasks
- **Over time:** Quickly breaks down
- **At 6 months:** Severely degraded performance

**Problem:** AI optimizes for single tasks, not system architecture

---

## PART 5: THE SOLUTION — SAFEGUARDING

### Three Steps to AI-Friendly Code

#### Step 1: Safeguard New Code

**Process:**
1. AI generates code
2. MCP server checks code health
3. If unhealthy, AI gets feedback (code smells, nesting depth, etc.)
4. AI enters **self-correcting refactoring loop**
5. Repeat until code health ≥ 9.5
6. Only then goes to human review

**Benefit:** Humans never see intermediate messy versions

#### Step 2: Uplift Existing Code

**Goal:** Bring average codebase from 5.15 → 10.0

**Case Study: Street Fighter Free (25-Year-Old C Game)**

**Specifications:**
- 300,000 lines of code
- 25 years old
- Far from AI-friendly

**Process:**
1. Set ambitious goal: Code health 10.0 (all files)
2. Use agents to refactor with constraints:
   - Maintain functional correctness (game must work)
   - Use replay trace harness (screenshots, frame hashes, playtests)
   - Build refactoring playbook as you go
3. Use MCP with code health metrics as quality signal

### Statistic #9: Street Fighter Uplift Results

**Timeline:**
- **Week 1-2:** Process definition, test automation, LLM experimentation
- **Week 3:** Actual uplift of 300,000 lines
- **Total time:** Less than 1 week (not full-time; 2 colleagues working part-time)

**Before:** Code base with many files at low code health (red/yellow/orange)

**After:** Perfect 10.0 — **every single file** code health 10.0

**What This Would Have Cost Manually:**
- Timeline: 12-18 months (Adam's estimate from past experience)
- Risk: Very high failure risk
- Team: 5-6 C-level experts with deep domain knowledge

**What It Actually Cost:**
- Timeline: < 1 week
- Team: 2 colleagues, part-time
- **API Token Cost: ~$4,000 USD**

---

### Statistic #10: The Refactoring Playbook Discovery

**Surprise Finding:** AI innovated domain-specific refactoring patterns

**Examples Discovered:**
- Shared index range
- Action parameter
- Context-specific deduplication patterns

**The "Action Parameter" Pattern:**
- Problem: Two functions doing identical X/Y coordinate transforms
- Solution: Extract common logic, pass the varying action as parameter
- Mechanism: Function pointer/strategy pattern
- Innovation: **Domain-specific application**, not generic

**Why This Matters:** Generic refactorings + code-base-specific innovations = mechanical, predictable, scalable refactoring

---

## PART 6: BUSINESS OUTCOMES OF UPLIFT

### Statistic #11: Code Health is Token-Optimized (40-45% Token Reduction)

**Finding:** Healthy code requires **40-45% fewer tokens** to implement features

**Why:** Cleaner code = easier for agents to navigate = less explanation needed

### Statistic #12: Street Fighter ROI

**AI-Induced Defect Reduction:** **17% fewer AI-induced defects** in future development

**Token Cost for New Features:** **45% cheaper** to add features (token-optimized)

**Break-Even & Beyond:** 
- Uplift cost: $4,000
- Payoff: Massive reduction in defects + 45% cheaper ongoing development
- Payback period: Weeks to months

---

## PART 7: BEYOND CODE — ARCHITECTURAL PROBLEMS

### Statistic #13: Merge Conflicts at Scale

**Problem:** When coding accelerates, merge conflicts increase

**Industry Response:** Better PR tools (stacked PRs, multi-queue systems)

**Adam's Take:** Treating symptom, not cause

### Root Cause: Socio-Technical Problems

**Definition:** Disconnect between agent work and architectural support

**Real Example: Meta's Folly Library**

**Finding:** File with asynchronous socket implementation modified by **58 different agents** (1 month)

**Code Analysis:** God class (massive module that attracts all changes)

**Characteristics:**
- Complex if statements followed by lengthy comments (separate responsibility)
- Deep nested complexity throughout
- Hundreds of functions, thousands of lines
- No matter what you work on, you end up in this file

**Consequence:** Different agents working on independent features forced into same code = merge conflicts

### The Solution: Modularization

**Refactoring reduces organizational friction, not just code quality**

**Next frontier:** AI-friendliness at **design and architectural level** (beyond module-level)

---

## SUMMARY: KEY IDEAS

### Idea #1: AI Exposes Code Quality as Business Risk

Code quality was always important. AI makes it **immediately visible** through defect rates, incident counts, and cost.

### Idea #2: Code Health is Measurable

Use objective metrics (code health scale 1.0-10.0) to quantify quality. Not opinion.

### Idea #3: AI is Pickier Than Humans

AI needs code health ≥ 9.5. Humans can work at 9.0. **For AI, quality matters MORE.**

### Idea #4: Self-Correcting Loops Work

AI + MCP server + code health feedback = iterative improvement until healthy. No human in loop until code is clean.

### Idea #5: Legacy Code Uplift is Mechanically Feasible

300,000 lines from unhealthy → perfect 10.0 in <1 week. With automation and right incentives, it's predictable work.

### Idea #6: Domain-Specific Refactorings Scale

AI discovers useful patterns as it works. Playbook grows. Reusability increases. Mechanical improvement.

### Idea #7: Healthy Code is Token-Optimized

Cleaner code = fewer tokens needed = cheaper AI = better economics

### Idea #8: The Architecture is the Bottleneck

Module-level code quality is solvable. Architectural alignment (god classes, modularization) is next frontier.

---

## FOR YOUR INVISICO SYSTEM

**Apply this framework:**

1. **Measure code health** of your decision-support codebase
2. **Set target:** 9.5+ for all new/modified code
3. **Safeguard with MCP:** Every agent-generated code gets health check before human review
4. **Uplift legacy:** Use agentic refactoring on old code (Invisico's decision models, algorithms)
5. **Build playbook:** Document domain-specific refactorings (how decision logic should be structured)
6. **Reduce defects:** 17% reduction in AI-induced bugs is massive for a decision-support system
7. **Optimize tokens:** 45% cheaper to add new decision types

**Metric to track:** Code health 10.0 → Token cost per feature → Incident rate

---

## RESEARCH PAPERS CITED

1. **"Code Red: The Business Impact of Code Quality"** — Task completion time by code health
2. **"Code for Machines"** — AI's sensitivity to code quality (break rate study)
3. **"AI Whiplash Report"** — Production data: +54% bugs, +242% incidents
4. **Alibaba Maintenance Study** — 6-month simulation of code agent degradation
5. **Street Fighter Refactoring Case Study** — 300k lines in <1 week, $4k cost
