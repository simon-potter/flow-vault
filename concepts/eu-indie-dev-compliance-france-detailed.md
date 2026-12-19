---
type: concept
title: 'EU Indie Dev Legal Compliance: Structures & Costs (France-Focused)'
source: >-
  https://www.reddit.com/r/microsaas/comments/1ynvjcf/eu_indie_devs_how_the_hell_are_you_handling_the/
community: r/microsaas
country_focus: France
year: 2026
source_kind: mcp:put_page
ingested_via: mcp:put_page
ingested_at: '2026-12-19T09:19:56.444Z'
trust_tier: external_untrusted
---

# EU Indie Dev Legal Compliance for SaaS/Apps
## With Deep Dive: France-Specific Options

**Source:** Reddit thread - EU indie devs discussing legal structures for side projects  
**Context:** Building €0-€10k/year side projects in Europe without breaking the bank

---

## Part 1: The Core Problem

### The Paradox
- **Cost to build & host:** €20/month (Supabase, Vercel, Stripe)
- **Cost to publish legally:** €2,000-€25,000+ per year
- **Revenue target:** €5,000/year

### What Triggers Legal Complexity?

1. **App store publishing** — Forces public disclosure of company name/address
2. **Personal data handling** — GDPR compliance required (not optional)
3. **Foreign company management** — Tax residency + filing requirements
4. **Liability risk** — Need legal entity OR acknowledge personal risk

### The Real Question
How do developers under €10k/year avoid €2k+ annual overhead for a failed project?

---

## Part 2: The European Strategies (From Reddit)

### Strategy 1: Web-First as Individual (Most Common)

**Timeline:** €0-€500/month revenue  
**Cost:** €0 (no formal entity)  
**How:**
- Publish web app under your own name
- Use Merchant of Record (MoR) for payments: **Paddle or Stripe Managed Payments**
  - MoR handles: VAT collection, invoicing, tax reporting
  - You handle: Product, support, GDPR compliance
- Skip app stores initially (they force public address)

**GDPR compliance as individual:**
- Privacy policy matching what you actually do
- Data Processing Agreements (DPA) with processors (Supabase, Vercel, Stripe all provide these)
- Breach notification plan: notify users within 72 hours if data exposed (GDPR Art. 33)
- Data minimization: collect only what you need
- Backups for disaster recovery
- Security scan before launch (check for public buckets, auth issues)

**Liability mitigation:**
- Know what data you store
- Know who can access it
- Document your security practices
- Have restore procedures
- Use tools like StaySecure to scan for common exposures before launch

**When to form entity:** Once hitting €500-€1,000/month consistently

---

### Strategy 2: Self-Employed Route (Spain/Italy/France)

**Timeline:** €0-€5k/year  
**Cost:** €100-€500/year (micro-entrepreneur or similar)  
**How:**
- Register as self-employed/freelancer in your country
- File taxes as individual business owner
- Use MoR for VAT/invoicing simplification
- Later transition to formal company

**Advantage:** Lower overhead than formal company, still some legal structure

---

### Strategy 3: Formal Company (SRL, Limited, etc.)

**Timeline:** €500+/month revenue  
**Cost:** €2,000-€5,000/year  
**Examples:**
- **Italy:** SRL (€2k/year minimum)
- **Spain:** S.L. similar structure
- **France:** SARL or EURL (see detailed section below)
- **Estonia:** e-Residency (Great until tax residency questions arise)
- **USA:** Wyoming LLC ($150 setup, $25k penalty risk if filing missed)

**Risk:** Fixed overhead even at €0 revenue. Only worthwhile at consistent €500+/month

---

### Strategy 4: What NOT to Do

❌ **Wyoming LLC without proper filing knowledge**
- $150 to set up sounds cheap
- $25k penalty if you forget one form (even at zero revenue)
- Tax residency complexities
- Overkill for €0-10k projects

