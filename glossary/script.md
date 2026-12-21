---
title: "Script"
searchTitle: "What Is Bitcoin Script? Opcodes, the Stack and Its Limits"
searchDescription: "Bitcoin Script is the small language that locks every coin. How a script runs, what an opcode is, why it has no loops, and how new opcodes are added."
slug: script
draft: false
updated: "2026-12-21"
shortDefinition: "The small programming language that locks every bitcoin. A script states the condition for spending a coin, and nodes run it to check each spend."
keyTakeaways:
  - "Every output carries a short script, and a spend is valid only if that script finishes with a true result"
  - "A script is a row of one-byte instructions, called opcodes, working on a stack of data"
  - "No loops, on purpose: nodes all over the network run each script, so it has to finish quickly"
  - "Wallets fill in a few standard templates, and almost nobody writes Script by hand"
  - "New opcodes arrive by soft fork, as the time locks and Tapscript did"
sources:
  - { label: "Satoshi Nakamoto on BitcoinTalk (June 17, 2010) - why Bitcoin has a script: it lets the parties 'describe their transaction as a predicate that the node network evaluates'; 'The script is actually a predicate. It's just an equation that evaluates to true or false.'; 'The receiver of a payment does a template match on the script.'", url: "https://bitcointalk.org/index.php?topic=195.msg1611#msg1611" }
  - { label: "Bitcoin Core source - src/script/script.h: the table of opcodes (OP_DUP is 0x76, OP_CHECKSIG is 0xac, OP_NOP2 and OP_NOP3 are now OP_CHECKLOCKTIMEVERIFY and OP_CHECKSEQUENCEVERIFY, OP_CHECKSIGADD was added by BIP 342) and the limits: 520 bytes per stack item, 201 non-push operations per script, 10,000 bytes per script, 1,000 items on the stack, 20 public keys per multisig; numeric opcodes work on 4-byte integers", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h" }
  - { label: "Bitcoin Core source - src/script/interpreter.cpp: EvalScript reads a script one instruction at a time; the fifteen disabled opcodes, from OP_CAT to OP_RSHIFT, marked CVE-2010-5137; VerifyScript runs scriptSig and then scriptPubKey on the same stack and fails unless the top item is true", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.cpp" }
  - { label: "Bitcoin Core source - src/addresstype.cpp: the script built for a pay-to-public-key-hash address, OP_DUP OP_HASH160 <key hash> OP_EQUALVERIFY OP_CHECKSIG", url: "https://github.com/bitcoin/bitcoin/blob/master/src/addresstype.cpp" }
  - { label: "Bitcoin Wiki - Script: 'It is intentionally not Turing-complete, with no loops'; a transaction is valid if nothing in the combined script triggers failure and the top stack item is true; the step-by-step run of a pay-to-pubkey-hash script; OP_HASH160 hashes with SHA-256 and then RIPEMD-160", url: "https://en.bitcoin.it/wiki/Script" }
  - { label: "Bitcoin Wiki - Common Vulnerabilities and Exposures, CVE-2010-5137: on July 28, 2010, two bugs were found, one a crash on a transaction containing OP_LSHIFT, fixed in version 0.3.5; afterwards many then-unused script words were disabled for safety", url: "https://en.bitcoin.it/wiki/Common_Vulnerabilities_and_Exposures" }
  - { label: "BIP 16 - Pay to Script Hash, by Gavin Andresen (assigned January 3, 2012): an output of the form OP_HASH160 <20-byte hash> OP_EQUAL; the conditions for redeeming move from the sender to the redeemer; the rules apply to blocks timestamped April 1, 2012 or later", url: "https://github.com/bitcoin/bips/blob/master/bip-0016.mediawiki" }
  - { label: "BIP 65 - OP_CHECKLOCKTIMEVERIFY, by Peter Todd: a new opcode that makes an output unspendable until some point in the future, made by redefining the existing NOP2 opcode", url: "https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki" }
  - { label: "BIP 112 - CHECKSEQUENCEVERIFY, by BtcDrak, Mark Friedenbach and Eric Lombrozo: a new opcode that restricts a script path by the age of the output being spent, made by redefining the existing NOP3 opcode", url: "https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki" }
  - { label: "BIP 141 - Segregated Witness: scripts and signatures move into a new structure called the witness; a witness script must leave exactly a single TRUE on the stack; developers are told to test scripts on testnet first", url: "https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki" }
  - { label: "BIP 342 - Validation of Taproot Scripts: OP_CHECKSIG verifies Schnorr signatures; OP_CHECKMULTISIG is disabled and OP_CHECKSIGADD introduced; the 10,000-byte script size limit and the 201 non-push opcode limit no longer apply; OP_SUCCESS opcodes allow new opcodes to be introduced more cleanly than through OP_NOP", url: "https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki" }
  - { label: "BIP 341 - Taproot: deployed together with BIP 342; the deployment activated at height 709,632 on mainnet", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki" }
  - { label: "LearnBitcoin - How Taproot Actually Works (rabbit hole), sections Tapscript and The road to activation: Tapscript is the existing SegWit script rules with a short list of changes; block 709,632 arrived on November 14, 2021", url: "https://www.learnbitcoin.com/rabbit-hole/how-taproot-works" }
  - { label: "LearnBitcoin - UTXOs (rabbit hole): every unspent output is a value gated by a locking script", url: "https://www.learnbitcoin.com/rabbit-hole/utxos" }
relatedTerms:
  - bitcoin-script
  - checktemplateverify-ctv
  - covenants
  - op-code-operation-code
  - opreturn
  - scriptless-scripts
  - utxo-unspent-transaction-output
  - p2pkh-pay-public-key-hash
  - p2sh
  - multisig
  - checklocktimeverify-cltv
  - checksequenceverify-csv
  - htlc-hashed-time-locked-contract
  - bip-342-tapscript
  - op-success
  - taproot
liveWidget: ~
---

Script is the small programming language built into Bitcoin that decides who may spend a coin. Every transaction output carries a short script stating a condition, most often "show a signature made with this key", and whoever spends the output must supply data that makes the script come out true. Satoshi explained the name in 2010: "The script is actually a predicate. It's just an equation that evaluates to true or false."

## How a script runs

Every [UTXO](/glossary/utxo-unspent-transaction-output) has a locking script, called `scriptPubKey` in the code. Spending it means supplying the unlocking data: a `scriptSig` in older transactions, the witness in SegWit and Taproot ones. A node runs the unlocking part and then the locking script on the same stack. The spend is valid if nothing fails along the way and the item left on top is true.

The stack is a pile of data where the last item put on is the first taken off. A script is read from left to right. Data in it goes onto the stack, and each instruction takes items off the top, does one job, and may put a result back.

The most familiar script pays to the hash of a public key, the form behind legacy addresses that start with 1:

`OP_DUP OP_HASH160 <key hash> OP_EQUALVERIFY OP_CHECKSIG`

The spender supplies a signature and a public key. `OP_DUP` copies the key and `OP_HASH160` hashes the copy. The script then puts the hash it was locked to on the stack, and `OP_EQUALVERIFY` fails the script unless the two hashes match. Last, `OP_CHECKSIG` checks the signature against the key.

## What an opcode is

An opcode is one instruction in a script, stored as a single byte: `OP_DUP` is 0x76 and `OP_CHECKSIG` is 0xac. Bitcoin Core lists them all in `script.h`. Some put values on the stack or rearrange it. Others do arithmetic on small numbers, hash data or check signatures, and `OP_IF` with `OP_ELSE` chooses between branches. The [opcode](/glossary/op-code-operation-code) entry sorts them into families.

## Limited on purpose

Script has no loops. The Bitcoin Wiki's summary is that it "is intentionally not Turing-complete, with no loops", so a script runs once from start to end and the work it can demand is bounded by its length. That matters because scripts are run by nodes all over the network, and a language that could loop would let one transaction tie up all of them.

Bitcoin Core's `script.h` also sets fixed ceilings: 10,000 bytes and 201 non-push opcodes for a script, 520 bytes for a stack item, and 1,000 items on the stack.

On July 28, 2010, two bugs were found, one of them a crash on a transaction containing `OP_LSHIFT`, and afterwards many then-unused opcodes were disabled for safety. Fifteen are still marked disabled in Bitcoin Core's interpreter, `OP_CAT` and `OP_MUL` among them.

## The scripts you actually meet

Almost nobody writes Script by hand. In the same 2010 post Satoshi wrote that "The receiver of a payment does a template match on the script", and wallets still work from a short list of templates:

- **[P2PK](/glossary/p2pk-pay-public-key)** (`<pubkey> OP_CHECKSIG`). The original form, paying straight to a public key.
- **[P2PKH](/glossary/p2pkh-pay-public-key-hash)**, the script walked through above. Legacy `1...` addresses.
- **[P2SH](/glossary/p2sh)** (`OP_HASH160 <hash> OP_EQUAL`). `3...` addresses; wraps any redeem script behind a hash.
- **P2WPKH / P2WSH** ([native SegWit](/glossary/native-segwit), witness version 0). `bc1q...` addresses; same logic as P2PKH / P2SH, in the witness.
- **P2TR** ([Taproot](/glossary/taproot), witness version 1). `bc1p...` addresses; Schnorr signatures, key-path or script-path spending.

A script outside the usual templates is easy to get wrong. BIP 141 warns that a script spendable under the old rules may not be spendable as a SegWit script, and tells developers to test on testnet first and then with "a small amount of money".

## How Script gets new features

New opcodes arrive by [soft fork](/glossary/soft-fork). P2SH, in force since April 1, 2012, let an output commit to the hash of a script and show the script only when the coin is spent. `OP_CHECKLOCKTIMEVERIFY` and `OP_CHECKSEQUENCEVERIFY` added time locks by redefining two do-nothing opcodes that had been held in reserve, NOP2 and NOP3. Tapscript ([BIP 342](/glossary/bip-342-tapscript)), active with Taproot since block 709,632 in November 2021, switched signature checks to Schnorr, replaced `OP_CHECKMULTISIG` with `OP_CHECKSIGADD`, and dropped the 10,000-byte and 201-opcode ceilings. It also renamed a set of unused opcode numbers [OP_SUCCESS](/glossary/op-success) so that later soft forks can give them a meaning.

## Questions people ask

### What is Bitcoin Script?

It is the language in which every bitcoin's spending condition is written. Each output carries a short script, and a transaction that spends it must supply the data, usually a signature, that makes the script finish with a true result.

### Is Bitcoin Script Turing complete?

No, and that is deliberate. Script has no loops, so the work a script can demand is bounded by its size. Nodes all over the network have to run each script, so the language was kept to things that can be checked quickly.

### What is an opcode?

An opcode is a single instruction in a script, one byte long. `OP_DUP` copies the top item on the stack, and `OP_CHECKSIG` checks a signature against a public key.

### What can Script do?

It can require a signature from one key, or from several keys out of a set ([multisig](/glossary/multisig)). It can require a secret whose hash matches a given value, and it can hold a coin until a date, a block height, or a set age. Those pieces combine with if-and-else branches, which is how a Lightning [HTLC](/glossary/htlc-hashed-time-locked-contract) is built.

The [UTXOs](/rabbit-hole/utxos) rabbit hole shows where locking scripts sit in the coins you hold, and [How Taproot Actually Works](/rabbit-hole/how-taproot-works) covers Tapscript, the newest version of the language.
