# Threshold Lab — Shamir vs FROST

## What It Is

Threshold Lab is a side-by-side interactive browser demo comparing Shamir's Secret Sharing (SSS) and FROST threshold signatures (FROST-Ed25519-SHA512, following RFC 9591 but not a conformant implementation of it — see [Deviations from RFC 9591](#deviations-from-rfc-9591)). Shamir SSS splits a secret into _n_ shares using polynomial interpolation over GF(256), requiring any _k_ shares to reconstruct the original — but reconstruction assembles the full secret in memory before it can be used. FROST (Flexible Round-Optimized Schnorr Threshold) distributes an Ed25519 signing key across _n_ participants so that any _k_ can co-sign a message in two rounds _without the private key ever existing on any single machine_. The demo uses real cryptographic primitives: hand-rolled GF(256) Shamir, real two-round FROST signing over the Ed25519 scalar field via `@noble/curves`, and SubtleCrypto HMAC-SHA256 — no simulation, no backend. The FROST signing is real arithmetic producing a real Ed25519 signature, but it is a teaching implementation with documented simplifications, not a drop-in RFC 9591 library.

The demo is built to teach both mechanisms, not just assert them:

- **Shamir "why exactly _k_?" interpolation view.** As you select shares, a live view fans out infinitely many curves of degree at most _k_−1 in the real-number illustration through _k_−1 points (the secret at _x_=0 could be anything → perfect secrecy), then snaps to the single curve that fits once you reach _k_ points (the secret is pinned down). The curves are real polynomials evaluated over the reals — an honest illustration of the Lagrange-interpolation theorem that governs the GF(256) implementation, kept separate from the actual share bytes shown alongside.
- **FROST aggregation view.** On Sign, each selected participant emits a partial-signature chip _z_i_ computed from only their own share, and a running sum accumulates them into the single 64-byte aggregate — making "_k_ partials add up, no share ever meets another, the key is never assembled" visible rather than a black-box "valid" badge.
- **Inline glossary.** First uses of _threshold (k of n)_, _nonce_, _commitment_, _hiding nonce_, _Lagrange coefficient_, _binding factor_, _partial signature_, and _DKG_ carry dotted-underline tooltips (hover/focus/tap) so the deeper layers don't assume vocabulary the top-level story hasn't introduced.
- **Progressive disclosure.** The interactive head-to-head comes first; the full seven-dimension comparison table follows it, collapsed to the three load-bearing rows with a "show all dimensions" expander — the summary you read _after_ building intuition, not the opening wall of jargon.

With threshold three over GF(256), the shares at indices 1 and 2 can have byte values `46` and `4f` (hex). A straight-line interpolation of those two points gives `41`. A third share at index 3 with value `48` confirms `41`; a third value of `4a` gives `43`. All 256 secret bytes are possible before the third share arrives. Only the dealer’s retained original lets the demonstration label a candidate as a match.

Each FROST signing attempt consumes its Round 1 nonces, including an attempt that the verifier rejects. Signing again creates fresh public commitments for the new attempt. The dealer is trusted during setup. The threshold applies to subsequent signing.

## When to Use It

- **Seed phrase / key escrow backup (use Shamir):** When you need to recover a static secret — a BIP-39 mnemonic, an encryption key, a root credential — and recovery is the goal, not ongoing signing. Shamir is simple and offline-friendly; the reconstruction window is the accepted trade-off.
- **Threshold signing without key assembly (use FROST):** When multiple parties must authorize transactions or signatures and the private key must never exist on any single machine. Ideal for hot wallets, distributed signing services, and HSM replacement.
- **Teaching the distinction between "split and reassemble" vs "compute without assembling" (use this demo):** Shamir and FROST are frequently conflated; this side-by-side walkthrough makes the architectural difference visceral.
- **Risk scenario modeling:** Use the interactive compromise cards to reason about what an adversary gains if a share is stolen before vs during reconstruction, or if a FROST participant is compromised mid-signing.
- **Do NOT use Shamir for ongoing signing:** If you need to sign frequently, the repeated reconstruction window is an unacceptable attack surface. Use FROST or a hardware key instead.

## Deviations from RFC 9591

The FROST panel runs genuine two-round threshold Schnorr arithmetic and emits a signature that
verifies as a standard Ed25519 signature. It is nonetheless a **teaching implementation, not a
conformant RFC 9591 (FROST-Ed25519-SHA512-v1) one.** Two documented simplifications:

- **The binding factor is simplified.** `src/frost/round2.ts` computes
  `ρ_i = H(i ‖ encoded_commitments ‖ message) mod l` with a bare SHA-512. RFC 9591 derives
  binding factors through its `H1` domain-separated hash, which prefixes a ciphersuite
  ContextString and hashes the message digest rather than the raw message. The code comment says
  so; this README previously did not. Binding factors from this demo will not match a conformant
  implementation, so it does not interoperate with one.
- **Keys come from a trusted dealer, not a DKG.** `src/frost/keygen.ts` generates the group secret
  in one place and splits it, so the key does exist on one machine at setup time. The
  *never-reconstructed* property the demo teaches holds for **signing**, which is the point being
  made — but a production deployment would use distributed key generation so no single machine
  ever holds the whole key at any moment.

