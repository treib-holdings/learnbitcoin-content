---
title: "Zero-Knowledge Proof"
slug: zero-knowledge-proof
linkText:
  - "zero-knowledge proof"
  - "zero-knowledge proofs"
  - "zero knowledge proof"
  - "ZKP"
  - "zk-STARK"
  - "zk-STARKs"
draft: false
published: "2026-12-08"
shortDefinition: "A proof that a statement is true which gives away nothing else: you can show you know a secret without showing the secret. Bitcoin's rules do not check such proofs today, but they run through the proposals, from rescuing coins after a quantum break to checking the chain's set of coins with one small file."
keyTakeaways:
  - "Defined in the 1980s by Goldwasser, Micali and Rackoff: a proof that conveys nothing beyond the fact that the statement is true"
  - "Modern systems add a second property, brevity: a short proof that a long computation was done correctly. Many uses lean on that, not on secrecy"
  - "A zk-STARK needs no trusted setup, and the paper that introduced it calls it post-quantum secure. Its proofs are large"
  - "In Bitcoin's post-quantum debate the main use is rescue: proving you know a wallet's seed without revealing a key an attacker could use"
  - "Bitcoin Script cannot verify these proofs today. Adding that ability is a proposal, not a plan"
sources:
  - { label: "Shafi Goldwasser, Silvio Micali and Charles Rackoff - The Knowledge Complexity of Interactive Proof Systems (SIAM Journal on Computing, February 1989; received August 26, 1985; scan on Silvio Micali's MIT page): 'Zero-knowledge proofs are defined as those proofs that convey no additional knowledge other than the correctness of the proposition in question'", url: "https://people.csail.mit.edu/silvio/Selected%20Scientific%20Papers/Proof%20Systems/The_Knowledge_Complexity_Of_Interactive_Proof_Systems.pdf" }
  - { label: "Eli Ben-Sasson, Iddo Bentov, Yinon Horesh and Michael Riabzev - Scalable, transparent, and post-quantum secure computational integrity (IACR ePrint 2018/046, January 2018): the zk-STARK; transparency as 'no reliance on any trusted party'", url: "https://eprint.iacr.org/2018/046" }
  - { label: "Olaoluwa Osuntokun - Post-Quantum BIP-86 Recovery via zk-STARK Proof of BIP-32 Seed Knowledge (bitcoin-dev list, April 8, 2026): a proof that a Taproot output key was generated using BIP-32 from a seed the prover knows", url: "https://www.learnbitcoin.com/archive/t/2026/post-quantum-bip-86-recovery-via-zk-stark-proof-of-bip-32-seed-knowledge#m-335a2fbb" }
  - { label: "BIP 361 - Post Quantum Migration and Legacy Signature Sunset (draft): a rescue protocol that uses BIP-32 hardened derivation to prove knowledge of a parent key an attacker would be very unlikely to know; research on ZK-STARK rescue suggests proofs 'could be efficiently scaled'", url: "https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki" }
  - { label: "Ethan Heilman - Post Quantum Signatures and Scaling Bitcoin with STARKs (Delving Bitcoin, April 7, 2025): replacing all the post-quantum signatures in a block with 'one big STARK'", url: "https://delvingbitcoin.org/t/post-quantum-signatures-and-scaling-bitcoin-with-starks/1584" }
  - { label: "A STARK proof of Bitcoin's UTXO set at block 972,500, with circuits proven in Lean (Delving Bitcoin, November 2026): one proof file of 1.6 MB that a browser verifies in about half a second; no scripts or signatures checked; 'not a proof from genesis'; no external review yet", url: "https://delvingbitcoin.org/t/a-stark-proof-of-bitcoin-s-utxo-set-at-block-972-500-with-circuits-proven-in-lean/3070" }
  - { label: "Proposal: OP_STARK_VERIFY - Native STARK Proof Verification in Bitcoin Script (Delving Bitcoin, October 2025): an opcode proposed to gauge interest in verifying such proofs on chain", url: "https://delvingbitcoin.org/t/proposal-op-stark-verify-native-stark-proof-verification-in-bitcoin-script/2056" }
  - { label: "Ryan Babbush and eight co-authors - Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities (arXiv, March 30, 2026; second version April 15, 2026): 'we use a zero-knowledge proof to validate these results without disclosing attack vectors'; the second version 'patches software bug enabling exploit against ZKP soundness'", url: "https://arxiv.org/abs/2603.28846" }
  - { label: "Craig Gidney - The French have the Quantum Circuits (June 1, 2026): circuits of similar cost were published independently two months after the proof", url: "https://algassert.com/post/2602" }
