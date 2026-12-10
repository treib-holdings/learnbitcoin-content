---
title: "Digital Time-Stamping (1991)"
slug: digital-time-stamping
linkText:
  - "digital time-stamping"
draft: false
published: "2026-12-10"
shortDefinition: "A way to prove that a digital document existed at a certain time, by hashing it into a chain that nobody can quietly rewrite. Stuart Haber and Scott Stornetta described it in 1991. Four of the eight references in Bitcoin's whitepaper are papers about it."
keyTakeaways:
  - "'How to Time-Stamp a Digital Document', by Stuart Haber and W. Scott Stornetta of Bellcore, was printed in the Journal of Cryptology, volume 3, number 2, dated January 1991, pages 99 to 111. It is the whitepaper's reference 3"
  - "In its linking scheme every certificate includes the hash from the request before it, so the certificates form a chain, and a back-dated one would not match the certificates already issued after it"
  - "A 1993 paper with Dave Bayer (reference 4) gathers many documents into one tree and suggests printing the single value at its top in a newspaper"
  - "A 1997 paper by the same two (reference 5) and a 1999 design from Belgium (reference 2) use that structure: a tree for each round, and each round hashed together with the one before"
  - "The whitepaper's section 3 describes the same server, and its section 4 replaces the newspaper with proof-of-work"
sources:
  - { label: "Stuart Haber and W. Scott Stornetta - How to Time-Stamp a Digital Document (Journal of Cryptology, vol. 3, no. 2, 1991, pages 99-111; the publisher's PDF, free to read): the lab notebook, the linking scheme, the distributed-trust scheme, the dates received and revised, and every quotation from the paper here", url: "https://link.springer.com/content/pdf/10.1007/BF00196791.pdf" }
  - { label: "Springer - the journal's record of the paper (DOI 10.1007/BF00196791): volume 3, issue 2, January 1991, pages 99-111", url: "https://doi.org/10.1007/BF00196791" }
  - { label: "Springer - the earlier version of the same paper in Advances in Cryptology - CRYPTO '90, pages 437-455 (DOI 10.1007/3-540-38424-3_32); the book's page says the conference was held August 11 to 15, 1990, at the University of California, Santa Barbara", url: "https://doi.org/10.1007/3-540-38424-3_32" }
  - { label: "Dave Bayer, Stuart Haber and W. Scott Stornetta - Improving the Efficiency and Reliability of Digital Time-Stamping (the copy on Dave Bayer's page at Columbia University, dated March 1992; printed in Sequences II: Methods in Communication, Security, and Computer Science, Springer-Verlag, 1993, pages 329-334): the tournament, the tree, Merkle's earlier use of hash trees, and the newspaper", url: "https://www.math.columbia.edu/~bayer/papers/Timestamp_BHS93.pdf" }
  - { label: "Springer - the publisher's record of that paper (DOI 10.1007/978-1-4613-9323-8_24): Sequences II, 1993, pages 329-334", url: "https://doi.org/10.1007/978-1-4613-9323-8_24" }
  - { label: "Stuart Haber and W. Scott Stornetta - Secure Names for Bit-Strings (Proceedings of the 4th ACM Conference on Computer and Communications Security, Zurich, April 1997, pages 28-35; a scan hosted by the Satoshi Nakamoto Institute): naming a bit-string by its place in a growing graph of hash values, and the service in use since January 1995", url: "https://cdn.nakamotoinstitute.org/docs/secure-names-bit-strings.pdf" }
  - { label: "ACM - the record of that paper (DOI 10.1145/266420.266430): CCS '97, Zurich, Switzerland, April 1997, pages 28-35", url: "https://doi.org/10.1145/266420.266430" }
  - { label: "H. Massias, X. Serret Avila and J.-J. Quisquater - Design of a Secure Timestamping Service with Minimal Trust Requirement (the authors' copy, hosted by the Satoshi Nakamoto Institute; printed in the Proceedings of the 20th Symposium on Information Theory in the Benelux, pages 79-86): rounds, the tree for each round, the chain of round values, and publication in a newspaper", url: "https://cdn.nakamotoinstitute.org/docs/secure-timestamping-service.pdf" }
  - { label: "UCL Crypto Group - the group's own list of publications (as saved by the Internet Archive on December 6, 2000): Henri Massias, Xavier Serret and Jean-Jacques Quisquater, Design of a secure timestamping service with minimal trust requirement, pages 79-86, May 1999", url: "https://web.archive.org/web/20001206175100/http://www.dice.ucl.ac.be:80/crypto/publications.html" }
  - { label: "20th Symposium on Information Theory in the Benelux, Haasrode, Belgium, May 27-28, 1999 - the programme (as saved by the Internet Archive on October 1, 1999): the paper stands in Session 2A, Cryptography 1, on May 27", url: "https://web.archive.org/web/19991001094116/http://www.esat.kuleuven.ac.be:80/%7Evanroose/WIC/Symposium99/Programme.html" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), section 3, Timestamp Server, section 4, section 7 and references 2 to 5: the hash of a block of items published in a newspaper or Usenet post, each timestamp including the previous one, and proof-of-work in their place", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
  - { label: "High Court of England and Wales - Crypto Open Patent Alliance v Wright, [2024] EWHC 1198 (Ch), judgment of Mr Justice Mellor, May 20, 2024 (The National Archives, Find Case Law), paragraph 665: Satoshi Nakamoto's email to Adam Back of August 21, 2008, as the court prints it", url: "https://caselaw.nationalarchives.gov.uk/ewhc/ch/2024/1198" }
  - { label: "Discover magazine, October 1992 - Foiling the Forgers (the reprint on Surety's site, as saved by the Internet Archive on December 11, 1997): Bellcore's time-stamping system and the weekly hash value printed in the New York Times", url: "https://web.archive.org/web/19971211145719/http://www.surety.com/in_news/discov.html" }
  - { label: "Surety - Prove Ownership (the company's own page, read December 9, 2026): 'Surety publishes a weekly summary hash value in The New York Times'; its About page says the company was founded in 1994 by Bellcore scientists", url: "https://www.surety.com/digital-copyright-protection/prove-ownership" }
