---
title: "Whitepaper"
searchTitle: "The Bitcoin Whitepaper: Satoshi Nakamoto's 2008 Paper"
searchDescription: "Who wrote the Bitcoin whitepaper, when it was published, how long it is and what it says, with a checked copy of the nine-page PDF to read."
slug: whitepaper
draft: false
updated: "2026-12-20"
shortDefinition: "The short paper in which Satoshi Nakamoto first described Bitcoin, 'Bitcoin: A Peer-to-Peer Electronic Cash System', announced on October 31, 2008."
keyTakeaways:
  - "Announced by Satoshi Nakamoto on the Cryptography Mailing List on October 31, 2008"
  - "Nine pages as read today, in the revision of March 24, 2009: an abstract, twelve sections and eight references"
  - "Its subject is double-spending, solved with a peer-to-peer network and proof-of-work in place of a trusted third party"
  - "The 21 million limit and the word blockchain are not in it; the rules live in the software that nodes run"
sources:
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (the paper itself: PDF, nine pages; the revision of March 24, 2009; an abstract, twelve numbered sections and eight references, the ninth page holding the references alone)", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "The paper as it stood in October 2008: an eight-page copy dated October 3, 2008, saved by a mailing-list member that week (hosted by Gwern Branwen); its abstract is the one in the announcement of October 31, and its section 6 has no paragraph on transaction fees", url: "https://gwern.net/doc/bitcoin/2008-10-03-nakamoto-bitcoindraft.pdf" }
  - { label: "Satoshi Nakamoto - Bitcoin P2P e-cash paper, the announcement on the Cryptography Mailing List (October 31, 2008)", url: "https://www.metzdowd.com/pipermail/cryptography/2008-October/014810.html" }
  - { label: "mempool.space - genesis block 0, mined January 3, 2009", url: "https://mempool.space/block/000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f" }
  - { label: "Hal Finney - Bitcoin P2P e-cash paper (Cryptography Mailing List, November 7, 2008): 'a very promising idea', but the paper 'does not clearly specify the various rules and verifications' that participants would have to follow", url: "https://www.metzdowd.com/pipermail/cryptography/2008-November/014827.html" }
  - { label: "Satoshi Nakamoto - reply to Hal Finney (Cryptography Mailing List, November 9, 2008 in UTC; the archive's page shows the evening before, in its own time zone): by Satoshi's own account, all the code was written before the paper", url: "https://www.metzdowd.com/pipermail/cryptography/2008-November/014832.html" }
  - { label: "Satoshi Nakamoto - Bitcoin v0.1 released (Cryptography Mailing List, January 8, 2009): the first release of the software, and 'Total circulation will be 21,000,000 coins'", url: "https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html" }
  - { label: "High Court of England and Wales - Crypto Open Patent Alliance v Wright, [2024] EWHC 1198 (Ch), judgment of Mr Justice Mellor, May 20, 2024 (The National Archives, Find Case Law), paragraphs 7 and 939 (the declarations of March 14, 2024: Dr Wright is not the author of the Bitcoin White Paper and is not Satoshi Nakamoto) and paragraphs 23.2 to 23.9 (the agreed chronology: the email to Adam Back of August 20, 2008, the release of October 31, 2008, and a further version of the paper uploaded to SourceForge on March 24, 2009)", url: "https://caselaw.nationalarchives.gov.uk/ewhc/ch/2024/1198" }
relatedTerms:
  - address-reuse
  - b-money
  - bitcoin-pizza-day
  - block-subsidy
  - double-spend
  - genesis-block
  - hal-finneys-running-bitcoin
  - hashcash
  - proof-work-pow
  - satoshi-nakamoto
liveWidget: ~
---

The Bitcoin whitepaper is the short paper that first described Bitcoin: a PDF titled **"Bitcoin: A Peer-to-Peer Electronic Cash System"**, published by [Satoshi Nakamoto](/glossary/satoshi-nakamoto) on October 31, 2008. It sets out how people can pay each other over the internet with no bank or other trusted third party keeping the record. The copy that survives from that week runs to eight pages; the file read today, revised in March 2009, runs to nine.

**Read it:** [*Bitcoin: A Peer-to-Peer Electronic Cash System*](/bitcoin.pdf) (PDF, nine pages, 184 KB).

The copy on this site is byte for byte the file that bitcoin.org and the Satoshi Nakamoto Institute serve. All three have the same SHA-256 fingerprint (checked November 10, 2026):

```text
b1674191a88ec5cdd733e4240a81803105dc412d6c6708d53ab94fc248f4f553
```

## How it was published

