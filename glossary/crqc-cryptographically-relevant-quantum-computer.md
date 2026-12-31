---
title: "CRQC (Cryptographically-Relevant Quantum Computer)"
slug: crqc-cryptographically-relevant-quantum-computer
linkText:
  - "CRQC"
draft: false
published: "2026-06-01"
updated: "2026-12-31"
shortDefinition: "The threshold at which a quantum computer is large and stable enough to break real-world cryptography - specifically, ECDSA on secp256k1 for Bitcoin."
keyTakeaways:
  - "Threshold of quantum hardware capable of breaking real-world cryptography"
  - "Logical qubits, coherence time, and gate fidelity matter as much as raw qubit counts"
  - "Estimates of the machine needed fell sharply in 2026: from millions of physical qubits to tens or hundreds of thousands, depending on the design"
  - "No such machine has been demonstrated. Neutral-atom experiments so far compute on hundreds of qubits"
sources:
  - { label: "Roetteler, Naehrig, Svore and Lauter - Quantum resource estimates for computing elliptic curve discrete logarithms, ASIACRYPT 2017 (at most 9n + 2 log2(n) + 10 logical qubits, which is 2,330 for a 256-bit curve, and about 1.3 x 10^11 Toffoli gates)", url: "https://arxiv.org/abs/1706.06752" }
  - { label: "Webber et al. - The Impact of Hardware Specifications on Reaching Quantum Advantage in the Fault Tolerant Regime (2021; 317 million physical qubits to break Bitcoin's 256-bit elliptic curve key within one hour, 13 million within one day, at a 0.1 percent gate error rate and a one-microsecond code cycle)", url: "https://arxiv.org/abs/2108.12371" }
  - { label: "Google Quantum AI - Quantum error correction below the surface code threshold, Nature (December 9, 2024; a 101-qubit distance-7 surface code at 0.143 percent logical error per cycle, error suppression by 2.14 for every two steps of distance, 2d^2 - 1 physical qubits per logical qubit)", url: "https://www.nature.com/articles/s41586-024-08449-y" }
  - { label: "Bluvstein et al. - Logical quantum processor based on reconfigurable atom arrays, Nature (December 6, 2023; up to 280 physical qubits and circuits with up to 48 logical qubits, using error detection)", url: "https://www.nature.com/articles/s41586-023-06927-3" }
  - { label: "BIP 361 - Post Quantum Migration and Legacy Signature Sunset (draft; academic road-maps now estimate a cryptographically-relevant quantum computer as early as 2027-2030, citing McKinsey's 2025 Quantum Technology Monitor)", url: "https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki" }
  - { label: "Michele Mosca - Cybersecurity in an era with quantum computers, will we be ready? (IACR ePrint 2015/1075; a 1/2 chance of breaking RSA-2048 by 2031)", url: "https://eprint.iacr.org/2015/1075" }
  - { label: "Ryan Babbush and eight co-authors, Craig Gidney among them - Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations (arXiv, March 30, 2026): the 256-bit elliptic curve problem with fewer than 1,200 logical qubits and 90 million Toffoli gates, or fewer than 1,450 and 70 million; on superconducting hardware, minutes using fewer than half a million physical qubits; a zero-knowledge proof in place of the circuits", url: "https://arxiv.org/abs/2603.28846" }
  - { label: "Cain, Xu, King, Picard, Levine, Endres, Preskill, Huang and Bluvstein - Shor's algorithm is possible with as few as 10,000 reconfigurable atomic qubits (arXiv, March 30, 2026): a few days for discrete logarithms on the P-256 curve with 26,000 physical qubits; experiments so far compute on arrays of hundreds of qubits and trap arrays of more than 6,000", url: "https://arxiv.org/abs/2603.28627" }
  - { label: "Andre Schrottenloher - Optimized Point Addition Circuits for Elliptic Curve Discrete Logarithms (arXiv, June 1, 2026): published circuits with costs similar to the March paper's, for secp256k1", url: "https://arxiv.org/abs/2606.02235" }
  - { label: "Thomas Haner and thirteen co-authors at IonQ - Computing 256-bit elliptic curve discrete logarithms in 26 days on a fault-tolerant trapped-ion quantum computer with 20,000 qubits (IACR ePrint 2026/1916, received September 8, 2026): secp256k1 in about 25.7 days using 19,397 physical qubits, on an architecture the authors propose", url: "https://eprint.iacr.org/2026/1916" }
  - { label: "Axel Pappalardo, Dahmun Goudarzi and eight co-authors - Shor's algorithm compiled on cat qubits: 22 593 qubits for RSA-2048 in 3.14 days (IACR ePrint 2026/2665, a preprint received October 28, 2026 and revised November 19, 2026; abstract read December 29, 2026): 'solving ECDLP on secp256k1 requires at most 30 000 cat qubits and 1 hour', an estimate that reuses the operations compiled for RSA-2048, on superconducting cat qubits, assuming a 1-microsecond cycle, phase-flip noise of 5 in 10,000 and no bit-flips, 'a bit-flip time of about 100 years'; relaxing that to about one hour raises the RSA-2048 figure from about 23,000 to about 45,000 cat qubits", url: "https://eprint.iacr.org/2026/2665" }
  - { label: "Konstantinos Karagiannis - Quantum Attacks on P-256 and secp256k1: An Apples-to-Apples Fault-Tolerant Cost Audit Through 2026 (arXiv, a preprint of December 28, 2026; abstract read December 29, 2026): 20 circuit variants from 11 studies costed again under one fault-tolerant model with three surface-code stacks; the figure of fewer than 500,000 physical qubits 'is consistent with our model only with a leaner layout, looser fault budget or denser cold storage than our default' (lowest 420,000 and 505,000); 102 short runs reach 479,000 at default settings if faulty runs can be discarded, 813,000 if not; 'Fewer logical qubits do not mean fewer physical qubits'; P-256 needs the same physical qubits as secp256k1 to within 4% and 1.45 to 1.93 times the expected runtime", url: "https://arxiv.org/abs/2612.44965" }
  - { label: "Craig Gidney - The French have the Quantum Circuits (June 1, 2026): 'It seems possible that cryptographically relevant quantum computers (CRQCs) could exist within years', which the post rates as possible (over 10 percent) but not likely (not over 50 percent)", url: "https://algassert.com/post/2602" }
  - { label: "NSA - NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems (press release, December 2, 2026)", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/" }
  - { label: "Office of the National Cyber Director, NSA and CISA - Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities (December 2, 2026): recent advances 'do not present an immediate and widespread threat to that cryptography'", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/" }
  - { label: "NSA - Immediate Actions to Push Toward Post-Quantum (cybersecurity advisory PP-26-4956, December 2026, version 1.0; PDF, seven pages): the inventory step lists algorithms 'not approved in CNSA 2.0 or CNSA 1.0'; the document describes no attack", url: "https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF" }
  - { label: "ODNI, ONCD, NSA, CISA and NIST - USG Follow-Up Joint Statement on Post-Quantum Cryptography (December 30, 2026): the algorithms to move first 'in light of recent advancements by frontier SI labs', to be treated with 'an increased sense of urgency and prioritization'; among them 'Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)'; three other families 'the most vulnerable'; elliptic curve cryptography 'should be quickly transitioned'; names neither secp256k1 nor Bitcoin; describes no attack", url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/" }
  - { label: "NIST - Accelerating Cryptographic Algorithm Transition Timelines (December 30, 2026): elliptic curves smaller than 384 bits deprecated now and disallowed after December 31, 2027, 'except for verifying signatures and recomputing keys for information that is already protected'; P-384 and larger curves deprecated after December 31, 2028", url: "https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition" }
relatedTerms:
  - post-quantum-bitcoin
  - shors-algorithm
  - grovers-algorithm
  - bip-361
  - ecdsa-elliptic-curve-digital-signature-algorithm
  - schnorr-signature
  - elliptic-curve
  - public-key
  - q-day
  - public-key-exposure
liveWidget: ~
---

CRQC is the working term for the scale of quantum hardware needed to actually break the cryptography securing modern systems - Bitcoin included. It's a moving target defined by both the algorithm being run ([Shor's](/glossary/shors-algorithm), in Bitcoin's case) and the cryptographic parameter being attacked (a 256-bit elliptic curve key, for [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) and [Schnorr](/glossary/schnorr-signature)).

"How many qubits does Bitcoin need to worry about?" is a question with a footnote longer than the answer.

## What separates qubits from CRQC

A quantum computer with N physical qubits is not equivalent to "N qubits of cryptographic-attack capability." Three factors separate raw hardware from CRQC status:

- **Logical vs. physical qubits.** Quantum operations are noisy. Reliable computation requires error correction, which uses many physical qubits to encode each fault-tolerant logical qubit. The surface code needs 2d^2 - 1 physical qubits per logical qubit at code distance d, around a hundred for the distance-7 code Google demonstrated in 2024, and the error rates a Shor run needs are millions of times lower than those codes deliver, so the distance and the overhead have to grow well beyond that.
- **Coherence time.** Quantum states decohere quickly. Running Shor's at cryptographic scale requires sustained coherence across tens of millions of gate operations.
- **Gate fidelity.** Each quantum gate operation has an error rate. Lower fidelity means more error correction, which means more physical qubits per logical qubit. Once the hardware is below the code's threshold the payoff is exponential: on Google's Willow chip, every increase of two in code distance cut the logical error rate by a factor of 2.14, so small fidelity gains pay back disproportionately.

## What's needed for Bitcoin

Estimates of the hardware needed to break [secp256k1](/glossary/elliptic-curve) with Shor's algorithm have fallen with each round of papers, and they fell again in 2026.

**Logical qubits and gates.**

- 2017: about 2,330 logical (error-corrected) qubits and on the order of 10^11 Toffoli gates, long the standard estimate.
- March 2026: fewer than 1,200 logical qubits and 90 million Toffoli gates, or fewer than 1,450 and 70 million, in a paper by Ryan Babbush and eight co-authors. That is two to three times below a 2023 estimate on each count. The authors withheld the circuits and published a zero-knowledge proof that they exist. On June 1, 2026 Andre Schrottenloher, a researcher at Inria in France, published circuits of similar cost.

**Physical qubits**, once error correction is counted. Each figure is for a different design:

- 2021: 13 million to finish within a day, or 317 million within an hour, assuming a surface code, a 0.1 percent gate error rate and a one-microsecond cycle.
- March 2026, superconducting: fewer than half a million, running for minutes.
- March 2026, neutral atoms: about 26,000, running for a few days. That estimate is for P-256, a curve the same size as Bitcoin's.
- September 2026, trapped ions: 19,397, running for about 26 days a try with an estimated 63 percent chance of success, for secp256k1 itself.
- October 2026, revised in November, superconducting "cat" qubits: at most 30,000, running for about an hour, for secp256k1 itself, in an estimate that reuses operations the paper worked out in full for RSA-2048, another widely used kind of key. The figure assumes that one of the two kinds of qubit error, the bit-flip, does not occur, which the paper equates to "a bit-flip time of about 100 years". With an added layer of error correction, the authors say, qubits that suffer a bit-flip about once an hour would do. For RSA-2048 that raises their count from about 23,000 qubits to about 45,000. Their summary gives no such figure for secp256k1.

These are designs on paper. Each assumes error rates, wiring and control that have not been shown together at the scale needed, and the trapped-ion figure is for an architecture its own authors propose. But the distance between the estimates and the laboratory is no longer what it was. The neutral-atom paper notes that arrays of more than 6,000 atoms have already been trapped, against the 10,000 to 26,000 its design calls for. What nobody has shown is error-corrected computation at that scale: the same paper puts the experiments so far at "computation on arrays of hundreds of qubits".

The physical-qubit figures above are not costed on one footing. A preprint of December 28, 2026, by a single author, costed 20 circuit variants from 11 studies again under one model. The model uses one family of error correction, the surface code, and the paper's summary does not mention the neutral-atom, trapped-ion or cat-qubit designs. By that summary the half-million figure fits the model only on more favorable assumptions than its default: the lowest result for one of the March paper's two circuits was 420,000, and for the other 505,000, just over the figure. A different approach, which splits the attack into 102 short runs, reached 479,000 at the default settings if faulty runs can be spotted and thrown away, and 813,000 if the runs must share one error budget.

Two more points from the same summary. Fewer logical qubits do not always mean fewer physical ones. And for ten of the 2026 circuits, if a key ingredient called T states is as error-prone as reported, the expected running time is 1.3 to 2.4 times that of a single try.

## Where the hardware is

Public quantum systems span multiple architectures, each with different scaling profiles:

- **Superconducting circuits.** Google's Willow processors ran surface codes below the error-correction threshold in 2024: a 101-qubit distance-7 code holding one logical qubit at 0.143 percent error per cycle, with each increase of two in code distance cutting the logical error rate by a factor of 2.14.
- **Neutral-atom arrays.** A processor with up to 280 trapped atoms ran circuits with up to 48 logical qubits in 2023, on small codes and with error detection rather than the deep correction a Shor run needs. By March 2026, researchers in the field reported fault-tolerant operations below the error-correction threshold, computation on arrays of hundreds of qubits, and arrays of more than 6,000 trapped atoms.
- **Trapped ions, photonics, topological qubits and other architectures** are in the same race, and the same three constraints apply to all of them.

Raw physical qubit counts are the most visible metric in press releases, but they're not the binding constraint - gate fidelity, coherence time, and error-correction overhead matter more for actually running Shor's at cryptographic scale. The attack needs more than a thousand logical qubits kept alive through tens of millions of gates. The demonstrations above held one logical qubit, or a few dozen on small codes.

No CRQC has been demonstrated against any real-world cryptography. On raw qubit count the gap has narrowed a great deal on paper. On running a long error-corrected computation, it is still wide.

## Why the timeline is hard to call

Forecasts have put a CRQC somewhere in the next ten to twenty years since at least 2015, when Michele Mosca estimated a one-in-two chance of RSA-2048 being broken by 2031. Two things move at once. The hardware improves step by step, and every added qubit adds noise that has to be corrected. The estimate of what the hardware must do has been falling much faster, as the 2026 figures above show.

Craig Gidney, one of the authors of the March 2026 paper, put it this way on June 1, 2026: "It seems possible that cryptographically relevant quantum computers (CRQCs) could exist within years." The same post rates that as not likely, meaning under a 50 percent chance, but possible, meaning over 10 percent.

For Bitcoin, the implication is that the migration must start well before a CRQC arrives, because coordinating the network on a new signature scheme takes years. [BIP-361's](/glossary/bip-361) authors cite this directly: *"academic road-maps now estimate a cryptographically-relevant quantum computer as early as 2027-2030."*

## December 2026

The pressure rose in December 2026 for a reason that is not only about quantum hardware. On December 2 the NSA [told the owners and operators of US national security systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) to "immediately accelerate the transition to post-quantum cryptography", saying that AI companies (its term is "Frontier SI companies") had disclosed "recent discoveries that impact the security of some cryptographic systems currently in use". A joint statement from three US agencies the same day gave their assessment that the advances "do not present an immediate and widespread threat to that cryptography". Neither statement said which systems were meant.

The NSA's [advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) of the same week is a checklist for those operators. Its first step is to find algorithms "not approved in CNSA 2.0 or CNSA 1.0", the agency's own approved lists, and its examples include "elliptic curves other than P-384 or P-521". Bitcoin's curve, secp256k1, falls under that description, as does every curve that was never on those lists. The advisory gives no reason beyond the lists and describes no attack.

Nine Bitcoin developers responded the next day by making post-quantum signatures their top priority. What they proposed is in [Post-Quantum Bitcoin](/glossary/post-quantum-bitcoin), and what a break would and would not mean for a coin is in [Q-Day](/glossary/q-day).

On December 30 five US agencies, NIST among them, [followed up](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) with guidance for the private sector. They said the US government had determined that mathematical discoveries by US AI labs had revealed findings that "pose a risk to some traditional public key cryptography". They said their assessment had not changed, but that the move to post-quantum cryptography should be treated "with an increased sense of urgency and prioritization". They then listed what to move first in light of those findings. The list includes "Prime Field Elliptic Curves other than P-384 or P-521", with P-256 and Ed25519 as its examples. Bitcoin's curve is of that kind. The statement names neither that curve nor Bitcoin, does not say what the findings are, and describes no attack. It calls three other families of cryptography "the most vulnerable", to be dealt with immediately, and says elliptic curve cryptography "should be quickly transitioned".

NIST [said the same day](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition) that progress toward a quantum computer and the labs' advances had made the move more urgent. Its schedule for the algorithms it approves now marks elliptic curves smaller than 384 bits as deprecated, meaning it recommends moving off them now, and as disallowed after December 31, 2027, except for checking signatures and recomputing keys for information already protected. P-384 and larger curves, P-521 among them, are to be deprecated after December 31, 2028, along with RSA, as open to attack by a quantum computer, and NIST plans to disallow all such algorithms, in general, after December 31, 2032. NIST's item does not mention Bitcoin.

See the [Quantum and Bitcoin rabbit hole](/rabbit-hole/quantum-and-bitcoin) for the honest timeline and what the migration window means in practice.