relatedTerms:
  - protocols-for-public-key-cryptosystems
  - hashcash
  - merkle-tree-merkle-root
  - hash
  - block
  - blockchain
  - block-header
  - proof-work-pow
  - whitepaper
sameAs:
  - "https://doi.org/10.1007/BF00196791"
liveWidget: ~
---

"The problem is to time-stamp the data, not the medium." That line is from the abstract of "How to Time-Stamp a Digital Document", a paper by Stuart Haber and W. Scott Stornetta of Bellcore in Morristown, New Jersey. It was printed in the Journal of Cryptology in 1991. Four of the eight references in Satoshi Nakamoto's [whitepaper](/glossary/whitepaper) are this paper and three that built on it.

**The problem.** On paper a date can be trusted, because paper is hard to change without leaving marks. The authors' example is an inventor's lab notebook, with numbered pages sewn in and a notary's stamp every so often. A file on a computer has none of that: "electronic digital documents are so easy to tamper with, and the change need not leave any telltale sign on the physical medium". A service that dates files for you does not solve it, since the service and a customer could agree to write any date they like. Haber and Stornetta wanted a date that holds "even with the collusion of a time-stamping service".

**The proposal.** You do not send the document. You send its [hash](/glossary/hash), which is short and gives nothing away. The service signs and dates it, and adds one thing more: details of the certificate it issued just before yours, with a hash of that certificate's own link to the one before. Every certificate is tied to its neighbor, and the certificates form a chain.

To back-date a document, the service would have to fit a new certificate into a chain whose later links are already in other people's hands. The paper says what is left for a cheat to try: "the only possible spoof is to prepare a fake chain of time-stamps, long enough to exhaust the most suspicious challenger that one anticipates".

