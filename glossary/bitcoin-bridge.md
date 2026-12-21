---
title: "Bitcoin Bridge"
searchTitle: "Bitcoin Bridge: What It Is and Who Holds the Keys"
searchDescription: "A Bitcoin bridge locks bitcoin and issues a token for it on another chain. How wrapped bitcoin works, who holds the keys, and what has gone wrong."
slug: bitcoin-bridge
draft: false
updated: "2026-12-21"
shortDefinition: "A service that locks bitcoin and issues a matching token on another chain. The token is a claim on whoever holds the keys to the locked coins."
keyTakeaways:
  - "A bridge locks bitcoin on the Bitcoin blockchain and issues a token for it on another chain"
  - "The token is a claim on the locked coins, not bitcoin itself"
  - "Bitcoin cannot check what happened on another chain, so key holders must sign every release"
  - "The key holders may be one custodian, a federation's multisig, or a group of signers who must reach a threshold"
  - "Bridges are a target for thieves: the US Treasury records almost $620 million taken from one in March 2022"
sources:
  - { label: "Back, Corallo, Dashjr, Friedenbach, Maxwell, Miller, Poelstra, Timon and Wuille - Enabling Blockchain Innovations with Pegged Sidechains (October 22, 2014): a two-way peg is 'the mechanism by which coins are transferred between sidechains and back at a fixed or otherwise deterministic exchange rate'; 'Bitcoin script is currently not expressive enough to encode the verification rules for an SPV proof'; Appendix A, the federated peg, 'necessarily compromises on trust, but requires no changes to Bitcoin'", url: "https://blockstream.com/sidechains.pdf" }
  - { label: "BiT Global Digital Limited v. Coinbase Global, Inc. (N.D. Cal., case 5:24-cv-09019), Document 1, complaint filed December 13, 2024: a user wraps bitcoin 'by depositing their Bitcoin into the digital wallet of a trusted third party, which is known as a custodian'; minting and burning; BitGo and its Singapore subsidiary hold two of the three custodian keys for wBTC and BiT Global Trust Limited the third; 'Two keys are required' (a party's own account of its product, not a finding of the court)", url: "https://storage.courtlistener.com/recap/gov.uscourts.cand.441129/gov.uscourts.cand.441129.1.0.pdf" }
  - { label: "Blockstream Help - How does the Liquid Federation's multisig work? (11-of-15 multisig; each of the 15 functionaries holds one key)", url: "https://help.blockstream.com/liquid-network/faqs/how-does-the-liquid-federations-multisig-work" }
  - { label: "Rootstock docs - PowPeg: began as a federation, then moved to the PowPeg (decided in 2020); multisig keys held in PowHSMs that sign only when commanded by proof of work; functionaries do not directly control the keys", url: "https://dev.rootstock.io/concepts/foundations/powpeg/" }
  - { label: "Threshold Network docs - tBTC: randomly selected operators secure deposits with threshold cryptography and need a threshold majority to act", url: "https://docs.threshold.network/tbtc-v2" }
  - { label: "Stacks docs - The sBTC Signers: peg wallet spends need a 70% signer threshold", url: "https://docs.stacks.co/learn/sbtc/sbtc-signers" }
  - { label: "Bitcoin Wiki - Atomic swap: two parties exchange coins without trusting a third party", url: "https://en.bitcoin.it/wiki/Atomic_swap" }
  - { label: "Robin Linus, Lukas Aumayr, Alexei Zamyatin, Andrea Pelosi, Zeta Avarikioti and Matteo Maffei - BitVM2: Bridging Bitcoin to Second Layers (paper): 'At the core of every bridge is the critical issue of custody'; 'almost all Bitcoin bridges rely on multi- or threshold signature schemes, where a group of t-of-n signers is entrusted with safekeeping BTC'; BitVM Bridge reduces the trust needed 'from an honest majority (t-of-n) to existential honesty (1-of-n) during setup'; 'Any user can act as challenger'", url: "https://bitvm.org/bitvm_bridge.pdf" }
  - { label: "BIP 300 - Hashrate Escrows (Consensus layer), by Paul Sztorc and CryptAxe (assigned August 14, 2017; header status Draft, layer Consensus (soft fork), read December 21, 2026): withdrawals 'are governed by proof-of-work -- instead of a federation or fixed set of pubkeys'", url: "https://github.com/bitcoin/bips/blob/master/bip-0300.mediawiki" }
  - { label: "US Department of the Treasury - Illicit Finance Risk Assessment of Decentralized Finance (April 2023): cross-chain bridges 'can be attractive targets for hackers because they often feature a central storage point of funds that back the bridged assets on the receiving blockchain'; on March 23, 2022 the Lazarus Group carried out 'the largest virtual assets heist to date, worth almost $620 million'; four of the five validating nodes needed to take control were reached by sending malware to a single engineer; the group also stole $100 million from a bridge called Horizon", url: "https://home.treasury.gov/system/files/136/DeFi-Risk-Full-Review.pdf" }
  - { label: "Chainalysis - $2 billion stolen in 13 cross-chain bridge hacks, most of it in 2022; bridges a target because funds sit in one central store (August 2, 2022)", url: "https://www.chainalysis.com/blog/cross-chain-bridge-hacks-2022/" }
  - { label: "Blockstream - Liquid Network Security Incident Assessment: a software bug created about 4,000 unbacked L-BTC; 3,996.02 BTC released through a peg-out; 3,400 BTC returned (September 23, 2026)", url: "https://blog.blockstream.com/liquid-network-security-incident-assessment/" }
