# Continuous Proof of Solvency

**A plain-language briefing for assurance professionals.** No cryptography background needed.

Read the formatted one-pager: **[GitHub Pages site](https://segovchik.github.io/continuous-proof-of-solvency/)**

---

## The problem, in one paragraph

When a crypto exchange or stablecoin issuer fails, it is almost never because the assets were fake — it is because the **internal ledger of customer balances** said things that were not true, and nobody outside the company could check. FTX is the canonical case. The industry's responses so far are periodic: monthly reserve attestations, and "proof of reserves" snapshots. Both are photographs of a single moment. Between photographs, anything can happen — and has: in 2022 one exchange moved $400m of reserves to another exchange right after its snapshot date, which then appeared in the second exchange's snapshot too. Regulators know this: the PCAOB has warned that proof-of-reserves reports "provide no meaningful assurance," largely because they ignore the liability side.

## What we built

1. **Every batch of bookkeeping produces a mathematical certificate.** Our trading venue processes activity in small blocks (every few seconds). For each block, the system produces a short certificate — a tamper-proof receipt for the bookkeeping itself. The mathematics guarantee the certificate could only have been produced if every entry followed the accounting rules: no balance created from nothing, every trade balanced, totals correct. The technique is called a zero-knowledge proof; the name matters less than the property: **it cannot be forged, and checking it takes milliseconds.**

2. **An independent referee checks every certificate before the books advance.** Each certificate is verified by a small program on a public blockchain (Solana) that we do not control after deployment. If a certificate is missing or wrong, the books cannot move forward and customer money cannot leave custody. The referee also enforces one standing rule: **assets held must always cover customer balances owed.**

3. **Anyone can audit the trail — without seeing customer data.** The full chain of certificates is public and permanent. An examiner, regulator, or customer can independently confirm every block since day one followed the rules. The certificates reveal no personal data and no individual balances.

## This is live, not a concept

The system runs in production on Solana mainnet, proving and settling real trading activity block by block.

- On-chain verifier: [`ttaiNybR4ncnBFsBCQKdVus8BNHepErToRp5cuULduL` on Solscan](https://solscan.io/account/ttaiNybR4ncnBFsBCQKdVus8BNHepErToRp5cuULduL)
- The venue: [dex.truefinance.ai](https://dex.truefinance.ai)

## Why this matters for assurance work

- **Evidence collection becomes verification** — hours shift from extracting and sampling ledgers to checking certificates that cannot cover up a rule violation.
- **Continuous, not monthly** — the GENIUS Act (US, 2025) requires monthly examined reserve reports from stablecoin issuers; Dubai's VARA requires daily reconciliation from custodians. A per-block trail turns those cadences into an export.
- **No snapshot to game** — solvency is checked on every block; borrowing assets for the report date is structurally impossible.
- **Privacy-preserving** — proves the rules were followed without exposing customer identities or balances.

## What this does NOT do

The certificates bind only what is recorded in the proven ledger and visible on-chain. They do not, by themselves, cover:

- **Off-ledger liabilities** — bank loans, legal claims, side agreements kept outside the system;
- **Off-chain assets** — fiat at banks, treasury bills at custodians (still need confirmations);
- **Ownership questions** — controlling a key is not the same as owning the asset free of encumbrances.

This is **evidence for an examination, not a replacement for one**. The professional opinion of a registered accounting firm remains the compliance artifact — under the GENIUS Act, by statute.

## The ask

We are researching how continuous cryptographic evidence fits into real-world attestation practice. We'd value **45 minutes with practitioners in digital-asset assurance** to pressure-test one question: *if a client's system produced this evidence, would it change your procedures, your hours, or your confidence — or not?* Nothing confidential, no sales pitch; a live demonstration if useful.