relatedTerms:
  - zkcp-zero-knowledge-contingent-payment
  - commit-reveal-rescue
  - bip-361
  - q-day
  - hash
  - hash-based-signature
  - crqc-cryptographically-relevant-quantum-computer
  - utxo-unspent-transaction-output
  - script
  - post-quantum-bitcoin
liveWidget: ~
---

A zero-knowledge proof lets you convince someone that a statement is true without telling them anything else. The classic case is knowledge of a secret: you prove that you know it, and the proof does not contain it.

The idea was set down in the 1980s by Shafi Goldwasser, Silvio Micali and Charles Rackoff, whose paper gives the definition still in use: "Zero-knowledge proofs are defined as those proofs that convey no additional knowledge other than the correctness of the proposition in question."

**Two properties, often confused.**

- **Zero knowledge.** The proof hides the secret. This is the privacy half.
- **Brevity.** The systems built since can also prove that a long computation was carried out correctly, with a proof far smaller and faster to check than redoing the work.

Much of what is called "ZK" today is used for the second property, and hides nothing at all. A proof that a block is valid has no secret in it. It is a receipt.

**SNARKs and STARKs.** You will see both names. SNARK is the loose general term for short proofs of this kind, and a STARK is one variety. The zk-STARK, introduced in 2018, has two features that matter for Bitcoin. It is transparent, which its authors define as "no reliance on any trusted party" to set it up. And the paper that introduced it calls it "post-quantum secure", the property Bitcoin is also looking for in [hash-based signatures](/glossary/hash-based-signature). The cost is size: the chain proof described below is 1.6 MB.

**Where it turns up around Bitcoin.**

- **Rescuing coins.** If elliptic-curve signatures can be forged, a signature no longer shows who owns a coin. A proof that you know the wallet seed the key was derived from still could, because an attacker who worked a private key out of a public key does not get the seed. [BIP-361's](/glossary/bip-361) draft gives this as its example of a rescue, and says of proofs of this kind that research suggests they "could be efficiently scaled". In April 2026 Olaoluwa Osuntokun posted a working prototype: a zk-STARK that a Taproot key was generated from a seed the prover knows.
- **Shrinking post-quantum signatures.** Post-quantum signatures are large. A 2025 proposal by Ethan Heilman would have the miner of a block replace all of them with "one big STARK" showing that they were valid.
- **Checking the chain.** In November 2026 a developer posted a single 1.6 MB proof that a browser verifies in about half a second. It covers the header chain from the first block and replays 37,500 recent blocks to arrive at the full set of [unspent coins](/glossary/utxo-unspent-transaction-output). Its author lists what it leaves out: it does not check scripts or signatures, it starts from a snapshot and so "is not a proof from genesis", and it had had no outside review.
- **Proving an attack is possible without publishing it.** A March 2026 paper on the cost of breaking Bitcoin's curve with a quantum computer withheld its circuits and published a zero-knowledge proof that they exist. The secret did not last: another researcher published circuits of similar cost two months later.
- **Trades.** A [zero-knowledge contingent payment](/glossary/zkcp-zero-knowledge-contingent-payment) uses one to sell information fairly.

**What Bitcoin itself can do.** Nothing in Bitcoin's consensus rules verifies a zero-knowledge proof. The examples above either run off the chain or would need a change to the rules. One such change was floated in 2025, an opcode called OP_STARK_VERIFY, and its author described the goal as gauging interest. Any rescue built on these proofs would need a soft fork first.

**The fine print.**

- **A proof is about a program.** It shows that a particular program accepted a particular input. Whether that program checks the right thing is a separate question, and bugs there are not caught by the math. The March 2026 paper is an example: its second version notes a patched "software bug enabling exploit against ZKP soundness".
- **Size and cost.** STARK proofs are big by Bitcoin's standards, and checking one inside a block would be new work for every node.
- **Not all alike.** Other proof systems under the SNARK name rest on different math. Some need a trusted setup, and some would fall to a quantum computer. The label "ZK" by itself says nothing about which.

**Read it:** [Osuntokun's post](/archive/t/2026/post-quantum-bip-86-recovery-via-zk-stark-proof-of-bip-32-seed-knowledge#m-335a2fbb) shows what a seed proof looks like in practice.
