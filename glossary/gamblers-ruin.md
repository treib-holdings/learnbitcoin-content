---
title: "Gambler's Ruin"
slug: gamblers-ruin
linkText:
  - "Gambler's Ruin"
  - "gambler's ruin"
draft: false
published: "2026-12-10"
shortDefinition: "A classic problem in probability: a gambler with a limited stake keeps playing, and the question is the chance that he loses it all. Bitcoin's whitepaper turns it around to work out an attacker's chance of catching up with the honest chain, and cites William Feller's 1957 textbook for the answer."
keyTakeaways:
  - "The whitepaper's last reference, number 8, is a probability textbook: William Feller's 'An Introduction to Probability Theory and Its Applications', dated 1957. It is the oldest work the paper cites"
  - "Section 11 of the whitepaper treats the contest between the honest chain and an attacker's chain as a gambler trying to climb back from a deficit"
  - "If the attacker finds blocks more slowly than the honest nodes, his chance of ever catching up from z blocks behind is (q/p) to the power z, which shrinks quickly as z grows"
  - "If the attacker finds blocks at least as fast as the honest nodes, the formula gives a chance of 1: he catches up in the end"
  - "This is the reason a payment gets safer with every block added after it"
sources:
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 11, Calculations, and reference 8: the Binomial Random Walk, the Gambler's Ruin problem, the formula for the attacker's chance of catching up, the Poisson step that follows, and the table of results", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "Library of Congress - catalog record 57010805: Feller, William, 1906-1970, An introduction to probability theory and its applications, 2d ed., New York, Wiley, 1957-71, 2 volumes", url: "https://lccn.loc.gov/57010805" }
  - { label: "Internet Archive - William Feller, An Introduction to Probability Theory and Its Applications, volume 1, second edition (New York, Wiley, 1957; a scanned copy that can be borrowed): the chapter on random walks and ruin problems", url: "https://archive.org/details/introductiontopr0001fell_edi2" }
  - { label: "National Academy of Sciences - William Feller, July 7, 1906-January 14, 1970, a biographical memoir by Murray Rosenblatt (2007; PDF): born in Zagreb, Eugene Higgins Professor of Mathematics at Princeton from 1950 until his death", url: "https://www.nasonline.org/wp-content/uploads/2024/06/feller-william.pdf" }
relatedTerms:
  - double-spend
  - race-attack
  - reorg-reorganization
  - transaction-finality
  - estimated-confirmation-blocks
  - hash-rate
  - poisson-process
  - proof-work-pow
  - whitepaper
liveWidget: ~
---

"The probability of an attacker catching up from a given deficit is analogous to a Gambler's Ruin problem." With that sentence, in section 11 of the [whitepaper](/glossary/whitepaper), Satoshi Nakamoto reached for a classic problem from the probability textbooks. The reference that goes with it, number 8, is the oldest in the paper: a textbook by William Feller, dated 1957.

**The problem.** A gambler plays round after round. Each round he wins a dollar with one fixed probability or loses a dollar with another. He starts with a certain amount, his opponent never runs out, and he stops when his own money is gone. What is the chance that he is ruined, and how does it depend on where he started? The answer is a standard result, and Feller's textbook gives it.

The whitepaper tells it the other way round: "Suppose a gambler with unlimited credit starts at a deficit and plays potentially an infinite number of trials to try to reach breakeven."

**How Bitcoin uses it.** Suppose you are paid in bitcoin and wait until the payment is z blocks deep. A cheat who wants the money back has to build a rival chain in secret, one that leaves the payment out, and get it ahead of the honest chain. Say he is z blocks behind.

Every new block is one round of the game. With probability p the honest nodes find it, and the cheat falls one further behind. With probability q the cheat finds it, and he closes the gap by one. The whitepaper calls this race "a Binomial Random Walk". The formula it takes from the textbook says:

- If the cheat is the slower side (q is less than p), his chance of ever catching up from z blocks behind is q/p multiplied by itself z times.
- If he is as fast as the honest nodes or faster, his chance is 1. He gets there in the end.

Take a cheat with a tenth of the network's computing power. Then q/p is one ninth, and each further block he has to make up cuts his chance to a ninth of what it was. The whitepaper puts it this way: "the probability drops exponentially as the number of blocks the attacker has to catch up with increases."

**The fine print.**

- **Which book, exactly.** The reference gives only the author, the title and the year. 1957 is the second edition of the first volume, published in New York by Wiley.
- **Who Feller was.** He was born in Zagreb on July 7, 1906, and was Eugene Higgins Professor of Mathematics at Princeton from 1950 until his death on January 14, 1970, almost thirty-nine years before the first Bitcoin block.
- **The formula is one step of the calculation.** It gives the chance of catching up from a known distance. The whitepaper then allows for the blocks the cheat may already have found while the honest ones were being made, and that step is its own, with no citation. Its table of results says a cheat with a tenth of the computing power has less than one chance in a thousand once a payment is 5 blocks deep. With three tenths, the chance is still better than one in six at 5 blocks, and it falls below one in a thousand by 25.
- **It only helps while the honest side is bigger.** The second case is the whitepaper's main assumption seen from the other side: "If a majority of CPU power is controlled by honest nodes, the honest chain will grow the fastest and outpace any competing chains."

**Read it:** section 11 of the [whitepaper](/bitcoin.pdf) (PDF, pages 6 to 8). Feller's book can be borrowed from the [Internet Archive](https://archive.org/details/introductiontopr0001fell_edi2).