❌ **Estonian e-Residency as tax solution**
- Looks great initially
- Tax residency rules bite you: you still owe taxes where you live
- Expensive accounting ($1000+/year)
- Useful for visibility/legitimacy, not cost savings

❌ **Italian SRL at €0 revenue**
- €2k/year overhead
- Zero revenue = losing money on legal structure
- Makes sense only at €500+/month

---

## Part 3: France-Specific Compliance Options (Detailed)

### Context
France has several legal structures for indie developers. The key variable is revenue and whether you want an "entity" (liability protection) or stay as individual.

### Option 1: Micro-Entrepreneur ("Micro-Entreprise")

**Cost:** €0 registration + ~€300-500/year accounting  
**Revenue threshold:** Up to €72,600/year (services) or €176,200/year (sales)  
**Tax rate:** 23% of revenue (simplified forfait method)  
**Liability:** Personal liability (no separation between personal/business)

**How it works:**
1. Register online at URSSAF (€0)
2. Get SIRET number (business ID)
3. File simplified tax return annually
4. Pay quarterly estimated taxes
5. Use MoR for VAT handling (Paddle/Stripe Managed)

**Best for:** €0-€10k projects where you want some structure but minimal cost

**GDPR compliance:** Still required (same as individual)
- Privacy policy
- DPA with processors
- Breach notification
- Data minimization

**Transition path:** When hitting €20k-€30k revenue, migrate to SARL/EURL (see below)

---

### Option 2: EURL ("Entreprise Unipersonnelle à Responsabilité Limitée")

**Cost:** €500-€2,000 setup + €1,000-€3,000/year accounting  
**Revenue threshold:** No limit  
**Liability:** Limited (company assets separate from personal)
**Tax options:** 
- Micro-regime (like micro-entrepreneur, simplified)
- Real regime (actual accounting, deductions)

**How it works:**
1. Register articles of association (can be simple)
2. Publish legal notice
3. Register with INPI (French business registry)
4. Obtain SIRET
5. File annual accounts

**Best for:** €10k-€100k revenue when you want liability protection

**Benefits vs. Micro-Entrepreneur:**
- Liability limited to company assets
- Can deduct actual business expenses
- More legitimate for client contracts
- Easier to hire employees later

**GDPR implications:**
- Company (not you personally) is data controller
- Need DPA with EURL as processor owner
- Clearer legal responsibility

---

### Option 3: SARL ("Société à Responsabilité Limitée")

**Cost:** €1,500-€3,000 setup + €2,000-€5,000/year accounting  
**Revenue threshold:** No limit  
**Liability:** Limited  
**Tax:** Real accounting required (more complex than EURL)
**Minimum shares:** 2 required (or structure as EURL if solo)

**When to use:** Only for €50k+ revenue or if you have co-founders

---

### Option 4: SAS / SASU (Simplified Joint-Stock Company)

**Cost:** €1,000-€3,000 setup + €1,500-€3,000/year accounting  
**Liability:** Limited  
**Tax:** Flexible (can elect different regimes)
**Administration:** Less formal than SARL

**Best for:** Tech founders who want flexibility + liability protection  
**Common among:** French startup founders

---

## Part 4: France-Specific Decision Tree

### Stage 1: Pre-Launch (€0 revenue)

```
Publishing to App Store?
├─ YES → Consider Micro-Entrepreneur later; web-only first
└─ NO → Launch as individual, use MoR (Paddle/Stripe)

Handling personal data?
├─ YES → GDPR compliance required (privacy policy, DPA, breach plan)
└─ NO → Minimal legal overhead
```

**Action:** No formal registration needed. Launch website. Use MoR. Document GDPR compliance.

---

### Stage 2: €100-€500/month

```
Ready to formalize?
├─ YES → Register as Micro-Entrepreneur (online, €0)
│        └─ Instant SIRET number
│        └─ File taxes annually (simplified)
│        └─ Pay ~23% of revenue in taxes
└─ NO → Continue as individual
```