Both are deliberate: they keep the mechanism legible. Neither is safe to carry into production
code. Use a maintained RFC 9591 implementation for anything real.

## Live Demo

[https://systemslibrarian.github.io/crypto-lab-shamir-vs-frost/](https://systemslibrarian.github.io/crypto-lab-shamir-vs-frost/)

Walk through both protocols side-by-side using the same logical key material. On the Shamir panel, set _n_ (total shares) and _k_ (threshold), split a secret, then select shares one at a time and watch the interpolation view go from a fan of undetermined curves (below _k_) to a single locked curve that reveals the secret (at _k_) — the "Private key in memory" badge flips to amber the moment the secret is assembled. On the FROST panel, distribute shares, generate Round 1 commitments, select _k_ participants, and sign — the partial signatures animate into one aggregate while the "Key never reconstructed" badge stays green throughout. Three interactive risk scenarios show what an attacker gains at each stage of each protocol.

**The failure paths are runnable, not described.** Both panels deliberately leave the sub-threshold button enabled, because disabling it would hide the property the page argues for:

- **Sign with _k_−1 participants anyway.** The identical Round 2 code produces a well-formed 64-byte Ed25519 signature — the arithmetic never complains — and `ed25519.verify()` against the group public key returns false. Add the missing signer and the same path verifies. _k_ is not a policy check; it is the number of points needed to interpolate the group secret at _x_=0.
- **Reconstruct Shamir below _k_ anyway.** Lagrange interpolation always returns bytes. The panel prints exactly what came back and compares it byte-for-byte with the secret that was split: no match, and nothing in the returned bytes says so. That indistinguishability *is* the perfect-secrecy claim.
- **Compromise a participant for real.** The attacker is handed a participant's genuine secret share, generates their own nonces, runs Round 2, and the resulting signature goes to the same verifier — which rejects it. The risk card then has an honest _k_-quorum (including the compromised participant) sign the same message and shows that verifier returning true. Both verdicts are computed in the browser.


## How to Run Locally

```bash
git clone https://github.com/systemslibrarian/crypto-lab-shamir-vs-frost
cd crypto-lab-shamir-vs-frost
npm install
npm run dev
```

To run the test suite (GF256 arithmetic, Shamir round-trips, FROST signing and verification,
sub-threshold signing and the solo-forgery attempt):

```bash
npm test
```

The suite includes the pure-Ed25519 signature vector in RFC 8032 §7.1 and
malformed-input rejection controls. Native WebCrypto independently verifies a
real threshold aggregate and rejects an aggregate with a corrupted partial
signature, alongside the lab's Noble-backed verifier. These checks do not make
the simplified binding-factor construction RFC 9591 conformant.

The browser gate runs the WCAG A/AA scan **and** functional assertions on the exhibits —
the key badges, the partial-sum aggregation, and the real Ed25519 verification result on both
the success and the failure path:

```bash
npx playwright install chromium
npm run test:a11y
```

No environment variables required. Everything runs in the browser with no backend.

## Adaptive-corruption research context

The live demo includes an **Adaptive corruption** section with dated primary sources, the `T=t+1` notation conversion, baseline and large-roster examples, and explicit proof/attack/executable-demo boundaries. A valid signature or failed single-share forgery is not an adaptive-security proof. See [the 2025 proof](https://eprint.iacr.org/2025/1061), [the September 2026 attack preprint](https://eprint.iacr.org/2026/2126), [the contextualization preprint](https://eprint.iacr.org/2026/2203), and [Bacho's October 2026 follow-up](https://eprint.iacr.org/2026/2554) (approved 20 October; preprint). The follow-up reports a concrete LDVR attack with 488 signers and 173 corruptions for canonical Curve25519 evaluation points. Separately, it measures a successful subset search with 228 signers and 114 corruptions when evaluation points are adversarially chosen. The latter measurement is not an end-to-end compromise of this browser demo. This addition does not change the signing engine or nonce/binding controls.

## Further reading

The reading section is visible outside `<main>`, before the footer. Its HTML and
this list are generated from `src/reading.json`; the build checks both copies.
DOI metadata, publication editions, page numbers and catalog identities were
checked on **21 December 2026 UTC**; the research and attack papers added after
them were checked against OpenAlex on **23 December 2026 UTC**.

<!-- BEGIN GENERATED FURTHER READING -->

The research papers and specifications behind this lab: where each construction comes from, the attacks and analyses that test it, and the standards it follows. Each note says what that source adds to this lab.

- **Shamir secret sharing.** Adi Shamir. How to share a secret. Communications of the ACM 22(11), 1979, pp. 612-613. [doi:10.1145/359168.359176](https://doi.org/10.1145/359168.359176). Original polynomial-sharing construction behind the Shamir exhibit.
- **The original FROST construction.** Chelsea Komlo, Ian Goldberg. FROST: Flexible Round-Optimized Schnorr Threshold Signatures. Selected Areas in Cryptography — SAC 2020, LNCS 12804, pp. 34–65, 2021. [doi:10.1007/978-3-030-81652-0_2](https://doi.org/10.1007/978-3-030-81652-0_2). Komlo and Goldberg’s original construction explains threshold Schnorr signing and its round structure. This is the published SAC 2020 edition of the work cataloged as ePrint 2020/852. Use RFC 9591 for the standardized two-round protocol and this lab’s documented deviations.
- **FROST signing protocol.** D. Connolly, C. Komlo, I. Goldberg, C. A. Wood. The Flexible Round-Optimized Schnorr Threshold (FROST) Protocol for Two-Round Schnorr Signatures. RFC 9591, RFC Editor, 2024. [doi:10.17487/RFC9591](https://doi.org/10.17487/RFC9591). Reference for the signing messages; compare with the lab’s documented simplifications.
- **Aggregated Ed25519 signature.** S. Josefsson, I. Liusvaara. Edwards-Curve Digital Signature Algorithm (EdDSA). RFC 8032, RFC Editor, 2017. [doi:10.17487/RFC8032](https://doi.org/10.17487/RFC8032). Defines the Ed25519 signature format and verification used by the signing demonstration.
- **Attack on two-round Schnorr multi-signatures.** Manu Drijvers, Kasra EdalatNejad, Bryan Ford, Eike Kiltz, Julian Loss, Gregory Neven, Igors Stepanovs. On the Security of Two-Round Multi-Signatures. 2019 IEEE Symposium on Security and Privacy (SP), pp. 1084–1101, 2019. [doi:10.1109/sp.2019.00050](https://doi.org/10.1109/sp.2019.00050). Describes practical sub-exponential attacks on the two-round Schnorr-based multi-signature schemes known at the time (BCJ, MWLD, CoSi, MuSig) and points out flaws in their published security proofs; read it with the binding factor in this lab’s FROST Round 2, which the lab’s glossary says stops a class of forgery attacks.
- **Nonce reuse in multi-party Schnorr signing.** Jonas Nick, Tim Ruffing, Yannick Seurin, Pieter Wuille. MuSig-DN: Schnorr Multi-Signatures with Verifiably Deterministic Nonces. Proceedings of the 2020 ACM SIGSAC Conference on Computer and Communications Security (CCS), pp. 1717–1731, 2020. [doi:10.1145/3372297.3417236](https://doi.org/10.1145/3372297.3417236). Explains why the usual deterministic nonces are unsafe when several parties sign: an attacker can trick an honest signer into two partial signatures with the same nonce, which reveals that signer’s secret key. This is why the FROST panel spends each Round 1 nonce pair on one signing attempt only.
- **Plausible adaptive-corruption attack on threshold Schnorr.** Elizabeth Crites, Alistair Stewart. A Plausible Attack on the Adaptive Security of Threshold Schnorr Signatures. Advances in Cryptology — CRYPTO 2025, pp. 457–479, 2025. [doi:10.1007/978-3-032-01887-8_15](https://doi.org/10.1007/978-3-032-01887-8_15). A plausible attack, as its title puts it, on the adaptive security of threshold Schnorr signatures, where the attacker chooses which signers to corrupt after watching the protocol; read it with the lab’s adaptive-corruption section, which keeps such research claims apart from what the exhibits run.
- **Survey of distributed key generation.** Renas Bacho, Alireza Kavousi. SoK: Dlog-based Distributed Key Generation. 2025 IEEE Symposium on Security and Privacy (SP), pp. 614–632, 2025. [doi:10.1109/sp61157.2025.00127](https://doi.org/10.1109/sp61157.2025.00127). Surveys discrete-log distributed key generation protocols, which create a threshold key without a trusted party, and classifies them by network assumption and cryptographic tools; read it for the step that would replace the trusted dealer this lab’s FROST setup still uses.

<!-- END GENERATED FURTHER READING -->

The Shamir DOI cites the November 1979 journal article. MIT's May 1979 technical
memo is a separate edition, not assumed to be the journal PDF. The
[verification record](docs/doi-verification.json) preserves that distinction and
the publisher metadata. This citation update does not complete the full
literature/Accuracy rollout pass.

## Related demos

<!-- BEGIN GENERATED RELATED DEMOS -->

- [FROST Threshold](https://systemslibrarian.github.io/crypto-lab-frost-threshold/)
- [Shamir Gate](https://systemslibrarian.github.io/crypto-lab-shamir-gate/)
- [DKG Gate](https://systemslibrarian.github.io/crypto-lab-dkg-gate/)
- [Reshare Circle](https://systemslibrarian.github.io/crypto-lab-reshare-circle/)
- [MuSig Gate](https://systemslibrarian.github.io/crypto-lab-musig-gate/)
- [GG20 Wallet](https://systemslibrarian.github.io/crypto-lab-gg20-wallet/)

<!-- END GENERATED RELATED DEMOS -->

## Part of the Crypto-Lab Suite

One of the live browser demos at [crypto-lab.systemslibrarian.dev](https://crypto-lab.systemslibrarian.dev/) — spanning Atbash (600 BCE) through NIST FIPS 203/204/205 (2024).

---

*"Whether you eat or drink, or whatever you do, do all to the glory of God." — 1 Corinthians 10:31*
