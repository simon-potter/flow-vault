---
type: concept
title: 'French SAS + Stripe + PennyLane: Compliance & Protection Playbook'
country: France
structure: SAS
payment_processor: Stripe
accounting_tool: PennyLane
year: 2026
source_kind: mcp:put_page
ingested_via: mcp:put_page
ingested_at: '2026-12-19T09:44:22.870Z'
trust_tier: agent_written
---

# French SAS for SaaS: Compliance & Protection Strategy

**Your Setup:**
- Legal entity: French SAS (Société par Actions Simplifiée)
- Payment: Stripe
- Accounting: PennyLane + accounting service
- Plan: Launch multiple SaaS projects

**Goal:** Protect company assets, stay GDPR-compliant, minimize tax friction, reduce liability exposure

---

## Part 1: Liability Protection (Legal Structure)

### Your Current Position

**Good news:** SAS already provides limited liability
- Company assets are separate from personal assets
- Creditors can't reach your personal bank account
- If a user sues, they sue the SAS (company), not you personally

**BUT:** This protection can be pierced if you:
- Comingle personal & business finances
- Fail to maintain corporate formalities
- Personally guarantee debts
- Commit fraud
- Act with gross negligence (gross culpability)

---

## Part 2: Operational Protections

### 1. Separate Banking & Finance

✅ **Do:**
- Maintain separate business bank account (you likely have this)
- Run all SaaS revenue/expenses through SAS account
- Never mix personal and business money
- Document all transactions (PennyLane should handle this)
- Reconcile monthly

❌ **Don't:**
- Use personal account for business payments
- Lend company money to yourself without formal documentation
- Take undefined "draws"
- Treat company as personal checking account

**Why:** Courts look for signs that you treated the company as a separate entity. Clean separation = protection holds.

---

### 2. Corporate Formalities (Statutes & Governance)

**You need to have:**
- SAS Statutes (Articles of Association) on file
- Clear ownership structure documented
- If solo founder: Document your authority to bind the company
- If multiple shareholders: Shareholder meeting minutes (annual, even if informal)
- Investment records: Document initial capital contribution

