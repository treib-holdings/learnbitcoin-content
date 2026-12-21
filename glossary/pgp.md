---
title: "PGP (1991)"
slug: pgp
linkText:
  - "PGP"
  - "Pretty Good Privacy"
draft: false
published: "2026-12-21"
shortDefinition: "Pretty Good Privacy, a program that encrypts and signs email and files with a pair of keys, one public and one private. Philip Zimmermann sent out version 1.0, free, on June 5, 1991, and was investigated for three years over its export. Bitcoin Core's releases are published with PGP signatures."
keyTakeaways:
  - "PGP stands for Pretty Good Privacy. It encrypts a message so that only the holder of a private key can read it, and signs one so that anyone with the public key can check who wrote it"
  - "Philip Zimmermann sent version 1.0, for MS-DOS, to two friends on June 5, 1991. They put it on Peacenet, in a Usenet newsgroup and on bulletin boards, free. He does not recall whether the postings began that day or the next"
  - "He gave it away that year because of a measure in Senate Bill 266, a 1991 anti-crime bill. By his account the measure, had it become binding law, would have made the makers of secure communications equipment build in a way for the government to read anyone's encrypted messages"
  - "A criminal investigation over its export ran for three years. On January 11, 1996 the U.S. Attorney's office wrote that he would not be prosecuted, and gave no reason"
  - "Hal Finney, who by his own account received the first bitcoin transaction, was one of the programmers of PGP 2.0 in 1992 and an author of the 2007 edition of the OpenPGP standard"
  - "Bitcoin itself does not use PGP. Its place is around Bitcoin: Bitcoin Core's download page asks you to check a release against PGP signatures"
sources:
  - { label: "Philip Zimmermann - PGP Marks 10th Anniversary (June 5, 2001, on his own site): 'It was on this day in 1991 that I sent the first release of PGP to a couple of my friends for uploading to the Internet'; Peacenet, the Usenet posting marked for the United States only, the five mortgage payments, PGP 2.0 in September 1992, and US Customs", url: "https://www.philzimmermann.com/EN/essays/PGP_10thAnniversary.html" }
  - { label: "Philip Zimmermann - Why I Wrote PGP (part of the original 1991 PGP User's Guide, updated in 1999; on his own site): Senate Bill 266 and its wording as he quotes it, why he published PGP for free that year, and the change in export policy at the end of 1999", url: "https://www.philzimmermann.com/EN/essays/WhyIWrotePGP.html" }
  - { label: "Philip Zimmermann - PGP User's Guide, Volume I, revised September 1, 1992, for PGP Version 2.0 (a copy kept by textfiles.com): the opening of 'Why Do You Need PGP?', the postcards, the synopsis, 'Software Written by Philip Zimmermann with Hal Finney, Branko Lankester, and Peter Gutmann', the patent warning, the acknowledgments and the IDEA cipher", url: "https://discmaster.textfiles.com/file/556/Experimental%20BBS%20Explossion%20III.iso/os2/pgp20os2.zip/PGPDOC1.DOC" }
  - { label: "Philip Zimmermann - Significant Moments in PGP's History: Zimmermann Case Dropped (on his own site): his lawyer Philip Dubois's news release of January 12, 1996, with the letter from the U.S. Attorney's office and its statement to the press", url: "https://www.philzimmermann.com/EN/news/PRZ_case_dropped.html" }
  - { label: "Philip Zimmermann - Background (on his own site, read December 21, 2026): a software engineer; PGP published for free on the Internet in 1991; the three-year criminal investigation over US export restrictions", url: "https://www.philzimmermann.com/EN/background/index.html" }
  - { label: "Steven Levy - Crypto Rebels, Wired, 1993: the first version ran only on PCs; 'It was overseas the day after the release'; the scrambling function he called Bass-O-Matic; the two US Customs officials who questioned him in February 1993", url: "https://www.wired.com/1993/02/crypto-rebels/" }
  - { label: "Hal Finney - Bitcoin and me (BitcoinTalk, March 19, 2013): 'I got my start in crypto working on an early version of PGP, working closely with Phil Zimmermann'; the first release of Bitcoin and the first transaction", url: "https://bitcointalk.org/index.php?topic=155054.msg1643833#msg1643833" }
  - { label: "IETF - RFC 4880, OpenPGP Message Format (November 2007, Standards Track): H. Finney of PGP Corporation is one of its five authors; 'PGP is a family of software systems developed by Philip R. Zimmermann from which OpenPGP is based'", url: "https://www.rfc-editor.org/rfc/rfc4880.html" }
  - { label: "bitcoin.org - the PGP public key published under the name Satoshi Nakamoto (read with GnuPG on December 21, 2026: a DSA key whose own creation date is October 30, 2008)", url: "https://bitcoin.org/satoshinakamoto.asc" }
  - { label: "Satoshi Nakamoto - Bitcoin P2P e-cash paper, the announcement on the Cryptography Mailing List (October 31, 2008)", url: "https://www.metzdowd.com/pipermail/cryptography/2008-October/014810.html" }
  - { label: "Satoshi Nakamoto - reply on the Cryptography Mailing List (November 6, 2008): governments 'are good at cutting off the heads of a centrally controlled networks like Napster'", url: "https://www.metzdowd.com/pipermail/cryptography/2008-November/014823.html" }
  - { label: "Bitcoin Core - Download, 'Verify your download' (read December 21, 2026): releases are signed by a number of individuals, and the reader is told to verify that the checksums file is PGP signed by keys they trust, using GNU Privacy Guard", url: "https://bitcoincore.org/en/download/" }
  - { label: "BIP 340 - Schnorr Signatures for secp256k1: Bitcoin has used ECDSA signatures over the secp256k1 curve to authenticate transactions, and the BIP specifies Schnorr signatures over the same curve", url: "https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki" }
