---
title: "Protocols for Public Key Cryptosystems (1980)"
slug: protocols-for-public-key-cryptosystems
linkText:
  - "Protocols for Public Key Cryptosystems"
draft: false
published: "2026-12-10"
shortDefinition: "Ralph Merkle's April 1980 paper, reference 7 in Bitcoin's whitepaper. One section shows how a single short hash, the root, can vouch for a whole file of entries, and how one entry can be checked with a handful of hashes. Every Bitcoin block is built that way."
keyTakeaways:
  - "By Ralph C. Merkle, in the proceedings of the 1980 IEEE Symposium on Security and Privacy, held in Oakland, California, April 14 to 16, 1980, where it fills pages 122 to 134"
  - "Its section 6, 'Public Key Distribution with Tree Authentication', hashes a whole public file down to one short value that it calls the root"
  - "To check one entry you need the entry and one hash for each level of the tree, which the paper calls the authentication path: about twenty hashes for a million entries"
  - "The whitepaper cites it where it says a block's transactions 'are hashed in a Merkle Tree', with only the root in the block's hash"
  - "The paper never says 'Merkle tree', and it was not the tree's first appearance: Merkle's Stanford thesis of June 1979 and a patent application of September 5, 1979 both describe it"
sources:
  - { label: "Ralph C. Merkle - Protocols for Public Key Cryptosystems (the copy on Ralph Merkle's own site; PDF, thirteen scanned pages numbered 122 to 134): the abstract, section 5 on certificates, section 6 on tree authentication, the root, the authentication path, and every quotation from the paper here", url: "https://www.ralphmerkle.com/papers/Protocols.pdf" }
  - { label: "IEEE Xplore - the record of the paper (DOI 10.1109/SP.1980.10006): 1980 IEEE Symposium on Security and Privacy, Oakland, CA, USA, date of conference April 14-16, 1980 (Crossref's record gives the same)", url: "https://doi.org/10.1109/SP.1980.10006" }
  - { label: "Ralph Merkle - his own list of papers: 'Protocols for Public Key Cryptosystems', IEEE Symposium on Security and Privacy, 1980, pages 122-134; and the Ph.D. thesis, Electrical Engineering, Stanford, 1979", url: "https://www.ralphmerkle.com/merkleDir/papers.html" }
  - { label: "Ralph Charles Merkle - Secrecy, Authentication, and Public Key Systems (Stanford Electronics Laboratories, Technical Report No. 1979-1, June 1979; PDF on his own site): chapter V, section 4, 'Tree Authentication'", url: "https://www.ralphmerkle.com/papers/Thesis1979.pdf" }
  - { label: "United States patent 4,309,569 - Method of providing digital signatures (inventor Ralph C. Merkle, assigned to Stanford University): filed September 5, 1979, granted January 5, 1982", url: "https://patents.google.com/patent/US4309569A/en" }
  - { label: "Satoshi Nakamoto - Bitcoin: A Peer-to-Peer Electronic Cash System (2008), sections 7 and 8 and reference 7: transactions hashed in a Merkle Tree with only the root in the block's hash, old blocks compacted 'by stubbing off branches of the tree', and the Merkle branch that links a transaction to its block", url: "https://www.learnbitcoin.com/bitcoin.pdf" }
relatedTerms:
  - merkle-tree-merkle-root
  - merkle-root
  - merkle-proof
  - block-header
  - spv-simplified-payment-verification
  - hash
  - new-directions-in-cryptography
  - whitepaper
sameAs:
  - "https://doi.org/10.1109/SP.1980.10006"
liveWidget: ~
---

"New cryptographic protocols which take full advantage of the unique properties of public key cryptosystems are now evolving." So begins "Protocols for Public Key Cryptosystems", a paper by Ralph Merkle in the proceedings of a conference held in Oakland, California, in April 1980. Most of its thirteen pages compare ways of handing out public keys and signing messages. One section, about two pages long, describes a tree of hashes. That section is why the paper is reference 7 in Satoshi Nakamoto's [whitepaper](/glossary/whitepaper).

**The problem.** A [public key](/glossary/public-key) is only useful if you are sure whose it is. One plan at the time was a public file, something like a phone book of keys, in which a central authority signs every entry. Merkle pointed at the weak spot. If the authority's secret key leaks, whoever has it "can produce false certificates at will", and no entry can be trusted any more.

**The proposal.** Do not sign the entries. [Hash](/glossary/hash) the whole file instead. A hash function turns the file, however long, into one short value, and "The (small) output of H will be called the root, R, of the public file." Publish the root everywhere. After that nobody can change an entry without the change showing, because the altered file no longer gives the same root. No secret key is involved, so there is nothing to steal.

Nobody wants to download a whole directory to check one line of it, so the hash is built in halves. The root is worked out from the hash of the first half of the file and the hash of the second half. Each half is worked out from its two quarters, and so on, down to single entries. To check your entry you need the entry itself and one hash from each level on the way up. The paper names that list of hashes "the authentication path". Its length is the number of times the file can be halved: about twenty hashes for a file of a million entries.

**What Bitcoin does with it.** In Bitcoin the file is the list of transactions in a block. Section 7 of the whitepaper says they "are hashed in a Merkle Tree [7][2][5], with only the root included in the block's hash". The root sits in the 80-byte [block header](/glossary/block-header), and the miners' work is done on the header alone.

The whitepaper draws two uses from this. Old blocks can be slimmed down "by stubbing off branches of the tree", since the root still vouches for what is left. And a wallet that keeps only the headers can still check that a payment is in a block, by asking for "the Merkle branch linking the transaction to the block it's timestamped in". That branch is Merkle's authentication path under a new name. See [Merkle tree](/glossary/merkle-tree-merkle-root) and [SPV](/glossary/spv-simplified-payment-verification).

**The fine print.**

- **The paper never says "Merkle tree".** Its name for the method is "tree authentication". The name everyone uses now came later.
- **It was not the tree's first appearance.** The 1980 paper points to another paper of Merkle's own, then still waiting to be printed, for the details. The tree is in his Stanford thesis, dated June 1979, and in a patent application filed on September 5, 1979, and granted on January 5, 1982. The timeline uses April 1980 because that is the paper Satoshi cited.
- **It was built for keys, not for payments.** In the paper the tree vouches for a directory of public keys. Using it to vouch for a batch of documents, and then for a block of transactions, came later. See [digital time-stamping](/glossary/digital-time-stamping).
- **Pages 122 to 133, or 134.** The whitepaper's reference says 122-133. The printed paper runs to page 134, which holds the drawing of the tree, and Merkle's own list of papers says 122-134.
- **Merkle was already in this story.** Diffie and Hellman's 1976 paper, ["New Directions in Cryptography"](/glossary/new-directions-in-cryptography), credits his independent work on sharing keys over an open line.

**Read it:** [Protocols for Public Key Cryptosystems](https://www.ralphmerkle.com/papers/Protocols.pdf) (PDF, thirteen scanned pages, on Ralph Merkle's own site).