On October 31, 2008, a message with the subject "Bitcoin P2P e-cash paper" reached the Cryptography Mailing List. It began: "I've been working on a new electronic cash system that's fully peer-to-peer, with no trusted third party." It listed five properties, pasted the abstract and linked to the PDF on bitcoin.org.

A draft existed by August 2008, when Satoshi wrote to Adam Back to check the [Hashcash](/glossary/hashcash) citation. The week after the announcement, Satoshi told the list that the code had come first and the paper second. The software followed on January 8, 2009, five days after the [genesis block](/glossary/genesis-block).

## Two versions

The file most people read is not quite the paper announced that day. The earlier copy has eight pages and a creation date of October 3, 2008, and its abstract is word for word the one in the announcement. The nine-page file's own metadata dates it to March 24, 2009. A 2024 High Court judgment in London records that Satoshi uploaded a further version to the project's SourceForge page that day.

The two differ most in section 6. The 2008 text never mentions fees. The 2009 text adds a paragraph saying transaction fees can also fund the incentive, and can replace new coins entirely once a predetermined number of coins is in circulation. It also rewords part of the abstract and moves the two sentences on [difficulty](/glossary/difficulty) to section 4.

## What it says

The paper has an abstract, twelve numbered sections and eight references.

1. **Transactions as chained signatures** (section 2). A coin is a chain of digital signatures, each owner signing it over to the next.
2. **The double-spend problem and its proposed solution** (sections 3 and 4). Transactions are timestamped into a publicly verified chain via [proof-of-work](/glossary/proof-work-pow).
3. **The network model** (section 5). Nodes broadcast, validate and converge on the longest chain.
4. **Incentives** (section 6). The [block subsidy](/glossary/block-subsidy) plus transaction fees pay the nodes that secure the network.
5. **Saving space and checking payments** (sections 7 to 9). [Merkle trees](/glossary/merkle-tree-merkle-root), [verifying a payment without a full node](/glossary/spv-simplified-payment-verification), and transactions with several inputs and outputs.
6. **Privacy** (section 10). A new key pair for each transaction; the paper anticipated the [address-reuse](/glossary/address-reuse) issue from the start.
7. **A security analysis** (section 11). An attacker with a minority of the computing power grows exponentially less likely to catch up as blocks are added. By its table, one with 10 percent has less than a 0.1 percent chance of reversing a payment once five blocks have been added after its block.

The oldest of the eight references is a 1957 book on probability, and three are papers by S. Haber and W.S. Stornetta.

## What it leaves out

The paper outlines a design, and the rules Bitcoin runs on are in the software. A week after the announcement Hal Finney, who thought the idea very promising, told the list that the paper did not clearly specify the rules participants would have to follow.

The 21 million limit is not in the paper; the figure came with the software announcement of January 8, 2009. The word "blockchain" does not appear, and "Bitcoin" appears only in the title and the web address. Ten-minute blocks come up once, as a supposition in a storage sum. Lightning, SegWit, Taproot, multisig setups and HD wallets are absent too; none of them existed yet.

Not every detail matches what was built. The paper has difficulty follow a moving average, and the software shipped with fixed windows of 2,016 blocks, a change [The Time Warp](/rabbit-hole/time-warp) traces.

## Questions people ask

### Who wrote the Bitcoin whitepaper?

The name on it is Satoshi Nakamoto, a pseudonym, and no candidate for the person behind it has been confirmed. Craig Wright claimed to be the author. On March 14, 2024, after a trial at the High Court in London, the judge declared that Wright is not the author of the paper and is not Satoshi Nakamoto.

### When was the Bitcoin whitepaper published?

On October 31, 2008. The announcement in the mailing list's archive is stamped 2:10 pm US Eastern time that day. The version read today is a revision dated March 24, 2009.

### How long is the Bitcoin whitepaper?

Nine pages in the version read today, and the ninth holds only the references. That comes to about 3,500 words with the code and tables counted, which takes about 20 minutes to read.

### Where can I read the Bitcoin whitepaper?

On this site at [/bitcoin.pdf](/bitcoin.pdf). The same file is served on bitcoin.org, where the 2008 announcement pointed. To check any other copy, compare its SHA-256 fingerprint with the one on this page.

### What does the Bitcoin whitepaper say?

That digital signatures can show who owns a coin but cannot stop the owner from spending it twice, unless a trusted third party checks every payment. The paper replaces that party with a peer-to-peer network that timestamps transactions into a chain of proof-of-work, a record nobody can change without redoing the work. As long as honest nodes control most of the computing power, their chain outpaces an attacker's.

See also [Satoshi Nakamoto](/glossary/satoshi-nakamoto) for the author, [Genesis Block](/glossary/genesis-block) for the network launch two months later, and [Journey Chapter 1](/journey/what-bitcoin-actually-is) for the idea in plain words.