relatedTerms:
  - new-directions-in-cryptography
  - public-key
  - private-key
  - crypto-anarchist-manifesto
  - blind-signatures
  - hal-finneys-running-bitcoin
  - bitcoin-core
  - satoshi-nakamoto
sameAs:
  - "https://en.wikipedia.org/wiki/Pretty_Good_Privacy"
  - "https://www.wikidata.org/wiki/Q1227452"
liveWidget: ~
---

"It's personal. It's private. And it's no one's business but yours." So begins the part of PGP's user's guide that explains why anyone would want the program. PGP stands for Pretty Good Privacy. Philip Zimmermann, a software engineer in Boulder, Colorado, wrote it and gave it away in June 1991. It took the [public and private keys](/glossary/new-directions-in-cryptography) that Diffie and Hellman had put in print in 1976 and put them on an ordinary personal computer, free, for anyone who wanted them.

**The problem.** Zimmermann's guide compared email to mail sent without an envelope: "If you really are a law-abiding citizen with nothing to hide, then why don't you always send your paper mail on postcards?" Strong encryption already existed. The guide of 1992 says who had it: intelligence agencies, arms and drug traffickers and "corporate giants", while ordinary people had mostly gone without. "Until now."

What made him give it away that year was a bill. Senate Bill 266, an anti-crime bill of 1991, carried a non-binding measure that, as he quoted it, wanted communications systems to let the government "obtain the plain text contents of voice, data, and other communications when appropriately authorized by law". He wrote later that this bill "led me to publish PGP electronically for free that year".

**The program.** PGP does two things with a pair of keys. It encrypts a message with the receiver's [public key](/glossary/public-key), so that only the matching [private key](/glossary/private-key) can open it. And it signs a message with the sender's private key, so that anyone holding the public key can check who wrote it. The guide's own summary: "Communicate securely with people you've never met". Nobody has to hand a key over in secret first.

On June 5, 1991 Zimmermann sent version 1.0, which ran on MS-DOS, to two friends. One posted it to Peacenet, a network used by peace groups and political activists. The other put it in a Usenet newsgroup, marked at Zimmermann's request as for the United States only, and on bulletin boards around the country. The mark did little. "It was overseas the day after the release", he told Wired two years later.

**What it cost him.** By his own account he missed five mortgage payments while he wrote it. Then came the law. The government held that PGP's spread around the world broke the US rules on exporting cryptography. In February 1993 two US Customs officials questioned him about how the program had left the country, and a criminal investigation ran for three years. On January 11, 1996 the U.S. Attorney's office wrote to his lawyer that Zimmermann "will not be prosecuted in connection with the posting to USENET in June 1991 of the encryption program Pretty Good Privacy. The investigation is closed." It gave no reason.

**Why it matters to Bitcoin.** Bitcoin does not use PGP. The link is in the people, the habits and the bet.

Hal Finney "got my start in crypto working on an early version of PGP, working closely with Phil Zimmermann", as he wrote in 2013. By crypto he meant cryptography. The title page of the guide to PGP 2.0, dated September 1, 1992, names him as one of four people who wrote the software, and he is one of the authors of the 2007 edition of OpenPGP, the internet standard that grew out of it. In January 2009 he [ran the first release of Bitcoin](/glossary/hal-finneys-running-bitcoin) and, by his own account, received its first transaction.

A PGP key stands in [Satoshi Nakamoto](/glossary/satoshi-nakamoto)'s name too. The website bitcoin.org still serves it, and the date written into it is October 30, 2008, the day before the [whitepaper](/glossary/whitepaper) was announced. The releases of [Bitcoin Core](/glossary/bitcoin-core) are signed today with the PGP keys of a number of people: its download page asks you to check that the list of checksums "is PGP signed by a sufficient amount of keys you trust".

The bet was that a tool already in many hands is hard to take back. Looking back in 1999, Zimmermann put it this way: "When use of strong cryptography becomes popular, it's harder for the government to criminalize it." Seventeen years after PGP, Satoshi wrote that governments "are good at cutting off the heads of a centrally controlled networks like Napster", and built a money with no head to cut off.

**The fine print.**

- **June 5 or June 6.** June 5, 1991 is the day he sent it out. Ten years later he wrote: "I don't recall if the postings to the Internet began on June 5th or 6th."
- **Pretty good, as the name says.** Wired wrote in 1993 that Zimmermann was not a professional cryptographer, and that he had written a scrambling function of his own for the program and called it Bass-O-Matic, after a blender in a Saturday Night Live sketch. The guide to version 2.0 credits a cipher developed at ETH in Zurich, IDEA.
- **One author, then many.** His guide to version 2.0 says: "Although I was the author of PGP version 1.0, major parts of later versions of PGP were implemented by an international collaborative effort".
- **The patent.** PGP's public-key method was RSA, which was patented in the United States. The guide warned its own readers: "you may be infringing this patent if you use PGP in the USA".
- **The export rules went.** Zimmermann wrote that in the closing months of 1999 the Clinton administration "essentially threw out the whole export control regime".
- **Bitcoin does not use PGP.** A bitcoin payment is signed with [ECDSA](/glossary/ecdsa-elliptic-curve-digital-signature-algorithm) or [Schnorr](/glossary/schnorr-signature) signatures, and nothing in it is encrypted. PGP's place is around Bitcoin, in the signatures that let you check a download.

**Read it:** [Why I Wrote PGP](https://www.philzimmermann.com/EN/essays/WhyIWrotePGP.html), on Philip Zimmermann's own site: a part of the 1991 user's guide, as he updated it in 1999.