**Three more papers.** The whitepaper cites the papers that made this practical.

- **1993, reference 4.** With Dave Bayer of Barnard College, Haber and Stornetta set out to "merge many unnoteworthy time-stamping events into one noteworthy event". The hashes of all the documents that arrive in a period are combined in pairs, and those results in pairs, until one value is left at the top. That is the tree from [Ralph Merkle's 1980 paper](/glossary/protocols-for-public-key-cryptosystems), and they say so: "Such hash trees were previously used by Merkle". Only the top value needs to be made public, and they named a place for it: "At a minimum, daily global winners could be recorded in newspaper advertisements, to end up indefinitely on library microfilm."
- **1997, reference 5.** In "Secure Names for Bit-Strings" the two authors, by then at a company called Surety Technologies, name a document by where it sits in "a growing, directed acyclic graph of one-way hash values". The paper says an implementation "has been in use since January 1995".
- **1999, reference 2.** Henri Massias, Xavier Serret Avila and Jean-Jacques Quisquater, of the UCL Crypto Group in Louvain-la-Neuve, describe a time-stamping service built for a Belgian project. It works in rounds. The requests of each round go into a tree, and the top of the tree is hashed together with the value of the round before. From time to time a value is published in "an unmodifiable, widely witnessed media (Ex: newspaper...)".

**What Bitcoin does with it.** Section 3 of the whitepaper, "Timestamp Server", cites all four at once: "A timestamp server works by taking a hash of a block of items to be timestamped and widely publishing the hash, such as in a newspaper or Usenet post [2-5]." It goes on: "Each timestamp includes the previous timestamp in its hash, forming a chain, with each additional timestamp reinforcing the ones before it." A Bitcoin [block](/glossary/block) is that timestamp. It holds a tree of transactions, and its [header](/glossary/block-header) carries the hash of the block before.

The thing Bitcoin could not keep was the publisher. A single service that collects the hashes and a newspaper that prints them are two central points, and a system with nobody in charge can have neither. Section 4 opens: "To implement a distributed timestamp server on a peer-to-peer basis, we will need to use a proof-of-work system similar to Adam Back's Hashcash [6], rather than newspaper or Usenet posts." Satoshi said the same to Adam Back in August 2008: "The main thing my system adds is to also use proof-of-work to support a distributed timestamp server." See [Hashcash](/glossary/hashcash).

**The fine print.**

- **1990 or 1991.** The journal issue is dated January 1991. The paper says it was received on August 19, 1990, and an earlier version is in the proceedings of the Crypto '90 conference, held that same month.
- **The newspaper was real.** A magazine account from October 1992 says Bellcore's system combined each week's hash values into one and printed it in the New York Times, among the public notices. Surety, a company founded in 1994 by Bellcore scientists, says on its site that it "publishes a weekly summary hash value in The New York Times".
- **None of these papers proposes a currency.** They are about dating documents: patents, business records, photographs. The 1991 paper remarks in passing that the same linking "could apply to sequential financial transactions". Making the chain the ledger of a currency was Satoshi's step.
- **The first paper has a second scheme.** Besides linking, it offers a way with no central service at all. The document's hash picks several other users at random, and each of them signs and dates it. The 1999 paper judged that kind of scheme "not really workable in a professional environment" and kept a central service that needs as little trust as possible.
- **Small slips in the whitepaper's list.** Reference 2 is printed there as "X.S. Avila" and "minimal trust requirements". On the paper the name is X. Serret Avila and the last word is "Requirement".

**Read it:** [How to Time-Stamp a Digital Document](https://link.springer.com/content/pdf/10.1007/BF00196791.pdf) (PDF, thirteen pages, from the publisher) and [Improving the Efficiency and Reliability of Digital Time-Stamping](https://www.math.columbia.edu/~bayer/papers/Timestamp_BHS93.pdf) (PDF, six pages, on Dave Bayer's page at Columbia University).