**Action:** Register Micro-Entrepreneur if approaching €1k/month consistently

---

### Stage 3: €500-€2,000/month

```
Want liability protection?
├─ YES → Migrate to EURL
│        └─ €500-€2k setup cost
│        └─ €1,500-€3k/year accounting
│        └─ Limited liability
│        └─ Can deduct expenses
└─ NO → Keep Micro-Entrepreneur (easier accounting)
```

**Action:** Hire accountant to help migrate from Micro-Entrepreneur to EURL (avoid errors)

---

### Stage 4: €2,000+/month

```
Business scaling?
├─ YES → Consider EURL or SASU (better for growth)
├─ Multiple projects? → EURL per project (separate risk)
└─ All good? → Keep current structure until €100k+
```

---

## Part 5: France-Specific GDPR Checklist (Any Structure)

### Before Publishing Any App/SaaS

- [ ] **Privacy Policy**
  - What data do you collect? (email, usage patterns, IP, etc.)
  - Why? (payment processing, analytics, support)
  - How long do you keep it?
  - Who can access it? (Stripe, Vercel, Supabase, etc.)
  - Write in plain language
  - Publish on your website

- [ ] **Data Processing Agreements (DPA)**
  - Supabase: https://supabase.com/legal (download DPA)
  - Vercel: https://vercel.com/legal (similar)
  - Stripe: https://stripe.com/en-fr/legal (DPA available)
  - Sign/accept from each provider before launching
  - Keep copies in your records

- [ ] **Breach Notification Process**
  - Document: If we detect a breach, what happens?
  - Timeline: Notify affected users within 72 hours (Art. 33 GDPR)
  - Contact: French data protection authority (CNIL) for breaches involving 1000+ users
  - Backup: Ensure you can restore from backups if data is lost

- [ ] **Data Minimization**
  - Ask: Do I really need this field?
  - Delete unnecessary data regularly
  - Don't collect birthdate if you only need age
  - Don't store passwords in plaintext

- [ ] **Security Scan Before Launch**
  - Check for public storage buckets (S3, Supabase, Vercel)
  - Verify authentication guards all endpoints
  - Review service role / anon key separation
  - Tools: StaySecure, manual audit
  - Fix findings before publishing

---

## Part 6: Merchant of Record (MoR) Strategy

### Why Use Paddle or Stripe Managed Payments?

**They handle:**
- VAT collection (legal requirement in EU)
- Invoice generation
- Tax reporting for your country
- Payment processing
- Refunds, chargebacks

**You handle:**
- Product delivery
- Customer support
- GDPR compliance
- Marketing

**Cost:** 5-10% of revenue (varies by provider)

**Example:**
- €1,000/month revenue
- Paddle takes ~€80-100 (payment processing fee)
- You keep €900-920
- Paddle files VAT returns for you in EU countries
- You file income tax in France on the €1,000

**Advantage:** Removes VAT/invoicing complexity. You focus on product.

---

## Part 7: Common Mistakes to Avoid

❌ **Publishing on App Store without legal entity**
- Google Play, Apple App Store REQUIRE public address
- Avoid this until you're ready to formalize
- Use web app first

❌ **Assuming GDPR doesn't apply to small apps**
- GDPR applies to ANY app collecting personal data
- Size of company doesn't matter
- "We're just a small project" doesn't exempt you
- Fines up to €20M or 4% of revenue

❌ **Setting up in Estonia/Wyoming to avoid French taxes**
- Tax residency rules: you owe taxes where you live
- French authorities still consider you tax resident
- Creates double-taxation problems + penalties
- Not worth the complexity for €0-€10k projects

❌ **Formal company too early**
- €2k/year overhead at €0 revenue is loss-making
- Wait until consistent €500+/month
- Use Micro-Entrepreneur as stepping stone

❌ **No backup/disaster recovery plan**
- If your database is hacked or deleted, you're liable
- GDPR requires you to handle breaches properly
- Cheap insurance: automated daily backups

