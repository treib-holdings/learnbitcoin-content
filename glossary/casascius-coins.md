---
title: "Casascius Coins"
slug: casascius-coins
linkText:
  - "Casascius coins"
  - "Casascius coin"
  - "Casascius physical coins"
  - "Casascius physical bitcoins"
draft: false
published: "2026-12-12"
updated: "2026-12-18"
shortDefinition: "Metal coins sold loaded with real bitcoin: a private key on a card inside, sealed under a hologram. Mike Caldwell sold them from 2011 to 2013. Thousands have never been opened, which makes them a hard case for any plan to switch off the signatures Bitcoin uses today."
keyTakeaways:
  - "Announced on the Bitcoin forum on August 19, 2011 by a member who posted as casascius, Mike Caldwell of Utah, and in stock on September 6, 2011"
  - "The bitcoin stays on the chain. The coin holds the private key to one address, sealed under a hologram that shows a honeycomb pattern once it is peeled"
  - "The key is a short code in a format made for these coins, the minikey: 22 characters on the first coins, 30 on later ones. The private key is the SHA-256 hash of the code"
  - "Sales of coins that contain bitcoin were suspended on November 27, 2013. The next day Caldwell wrote that FinCEN believed this was money transmitting, a view Caldwell did not share"
  - "On December 8, 2026, of the 27,834 coin and bar addresses on a fan-made tracker's lists, 16,939 had never been spent from. They held 33,865 BTC"
sources:
  - { label: "casascius, BitcoinTalk - Coming Very Soon, a real Bitcoin you can hold! (and is worth 1 BTC), August 19, 2011: the announcement, and the maker's replies in the thread the same day: the hologram that tears 'in a tamper evident pattern', and the 22 characters whose SHA256 hash is the private key", url: "https://bitcointalk.org/index.php?topic=38048.msg467209#msg467209" }
  - { label: "casascius, BitcoinTalk - CASASCIUS PHYSICAL BITCOIN - In Stock Now! (pic), September 6, 2011", url: "https://bitcointalk.org/index.php?topic=41892.msg509883#msg509883" }
  - { label: "Physical Bitcoins by Casascius - the maker's own site as the Internet Archive saved it on November 7, 2011: how a coin works, the hologram, the eight characters on the outside, the 1 and 25 bitcoin coins, and who ran the site", url: "https://web.archive.org/web/20111107191637/http://casascius.com/" }
  - { label: "The same site as saved on December 23, 2012: the silver coin of ten bitcoin, the bar of 100, the two-factor version, and the minikey", url: "https://web.archive.org/web/20121223113158/http://casascius.com/" }
  - { label: "The same site as saved on February 8, 2014: 'As of Nov 27, 2013, I suspended sales of items that contain digital bitcoins. Current items for sale do not contain bitcoins.'; and that a two-factor item's key must be decrypted with the buyer's passphrase before the funds can be redeemed", url: "https://web.archive.org/web/20140208014552/http://casascius.com/" }
  - { label: "casascius, BitcoinTalk - post of November 28, 2013: 'FinCEN has reached out to me to say they believe I am a money transmitter (hence subject to KYC) despite my belief otherwise'", url: "https://bitcointalk.org/index.php?topic=244967.msg3749292#msg3749292" }
  - { label: "Bitcoin Wiki - Mini private key format: designed for and first used in Casascius physical bitcoins; 30 characters, 22 on Series 1, a form it discourages for future use; the private key is the SHA256 hash of the string", url: "https://en.bitcoin.it/wiki/Mini_private_key_format" }
  - { label: "BIP 38 - Passphrase-protected private key (Mike Caldwell, November 2012; Aaron Voisine added as an author in April 2014): the motivation, on physical bitcoins and trust in their issuer", url: "https://github.com/bitcoin/bips/blob/master/bip-0038.mediawiki" }
  - { label: "bitcoin-dev mailing list - Post-quantum spend paths for physical bitcoins (Casascius minikeys), started December 6, 2026 (our archive): the collector's question, the objection of December 8, and our own count of the same day against a node at block 979,291", url: "https://www.learnbitcoin.com/archive/t/2026/post-quantum-spend-paths-for-physical-bitcoins-casascius-minikeys" }
relatedTerms:
  - paper-wallet
  - private-key
  - brain-wallet
  - hash
  - fincen
  - public-key-exposure
  - post-quantum-bitcoin
  - q-day
liveWidget: ~
---

"I have decided to create some real physical Bitcoins." A member of the Bitcoin forum who posted as casascius wrote that on August 19, 2011, and described a brass coin worth one bitcoin. The member was Mike Caldwell, of Utah. By September 6 the coins were in stock, and for a little over two years Caldwell sold them, for bitcoin, from the Casascius site.

