---
title: "The BIP 39 Word List"
searchTitle: "BIP 39 Word List: All 2,048 Seed Phrase Words, Numbered"
searchDescription: "The full BIP 39 English word list: all 2,048 seed phrase words, each with its number and its 11 bits. Find a word by its first letters, or print the list."
description: "This is the English word list of BIP 39: the 2,048 words its seed phrases are made of. A seed phrase is the 12 to 24 words a Bitcoin wallet asks you to write down as its backup, and BIP 39 is the most common standard for them. The words are in the standard's own order, each with its number and its 11 bits."
published: "2026-12-20"
---

## Why 2,048 words

A wallet starts with a long random number, and BIP 39 is a way to write that number down in words. The number is cut into pieces of 11 bits, a bit being a single 0 or 1. Eleven bits can take 2,048 different values (2 to the power of 11), so the list has exactly 2,048 words, one for each value.

Twelve words hold 132 bits: 128 random bits and 4 bits of checksum, a short code worked out from the random bits so that a wallet can notice most mistyped phrases. Twenty-four words hold 264: 256 random bits and 8 of checksum. BIP 39 also defines phrases of 15, 18 and 21 words.

## Four letters are enough

The list was built so that the first four letters of a word identify it. No two words here begin with the same four letters, which helps when there is little room to write them. The shortest words have three letters ("act", "zoo") and are complete as they stand. The longest have eight.

The authors also kept look-alike pairs out. The list has "build" and no "built", "woman" and no "women".

## Why you cannot pick your own words

The last word of a phrase is partly a checksum: some of its bits are worked out from all the bits before it, with a hash function called SHA-256. Pick 11 words off the list and only 128 of the 2,048 words can come twelfth. In a 24-word phrase only 8 can come last. A wallet that follows BIP 39 checks this and warns when the last word does not fit.

The bigger problem is the person choosing. A secret that somebody makes up can be guessed, and thieves run programs that do the guessing. A 2016 study tried about 300 billion guessable phrases against [brain wallets](/glossary/brain-wallet), an older kind of wallet whose owner made up the secret. It found 884 of them, and all but 21 had been emptied. BIP 39 says in its own text that it is for carrying "computer-generated randomness" and is "not a way to process user-created sentences". The words should come from the wallet's random number generator, never from a person and never from a website.

## The other languages

BIP 39 has ten lists of 2,048 words each: English, Japanese, Korean, Spanish, Chinese (Simplified), Chinese (Traditional), French, Italian, Czech and Portuguese. The standard itself says that using a list other than English is "strongly discouraged", because "the vast majority of BIP39 wallets supports only the English wordlist".

The lists cannot stand in for each other. A wallet makes its seed from the words as text, so a phrase translated word for word into another language gives a completely different seed.

## What a wallet does with the words

The numbers and bits on this page matter only while a phrase is being made and checked. After that the wallet treats the words as text. It feeds them, with an optional [passphrase](/glossary/mnemonic-password), into a function called PBKDF2 for 2,048 rounds and gets a 512-bit seed. [BIP 32](/glossary/bip-32) is the standard that turns a seed into the wallet's keys. The [BIP 39](/glossary/bip-39) and [seed phrase](/glossary/seed-phrase) entries in the glossary follow each step.

For keeping the words once you have them, read [Seed Backup Strategies](/rabbit-hole/seed-backup-strategies). The developers' mailing-list threads about the standard are collected under [BIP 39 in the Bitcoin Dev Archive](/archive/bips/39).

## Questions people ask

### How many words are in the BIP 39 word list?

2,048. Each word stands for 11 bits, and 11 bits have 2,048 possible values. The first word is "abandon" and the last is "zoo". Every one of the ten language lists has the same number of words.

### Is it safe that the word list is public?

Yes. The list is published in the BIPs repository for anyone to read. What protects a wallet is which words it drew and in what order: a 12-word phrase carries 128 random bits and a 24-word phrase 256. Knowing the list tells nobody which words are yours.

### Can the same word appear twice in a seed phrase?

Yes. Each word is picked by its own 11 bits, and nothing stops two groups of bits from being the same. The first phrase in the published BIP 39 test vectors is "abandon" eleven times and then "about". That phrase is in public files, so anything sent to its wallet can be taken by anyone.

### Do all wallets use the same word list?

Most do. BIP 39 is the most common standard for seed phrases, and the standard says the vast majority of wallets that follow it support only the English list. Some seed phrases are not BIP 39 phrases at all, so if a word of yours is missing here, look at your wallet's own documentation before you assume a mistake.

### Can I print the word list or save it as a PDF?

Yes. Print this page from your browser, or choose "Save as PDF" in the print window. The list comes out in columns, every word with its number, without the site's menus or the text around it. The original text file is in the BIPs repository, and its SHA-256 hash is given above.

### Is "bitcoin" one of the words?

No. The word "satoshi" is on the list, as number 1532. To check any other word, type its first letters into the box above the list.
