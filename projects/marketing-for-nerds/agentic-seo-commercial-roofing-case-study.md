---
type: reference
title: Automated SEO for Commercial Roofing Client - 8 Months, ~1 Hour/Month
source_url: >-
  https://www.reddit.com/r/Agentic_SEO/comments/1yw7ruu/automated_seo_for_commercial_roofing_client_8
source_type: reddit-thread
subreddit: r/Agentic_SEO
post_date: 2026-12-30T00:00:00.000Z
related_projects:
  - marketing-for-nerds
  - startup-ideas
source_kind: mcp:put_page
ingested_via: mcp:put_page
ingested_at: '2027-01-01T14:50:49.010Z'
trust_tier: external_untrusted
tags:
  - agentic-seo
  - ai-overviews-tracking
  - automation
  - case-study
  - claude-mcp
  - commercial-roofing
  - flexqueries
  - hands-off-marketing
  - scalable-seo
  - search-console-automation
---

# Agentic SEO Case Study: Commercial Roofing Client
## 8 Months In, ~1 Hour/Month Hands-On Time

**Source:** Reddit r/Agentic_SEO  
**Author:** Built on Flexqueries MCP (creator's own disclosure)  
**Client:** Commercial roofing company  
**Timeline:** 8 months  
**Hands-on time:** ~1 hour/month (review + approval)  
**Pricing:** $1,500/month  
**Core tool:** Claude's scheduled tasks + Flexqueries MCP

---

## Results Summary

### Traffic Growth
- **Daily clicks:** ~10/day → 100+ most days
- **Impressions:** Continuous rise (see graph trend)
- **Hands-on management:** ~1 hour per month (mostly reviewing and approving)

### Key Finding (and the Critical Caveat)
Since November, impressions continue rising but clicks have stalled. This suggests:
- AI Overviews might be capturing search volume without sending clicks
- New content ranking in lower positions
- Some queries may be lower commercial intent

**Critical unanswered question:** Clicks don't matter if they don't convert. Real metric = calls, quote requests, contracts. GA4 data mentioned in monthly reports but not shared publicly.

---

## The Automation Stack

### Core Technology
- **Orchestrator:** Claude's scheduled tasks (native, no n8n/Make/GitHub Actions/cron)
- **MCP Integration:** Flexqueries MCP (builder's own tool)
- **Data source:** Search Console + GA4 + rank tracking
- **Content delivery:** Custom code integration (client site) — approved content goes live without CMS touch
- **Cost model:** Pay-per-use balance (same as dashboard, no separate subscription)

### Why This Architecture?
- **Simplicity:** One system (Claude tasks) orchestrating everything
- **Cost:** Shared balance with dashboard; cheap enough for small clients ($1.5k/month)
- **Ownership:** No dependency on third-party cron services

---

## The Weekly Automation Loop

### Step 1: Weekly Search Console Review

**What it does:**
- Pulls Search Console data by page and query
- Flags anything that moved enough to matter (threshold-based)
- Index check on newly published pages (no waiting weeks to find out page never indexed)

**Human touch:** 0 (fully automated)

**Why it matters:** Catches ranking shifts early, prevents index failures from silently killing new content

---

### Step 2: Monthly Keyword Research

**What it does:**
- Runs keyword research on commercial intent terms (e.g., "TPO roof replacement cost", "commercial roof coating contractor")
- Checks what competitors rank for that the client doesn't
- **Clusters new keywords into content buckets** (not a flat list)

**Key insight:** Clustering → editorial strategy (which topics to cover) instead of one-off keyword list

**Human touch:** 0 (fully automated)

---

### Step 3: Content Brief Generation

**What it does:**
- When a keyword cluster fills up, generates a content brief based on:
  - What's actually ranking on page 1
  - What those pages are missing
- Brief goes to writer
- When draft comes back, it gets scored against the brief

**Scoring:** Automated comparison (brief requirements vs. draft output)

**Human touch:** Review brief before it goes to writer (approval gate)

---

### Step 4: Publishing (Fully Automated)

**What it does:**
- Approved content pieces go live without human CMS interaction
- Handled through code integration built during client onboarding

**Human touch:** 0 (fully automated)

**Why this matters:** Removes publishing bottleneck; content flows from writer → approval → live automatically

---

### Step 5: Rank Tracking + Feedback Loop

**What it does:**
- Runs rank tracking on target keyword set
- Feeds history back into weekly check
- Measures whether changes actually improved rankings

**Human touch:** Review trends (automated detection, human interpretation)

---

### Step 6: Full Site Audit (Monthly)

**What it does:**
- Runs comprehensive site audit
- Returns prioritized issues with fix guidance
- Captures:
  - Broken internal links
  - Schema errors
  - Page speed regressions

**Human touch:** Review audit findings before implementation

**Why this matters:** Prevents technical debt from accumulating; stays ahead of penalties

---

### Step 7: AI Overviews Tracking

**What it does:**
- Tracks whether the client shows up in Google AI Overviews
- Focuses on "money terms" (high commercial value queries)

**How tracking works:**
- Maintains fixed set of buyer-intent questions
- Runs same questions on a schedule
- Each run checks:
  1. Whether AI Overview appeared at all
  2. Whether client was mentioned (and linked)
  3. Which other sites were cited

**Most useful signal:** Competitor sites cited most often = targets to beat or get mentioned on

**Limitations:** Search Console AI report shows traffic by page, but can't show:
- What question was asked
- What AI answer said about the client
- Who else got cited

Flexqueries fills this gap by running questions manually, saving full answer and sources each time.

---

### Step 8: Monthly Reporting

**What it does:**
- Pulls audit findings, rankings, Search Console, GA4 into one report
- No deck built; report is the report

**Human touch:** Send it to client (no more work)

---

## The Human Decision Layer (Critical)

Automation doesn't mean "no human judgment." The founder deliberately preserved three decision gates:

### Gate #1: Brief Approval
**Trigger:** Before writer starts  
**Decision:** Does brief accurately reflect what's ranking and what we should cover?

### Gate #2: Audit Review
**Trigger:** Before implementing any fix  
**Decision:** Is this item worth fixing now? Broken links? Schema? Speed? Priority?

### Gate #3: Slack Alerts for Edge Cases
**Trigger:** When automation flags something ambiguous  
**Decisions:** 
- Low draft scores: worth revising or scrap?
- Audit item worth debating: fix now or defer?
- Any signal that needs judgment

**Why this matters:** "I think that hour a month is the part that shouldn't be automated" (community feedback). Agreeing point.

---

## The Content Strategy

### Publishing Cadence
- **Frequency:** Usually 1 piece per week
- **Quality requirement:** "Super high info" + includes new content not available in Google searches
- **Approach:** Not publishing commodity content; each piece must answer something not easily found

### Why Commercial Roofing?
- "Picked this account to write up because it's about as boring a niche as it gets"
- Thesis: If agentic SEO works in boring niches, it works almost anywhere

---

## Critical Feedback from Thread

### Challenge #1: Clicks vs. Conversions

**Question:** What about actual sales? Calls? Quote requests? Contracts?

**Gap:** The public data shows clicks/impressions only. For commercial roofing, deals close and revenue matter, not clicks.

**Response:** Monthly reports include GA4, which should show leads. Not shared publicly.

**Implied answer:** Need to see conversion data to validate the strategy.

---

### Challenge #2: Baseline and Benchmarking

**Question:** What was the starting point? If site was new or neglected, 10→100 clicks in 8 months is normal consistent effort (automated or not).

**Missing data:**
- Share of branded searches (traffic you'd get anyway)
- Manual SEO comparison account (to show automation benefit)
- Multiple accounts' performance (not just this one case)

**Current signal:** Single case, hand-picked, from the tool creator = selection bias

---

### Challenge #3: AI Overview Impact

**Observed:** Since November, impressions UP but clicks FLAT

**Hypothesis:** AI Overviews capturing search volume without sending traffic

**Reason to care:** If AI is answering questions directly, clickthrough drops even if you rank #1

**Current tracking:** Search Console AI report exists, but limited visibility into what the AI said about the client

---

## The Flexqueries MCP

### What It Does
Manages the MCP (Model Context Protocol) integrations for Claude's scheduled tasks

### Specific Functions (From This Case)
1. Weekly Search Console data pull + flagging
2. Monthly keyword research + clustering
3. Content brief generation (based on SERP analysis)
4. Draft scoring (brief vs. actual output)
5. AI Overview tracking (question → answer → source tracking)
6. Full site audit (issues + prioritization)
7. Monthly report assembly

### Pricing
- Pay-per-use balance (shared with dashboard)
- No separate subscription
- Cost stays low enough for $1.5k/month client budget

---

## Key Operational Insights

### Insight #1: Keyword Clustering > Flat Lists
Instead of "here are 100 keywords," the system clusters by content buckets. This creates editorial strategy, not keyword spam.

### Insight #2: Brief-Based Content Workflow
Content quality is maintained by:
1. Brief based on SERP analysis (what's ranking, what's missing)
2. Brief → Writer (clear direction)
3. Draft → Automated scoring (meets brief requirements?)
4. Only approved drafts → Live

### Insight #3: Human Gatekeeping Isn't a Bottleneck
One person handling ~1 hour/month of review/approval isn't a scalability blocker. It's the quality check that matters.

### Insight #4: AI Overview Tracking is Necessary
No longer enough to track Google rankings. Must track:
- Do you show up in AI Overviews?
- Are you linked (not just mentioned)?
- Who else is cited (competition for answer)

### Insight #5: Search Console's AI Report is Incomplete
Search Console now shows AI Overviews traffic by page, but lacks:
- The actual question asked
- What AI said about you (positive/negative/neutral)
- Who else was recommended

Creator fills gap with scheduled question checks + manual tracking.

---

## What's Missing (Community's Unanswered Questions)

### #1: Conversion Impact
**Asked:** How many calls/quote requests before vs. after?  
**Answer:** Not shared (GA4 data in monthly report)
**Why it matters:** 100 clicks/day is irrelevant if 0 convert

### #2: Baseline Comparison
**Asked:** Do you have a similar manually-managed account for comparison?  
**Answer:** No public comparison shown
**Why it matters:** Proves automation is the difference, not just consistent effort

### #3: Multiple Account Performance
**Asked:** How have your other accounts performed with this system?  
**Answer:** Only this one case shared
**Why it matters:** Single case + selection bias + tool creator = need broader proof

### #4: Long-term Sustainability
**Asked:** How long does the automation take to "pay for itself"?  
**Answer:** Not calculated
**Why it matters:** If setup costs $5k and takes 8 months to recoup, ROI matters

### #5: Failure Cases
**Asked:** Have any accounts not grown? Stayed flat? Declined?  
**Answer:** No failure cases shared
**Why it matters:** Selection bias is the biggest threat to credibility

---

## For the Marketing for Nerds Project

### This is Salad Building at Scale

**The pattern:**
- One base recipe (Claude tasks + Flexqueries MCP)
- Components (Search Console pull, keyword research, brief generation, audit, reporting)
- Each component automated independently
- Assembled into a workflow
- One person maintains quality gates

**The insight:** You don't automate everything. You automate the repeatable parts. You preserve judgment on the parts that matter (brief approval, audit review, edge cases).

### Relevance to Invisico

**This is a strategic decision framework:**
- "Should we automate this?" (Yes if repeatable, no if judgment-needed)
- "Which human gates do we preserve?" (Approval points that prevent bad decisions)
- "How do we scale without doubling headcount?" (Smart automation + thin human layer)

**Decision required (founder didn't make explicit):**
- How much automation is the right amount?
- Which decisions must stay human?
- What's the ROI threshold for building custom automation (vs. using general tools)?

These are pattern-breaking questions. Most marketers default to "automate everything" or "do it all manually." This founder went somewhere in the middle, deliberately.

---

## Red Flags Worth Noting

### Flag #1: Clicks Flat Since November
Impression growth continues, but clicks stalled. This is a recent shift that suggests either:
- Content ranking lower (not page 1 anymore)
- Queries less commercial
- AI Overviews consuming clicks

Need investigation.

### Flag #2: No Conversion Data Public
All metrics are traffic metrics. No link between 100 clicks/day and actual revenue/leads.

### Flag #3: Selection Bias
- One case study
- Hand-picked by the author
- Author built the tool being used
- No failure cases shared

### Flag #4: Scalability Unclear
- Works for $1.5k/month commercial roofing client
- Will it work for $5k/month SaaS clients?
- What's the setup cost? ("Code integration I built during onboarding")
- How long does setup take?

### Flag #5: Tool Dependency
- Entire workflow depends on Flexqueries MCP
- What if creator stops maintaining it?
- Could this be replicated with n8n + Make + cron? (Creator avoided this)
- Why avoid standard tools?

---

## Implementation Thinking

### If You're Considering This Approach

**What this case proves:**
- Boring niches can scale with agentic SEO
- 1 hour/month is achievable for account management
- Automation can handle most of the work
- Human judgment gates work (don't kill all automation)

**What this case doesn't prove:**
- Whether clicks turn into revenue
- Whether this works at higher price points ($5k+/month)
- Whether this scales beyond one case
- Setup cost and timeline
- Long-term sustainability (what breaks over time?)

### Questions Before Implementing

1. **Conversion:** How many qualified leads does your niche need per month to justify the effort?
2. **Baseline:** What would manual SEO produce for this client in the same time?
3. **Customization:** How much of Flexqueries would you need to rebuild for your workflow?
4. **Scaling:** At what price point ($3k? $5k? $10k?) does custom automation make financial sense?
5. **Risk:** What happens if the automation breaks? How long to recover?

---

## Key Quotes

"Picked this account to write up because it's about as boring a niche as it gets (commercial roofing). If agentic SEO can make an impact here it can probably make it almost anywhere."

"My hands-on time on the account is about an hour a month now, mostly reviewing and approving."

"The whole thing runs on Claude's scheduled tasks calling the Flexqueries MCP. No n8n, Make, GitHub Actions or cron anywhere."

"I think that hour a month is the part that shouldn't be automated." (Community feedback, agreed by creator)

"Since around November, impressions have kept rising, but clicks seem to have stalled." (Observation from thread, not addressed by creator)

---

## References & Links

- **Original Reddit Post:** r/Agentic_SEO (December 2026)
- **Tool:** Flexqueries MCP (creator-built)
- **Orchestrator:** Claude's scheduled tasks
- **Data sources:** Search Console, GA4, rank tracking
- **Client niche:** Commercial roofing
- **Contract value:** $1,500/month