**How one works.** The bitcoin is not in the metal. It sits on the chain like any other bitcoin, at an address made for that one coin. What the coin carries is the [private key](/glossary/private-key) to that address, printed on a small card set into the back and covered by a hologram sticker. Caldwell's site put the idea in two sentences: "The hologram leaves behind a honeycomb pattern if it is peeled. If the hologram is intact, the bitcoin is good." The first eight characters of the address show on the outside, so anyone can look up the balance without opening the coin. To spend the bitcoin you peel the hologram, read the code and type it into a wallet that accepts this kind of code. What is left is a keepsake.

The code is short so that it fits. A format was made for it, the minikey: 22 characters on the first coins of 2011 and 30 on the later ones. The real private key is the SHA-256 [hash](/glossary/hash) of those characters.

The coins came, among other pieces, as brass coins of one bitcoin, silver ones of ten, gold-plated ones of 25 and gold-plated bars of 100, with smaller ones later.

**What a buyer had to trust.** The maker. On an ordinary coin the maker produced the key, so a buyer had to believe that no copy was kept. BIP 38, which Caldwell proposed in 2012, says so plainly: "An issuer of physical bitcoins must be trustworthy and trusted. Even if trustworthy, users are rightful to be skeptical about a third party with theoretical access to take their funds." BIP 38 was written in part to answer that. It lets a buyer's own passphrase go into the making of a key, so that the maker alone cannot spend from it. The site offered a "two-factor" bar, whose key had to be decrypted with the buyer's passphrase before the bitcoin could be redeemed.

**Why the loaded coins stopped.** On November 28, 2013, Caldwell wrote on the forum that [FinCEN](/glossary/fincen), the US Treasury's financial crimes bureau, had been in touch: "FinCEN has reached out to me to say they believe I am a money transmitter (hence subject to KYC) despite my belief otherwise." The site came to say: "As of Nov 27, 2013, I suspended sales of items that contain digital bitcoins. Current items for sale do not contain bitcoins."

**How many are left.** The addresses of nearly all the coins are on public lists, so anyone with a node and an address index can count the ones that have never been spent from. We counted on December 8, 2026, at block 979,291. The Uberbills tracker, which Caldwell's site listed as made by fans, lists 27,834 coin and bar addresses. Of those, 16,939 had never been spent from. They held 33,865 BTC: 33,478 of it the face value of the coins, the rest sent to them later. From December 2 to December 8, 43 were spent from for the first time, which we count as opened, two of them bars of 100 BTC. Of the 43, 41 were opened on December 3, 4 and 5. The year's average was 13 a week, but coins are opened in bursts, and two runs in September and October of that year were larger.

**Why developers are discussing them.** On December 3, 2026, nine Bitcoin developers said that signatures a quantum computer could not forge were their top priority (see [Post-Quantum Bitcoin](/glossary/post-quantum-bitcoin)). Three days later a collector wrote to the bitcoin-dev mailing list about what a change of signatures could mean for a sealed coin. If today's signatures were ever switched off, the collector wrote, every sealed coin would be stranded "unless its owner peeled it in time, destroying the object to save the funds". The request was for a way to spend by proving that you know the code inside, which a machine that breaks the signature still could not work out. Another member objected that the rules should not be written around collectibles: ["Preserving the off-chain numismatic premium of third-party physical coins is also outside the scope of consensus rules."](/archive/t/2026/post-quantum-spend-paths-for-physical-bitcoins-casascius-minikeys) That link opens the thread in our archive. The [reader's guide](/archive/guides/post-quantum) to the whole conversation sets it among the answers to one question: what happens to coins that never move?

**The fine print.**

- **Whoever holds it has the bitcoin.** A sealed coin can be handed over like cash, and whoever peels it first gets what is inside. Caldwell's site warned buyers: "you should only accept Casascius Bitcoins bearing an undamaged Casascius hologram from others".
- **"Never spent" is not quite "never opened".** Four of the 16,939 addresses, holding 28 BTC, belong to keys that have been used to sign on other chains. Their bitcoin has not moved, but somebody has had the key out.
- **The first coins have the weaker code.** The page that documents the minikey discourages the 22-character form for anything new and tells services to support the 30-character one.
- **The counts are ours.** They cover only the addresses on the tracker's lists. The tracker's own summary counts 27,916 items and 17,437 still sealed, 82 and 498 more than its lists gave us. Its figures match the record for late April 2026, so the summary seems to have stopped there while the lists carried on, and it counts 82 bars of 100 BTC that the lists do not show. Our list post of December 8 says one bar was opened that week. There were two, and our post of December 11 corrects it.
- **The same casascius.** The rabbit hole on [brain wallets](/rabbit-hole/brain-wallets) tells how the same forum member, five weeks before announcing the coins, hid bitcoin behind a single sentence and offered it to whoever worked out where it was.

The rabbit hole [Casascius: A Bitcoin You Can Hold](/rabbit-hole/casascius-physical-bitcoins) tells the whole story and follows every coin on the chain to December 12, 2026.

**Read it:** [the announcement of August 19, 2011](https://bitcointalk.org/index.php?topic=38048.msg467209#msg467209) on the Bitcoin forum.