relatedTerms:
  - bip-300-drivechains
  - bip-301
  - liquid-network
  - one-way-peg
  - peg
  - peg-out
  - sidechain
  - atomic-swap
  - counterparty-risk
  - fraud-proof
  - multisig
  - custodial-wallet
  - liquid-federation
liveWidget: ~
---

A Bitcoin bridge is a service that locks bitcoin on the Bitcoin blockchain and issues a matching token on another chain, where the token can be traded and used in that chain's applications. The token is often called wrapped bitcoin. It is a claim on the locked coins, and it is only as good as whoever holds the keys to them.

## How a bridge works

The bitcoin never leaves the Bitcoin blockchain. It sits in an address the bridge controls while three steps happen around it:

1. **Deposit.** A user sends bitcoin to the bridge's address.
2. **Mint.** The bridge creates the same amount of its token on the other chain.
3. **Burn and release.** To get bitcoin back, a holder hands in the token, which is destroyed, and the bridge pays out bitcoin from its address.

The 2014 paper that proposed [sidechains](/glossary/sidechain) called this a two-way peg: the mechanism that moves coins to a sidechain and back at "a fixed or otherwise deterministic" rate. Its authors wanted Bitcoin itself to release the coins on seeing a proof from the other chain, and wrote that "Bitcoin script is currently not expressive enough" to check one. Bitcoin cannot see what happens on another chain, so somebody has to sign each release.

## Who holds the keys

A paper on bridge design says "At the core of every bridge is the critical issue of custody," and that "almost all Bitcoin bridges rely on multi- or threshold signature schemes, where a group of t-of-n signers is entrusted with safekeeping BTC." The designs differ in who the signers are.

- **A custodian.** A user deposits bitcoin "into the digital wallet of a trusted third party, which is known as a custodian." Those are the words of a complaint filed in a US federal court in December 2024 by one of the companies behind the token called wBTC. By that filing wBTC's wallet has three keys and needs two: BitGo and its Singapore subsidiary hold two, and BiT Global Trust Limited holds the third.
- **A federation.** The [Liquid](/glossary/liquid-network) sidechain keeps its pegged bitcoin in an 11-of-15 [multisig](/glossary/multisig). Fifteen functionaries, run by companies in its federation, hold one key each. The sidechains paper said this design "necessarily compromises on trust, but requires no changes to Bitcoin."
- **Hardware tied to proof of work.** Rootstock, another sidechain, began with a federation and later moved to its PowPeg, where the multisig keys sit in hardware modules that sign only when Rootstock's proof-of-work chain commands it.
- **A wider group of signers.** Two other tokens spread the keys further. tBTC uses a randomly selected group of operators and requires "a threshold majority agreement" before they can act. sBTC has a set of named signer organizations, and 70 percent of them must approve a spend.

Two proposals aim to need less trust. BitVM Bridge would let anyone challenge a dishonest operator on Bitcoin with a [fraud proof](/glossary/fraud-proof), and its paper claims deposits are safe if one member of the setup committee is honest. [BIP 300](/glossary/bip-300-drivechains) would have withdrawals "governed by proof-of-work" in place of a federation. It is a draft, and the soft fork it needs has not been activated.

## A swap is not a bridge

An [atomic swap](/glossary/atomic-swap) trades bitcoin for a coin on another chain directly between two people. No token is issued and nobody holds the coins in between, but each trade needs a willing partner.

## What can go wrong

The locked coins sit in one place. The US Treasury's 2023 assessment says bridges "can be attractive targets for hackers because they often feature a central storage point of funds that back the bridged assets." On March 23, 2022 the Lazarus Group, hackers sponsored by North Korea, took "almost $620 million" from one bridge. They reached four of the five validating nodes needed to take control of it by sending malware to a single engineer. The same group took $100 million from another bridge. Chainalysis estimated in August 2022 that $2 billion had been stolen in 13 cross-chain bridge hacks, most of it that year.

Bitcoin's own federated pegs are not immune: in September 2026 a software bug let an attacker take about 3,996 BTC out of Liquid's peg, and 3,400 BTC was later returned (see [Liquid Network](/glossary/liquid-network)).

A bridged coin also takes on the other chain's risks, from bugs in its software to changes in its rules. Bitcoin kept on Bitcoin itself, on-chain or over Lightning, avoids that extra layer.

## Questions people ask

### Is bridged bitcoin real bitcoin?

No. The real bitcoin stays on the Bitcoin blockchain under the bridge's keys, and what you hold on the other chain is a token the bridge promises to redeem. That is a form of [counterparty risk](/glossary/counterparty-risk): if the key holders fail, steal or are hacked, the token is a claim on whatever is left.

### How does wrapped bitcoin work?

A user sends bitcoin to a custodian or a group of signers, who issue the same amount of a token on another chain. Handing the token back destroys it and releases the bitcoin. The token stands for bitcoin only while redemption works.

### Who holds the coins behind a bridge?

Whoever holds the keys to the bridge's Bitcoin address. Depending on the design that is one custodian, a federation of companies, or a group of signers who must reach a threshold. Bitcoin checks their signatures and nothing else: it does not look at the other chain.

### Has a bridge ever been hacked?

Many times. The US Treasury records almost $620 million taken from one bridge on March 23, 2022, and Chainalysis counted 13 bridge hacks worth $2 billion by August 2022. Liquid, a Bitcoin sidechain, lost coins from its peg to a software bug in September 2026.

[Mt. Gox to FTX: The Custody Graveyard](/rabbit-hole/mt-gox-ftx-graveyard) follows what became of coins left with custodians, and the Journey chapter [Keys: What You Actually Hold](/journey/be-your-own-bank) covers holding your own.
