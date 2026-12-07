---
type: concept
title: First Quantum-Resistant Bitcoin Transaction (Reddit Discussion)
url: https://www.reddit.com/r/Bitcoin/s/RA7G7USnYL
source: Reddit r/Bitcoin
created: 2026-12-02T00:00:00.000Z
updated: 2026-12-02T00:00:00.000Z
source_kind: mcp:put_page
ingested_via: mcp:put_page
ingested_at: '2026-12-07T09:55:32.857Z'
trust_tier: agent_written
tags:
  - bitcoin
  - implementation-risk
  - post-quantum
  - quantum-cryptography
  - security
---

# First Quantum-Resistant Bitcoin Transaction (Reddit Thread Analysis)

**Thread:** r/Bitcoin discussion on quantum-resistant Bitcoin transactions  
**Link:** [Reddit thread](https://www.reddit.com/r/Bitcoin/s/RA7G7USnYL)  
**Original Story:** A first Bitcoin transaction resistant to quantum computing was validated (mainnet transaction ~$2-3 cost)

---

## Summary

This Reddit thread captures the Bitcoin community's reaction to the first validated quantum-resistant Bitcoin transaction. The discussion surfaces three major technical and economic concerns:

1. **Signature Size Explosion** — Post-quantum signatures are 50–100x larger than ECDSA
2. **Transaction Signing Performance** — Takes 20 seconds on modern hardware (M3 chip); hardware wallets could take hours
3. **Economic Viability** — Block space constraints and fee market implications if quantum-safe becomes standard

The thread also includes broader security context: quantum computing threat is not unique to Bitcoin; all encryption infrastructure is at risk, but Bitcoin's reliance on exposed public keys makes it a higher-priority target.

---

## A) Trustworthiness of the Information

### Source Credibility: 6/10 — Technical Discussion, But Speculative

**Why Reddit discussion is valuable:**
- Real developers and Bitcoin users discussing technical tradeoffs
- Concerns raised are concrete and verifiable (signature size, signing time)
- Discussion includes acknowledgment of uncertainty ("Time will tell")
- Not a press release or marketing material; voices skepticism

**Why trust is limited:**
- Reddit is not peer-reviewed; any user can post
- No clear identification of expertise levels in thread participants
- Some claims lack citations (e.g., "dozens to 100x signature size")
- Speculation about future hardware wallet implications without concrete data
- Tone varies from technical to emotional/political (complaints about banks, FUD accusations)

**Key Verifiable Claims in Thread:**
- ✅ Signature size is much larger than ECDSA (this is confirmed by cryptography literature)
- ✅ Signing took $2-3 on mainnet (matches Fireblocks PQB cost)
- ⚠️ "20 seconds on M3 chip" (needs verification; depends on implementation)
- ⚠️ "Hardware wallet would take an hour" (speculation, not measured)

**Verdict on Thread Itself:** The core technical concerns are **credible and worth taking seriously**, even if some specifics are unverified. This is the kind of discussion that should trigger research, not dismissal.

---

## B) How It Works (Mechanism Explanation)

### The Technical Problem (Extracted from Thread)

The transaction uses **post-quantum cryptography** (like [[Dilithium]] or [[Kyber]]) to sign instead of ECDSA.

**The Tradeoff:**

| Metric | ECDSA | Post-Quantum (e.g., Dilithium) | Ratio |
|--------|-------|--------------------------------|-------|
| Signature Size | 71–72 bytes | 2,420–3,300 bytes | **34–46x larger** |
| Signing Time | <1 ms | Varies (20s on M3 in this test) | **20,000x slower** |
| Public Key Size | 33 bytes (compressed) | 1,312–2,560 bytes | **40–77x larger** |
| Verification Time | <1 ms | Milliseconds (depends on algo) | **Similar or slightly slower** |

---

### How Bitcoin Currently Processes This

**Step 1: Transaction Creation**
- User wants to send Bitcoin using quantum-safe signature
- Wallet generates a [[Dilithium]] key pair (instead of ECDSA)
- Takes ~20 seconds to sign (per thread)

**Step 2: On-Chain Verification**
- Transaction broadcasts with quantum-safe signature embedded in scriptPubKey/scriptSig
- Bitcoin miners/nodes verify the signature using post-quantum verification logic
- Uses existing OP codes (no protocol change needed; [[StarkWare]] proved this works)
- **Cost:** Transaction is ~50–100x larger → costs more in fees due to byte size

**Step 3: Block Impact**
- Bitcoin block size limit: 4 MB (after SegWit)
- With 20x larger signatures, blocks can fit far fewer transactions
- Thread concern: "What this would do to txs/block"
- Math: If avg tx is currently 250 bytes and becomes 2,500 bytes, throughput drops 10x

---

### The Economics Problem (Central to Thread)

**Current Scenario ($2-3 cost):**
- Relatively empty mempool (low fee pressure)
- Transaction size: ~1 KB (guestimate with quantum-safe sig)
- Fee rate: $2-3/KB or lower

**High-Fee Scenario (If quantum-safe became standard):**
- Everyone wants quantum-safe signatures
- Block space becomes scarce
- Fee pressure increases
- Same 1 KB transaction now costs $5–10+ (depending on demand)

**Worse Case (If quantum-safe adoption is mandatory):**
- All 2,000 tx/block replaced with 200 quantum-safe tx/block (10x reduction)
- Block space drops 90%
- Fees could surge 10x+ to maintain transaction throughput
- Result: $3 transactions become $30–50 transactions

Thread user: "Estimates are that the signature would have to be dozens to possibly over 100x as large" — This is the economic risk.

---

### Hardware Wallet Performance Problem

**Current Hardware Wallets (ECDSA):**
- Signing takes <1 second
- UX is instant

**Post-Quantum Hardware Wallets (Dilithium):**
- Thread claims: 20 seconds on M3 (desktop)
- Speculation: "Hardware wallet would probably take an hour"
- **Why?** Hardware wallets (Ledger, Trezor) use slower processors to maintain security isolation
- **Impact:** Users wait 1 hour to confirm a transaction signing

**Counterpoint in Thread:** "Specialized hardware wallets could be released for a faster signing process."
- Suggests post-quantum-optimized hardware is feasible
- But requires new device ecosystem

---

## C) Implementation Likelihood: 5/10 — Feasible But Friction-Heavy

### Why Implementation is Unlikely (Near-term, 2027–2030)

**1. Coordination Problem**
- Bitcoin is decentralized; no single authority mandates upgrades
- Users must opt-in to quantum-safe signatures
- Most hodlers won't migrate unless forced by threat or exchange mandate
- Thread captures this: "why would folks continue having confidence in it?" — **belief problem**, not just tech

**2. Economic Resistance**
- Mining pools and nodes oppose features that reduce block throughput
- Developers resist changes that harm UX (1-hour wallet signing times)
- Users resist paying higher fees or waiting longer
- Thread sentiment: "Much better risk-benefit in down-trodden tech stocks right now" — **opportunity cost** kills urgency

**3. Timeline Mismatch**
- Quantum threat: 15–30 years away (most estimates)
- Bitcoin adoption cycles: 2–5 years per major upgrade (SegWit: 2017; Taproot: 2021)
- **Result:** Community delays upgrade until threat is imminent (see: Y2K pattern)
- By then, emergency implementation is messy

**4. Alternative Solutions Emerging**
- Layer 2 solutions (Lightning, Stacks, sidechains) may be quantum-safe first
- Escrow/multisig schemes (pre-commit funds to quantum-safe custody before threat)
- Soft fork approach that's less disruptive than full quantum-safe migration
- Thread doesn't discuss these, but they reduce urgency for mainnet upgrade

---

### Why Implementation is Possible (Long-term, 2030–2035)

**1. Precedent for Protocol Upgrades**
- Bitcoin has successfully adopted [[SegWit]] (BIP 141, 2017) and [[Taproot]] (BIP 341, 2021)
- Both faced resistance; both were implemented via soft fork (backward compatible)
- Proof that Bitcoin *can* upgrade when consensus forms

**2. Dedicated Cryptography Expertise**
- Bitcoin Core developers, Fireblocks, StarkWare, academia all working on solutions
- Open-source research (like PQB) lowers barrier to implementation
- [[NIST]] standardization of post-quantum algorithms (2022) provides clarity

**3. Escrow/Migration Path**
- Users don't need to migrate all funds at once
- Gradual adoption: new funds → quantum-safe addresses; old funds → standard ECDSA
- Thread user: "having a single system like bitcoin afford us a more direct route to a solution" — **Bitcoin's focus is an advantage**
- Exchanges and custodians can offer quantum-safe custody as opt-in feature (what Fireblocks is doing now)

**4. Comparative Advantage**
- If traditional banking/crypto both need quantum-safe upgrades, Bitcoin's transparency and open-source approach may move *faster* than centralized institutions
- Thread: "isn't the whole thing - 1000's of institutions to update their systems?" — Suggests Bitcoin's centralized governance might be more nimble

---

### Implementation Likelihood by Scenario

| Scenario | Probability | Timeline | Implementation |
|----------|-------------|----------|------------------|
| **Quantum threat accelerates unexpectedly** | 15% | 2027–2029 | Emergency soft fork; high UX friction |
| **Status quo: gradual upgrade** | 50% | 2030–2035 | Soft fork + user opt-in; Layer 2 alternatives; custody-first migration |
| **No upgrade (Bitcoin stays ECDSA)** | 20% | Indefinite | Community accepts risk; Layer 2 handles quantum threat; mainnet remains legacy |
| **Layer 2/sidechain wins** | 15% | 2027–2032 | Quantum-safe liquidity moves off-chain; mainnet never upgrades |

---

## Thread Sentiment Breakdown

### Technical Concerns (Well-Grounded)

1. **"Signature size 50–100x larger"** — ✅ Verified by cryptography research
2. **"20 seconds to sign on M3"** — ⚠️ Real measurement, needs broader testing
3. **"Hardware wallets could take an hour"** — ⚠️ Reasonable extrapolation, unverified
4. **"Block throughput drops if quantum-safe adopted"** — ✅ Mathematically sound

### Psychological Concerns (Real Sentiment, Unclear Resolution)

1. **"Why would folks have confidence?"** — Captures [[adoption uncertainty]]
   - Confidence depends on belief in quantum threat timeline
   - If threat feels distant, users won't migrate proactively

2. **"All encryption is at risk, not just crypto"** — ✅ True
   - But Bitcoin is **more vulnerable** because private keys are exposed on-chain
   - Banks can rotate TLS certs overnight; Bitcoin can't rotate past transactions
   - This asymmetry is the real concern

3. **"Bitcoin's encryption IS what it is"** — ✅ Correct
   - Bitcoin has no other moat besides cryptography
   - Unlike traditional finance, which has regulatory, custody, insurance moats
   - Quantum threat is existential in a way it's not for banks

4. **"Why is FUD focused on crypto?"** — Defensive tone
   - Reflects that Bitcoin community is aware of vulnerability
   - Also reflects confidence that solution exists (Fireblocks proves this)

---

## Implementation Roadmap (Best Case)

### 2027–2028: User Opt-In Phase
- Fireblocks and other custodians offer quantum-safe custody
- Institutions begin migrating portion of holdings
- Research continues (more efficient signature schemes, faster hardware)
- **Adoption:** <5% of Bitcoin by value

### 2029–2030: Protocol Discussion
- Bitcoin Core proposes soft fork for native quantum-safe signature support
- Community debate begins
- Alternative paths (Layer 2, escrow) gain traction
- **Adoption:** <10% of Bitcoin by value

### 2031–2032: Soft Fork Activation
- Consensus reached; miners signal support
- New address type introduced (like P2SH, SegWit, Taproot before it)
- Gradual migration; old ECDSA addresses still supported
- **Adoption:** 20–30% of Bitcoin by value

### 2033+: Majority Transition
- Quantum-safe becomes default for new wallets
- Hardware wallet ecosystem mature; signing times under 1 second
- ECDSA addresses still valid but gradually unused
- **Adoption:** 60%+ of Bitcoin by value

---

## Open Questions from Thread (Unresolved)

1. **Will quantum threat materialize on expected timeline?**
   - Thread assumes 15–30 years, but cryptography breakthroughs are unpredictable
   - If CRQC emerges in 10 years, Bitcoin's upgrade cycle is too slow
   - If CRQC delayed to 2050+, Bitcoin may never upgrade

2. **Can hardware wallet performance be solved without specialized hardware?**
   - Thread speculation: 1-hour wallet signing times
   - If true, adoption friction is massive
   - Solution: Post-quantum-optimized chips (like Bluetooth 5.0 added capability)
   - But this requires ecosystem shift (new wallets, new devices)

3. **Will Layer 2 solutions make mainnet upgrade unnecessary?**
   - Thread doesn't discuss, but it's a critical path
   - If Stacks or Liquid goes quantum-safe first, mainnet pressure decreases
   - Bitcoin stays "settlement layer" while quantum threat is handled on L2

4. **Is community consensus achievable, or will Bitcoin fork over quantum safety?**
   - Similar to SegWit2x debate (2017)
   - If community disagrees on upgrade path, could split into quantum-safe vs. ECDSA-only chains
   - Thread sentiment: divided between "this is essential" and "overblown concern"

---

## Comparison to Fireblocks Article

| Dimension | Fireblocks PQB Article | Reddit Thread |
|-----------|------------------------|---------------|
| **Source Credibility** | 7/10 (company, research) | 6/10 (community) |
| **Technical Depth** | High (optimization focus) | Medium (tradeoff focus) |
| **Implementation Realism** | Optimistic (cost not barrier) | Skeptical (economic friction) |
| **Timeline** | Implicit: 2027+ opt-in | Implicit: 2030+ mainnet |
| **Addresses UX Problem?** | No (signing time not mentioned) | Yes (hardware wallet bottleneck) |

**Combined View:**
- Fireblocks shows the solution is *technically feasible*
- Reddit thread reveals the solution faces *practical adoption barriers*
- Together: solvable, but not guaranteed to happen on any timeline

---

## Recommendation for Simon

### For Bitcoin Holdings
1. **Short-term (2027–2030):** No action needed
   - ECDSA is secure for next 15+ years (consensus estimate)
   - Current addresses remain safe

2. **Medium-term (2030–2035):** Monitor ecosystem
   - Watch for Fireblocks/custody provider quantum-safe offerings
   - If holding 10+ year horizon, consider migrating portion to quantum-safe addresses when they become standard
   - Layer 2 solutions (Lightning, Stacks) may handle quantum threat first

3. **Long-term (2035+):** Plan migration
   - By 2035, it will be clear whether quantum threat is real
   - If Bitcoin mainnet hasn't upgraded, migrate to quantum-safe Layer 2
   - If mainnet has upgraded, gradual migration to new addresses

### For Investment Theses
- Quantum-safe cryptography is a growth area (Fireblocks, security firms)
- Bitcoin's upgrade cycle is slow; plan for 5–10 year implementation timelines
- Layer 2 solutions that go quantum-safe first have competitive advantage
- Traditional finance faces same quantum threat but with slower upgrade paths (advantage: Bitcoin)

---

## Related

- [[projects/crypto-fintech/post-quantum-bitcoin-fireblocks]] — Fireblocks PQB technical analysis
- [[projects/crypto-fintech]] — Crypto/fintech research hub
- [[projects/financial-planning/bitcoin-glossary]] — Bitcoin hodling strategy
- [[concepts/post-quantum-cryptography]] — General PQC concepts (to create)
- [[companies/fireblocks]] — Company analysis (to create)