---

## Part 8: Realistic Timeline for French Indie Dev

### Month 0-2: Pre-Launch
- Build web app
- Write privacy policy (reference what data you collect)
- Download DPAs from Supabase, Vercel, Stripe
- Security scan (public buckets? auth issues?)
- Set up MoR (Paddle or Stripe Managed)
- **Cost:** €0 (use free tiers)
- **Legal risk:** Minimal if GDPR-compliant

### Month 2-6: Launch & Early Traction (€0-€500/month)
- Publish web app
- Share on Product Hunt, Twitter, Reddit
- Get first customers
- Monitor for data breaches, issues
- **Cost:** €0 (no formal entity needed)
- **Decision:** If getting traction, plan Micro-Entrepreneur registration

### Month 6-12: Validation (€100-€500/month)
- **Decision point:** Is this real?
  - YES → Register as Micro-Entrepreneur
  - NO → Shut down cleanly, learn, move on
- Register at URSSAF (online, €0)
- Get SIRET number
- File first tax return
- **Cost:** €300-500/year (minimal accounting)

### Year 2: Scale or Decide (€500-€2,000+/month)
- If hitting €500+/month consistently → Migrate to EURL
- If stalling → Shut down Micro-Entrepreneur (simple process)
- If multiple projects → Consider structure per project
- **Cost:** €1,500-€3k to migrate; €2k/year ongoing

---

## Part 9: French Contacts & Resources

### Registration & Legal
- **URSSAF** (micro-entrepreneur registration): https://www.urssaf.fr/
- **INPI** (business registry): https://www.inpi.fr/
- **CNIL** (data protection authority): https://www.cnil.fr/
- **French Business Lawyer** (for EURL setup): ~€300-500 flat fee

### Accounting
- **Online accounting tools:** Freebe, Compta.com (~€200-500/year)
- **Accountants for Micro-Entrepreneur:** Fidor, Expert-Comptable search (~€300-800/year)
- **Tax consultant for EURL migration:** €500-1,000 one-time

### Payment & VAT
- **Paddle** (MoR): https://www.paddle.com/
- **Stripe Managed Payments**: https://stripe.com/en-fr

### GDPR & Data Protection
- **CNIL Privacy Policy Template**: https://www.cnil.fr/ (French language)
- **DPA Downloads**:
  - Supabase: https://supabase.com/legal
  - Vercel: https://vercel.com/legal
  - Stripe: https://stripe.com/en-fr/legal

---

## Summary: What Simon Should Do (Based on Spottmedia Projects)

If launching one of your projects (Invisico, Mediary, Teach Plus) from France at €0-€10k ARR:

### Stage 1: Pre-Launch
1. Build web app (not app store)
2. Write privacy policy
3. Download DPAs from processors
4. Security scan
5. Set up Paddle/Stripe Managed
6. **Cost:** €0 | **Legal:** Compliant

### Stage 2: €100-€500/month (Validation)
1. Register Micro-Entrepreneur at URSSAF
2. File quarterly tax estimates
3. Continue MoR for VAT/invoicing
4. **Cost:** €300-500/year | **Legal:** Protected

### Stage 3: €500+/month (Scaling)
1. Hire accountant or use online tool
2. Plan migration to EURL (liability protection)
3. Keep separate EURL per project if testing multiple
4. **Cost:** €2,000-€3,500/year | **Legal:** Fully protected

**Decision:** If a project stalls at €1,000/year revenue, you can dissolve Micro-Entrepreneur cleanly (€0 cost) rather than carrying a €2k/year SRL burden.

---

## Related

- [[projects/spottmedia-philosophy]] — Build real value; compliance enables scale
- [[concepts/micro-saas-discovery-launch-reddit-2026]] — Validating before spending on legal structure
- [[concepts/plugin-economics-claude-2026]] — Plugin-first reduces complexity vs. standalone SaaS