**Action items:**
- [ ] Request your SAS Statutes from your lawyer/accountant
- [ ] Keep them in a safe place (physical or digital)
- [ ] Review annually (they're your governance rules)
- [ ] If making major decisions: Document them (email to yourself counts)
  - Example: "I decided to pivot Invisico to focus on enterprise clients. Documented 2026-12-19"

**Why:** If sued, plaintiffs will argue the SAS wasn't a "real" company. Having formal documents shows you took it seriously.

---

### 3. Terms of Service (Legal Defense)

**You need:**
- **Terms of Service (ToS)** that users accept before using SaaS
- **Privacy Policy** (linked from ToS)
- **Acceptable Use Policy** (what users can't do with your product)
- **Limitation of Liability clause** (capping your exposure)
- **Indemnification clause** (users indemnify you for their misuse)

**Standard clauses to include:**

```
Limitation of Liability:
"Except for data breaches caused by our gross negligence, 
our total liability shall not exceed the amount paid in the 
last 12 months or €500, whichever is greater."

Disclaimers:
"The Service is provided AS-IS without warranties. We don't 
guarantee uptime, data preservation, or specific outcomes."

Acceptable Use:
"You may not: (a) reverse-engineer the service, (b) use 
it for illegal purposes, (c) attack our infrastructure, 
(d) resell without permission."

Indemnification:
"You agree to indemnify us against claims arising from 
your use of the Service, your data, or your breach of 
this agreement."
```

**French-specific notes:**
- Must be in French (or English + French translation)
- CNIL (data authority) expects "clear and transparent" language
- Avoid overly complex legal jargon (French courts favor clarity)
- Must comply with French Consumer Code (Consumer protection applies)

**Tools to generate ToS:**
- **Termly** (auto-generates, keeps updated): termly.io
- **Iubenda** (EU-focused, GDPR-compliant): iubenda.com
- **French legal templates** (from French lawyers, cheaper): Legalstart, Rocket Lawyer FR
- **Custom from lawyer**: €500-€2k one-time (safest)

**Action:**
- [ ] Generate or commission ToS + Privacy Policy
- [ ] Publish on SaaS website (before anyone signs up)
- [ ] Link from signup flow
- [ ] Require checkbox acceptance ("I agree to ToS")
- [ ] Keep copy in records (you need proof users accepted)

---

### 4. Insurance

**Types to consider:**

#### a) Professional Liability Insurance ("Responsabilité Civile Professionnelle")

**Coverage:** If your SaaS causes financial loss to a customer (data loss, downtime, errors)

**Cost:** €300-€1,000/year depending on revenue

**French providers:**
- AXA, Allianz, Generali
- Specialist SaaS brokers: April International, Hiscox

**What to look for:**
- Min €500k coverage (standard)
- Cyber liability rider (data breach costs)
- Covers both you + your SAS
- Covers liability from third-party vendors (Stripe breach, Supabase outage)

**Action:** Get quote from 2-3 providers before launch. Budget €500-€1k/year.

---

#### b) Cyber Liability Insurance ("Assurance Cyber")

**Coverage:** Data breaches, ransomware, business interruption

**Cost:** €1,000-€5,000/year depending on scale + data volumes

**French providers:** Same as above

**What it covers:**
- Notification costs (email to affected users)
- Credit monitoring for users
- Legal defense in breach lawsuits
- Business interruption (lost revenue if hacked)
- Extortion (ransomware demands)

**Action:** Get quote if you handle sensitive data (email, payment info, etc.). Can sometimes be bundled with Professional Liability.

---

#### c) D&O Insurance ("Assurance Dirigeants")

**Coverage:** Personal liability for you as founder/director

**Cost:** €500-€2,000/year

**When needed:** If you have employees, investors, or significant revenue

**Action:** Useful but not essential at pre-launch stage. Add when scaling.

---

## Part 3: GDPR Compliance (Data Controller Responsibilities)

### Your Role

**You (via SAS) are the "Data Controller"**
- You decide what data to collect
- You decide how to use it
- You're responsible to users + CNIL (French data authority)

**Stripe is a "Data Processor"**
- Processes payments on your behalf
- Has a DPA with you
- Must follow your instructions
- Can't use data for their own purposes (except anonymized analytics)

### Required Documentation

#### 1. Privacy Policy (Updated for SAS)

**Must include (French law + GDPR):**

```
1. WHO ARE WE?
   - Company name: [SAS name]
   - Address: [registered office]
   - Contact: [email/phone]
   - Responsible person: [your name, role]

2. WHAT DATA DO WE COLLECT?
   - On signup: email, name, password
   - In-app: usage patterns, feature interactions
   - Payments: card info (Stripe handles, we don't see it)
   - Cookies: Google Analytics, session tracking
   - IP address, browser info

3. WHY DO WE COLLECT IT?
   - Provide the service
   - Process payments
   - Improve the product (analytics)
   - Customer support
   - Legal compliance (invoicing, taxes)

4. WHO CAN ACCESS IT?
   - Our team (you)
   - Stripe (payment processor)
   - Vercel/Supabase (hosting)
   - Google Analytics
   - Our accountant (for invoicing)
   - Any subprocessors you use

5. HOW LONG DO WE KEEP IT?
   - User data: until they delete account (then 30 days for backups)
   - Payment info: Stripe keeps per their policy (not us)
   - Analytics: 14 months (Google Analytics default)
   - Invoices: 6 years (French law)

6. WHAT ARE YOUR RIGHTS?
   - Access: Can request copy of data we have
   - Deletion: Can ask us to delete (right to be forgotten)
   - Correction: Can ask us to fix wrong info
   - Export: Can request data in portable format
   - Portability: Can move to another service
   - Withdraw consent: Stop using the service

7. HOW DO WE PROTECT DATA?
   - Encrypted in transit (HTTPS)
   - Encrypted at rest (database encryption)
   - Access controls (only needed staff)
   - Regular backups
   - Incident response plan

8. COOKIES & TRACKING
   - We use [list cookies]
   - Required for: [functionality]
   - Analytics: [Google Analytics, Mixpanel, etc.]
   - Users can opt out at [link]

9. WHAT IF THERE'S A BREACH?
   - We notify affected users within 72 hours
   - We notify CNIL if affecting 1000+ people
   - You'll receive: [what info]

10. WHO TO CONTACT
    - Privacy questions: [email]
    - Data access requests: [email]
    - CNIL complaint: https://www.cnil.fr/
```

**French-specific requirements:**
- Must be in French (and English if you market to English speakers)
- "Clear and transparent" language (avoid legal jargon)
- Must be accessible from every page (usually in footer)
- Link from ToS
- Dated + versioned (keep history of changes)

**Action:**
- [ ] Use Termly/Iubenda or French legal template
- [ ] Customize for your actual data practices
- [ ] Publish before launch
- [ ] Review annually

---

#### 2. Data Processing Agreements (DPA)

**You need signed DPA from EACH processor:**

**Stripe:**
- Go to: https://stripe.com/en-fr/legal
- Find: "Data Processing Agreement" or "DPA"
- **Action:** Download, read, keep on file
- Note: Stripe's DPA is pre-signed; you just accept terms

**Supabase (if using for database):**
- Go to: https://supabase.com/legal
- Find: DPA section
- **Action:** Download, accept, keep on file

**Vercel (if hosting frontend):**
- Go to: https://vercel.com/legal
- Find: DPA or Data Processing Addendum
- **Action:** Download, accept, keep on file

**Google Analytics:**
- Go to: https://support.google.com/analytics/answer/3379636
- Find: Data Processing Amendment (DPA)
- **Action:** Accept via Google Analytics settings

**Your Accountant (if they access customer data):**
- Create simple DPA (template from CNIL)
- Specifies: What data they can see, how they use it, confidentiality
- **Action:** Have them sign before giving access

**PennyLane (if connected to Stripe):**
- Check: Does PennyLane have DPA?
- If yes: Accept it
- If no: Request it or avoid connecting sensitive data
- **Action:** Verify before connecting

**Action checklist:**
- [ ] Download DPA from Stripe
- [ ] Download DPA from Supabase/Vercel
- [ ] Accept Google Analytics DPA
- [ ] Create DPA for accountant
- [ ] Keep all 4+ copies in "Compliance" folder
- [ ] Review if adding new tools

---

#### 3. Data Processing Record ("Registre de Traitement")

**What it is:** A document listing every way you process personal data

**Why you need it:** GDPR Article 30. CNIL expects you to have this if audited.

**What to include:**

```
TREATMENT #1: User Accounts
- What data: email, name, password hash
- Why: Provide service
- Who processes: Our team
- Stored where: Supabase (Ireland)
- How long: Until account deletion
- Legal basis: User consent (ToS acceptance)

TREATMENT #2: Payment Processing
- What data: Card number, billing address
- Why: Process subscription
- Who processes: Stripe
- Stored where: Stripe (USA, with EU privacy protections)
- How long: Per Stripe retention policy
- Legal basis: Contract (payment processing)

TREATMENT #3: Analytics
- What data: Usage patterns, feature clicks, IP address
- Why: Improve product, understand user behavior
- Who processes: Google Analytics
- Stored where: Google (USA with Privacy Shield/SCCs)
- How long: 14 months
- Legal basis: Legitimate interest (product improvement)

TREATMENT #4: Invoicing
- What data: Company name, email, address (from Stripe)
- Why: Generate invoices for taxes + customer records
- Who processes: Accountant, PennyLane
- Stored where: PennyLane cloud, accountant's system
- How long: 6 years (French tax requirement)
- Legal basis: Legal obligation (tax law)
```

**Tools to create this:**
- **CNIL template** (free): https://www.cnil.fr/ (search "registre de traitement")
- **Simple spreadsheet:** Create in Excel/Google Sheets with columns above
- **Dedicated tools:** OneTrust, TrustArc (overkill for small SaaS)

**Action:**
- [ ] Download CNIL template
- [ ] List each data processing activity (usually 3-6 items)
- [ ] Review with accountant
- [ ] Keep in compliance folder
- [ ] Update if adding new features/data

---

#### 4. Breach Notification Plan

**What you do if data is exposed:**

```
SCENARIO: Database compromised, 100 users' emails exposed

IMMEDIATE (within hours):
1. Confirm breach is real (not false alarm)
2. Contain it (disable compromised account, rotate keys)
3. Assess scope (how much data, how many people, what type)
4. Preserve evidence (logs, backups, system state)
5. Notify your team

WITHIN 72 HOURS:
6. Notify CNIL at: notifications-rgpd@cnil.fr
   - Form: https://www.cnil.fr/ (breach notification form)
   - Include: What happened, who's affected, what you're doing
7. Notify affected users (email from known address)
   - What we know was exposed
   - What you should do (password reset, monitor accounts)
   - Our contact for questions
   - Compensation/credit monitoring if appropriate

WITHIN 10 DAYS:
8. Document investigation results
9. Notify insurance company (if applicable)
10. Post-mortem: What went wrong? How to prevent next time?

LONG-TERM:
11. Update security practices
12. Consider letter/email campaign (ongoing monitoring offer)
```

**French-specific:**
- CNIL form is mandatory if 1000+ people affected
- If <1000, you still should notify them
- Notification must be in French (or user's language)
- Keep records of who you notified + when

**Action:**
- [ ] Create breach notification template (email to users)
- [ ] Get CNIL breach form link: https://www.cnil.fr/
- [ ] Save CNIL contact email
- [ ] Document who to call (team, insurance, lawyer)
- [ ] Drill: Imagine a breach, walk through the plan

---

## Part 4: Stripe-Specific Compliance

### Payment Security (You Don't Store Card Data)

**Good news:** Stripe handles card data, not you
- You never see full card numbers
- You're not PCI-DSS compliant (Stripe is)
- Less risk for you

**But you must:**
- Use Stripe's official SDKs (not custom card forms)
- Never store card numbers in your database
- Use Stripe's webhooks for payment updates (not polling)
- Enable Stripe's fraud detection
- Use HTTPS everywhere

### Stripe Dashboard Security

**Protect your Stripe account:**
- [ ] Enable two-factor authentication (2FA)
- [ ] Use strong password (not shared)
- [ ] Restrict team member access (principle of least privilege)
  - Accountant needs: view transactions only
  - You need: full access
  - Support team needs: dispute resolution only
- [ ] Enable webhook signing (verify requests come from Stripe)
- [ ] Log all dashboard activity (Stripe does this, review monthly)
- [ ] Disable unused API keys

### PCI DSS Compliance

**You're not fully PCI-compliant because Stripe is**
- But you must implement "SAQ A" (Self-Assessment Questionnaire A)
- This is a checklist of basic security practices
- Stripe guide: https://stripe.com/en-fr/payments/pci

**SAQ A checklist:**
- [ ] Use Stripe's official payment methods
- [ ] Don't store card data
- [ ] Use HTTPS on all pages
- [ ] Keep software updated (framework, libraries)
- [ ] Use strong passwords
- [ ] Monitor for suspicious activity
- [ ] Annual vulnerability scan (you can do basic one yourself)

**Action:** Review Stripe's PCI guide, tick off each item.

---

## Part 5: Tax & VAT Compliance (With PennyLane)

### VAT Handling

**Your SAS must charge VAT on subscriptions (20% standard rate in France)**

**But:** If your customers are in the EU and NOT in France:
- Apply their country's VAT rate (usually 15-27%)
- Different for digital services (SaaS)
- **Action:** Use Stripe's Tax feature or PennyLane's VAT automation

**Stripe Tax (recommended):**
- Stripe automatically calculates + collects correct VAT
- Applies by customer location
- One less thing to worry about
- Cost: 0.5% of transaction value (included in Stripe fees)

**PennyLane integration:**
- Syncs transactions from Stripe
- Categorizes income/expenses
- Generates VAT return (CA3 form)
- Tracks quarterly payments
- Your accountant uses this for filing

**Action:**
- [ ] Enable Stripe Tax
- [ ] Connect Stripe to PennyLane
- [ ] Test: Create a test invoice, verify VAT is calculated
- [ ] Monthly: Review PennyLane for categorization errors

---

### Income Tax

**Your SAS structure determines tax treatment:**

**Option 1: Transparent (default for most SAS)**
- SAS itself doesn't pay tax
- Income passes to shareholders (you)
- You pay personal income tax on your share
- File personal tax return (not company return)
- Easier if solo founder

**Option 2: Opaque (elect to pay corporate tax)**
- SAS pays corporate income tax (~25%)
- You pay personal tax only on dividends
- More complex, usually for multi-founder companies
- **Not recommended unless you have co-founders**

**Action:**
- [ ] Ask your accountant: Which option did we choose?
- [ ] Get written confirmation (it's in SAS statutes)
- [ ] File income tax based on that option

---

### Quarterly VAT Returns

**France requires VAT return every 3 months (CA3 form)**

**PennyLane handles calculation, you file:**
- [ ] Jan-Mar: File by Apr 24
- [ ] Apr-Jun: File by Jul 24
- [ ] Jul-Sep: File by Oct 24
- [ ] Oct-Dec: File by Jan 25

**Action:**
- [ ] Set calendar reminders for 1 week before deadline
- [ ] Review PennyLane's CA3 draft for accuracy
- [ ] File online via French tax portal (impots.gouv.fr)
- [ ] Pay VAT owed (Stripe collects it; you owe to government)

---

### Annual Accounting

**Your SAS must file annual accounts with INPI (business registry)**

**Timeline:**
- Fiscal year ends (usually Dec 31)
- By Jun 30 next year: File accounts

**Documents needed:**
- Income statement (P&L)
- Balance sheet (assets/liabilities)
- Cash flow statement
- Notes (explanations of major items)

**PennyLane + accountant handle:**
- Generating these from Stripe/bank data
- Ensuring they're correct
- Filing with INPI (online)
- Keeping copies

**Action:**
- [ ] By Jun 1: Schedule with accountant to file
- [ ] Prepare any supporting docs (invoices, receipts)
- [ ] Review draft accounts for accuracy
- [ ] Sign off on filing
- [ ] Keep copy in records

---

## Part 6: Risk Mitigation Checklist

### Before Launch

- [ ] **Legal**
  - [ ] SAS Statutes reviewed and on file
  - [ ] Terms of Service drafted (web + mobile)
  - [ ] Privacy Policy drafted
  - [ ] Acceptable Use Policy drafted
  - [ ] DPA signed with Stripe, Supabase, Vercel
  - [ ] Insurance quote obtained (Professional Liability min €500k)
  - [ ] Limitation of Liability clause reviewed by lawyer

- [ ] **Data Protection**
  - [ ] Data Processing Record created
  - [ ] Breach Notification Plan drafted
  - [ ] Privacy Policy published
  - [ ] All DPAs downloaded and filed
  - [ ] GDPR checklist completed (see below)
  - [ ] Security scan: Check for public buckets, auth issues

- [ ] **Financial**
  - [ ] Separate SAS bank account opened
  - [ ] Stripe account connected to SAS
  - [ ] PennyLane connected to Stripe + bank
  - [ ] Accountant assigned and briefed
  - [ ] Tax structure (transparent vs opaque) confirmed
  - [ ] Stripe Tax enabled
  - [ ] VAT calculation tested

- [ ] **Technical Security**
  - [ ] All infrastructure on HTTPS
  - [ ] Database encrypted at rest
  - [ ] Automated daily backups configured
  - [ ] Backup restoration tested (restore one, verify data)
  - [ ] API keys stored in secrets (not in code)
  - [ ] Stripe webhook signing enabled
  - [ ] Rate limiting on login/signup
  - [ ] SQL injection prevention (use parameterized queries)
  - [ ] Cross-site scripting (XSS) prevention (sanitize inputs)
  - [ ] Authentication: Passwords hashed with bcrypt/Argon2

- [ ] **Operational**
  - [ ] Incident response playbook (who to call, what to do)
  - [ ] Uptime monitoring configured (alerts if down)
  - [ ] Error logging configured (catch bugs before users do)
  - [ ] Support email monitored daily
  - [ ] Refund policy documented + published
  - [ ] User data export feature (for GDPR data portability)
  - [ ] User account deletion feature (working, tested)

---

### Monthly

- [ ] **Financial**
  - [ ] Review PennyLane for category accuracy
  - [ ] Check bank reconciliation (matches Stripe)
  - [ ] Review VAT calculations (looks right for your customers)

- [ ] **Compliance**
  - [ ] Check CNIL for new guidance (cnil.fr/en)
  - [ ] Review any customer support complaints about data/privacy
  - [ ] Spot-check Terms of Service for needed updates

- [ ] **Security**
  - [ ] Review error logs for suspicious patterns
  - [ ] Check Stripe's security dashboard for alerts
  - [ ] Verify backups completed successfully

---

### Quarterly

- [ ] **Tax**
  - [ ] File VAT return (CA3 form) before deadline
  - [ ] Review quarterly P&L

- [ ] **Compliance**
  - [ ] Security scan (use StaySecure or similar)
  - [ ] Review Terms of Service for needed changes
  - [ ] Update Privacy Policy if data practices changed

---

### Annually

- [ ] **Legal**
  - [ ] Review SAS Statutes for needed changes
  - [ ] Get insurance renewal quote
  - [ ] Consider updating ToS/Privacy Policy

- [ ] **Financial**
  - [ ] File annual accounts (by Jun 30)
  - [ ] Tax planning for next year
  - [ ] Pay any corporate tax owed

- [ ] **Compliance**
  - [ ] Data Processing Record review (any new data types?)
  - [ ] DPA review (any new vendors?)
  - [ ] Security audit (penetration testing if budget allows)
  - [ ] GDPR compliance review (am I still compliant?)

---

## Part 7: Practical Setup Instructions

### Step 1: Create Compliance Folder (Digital)

```
SaaS-Compliance/
├── Legal/
│   ├── SAS_Statutes.pdf
│   ├── Terms_of_Service.pdf
│   ├── Privacy_Policy.pdf
│   ├── Acceptable_Use_Policy.pdf
│   └── Insurance_Policy.pdf
├── GDPR/
│   ├── DPA_Stripe.pdf
│   ├── DPA_Supabase.pdf
│   ├── DPA_Vercel.pdf
│   ├── DPA_Accountant.pdf
│   ├── Data_Processing_Record.xlsx
│   └── Breach_Notification_Plan.md
├── Financial/
│   ├── Stripe_Account_Setup.md
│   ├── PennyLane_Setup.md
│   └── VAT_Checklist.md
└── Security/
    ├── Incident_Response_Plan.md
    ├── Backup_Verification_Log.xlsx
    └── Security_Scan_Results.pdf
```

**Action:**
- Create this folder structure (Dropbox, Google Drive, or encrypted)
- Download all documents ASAP
- Share with accountant (read-only)

---

### Step 2: Customize Legal Documents

**Privacy Policy:**
- Use Termly.io or Iubenda
- Select: France + GDPR
- Customize: List your actual data practices
- Download French version
- Publish on website

**Terms of Service:**
- Use Termly.io or French legal template
- Customize: Your limitation of liability (€500 min recommended)
- Add: Your acceptable use policy
- Customize: Your support/refund policy
- Publish on website

---

### Step 3: Set Up Stripe for Compliance

1. **Enable Stripe Tax**
   - Go to: Dashboard → Settings → Tax
   - Enable: Tax on subscriptions
   - Configure: Tax IDs for your company
   - Test: Create invoice, verify VAT calculated

2. **Configure Webhooks**
   - Go to: Dashboard → Webhooks
   - Add endpoint: Your server URL (e.g., api.yourapp.com/stripe-webhook)
   - Select events: invoice.payment_succeeded, invoice.payment_failed, customer.subscription.deleted
   - Your server must verify webhook signature (Stripe's secret key)

3. **API Keys Security**
   - Go to: Dashboard → API Keys
   - Restrict: Don't share or publish keys
   - Use: Different key for test vs live
   - Store: In `.env` file, never in code

4. **Team Access**
   - Go to: Dashboard → Team Settings
   - Add accountant: View-only access (they don't need to approve charges)
   - Restrict: They can't change Stripe settings

---

### Step 4: Connect PennyLane

1. **Link Stripe**
   - Go to: PennyLane → Connections → Stripe
   - Authorize: Allow PennyLane to read your Stripe transactions
   - Verify: Transactions appear in PennyLane within 1 hour

2. **Link Bank Account**
   - Go to: PennyLane → Connections → Your Bank
   - Add: SAS bank account
   - Verify: Bank transactions sync

3. **Configure VAT**
   - Go to: PennyLane → Settings → VAT
   - Country: France
   - Rate: 20% (or applicable)
   - If EU customers: Enable reverse-charge (PennyLane calculates per customer country)

4. **Test End-to-End**
   - Create test invoice in Stripe
   - Wait 10 minutes
   - Verify: Appears in PennyLane
   - Categorize: Check it's categorized as "Income" correctly
   - Expected VAT: Verify calculation is correct

---

### Step 5: Security Hardening

**Before accepting first customer:**

1. **Database Security**
   - Enable encryption at rest
   - Enable automated daily backups
   - Test backup restoration (restore one, verify data integrity)
   - Delete backups older than 30 days (compliance)

2. **Application Security**
   - All pages on HTTPS (force redirect http → https)
   - Security headers:
     ```
     Content-Security-Policy: default-src 'self'
     X-Content-Type-Options: nosniff
     X-Frame-Options: DENY
     X-XSS-Protection: 1; mode=block
     ```
   - Rate limiting: Max 5 login attempts per minute
   - Password hashing: Bcrypt/Argon2 (not MD5, not SHA1)

3. **API Security**
   - API keys in secrets (not in code)
   - Stripe webhook signature verification
   - Logs: Don't log sensitive data (passwords, card numbers)
   - Rotation: Change keys if exposed

4. **Access Control**
   - Only you can access admin panel
   - If hiring: Restricted permissions (read invoices, can't delete)
   - 2FA on your account (Stripe, PennyLane, hosting)

5. **Monitoring**
   - Uptime monitoring: Get alerted if down
   - Error tracking (Sentry, LogRocket)
   - Database monitoring: Get alerted if large sudden queries
   - Security log review: Monthly

---

## Part 8: Crisis Scenarios & What to Do

### Scenario 1: Data Breach (Emails Exposed)

**Immediate (1 hour):**
1. Confirm breach (not false alarm)
2. Rotate database passwords
3. Revoke exposed access tokens
4. Gather evidence (logs, affected records)
5. Call your lawyer (have number ready)
6. Notify your insurance company

**Within 24 hours:**
7. Notify CNIL (if 1000+ people affected)
8. Draft user notification email
9. Implement fix (patch security hole)
10. Document root cause analysis

**Within 72 hours:**
11. Send notification to all affected users
12. Publish incident report (transparency builds trust)
13. Update security practices

**Action now:** Get contact number for lawyer specializing in GDPR

---

### Scenario 2: User Sues You (Service Caused Financial Loss)

**Immediate:**
1. Do NOT delete any evidence (logs, emails, code)
2. Contact your insurance company (they'll assign lawyer)
3. Contact your lawyer
4. Tell your accountant (financial impact)
5. Do NOT admit fault publicly

**What protections help:**
- Limitation of Liability clause (limits damages to what they paid)
- Proof of reasonable security (backups, encryption, monitoring)
- DPAs in place (shows you followed GDPR)
- Insurance policy (covers legal costs)

**Action now:** Know your insurance's claim process (call their number)

---

### Scenario 3: Payment Processing Problem (Stripe Frozen Account)

**Immediate:**
1. Contact Stripe support (chat in dashboard)
2. Email Stripe's appeals address (provided in freeze notice)
3. Gather documentation: ToS, TOS compliance, customer complaints
4. Contact your accountant (revenue impact)
5. Prepare 7-day cash buffer (worst case: weeks to resolve)

**Prevention:**
- Monitor Stripe dashboard for disputes/chargebacks
- Respond to customer complaints quickly
- Clear refund policy (reduces disputes)
- Good documentation (invoices, ToS acceptance)

**Action now:** Know who to email at Stripe (in Terms of Service)

---

## Part 9: Annual Compliance Audit Checklist

**Every January, go through this:**

- [ ] **Legal**
  - [ ] Review SAS Statutes for needed changes
  - [ ] Update ToS for new features/policies
  - [ ] Update Privacy Policy (any new data practices?)
  - [ ] Review Terms for CNIL guidance changes (cnil.fr/en)
  - [ ] Insurance renewal: Get quote, consider coverage increases

- [ ] **GDPR**
  - [ ] Data Processing Record: Any new data types? Update it.
  - [ ] DPA check: Any new vendors? Get DPA, add to file.
  - [ ] Privacy Policy: Ensure it matches actual practices
  - [ ] User features: Can users export their data? Delete account?

- [ ] **Financial**
  - [ ] Tax planning: Consult accountant about optimization
  - [ ] VAT: Verify quarterly returns were filed correctly
  - [ ] Annual accounts: Filed on time with INPI?
  - [ ] Budget: Plan for insurance, compliance tools, lawyer retainer

- [ ] **Security**
  - [ ] Security audit: Run penetration test or hire firm (~€1-3k)
  - [ ] Backup testing: Verify restore works
  - [ ] Password policy: Force change if too old
  - [ ] Vendor review: Any processors with known breaches? Migrate if needed.

- [ ] **Operational**
  - [ ] Support review: Any patterns in complaints? Fix them.
  - [ ] Uptime review: What was our availability? Target improvements.
  - [ ] Incident log: Document any issues, how they were resolved.
  - [ ] Future planning: What compliance changes coming (AI regulation, etc.)?

---

## Summary: Your Compliance Stack

| Component | Tool/Setup | Cost | Frequency |
|-----------|-----------|------|----------|
| **Legal Structure** | SAS (you have) | €0/year | One-time |
| **Legal Docs** | ToS, Privacy, AUP | €500 (one-time) or €50/year (Termly) | Annual review |
| **Insurance** | Professional Liability + Cyber | €1,000-€3,000/year | Annual renewal |
| **Payment** | Stripe + Stripe Tax | 2.9% + 0.3% per transaction | Ongoing |
| **Accounting** | PennyLane + Accountant | €300-€600/year (PL) + €1-2k/year (accountant) | Monthly/Quarterly |
| **Data Protection** | Privacy Policy + DPAs + Registre | €0-€500 | Annual review |
| **Backups** | Automated (database native) | €0-€100/month | Daily |
| **Monitoring** | Uptime + error tracking | €0-€200/year | Continuous |
| **Security** | Hardening + annual audit | €0 (DIY) or €1-3k/year (hired) | Quarterly checks, annual audit |

**Total annual compliance cost:** €3,500-€8,500 (including insurance, accounting, tools)

**Payoff:** 
- Protection against lawsuits (insurance + legal docs)
- Peace of mind (documented processes, regular audits)
- Tax efficiency (accountant optimizes structure)
- Regulatory compliance (GDPR, VAT)
- Trust with customers (transparency, security)

---

## Next Steps

1. **This week:**
   - [ ] Create compliance folder (Dropbox/Google Drive)
   - [ ] Download DPAs from Stripe, Supabase, Vercel
   - [ ] Get 2-3 insurance quotes (Professional Liability)

2. **Next week:**
   - [ ] Generate ToS + Privacy Policy (Termly/Iubenda)
   - [ ] Review SAS Statutes with accountant
   - [ ] Enable Stripe Tax + webhooks
   - [ ] Connect PennyLane to Stripe

3. **Before launch:**
   - [ ] Sign DPAs, store in compliance folder
   - [ ] Purchase Professional Liability insurance
   - [ ] Security scan + hardening
   - [ ] Publish ToS + Privacy Policy on site
   - [ ] Data Processing Record completed
   - [ ] Test everything end-to-end

4. **Post-launch:**
   - [ ] Monthly: Review PennyLane, monitor security
   - [ ] Quarterly: File VAT, security scan
   - [ ] Annually: Full compliance audit, insurance renewal

---

## Resources

### French Authorities
- **CNIL** (data protection): https://www.cnil.fr/
- **URSSAF** (employment/social): https://www.urssaf.fr/
- **INPI** (business registry): https://www.inpi.fr/
- **French Tax** (impots): https://www.impots.gouv.fr/

### Legal/Compliance Tools
- **Termly** (ToS/Privacy generator): https://termly.io/
- **Iubenda** (EU-compliant): https://www.iubenda.com/
- **LegalStart** (French legal templates): https://www.legalstart.fr/
- **Rocket Lawyer FR** (French lawyer network): https://www.rocketlawyer.fr/

### Payments & Accounting
- **Stripe Tax**: https://stripe.com/en-fr/payments/tax
- **Stripe PCI Compliance**: https://stripe.com/en-fr/payments/pci
- **PennyLane**: https://www.pennylane.io/

### Security & Monitoring
- **StaySecure** (security scan): https://www.staysecure.dev/
- **Sentry** (error tracking): https://sentry.io/
- **Uptime monitoring**: https://www.uptime.com/ or Datadog

### Insurance (Get quotes)
- **April International**: https://www.april.fr/
- **Hiscox**: https://www.hiscox.fr/
- **Allianz**: https://www.allianz.fr/
- **AXA**: https://www.axa.fr/

---

## Related

- [[concepts/eu-indie-dev-compliance-france-detailed]] — Starter path for €0-10k/year solo devs
- [[projects/logisport/_index]] — Your security infrastructure foundation
- [[projects/spottmedia-philosophy]] — Building trustworthy systems
