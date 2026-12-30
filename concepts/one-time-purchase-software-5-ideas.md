---
type: concept
title: 5 Things You Can Code Once and Sell Repeatedly (One-Time Purchase Model)
source: https://www.youtube.com/watch?v=mWHhj-4-sP8
channel: Unpopular Dev
uploaded: '2026-12-29'
duration: '17:36'
words: 2720
model: perpetual license / one-time purchase
source_kind: mcp:put_page
ingested_via: mcp:put_page
ingested_at: '2026-12-30T06:54:37.694Z'
trust_tier: external_untrusted
---

# 5 Things You Can Code Once and Sell Repeatedly

**Source:** [YouTube - Unpopular Dev](https://www.youtube.com/watch?v=mWHhj-4-sP8)  
**Duration:** 17:36  
**Transcript:** Saved at `/opt/hermes/workspace/media-raw/youtube-mWHhj-4-sP8`

---

## The Core Argument

**If starting from zero today with a full-time job and no customers, build a $29 one-time purchase application, not another subscription SaaS.**

### Why One-Time Purchase Beats SaaS

**Customer Psychology:**
- "$4.99/month" triggers mental accounting: "How often will I use this? Will I forget to cancel? How many subscriptions do I have already?"
- "$29 once" = You buy it, you own it, you move on
- Many people close SaaS pricing pages for products they'd buy outright

**Developer Perspective:**
- Build once, finish a useful version
- Sell same version to hundreds of people
- Include 12 months of updates
- Charge separately for major upgrades
- Customers keep using version they purchased
- Bugs and support still exist, but discovery/acquisition is a one-time problem per customer

**The Tradeoff:**
- SaaS: Keep giving existing customers reasons to stay
- One-time: Keep finding new customers
- With local software (no servers), the second problem is simpler

---

## Five Product Categories

### **1. Chrome Extensions**

**Idea Framework:** Look for 30-tab decision problems
- Buying used car (comparing listings)
- Apartment hunting
- Gaming PC components
- Anywhere people are copying info between websites, taking screenshots, losing track

**Specific Example: Used Car Browser Extension**

**Problem:** Someone shopping for Honda Civic, $18k budget, 60 listings over 3 weeks
- Listings disappear/change price
- Same vehicle reappears with different description
- Contacted 6 sellers, forgot what 2 said

**Solution:** Personal database browser extension
- Click button when visiting listing
- Captures: Price, mileage, year, location, VIN
- Add personal notes, seller contact status
- Side-by-side comparison
- Price change tracking
- Duplicate vehicle detection (same VIN across websites)

**Technical Approach:**
- Single website first (one Craigslist or CarGurus instance)
- Content script to extract info
- IndexedDB for local storage
- Simple React dashboard
- Manual entry option for extraction failures
- **No backend** in first version

**Pricing:** $19
- Rationale: Someone spending $18k on a car has incentive for better decision
- Interesting note: Subscription *works against* you here (customer buys car, stops needing software = churn)

**Distribution:**
- Used car communities
- Buying guides
- Chrome Web Store
- Free complicated spreadsheets with thousands of downloads (starting point)

---

### **2. Mac and Windows Desktop Applications**

**Problem:** Web developers underestimate desktop software
- Forget customers have perfectly capable computers
- Those computers contain valuable things

**Specific Example: Photo Library Merger**

**Problem:** Someone has 40,000 photos scattered across
- Old laptop
- Two external hard drives
- iCloud export
- Google Photos backup
- Same photo appears 5 times (original, compressed, different filename, lost dates, separate metadata)
- Terrified of accidentally deleting something irreplaceable

**Solution:** Local photo library manager for merging collections
- File hashes for exact duplicate detection
- Perceptual hashing for visually similar images
- Metadata comparison for versions
- SQLite index (don't rescan on every open)
- **Most important:** Preview screen showing exactly what will happen
  - Which photos copied
  - Which grouped together
  - Which need human decision
- Create new consolidated library, leave originals untouched
- Detailed operation log for every change

**Why This Sells:**
- AI coding agent can write duplicate detection script
- **But:** Would you run it on your only copies of your grandparents' photos?
- Reliability, transparency, recovery become commercially valuable

**Customer Acquisition:**
- Free scan showing what application found
- Then charge $39 for full version

**Marketing:**
- Extremely specific tutorials
  - "Merge two photo libraries without losing original dates"
  - "Organize a Google Photos export"
  - "Consolidate photos from multiple external drives"
- These are problems people actively encounter in front of computer
- Convenient moment to introduce software

**Technical Approach:**
- Build with something like Tauri
- Keep processing local
- Never upload customer photos

---

### **3. Mobile Applications**

**Strategy:** Build around unique phone hardware
- Camera
- GPS
- Bluetooth
- Motion sensors
- Notifications
- Always with owner

**Specific Example: Offline Road Trip Companion**

**Problem:** 2-week road trip through national parks
- Campsite reservations in email
- Confirmation numbers in screenshots
- Parking instructions in PDF
- Locations in maps app
- Itinerary in partner's spreadsheet
- Everything breaks with no cellular reception

**Solution:** Offline travel companion for road trips and camping
- Create trip, organize by days
- Reservation documents, campsite coordinates, check-in instructions, emergency contacts, parking, notes
- Downloads necessary info to device
- Tells you what's available offline
- Share trip package with travel companions
- Location-based notifications surface relevant details

**Start Smaller:**
- Local document storage
- Itinerary
- GPS bookmarks
- Simple export format
- Leave navigation to map apps
- Add offline maps later (if licensing/costs make sense)
- Design for one specific traveler type: RV owners, regular campers

**Why Specific Traveler Type:**
- Know where to find customers
- Understand which features matter
- Know the language to use

**Customer Research:**
- Read RV forums
- Watch how people organize trips
- Look at printable planners they buy

**Pricing:** $15
- Psychology: Happily spend $15 on trip prep for vacation costing thousands
- Resent monthly subscription for 8 months sitting at home

---

### **4. Gaming Tools and Add-ons**

**Insight:** Programmers forget how much people spend on activities they enjoy
- Productivity app: $3 (hard sell)
- Steering wheel for virtual car: $600 (easy sell)

**Strategy:** Gaming communities build software around games
- Look for where existing tools leave meaningful gaps
- Ensure game developer permits commercial companion software

**Specific Example: Game Profile and Save Manager**

**Problem:** 4-year heavily-modded game player
- Hundreds of mods
- Multiple character saves
- Different configurations
- Incomprehensible dependencies
- Everything works
- Game receives update
- Breaks everything

**Solution:** Profile and save management tool
- Automatically backup before launch
- Record installed mod versions
- Check declared dependencies
- Maintain separate configurations for playthroughs
- Compare current vs last working snapshot
- Identify: Which mods changed? Which files disappeared? Which dependencies missing? Where compatible backups?
- Restore previous configuration

**Technical Stack:**
- File system monitoring
- Incremental backups
- Dependency graphs
- Version comparison
- Local database
- These are ordinary programming concepts applied to problem that ruins weekend

**Pricing:** $10-20 depending on tool substance

**Distribution:**
- Dedicated forums
- Community guides
- Discord servers
- Modding communities
- YouTube channels discussing config problems

**Important Caveat:**
- Maintenance risk: Major game update breaks integration overnight
- Factor into pricing
- Avoid promising unlimited compatibility with every future version
- **Don't support 20 games:** Support one game so well experienced players recommend it to newcomers

**Advantage:** If you're already in gaming community, you understand what annoys customers (more valuable than another programming framework)

---

### **5. Specialized Software for Expensive Hobbies**

**Insight:** Use algorithms from technical interviews to solve real garage problems

**Strategy:** Every hobby has:
- Own calculations
- Specific constraints
- Equipment quirks
- Expensive mistakes

**Specific Example: Woodworking Cutting Diagram Generator**

**Problem:** Cabinet maker needs to cut 30 rectangular pieces from standard plywood sheets
- How many sheets to buy?
- How arrange pieces?
- Which can rotate without ruining wood grain?
- How much lost to blade width?
- Reuse leftover pieces from previous projects?

**Solution:** Cutting diagram application
- Input: Available sheet dimensions, parts needed, blade width, orientation restrictions
- Output: Several possible layouts, material usage estimates, printable cutting plan
- Maintain inventory of leftover material

**Technical Approach:**
- 2D cutting stock problem variation
- Rectangle packing algorithms
- Different sorting strategies
- Cutting heuristics
- Don't need mathematically optimal: Just valid, practical layouts better than pencil-and-paper

**Economics:**
- Plywood sheet: $75
- Original plan: 8 sheets = $600
- Application finds layout: 7 sheets = $525
- Charge $39 for software
- Customer saved $36 on first project, owns app forever

**Other Hobby Examples:**
- Sewing
- Vinyl cutting
- Home renovation
- 3D printing
- Amateur astronomy
- Every hobby has its own calculations, constraints, equipment, mistakes

**Competitive Advantage:** Having hobby outside programming
- Exposed to problems 1000s of developers never search for
- Genuine commercial advantage

---

## The Financial Reality

### Unit Economics

**$29 application:**
- 5 sales/month = $145
- 20 sales/month = $580
- 35 sales/month = $1,000 (before fees, taxes, refunds, support)
- That's ~1 customer/day (sounds easy until you try)

**Customer Acquisition Problem:**
- 2% conversion rate on qualified traffic
- Need 1,750 visitors/month to get 35 sales
- Next month: Find 1,750 more visitors
- With SaaS, existing customers need to stay
- With one-time, new customers need to arrive

**The Psychology of One-Time Purchase:**
- **Better:** Solving problem people are already searching for
- **Better:** Runs locally, predictable maintenance
- **Better:** One-time customer acquisition vs ongoing retention

---

## The Scaling Strategy

### Product Ecosystem

**After first success (e.g., photo library merger app):**

Second product options:
- Backup verification tool
- Metadata recovery utility
- Organize family videos

**Monetization options:**
- Sell individually
- Discounted bundle
- Paid upgrade (2 years later)

**Advantage:** Already earned trust from first purchase
- Second product significantly more interesting than starting from zero
- Existing customer = warm audience

---

## The Minimal Viable Goal

**If doing alongside full-time job, start embarrassingly small:**

1. Build one useful piece of software
2. Put actual price on it
3. Convince one complete stranger to buy it

**Then attempt most interesting transaction:** Sell exact same version to second person
- Didn't negotiate another contract
- Didn't agree to deadline
- Didn't spend another weekend on custom solution
- **Work you already completed earned money again**

**This is the key insight:** Once you've experienced a piece of work earning money multiple times with zero additional effort, spending evenings improving software you own starts feeling like reasonable use of programming skills.

---

## Key Differences: One-Time vs SaaS

| Aspect | One-Time Purchase | SaaS |
|--------|-------------------|------|
| **Pricing Friction** | Low ($29 decision) | High ($X/month ongoing) |
| **Customer Acquisition** | Repeating problem | One time |
| **Customer Retention** | N/A | Requires ongoing value |
| **Churn Risk** | Customer succeeds = no problem | Customer succeeds = churns |
| **Servers/Hosting** | Local optional | Required |
| **Support Burden** | Finite (product is finished) | Infinite (product never done) |
| **Subscription Fatigue** | Immune | Victim |
| **Scaling Revenue** | Product line, upgrades | Increase MRR per customer |

---

## Application to Spottmedia

### Could Apply One-Time Model

**Invisico:**
- Could sell "Decision Framework Analyzer" as $49 one-time tool
- Customers analyze their decision process once
- Get recommendation
- Keep framework forever
- Later upgrade to SaaS for ongoing use

**Mediary:**
- Could sell "Trust Audit Report Generator" as $99 tool
- Analyze vendor/partner once
- Get detailed report
- Keep report forever
- Later upgrade to subscription for continuous monitoring

**Teach Plus:**
- Could sell "Course Structure Analyzer" as $29 tool
- Teachers analyze their course
- Get optimization recommendations
- Keep template forever
- Later upgrade to SaaS for ongoing automation

**LogiSpot:**
- Could sell "Compliance Checklist Generator" as $39 tool
- Scan codebase/infrastructure
- Get compliance report
- Keep checklist forever
- Later upgrade to SaaS for continuous monitoring

### The Strategy

One-time tools = customer acquisition funnel
- Low friction entry ($29-99)
- Proves value
- Builds trust
- Natural upgrade path to SaaS

---

## The Most Important Insight

**"A piece of work you'd already completed earned you money again."**

This is fundamentally different from:
- Trading time for money (consulting)
- Building subscription that requires continuous work (SaaS)
- Shipping once (games)

It's the experience of **leverage** at its purest: Work once, get paid repeatedly, with zero additional effort on that exact transaction.

---

## Related

- [[concepts/new-developer-income-rules-2027]] — Build → audit → deliver → support
- [[concepts/ai-startups-2146-analysis-winning-model]] — Gray category (boring software) wins
- [[concepts/micro-saas-discovery-launch-reddit-2026]] — Validation and launch strategy
- [[concepts/plugin-economics-claude-2026]] — Another leverage model (plugin distribution)
