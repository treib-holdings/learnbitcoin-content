---
title: "ASICBoost"
slug: asicboost
draft: false
updated: "2026-12-22"
shortDefinition: "A mining optimization technique reducing parts of the SHA-256 calculation, lowering energy costs and boosting efficiency."
keyTakeaways:
  - "Optimizes the SHA-256 hashing process"
  - "Increases mining efficiency and profitability"
  - "Originally sparked debates on fairness and patents"
sources:
  - { label: "Gregory Maxwell - BIP proposal: Inhibiting a covert attack on the Bitcoin POW function (bitcoin-dev, April 5, 2017): 'Reverse engineering of a mining ASIC from a major manufacture has revealed that it contains an undocumented, undisclosed ability to make use of this attack'", url: "https://www.learnbitcoin.com/archive/m/CAAS2fgR84898xD0nyq7ykJnB7qkdoCJYnFg6z5WZEUu0%2B-%3DmMA%40mail.gmail.com" }
relatedTerms:
  - asic-application-specific-integrated-circuit
  - asic-resistance
  - mining-algorithm
  - mining-software
liveWidget: ~
---

ASICBoost is a mining-efficiency optimization that exploits a quirk in SHA-256's structure to skip some redundant work, gaining roughly 15-20% efficiency on top of baseline [ASIC](/glossary/asic-application-specific-integrated-circuit) performance. Two variants exist:

- **Overt ASICBoost.** Manipulates the block header version field to find collisions that share state in the SHA-256 midstate computation. Visible on-chain; doesn't require any tricks at the protocol level.
- **Covert ASICBoost.** Manipulates the merkle root by reordering transactions, achieving the same midstate-collision effect. Not directly visible on-chain. Famously incompatible with [SegWit](/glossary/segwit-segregated-witness-bip-141), which restructures how the merkle root is computed.

The covert variant became a political flashpoint during the 2017 [SegWit](/glossary/segwit-segregated-witness-bip-141) activation deadlock. Greg Maxwell reported in April 2017 that a mining chip from a major manufacturer, which his message did not name, contained an undisclosed ability to use covert ASICBoost. He added that an incompatibility with SegWit "would go a long way to explain some of the more inexplicable behavior from some parties in the mining ecosystem". The accusation was disputed; the timing was suggestive.

The episode raised the question: who is gaining hidden efficiency advantages, and does the network know? The answer, broadly, was "yes, this was happening" - leading to discussions about whether to deliberately disable covert ASICBoost in future protocol changes.

Today (2026), modern mining ASICs widely implement overt ASICBoost as standard, with the optimization built into firmware. It's no longer a secret advantage; it's table stakes. The story is now mostly historical, but it's a useful case study in how hardware-level optimizations can interact with consensus-level decisions in subtle ways.
