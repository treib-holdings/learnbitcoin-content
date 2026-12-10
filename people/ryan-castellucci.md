---
name: "Ryan Castellucci"
slug: "ryan-castellucci"
aliases: []
handles:
  - { where: "own site", name: "rya.nc", url: "https://rya.nc/" }
  - { where: "GitHub", name: "ryancdotorg", url: "https://github.com/ryancdotorg" }
  - { where: "BitcoinTalk", name: "ryanc", url: "https://bitcointalk.org/index.php?topic=15911.msg1668544#msg1668544" }
match: ["Ryan Castellucci"]
living: true
eras: ["2013-2017", "2018-today"]
roles: ["researcher"]
summary: "Security researcher who wrote Brainflayer and gave the 2015 DEF CON talk on cracking brain wallets; co-author of two papers on brain wallet cracking."
ownWords:
  - { title: "Why I'm Releasing a Brainwallet Cracker at DEFCON 23", date: "2015-07-08", where: "Ryan Castellucci's site", url: "https://rya.nc/defcon-brainwallets.html" }
  - { title: "Cracking Cryptocurrency Brainwallets (the slides)", date: "2015-08-07", where: "Ryan Castellucci's site", url: "https://rya.nc/files/cracking_cryptocurrency_brainwallets.pdf" }
  - { title: "Brainflayer (the repository and its README)", date: "2015-08-08", where: "GitHub", url: "https://github.com/ryancdotorg/brainflayer" }
  - { title: "Post of August 10, 2015: 'I have not taken anyone's bitcoins'", date: "2015-08-10", where: "BitcoinTalk", url: "https://bitcointalk.org/index.php?topic=1148611.msg12099401#msg12099401" }
  - { title: "The Bitcoin Brain Drain: A Short Paper on the Use and Abuse of Bitcoin Brain Wallets (with Marie Vasek, Joseph Bonneau, Cameron Keith and Tyler Moore)", date: "2016-02-25", where: "Financial Cryptography 2016", url: "https://fc16.ifca.ai/preproceedings/36_Vasek.pdf" }
  - { title: "Forensic Bitcoin Cracking: As Easy as 1, 3, 7...", date: "2016-09-17", where: "Ryan Castellucci's site", url: "https://rya.nc/forensic-bitcoin-cracking.html" }
  - { title: "Post of January 18, 2017: questions to a lawyer", date: "2017-01-18", where: "BitcoinTalk", url: "https://bitcointalk.org/index.php?topic=1724798.msg17537875#msg17537875" }
  - { title: "Measuring the Use and Abuse of Brain Wallets (the slides; Marie Vasek and Ryan Castellucci)", date: "2017-07-25", where: "Ryan Castellucci's site", url: "https://rya.nc/files/measuring_the_use_and_abuse_of_brain_wallets.pdf" }
  - { title: "Bitfi's Hardware Wallet is Terrible", date: "2018-07-27", where: "Ryan Castellucci's site", url: "https://rya.nc/bitfi-wallet.html" }
photo: null
published: "2026-12-10"
reviewedAt: "2026-11-28"
sources:
  - { label: "Ryan Castellucci, rya.nc - About (last modified March 8, 2025; read November 28, 2026): 'I'm a professional computer security researcher'", url: "https://rya.nc/about.html" }
  - { label: "ryanc, BitcoinTalk - post of December 19, 2016: 'I wrote brainflayer and have coauthored two papers about brainwallet cracking.'", url: "https://bitcointalk.org/index.php?topic=1719563.msg17234027#msg17234027" }
  - { label: "Ryan Castellucci - Cracking Cryptocurrency Brainwallets, the slides they published after the DEF CON 23 talk (August 7, 2015)", url: "https://rya.nc/files/cracking_cryptocurrency_brainwallets.pdf" }
  - { label: "The two transactions of March 24, 2013 (UTC), in blocks 227,725 and 227,727", url: "https://mempool.space/tx/48452bb4371e42ed526e7bcfd72d9c98fa0105f856d52e9a9a50073c5a3ee982" }
  - { label: "Ryan Castellucci, rya.nc - Why I'm Releasing a Brainwallet Cracker at DEFCON 23 (July 8, 2015)", url: "https://rya.nc/defcon-brainwallets.html" }
  - { label: "ryancdotorg/brainflayer - the repository: code public from August 8, 2015 (00:07 UTC, by GitHub's public event archive); its first README; its README today (read November 28, 2026)", url: "https://github.com/ryancdotorg/brainflayer" }
  - { label: "ryanc, BitcoinTalk - post of August 10, 2015: 'I have not taken anyone's bitcoins.'", url: "https://bitcointalk.org/index.php?topic=1148611.msg12099401#msg12099401" }
  - { label: "Marie Vasek, Joseph Bonneau, Ryan Castellucci, Cameron Keith, Tyler Moore - The Bitcoin Brain Drain: A Short Paper on the Use and Abuse of Bitcoin Brain Wallets (Financial Cryptography 2016)", url: "https://fc16.ifca.ai/preproceedings/36_Vasek.pdf" }
  - { label: "The draft of the DEF CON slides, filed with the conference on July 20, 2015", url: "https://media.defcon.org/DEF%20CON%2023/DEF%20CON%2023%20presentations/DEF%20CON%2023%20-%20Ryan-Castellucci-Cracking-Cryptocurrency-Brainwallets.pdf" }
  - { label: "Nicolas Courtois, Guangyan Song, Ryan Castellucci - Speed Optimizations in Bitcoin Key Recovery Attacks (Cryptology ePrint Archive 2016/103)", url: "https://eprint.iacr.org/2016/103" }
---

Ryan Castellucci is a [security researcher](https://rya.nc/about.html). In their own words of 2016:
"I wrote brainflayer and have coauthored two papers about brainwallet
cracking." Brainflayer is a program that tests guessed passphrases
against every Bitcoin address at once. By their slides, an earlier
cracker of theirs found a brain wallet holding 250 BTC; in March 2013 a
payment meant to warn the owner spent the whole coin by mistake, and
they sent it back. The slides go on to tell how word then reached the
owner. A month before their talk at DEF CON 23 in August 2015 they gave
their reasons for publishing the tool: there was "no getting the bug
fixed", others were already exploiting it, and a public tool would "give
concrete, indisputable evidence of what's actually possible". They told
users of brain wallets: "move your coins - NOW!" The code went public
about three hours after the talk's slot, with the line "Don't be a
jerk." Days later they wrote that "other than by accident" they had "not
taken anyone's bitcoins". A 2016 paper they co-wrote, with Marie Vasek
as its first author, counted 884 brain wallets and found all but 21
drained. The repository's README says they are "not currently
maintaining" the program.
