---
type: concept
title: Post-Quantum Bitcoin (Fireblocks PQB)
url: >-
  https://www.theblock.co/news/web3/2026-12-01-fireblocks-quantum-safe-bitcoin-transactions-cheap-as-coffee-446110
source: The Block
created: 2026-12-02T00:00:00.000Z
updated: 2026-12-02T00:00:00.000Z
source_kind: mcp:put_page
ingested_via: mcp:put_page
ingested_at: '2026-12-02T18:47:40.978Z'
trust_tier: agent_written
tags:
  - bitcoin
  - post-quantum
  - quantum-cryptography
  - security
---

# Post-Quantum Bitcoin (Fireblocks PQB)

**Source:** [The Block article](https://www.theblock.co/news/web3/2026-12-01-fireblocks-quantum-safe-bitcoin-transactions-cheap-as-coffee-446110)  
**Researcher:** Oren Yomtov (Fireblocks)  
**Date:** December 1, 2026  
**Key Innovation:** 20x reduction in quantum-safe Bitcoin transaction costs ($60 → $3)

---

## Summary

Fireblocks released **Post-Quantum Bitcoin (PQB)**, an open-source research project that dramatically reduces the cost of quantum-resistant Bitcoin transactions. The research builds on [[StarkWare]]'s earlier quantum-safe transaction format (used for the first mainnet quantum-safe Bitcoin transaction) but optimizes it for practical, everyday use.

**Core Achievement:** Cuts quantum-resistant transaction costs from ~$60 to ~$3 per transaction—a 20x improvement that makes quantum-safe transactions economically viable without requiring any changes to Bitcoin's consensus rules.

---

## Key Concepts

### 1. Quantum Threat to Bitcoin (The Why)

**Problem:** Bitcoin's security relies on ECDSA (Elliptic Curve Digital Signature Algorithm), which is vulnerable to Shor's algorithm—a quantum computing algorithm that could break ECDSA in polynomial time if a sufficiently powerful quantum computer exists.

**Timeline:** Industry estimates suggest cryptographically relevant quantum computers (CRQCs) could emerge within 10–20 years, though timelines vary.

**Impact on Bitcoin:**
- Private keys could theoretically be derived from public keys
- Funds stored in certain address types could become vulnerable
- UTXOs with exposed public keys (e.g., from reused addresses) are at highest risk

---

### 2. Post-Quantum Cryptography (The Solution)

**Approach:** Replace ECDSA with post-quantum cryptographic algorithms that are mathematically hard for both classical and quantum computers to break.

**Candidates:**
- **CRYSTALS-Dilithium** (lattice-based, signing)
- **CRYSTALS-Kyber** (lattice-based, key encapsulation)
- **SPHINCS+** (hash-based, stateless)
- **Rainbow** (multivariate polynomial-based)

These are slower and produce larger signatures/keys than ECDSA, which is where the cost problem comes in.

---

### 3. StarkWare's Quantum-Safe Transaction Format (The Foundation)

**Concept:** StarkWare (known for StarkNet and Cairo) pioneered an on-chain transaction format that allows quantum-resistant signatures to be verified on Bitcoin mainnet **without consensus changes**.

**How It Works:**
- Wraps post-quantum signatures in a Bitcoin-compatible transaction format
- Uses Bitcoin's existing OP codes and script capabilities
- Verifies the quantum-safe signature cryptographically but as *part of the transaction logic*, not at the protocol level

**Cost Problem with StarkWare's Format:**
- Post-quantum signatures are large (Dilithium signatures: ~2.4–3.3 KB vs. ECDSA: 71–72 bytes)
- Large signatures = more data = higher transaction fees
- At Bitcoin's 2026 fee rates, this pushed costs to $60+ per transaction

---

### 4. Fireblocks' Optimization (The Innovation)

**What PQB Does:**
- Implements several compression and encoding optimizations on top of StarkWare's format
- Reduces the on-chain footprint of post-quantum signatures
- Maintains cryptographic security while reducing data size by ~20x

**Likely Techniques (inferred from public research):**
- More efficient signature compression
- Optimized Merkle tree structures for multi-signature schemes
- Better byte-packing and encoding schemes
- Possible use of threshold signatures to reduce per-signature overhead

**Result:** Drops cost from $60 to $3, making quantum-safe Bitcoin viable for routine transactions.

---

## Fireblocks Credibility Assessment

### ✓ Strong Signals

1. **Custodial Track Record**
   - Founded ~2018, now a leading institutional Bitcoin/crypto custodian
   - Manages billions in assets for hedge funds, traditional finance, exchanges
   - Security-first reputation in the industry

2. **Open-Source Research**
   - Publishing as open-source (not proprietary) lowers financial incentive to overstate results
   - Peer review becomes possible; community validation is built in

3. **Building on Established Work**
   - References [[StarkWare]]'s prior quantum-safe transaction (which happened on mainnet)
   - Not claiming to solve quantum-resistant Bitcoin from scratch
   - Incremental optimization is more credible than revolutionary claims

4. **No Consensus Rule Changes Required**
   - Fits within Bitcoin's existing capabilities
   - Doesn't require community adoption or controversial hard forks
   - Practical from day one

5. **Researcher Credibility**
   - Oren Yomtov is a known cryptography researcher
   - Fireblocks' research team has published peer-reviewed work

### ⚠ Caveats

1. **Not Yet Battle-Tested**
   - This is research/early implementation, not production code
   - Real-world quantum resistance claims need independent audit
   - Performance under various fee conditions untested at scale

2. **UX/Adoption Friction**
   - Even at $3/tx, quantum-safe Bitcoin requires opt-in adoption
   - Most users won't migrate existing funds proactively
   - Requires wallet support and user education

3. **Quantum Timeline Uncertainty**
   - If quantum computers remain decades away, urgency may fade
   - If quantum threat accelerates, $3 may still seem expensive

4. **Alternative Approaches Exist**
   - **Bitcoin-layer solutions:** Soft forks that upgrade ECDSA (e.g., BIP 341 Taproot can support new signing algorithms)
   - **Layer 2:** Quantum-safe signatures on sidechains or rollups
   - **Escrow/multisig:** Pre-commitment to quantum-safe custody before quantum threat
   - Fireblocks' on-chain approach is *one option*, not the only path

### Overall Credibility: **7/10 — High on Research, Medium on Practical Urgency**

**Why not 9/10?**
- Track record is real, but quantum threat remains theoretical
- Practical adoption path unclear; most Bitcoin users won't opt-in without consensus
- Needs independent cryptographic audit and real-world testing

**Why 7/10 and not lower?**
- Fireblocks is a legitimate, well-funded custodian with security expertise
- Open-source publication and peer review are possible
- Building on proven StarkWare work, not making wild claims
- Fits Bitcoin's existing architecture (no fork required)

---

## How This Integrates into Bitcoin

### Path 1: User-Opt-In (Current Fireblocks Approach)

**Timeline: Now**

1. Users who want quantum-safe protection can send funds using the PQB format
2. Transaction is validated on-chain using existing OP codes
3. Custody providers (Fireblocks, exchanges) offer it as an option
4. No consensus change needed; backward compatible

**Limitation:** Only works for users who opt-in. Existing Bitcoin remains ECDSA-based.

---

### Path 2: Soft Fork Upgrade (Future, If Consensus Emerges)

**Timeline: 2027–2030**

If quantum threat accelerates or Bitcoin community agrees:

1. **Bitcoin Core proposes a soft fork** that adds native post-quantum signature verification
2. Network votes on upgrade
3. New address type emerges (e.g., `bc1q...` for quantum-safe, like Taproot)
4. Users gradually migrate funds to new addresses
5. Fireblocks' PQB format becomes a bridge until full upgrade

**Example:** Similar to how SegWit (2017) and Taproot (2021) added new address types without breaking the protocol.

---

### Path 3: Sidechain/Layer 2 (Alternative)

**Timeline: 2027+**

1. Build a Bitcoin sidechain (e.g., Stacks, Liquid, or new L2) with native post-quantum support
2. Custody providers offer bridged custody on L2
3. Users get quantum-safe transactions at faster settlement and lower cost
4. Eventual atomic swap to Layer 1 when Layer 1 upgrades

---

## Practical Implications for Crypto Investors/Custodians

### For Long-Term Hodlers (10+ years)

- **Action:** Monitor quantum-safe custody offerings from Fireblocks, Coinbase Custody, etc.
- **Why:** If you're holding for 20+ years, quantum threat becomes real. Opt-in migration now is cheaper than emergency re-keying later.
- **Timeline:** Start learning about PQB and quantum-safe addresses in 2027.

### For Active Traders

- **Action:** None needed immediately. Exchanges handle custody security.
- **Consider:** Choose exchanges/wallets that support quantum-safe migration (future feature).

### For Bitcoin Infrastructure (Mining Pools, Exchanges)

- **Action:** Begin integration testing of Fireblocks PQB or similar solutions.
- **Why:** Early adoption = competitive advantage if quantum threat accelerates.
- **Timeline:** 2027–2028 pilot programs, 2029+ production rollout.

---

## Open Questions

1. **Is $3 sustainable?** Depends on Bitcoin fee market. If fees rise sharply, quantum-safe costs may too.
2. **Will consensus shift?** Bitcoin community is decentralized; quantum threat may not trigger urgency until CRQCs are imminent.
3. **What's the real timeline?** NIST estimates vary from 15–30 years. Industry estimates diverge more.
4. **Will Layer 2 alternatives emerge first?** Possibly faster/cheaper than waiting for Layer 1 upgrade.

---

## References

- **Fireblocks PQB Research:** Open-source (GitHub link in article)
- **StarkWare Quantum-Safe BTC Tx:** First mainnet quantum-safe Bitcoin transaction
- **NIST Post-Quantum Cryptography Standards:** [NIST PQC Standardization](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization-and-analysis)
- **Bitcoin Soft Fork History:** Segwit (BIP 141), Taproot (BIP 341)

---

## Related

- [[projects/crypto-fintech]] — Crypto & fintech research hub
- [[projects/financial-planning/bitcoin-glossary]] — Bitcoin hodling strategy
- [[companies/fireblocks]] — Company page (to create)
- [[companies/starkware]] — Company page (to create)
