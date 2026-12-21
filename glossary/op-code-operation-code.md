---
title: "OP Code (Operation Code)"
searchTitle: "What Is an Opcode in Bitcoin? Op Codes and What They Do"
searchDescription: "An opcode is one instruction in Bitcoin Script, such as OP_CHECKSIG. The main kinds, how many there are, which are disabled, and how new ones are added."
slug: op-code-operation-code
draft: false
updated: "2026-12-21"
shortDefinition: "A single instruction in Bitcoin's scripting language, one byte long, such as OP_CHECKSIG. Usually written as one word: opcode."
keyTakeaways:
  - "Each opcode is one byte and does one small job, such as copying an item or checking a signature"
  - "Bitcoin Core names 112 opcodes; 15 of them are disabled and 8 are spare numbers that do nothing"
  - "OP_RETURN makes a script fail at once, which is why an output that starts with it can never be spent"
  - "New opcodes arrive by soft fork, by giving a rule to a spare number"
sources:
  - { label: "Bitcoin Core source - src/script/script.h: the opcodetype table, from OP_0 (0x00) and OP_PUSHDATA1 (0x4c) to OP_CHECKSIGADD (0xba), in groups marked push value, control, stack ops, splice ops, bit logic, numeric, crypto and expansion; OP_NOP2 and OP_NOP3 kept as second names for OP_CHECKLOCKTIMEVERIFY and OP_CHECKSEQUENCEVERIFY; IsUnspendable, true for a script that begins with OP_RETURN (the count of 112 named opcodes is this entry's)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/script.h" }
  - { label: "Bitcoin Core source - src/script/interpreter.cpp: the fifteen disabled opcodes, from OP_CAT to OP_RSHIFT, checked before the test for whether a branch is executed and marked CVE-2010-5137; OP_RETURN returns an error; the spare NOPs fail under the DISCOURAGE_UPGRADABLE_NOPS flag", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/interpreter.cpp" }
  - { label: "Bitcoin Core source - src/script/script.cpp: GetScriptOp reads a byte below OP_PUSHDATA1 as the number of data bytes that follow; IsOpSuccess lists the Tapscript OP_SUCCESS values (the count of 87 is this entry's)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/script/script.cpp" }
  - { label: "Bitcoin Core source - src/policy/policy.h: STANDARD_SCRIPT_VERIFY_FLAGS, the flags 'that standard transactions will comply with', include DISCOURAGE_UPGRADABLE_NOPS and DISCOURAGE_OP_SUCCESS", url: "https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.h" }
  - { label: "Bitcoin Core source - src/validation.cpp, MemPoolAccept::PolicyScriptChecks: a node that requires standard transactions checks scripts with STANDARD_SCRIPT_VERIFY_FLAGS before accepting a transaction", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "Bitcoin Core source - src/kernel/mempool_options.h: require_standard is true by default", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/mempool_options.h" }
  - { label: "Bitcoin Wiki - Script: 'a list of all Script words, also known as opcodes, commands, or functions'; values 1 to 75 push that many bytes of data; what each opcode does; 'If any opcode marked as disabled is present in a script, it must abort and fail'; the six reserved words; OP_RETURN outputs are provably unspendable and used for attaching extra data", url: "https://en.bitcoin.it/wiki/Script" }
  - { label: "Bitcoin Wiki - Common Vulnerabilities and Exposures, CVE-2010-5137: on July 28, 2010, two bugs were found, and afterwards 'many currently-unused script words were disabled for safety'", url: "https://en.bitcoin.it/wiki/Common_Vulnerabilities_and_Exposures" }
  - { label: "BIP 65 - OP_CHECKLOCKTIMEVERIFY, by Peter Todd: 'CHECKLOCKTIMEVERIFY redefines the existing NOP2 opcode'", url: "https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki" }
  - { label: "BIP 112 - CHECKSEQUENCEVERIFY, by BtcDrak, Mark Friedenbach and Eric Lombrozo: 'CHECKSEQUENCEVERIFY redefines the existing NOP3 opcode'", url: "https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki" }
  - { label: "Bitcoin Core source - src/kernel/chainparams.cpp: on mainnet BIP65Height is 388381 and CSVHeight is 419328", url: "https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp" }
  - { label: "mempool.space API - Bitcoin block 388,381: timestamp 1450113884 (December 14, 2015)", url: "https://mempool.space/api/block/000000000000000004c2b624ed5d7756c508d90fd0da2c7c679febfa6c4735f0" }
  - { label: "mempool.space API - Bitcoin block 419,328: timestamp 1467674161 (July 4, 2016)", url: "https://mempool.space/api/block/000000000000000004a1b34462cb8aeebd5799177f7a29cf28f2d1961716b5b5" }
  - { label: "BIP 342 - Validation of Taproot Scripts: opcode 186 (0xba) is named OP_CHECKSIGADD; the OP_SUCCESS values, which make a script pass unconditionally; 'Using an OP_SUCCESSx before its meaning is defined by a softfork is insecure and leads to fund loss'; opcodes made from OP_NOP 'only have read-only access to the stack'", url: "https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki" }
  - { label: "BIP 341 - Taproot: 'The deployment did activate at height 709632 on Bitcoin mainnet'", url: "https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki" }
  - { label: "BIP 347 - OP_CAT in Tapscript, by Ethan Heilman and Armin Sabouri (assigned December 11, 2023): a proposal to redefine OP_SUCCESS126, 'the same opcode value used by the original OP_CAT'", url: "https://github.com/bitcoin/bips/blob/master/bip-0347.mediawiki" }
  - { label: "BIP 119 - CHECKTEMPLATEVERIFY, by Jeremy Rubin (assigned January 6, 2020): a proposal that 'uses opcode OP_NOP4 (0xb3) as a soft fork upgrade'", url: "https://github.com/bitcoin/bips/blob/master/bip-0119.mediawiki" }
  - { label: "ChainQuery - decodescript help: 'Decode a hex-encoded script', returning the disassembly of the script", url: "https://chainquery.com/rpc/decodescript" }
  - { label: "Bitcoin Optech - Transaction size calculator, Common elements: 'all current opcodes in Bitcoin are a single byte'", url: "https://bitcoinops.org/en/tools/calc-size/" }
  - { label: "LearnBitcoin - How Taproot Actually Works (rabbit hole), section The road to activation: block 709,632 arrived on November 14, 2021", url: "https://www.learnbitcoin.com/rabbit-hole/how-taproot-works" }
  - { label: "LearnBitcoin - The BIP Process (rabbit hole): the proposals for new opcodes, BIP 119 and BIP 347 among them, and where they stand", url: "https://www.learnbitcoin.com/rabbit-hole/bip-process" }
relatedTerms:
  - bip-119-ctv
  - bitcoin-script
  - checktemplateverify-ctv
  - covenants
  - opreturn
  - script
  - scriptless-scripts
  - checklocktimeverify-cltv
  - checksequenceverify-csv
  - op-success
  - op-checksigadd
  - bip-342-tapscript
  - soft-fork
sameAs:
  - "https://en.bitcoin.it/wiki/Script"
liveWidget: ~
---

An opcode, short for operation code, is a single instruction in [Script](/glossary/script), the small language that locks every bitcoin. Each opcode is one byte long and does one small job: `OP_DUP` copies a piece of data, and `OP_CHECKSIG` checks a signature against a public key. A coin's locking script is a short row of opcodes and data, and nodes run it to decide whether a spend is allowed.

## One byte, one job

On the chain a script is a row of bytes, read from left to right. Byte values 1 to 75 have no name. Each means "the next this-many bytes are data", and the node puts that data on the stack. The other values are the named opcodes, written with an `OP_` prefix: `OP_HASH160` is the byte 0xa9 and `OP_EQUAL` is 0x87. ChainQuery's [`decodescript`](https://chainquery.com/rpc/decodescript) call turns the raw bytes of a script into those names.

## The main kinds

Bitcoin Core lists every opcode in a file named `script.h`. Sorted by job, the working ones fall into a few kinds:

- **Pushing values.** `OP_0`, `OP_1` to `OP_16` and the `OP_PUSHDATA` opcodes put numbers and data on the stack.
- **Flow control.** `OP_IF`, `OP_NOTIF`, `OP_ELSE` and `OP_ENDIF` choose between branches.
- **Stack.** `OP_DUP`, `OP_DROP`, `OP_SWAP` and others copy, remove and reorder items.
- **Numbers and comparison.** `OP_ADD`, `OP_SUB`, `OP_EQUAL`, `OP_LESSTHAN` and others.
- **Hashing and signatures.** `OP_SHA256`, `OP_HASH160`, `OP_CHECKSIG`, `OP_CHECKMULTISIG`.
- **Time locks.** [`OP_CHECKLOCKTIMEVERIFY`](/glossary/checklocktimeverify-cltv) and [`OP_CHECKSEQUENCEVERIFY`](/glossary/checksequenceverify-csv).

A name ending in VERIFY means the opcode fails the script on the spot if its check does not pass. `OP_VERIFY` does that for the top item on the stack, and `OP_EQUALVERIFY` is `OP_EQUAL` followed by `OP_VERIFY`.

## Disabled opcodes

Fifteen opcodes are switched off: the ones that join and cut data, such as `OP_CAT`, the bit operations, such as `OP_XOR`, and the ones that multiply, divide and shift numbers. Outside Tapscript, a script that contains one of them fails, even in a branch that is never run. The questions below give the full list.

They were disabled as a precaution after two bugs were found on July 28, 2010. One result is that a script can add and subtract but cannot multiply or divide.

## OP_RETURN

`OP_RETURN` makes a script fail the moment it is reached. An output whose script begins with it can never be spent, and a comment in Bitcoin Core notes the benefit: "This allows outputs to be pruned instantly when entering the UTXO set." People use such outputs to attach a small piece of data to a transaction. The [OP_RETURN](/glossary/opreturn) entry covers the size limits and the argument over them.

## How new opcodes are added

A new opcode changes the rules every node enforces, and the three added since 2015 all came by [soft fork](/glossary/soft-fork).

Ten opcode numbers, `OP_NOP1` to `OP_NOP10`, did nothing and were held in reserve. BIP 65 turned NOP2 into `OP_CHECKLOCKTIMEVERIFY`, enforced since December 2015, and BIP 112 turned NOP3 into `OP_CHECKSEQUENCEVERIFY`, enforced since July 2016. Eight are left. An opcode made this way can fail a script but cannot change the stack: BIP 342 says such opcodes "only have read-only access to the stack".

Tapscript, the script rules that came with Taproot at block 709,632 in November 2021, added `OP_CHECKSIGADD` as byte 0xba. It also renamed 87 opcode numbers [OP_SUCCESS](/glossary/op-success), the fifteen disabled ones among them. For now a Tapscript containing one of these passes unconditionally, and a later soft fork can give any of them a rule.

Two proposals would use these routes: BIP 119 turns NOP4 into `OP_CHECKTEMPLATEVERIFY`, and BIP 347 brings `OP_CAT` back in Tapscript at its old number, 126.

## What to watch out for

The spare numbers are not for use. On its default settings a Bitcoin Core node will not accept or pass on a transaction whose script runs a spare NOP or contains an OP_SUCCESS. BIP 342 warns: "Using an OP_SUCCESSx before its meaning is defined by a softfork is insecure and leads to fund loss."

## Questions people ask

### What is an opcode in Bitcoin?

An opcode is one instruction in Bitcoin Script, stored as a single byte. Each does a small job, such as putting data on the stack or checking a signature. "Op code" and "opcode" are the same thing, and developers write it as one word.

### How many opcodes does Bitcoin have?

A byte has 256 possible values. Bitcoin Core gives names to 112 of them, from `OP_0` to `OP_CHECKSIGADD`, and the 75 values from 1 to 75 are the unnamed opcodes that push data. Of the 112, fifteen are disabled, six are reserved words that make a script fail, and eight are spare NOPs.

### Which opcodes are disabled?

Fifteen: `OP_CAT`, `OP_SUBSTR`, `OP_LEFT`, `OP_RIGHT`, `OP_INVERT`, `OP_AND`, `OP_OR`, `OP_XOR`, `OP_2MUL`, `OP_2DIV`, `OP_MUL`, `OP_DIV`, `OP_MOD`, `OP_LSHIFT` and `OP_RSHIFT`. Outside Tapscript, a script containing any of them is invalid. Tapscript treats those numbers as OP_SUCCESS, and disables `OP_CHECKMULTISIG` and `OP_CHECKMULTISIGVERIFY` in its own scripts.

### What is OP_RETURN?

It is the opcode that ends a script as a failure. Placed first in an output's script, it makes the output impossible to spend, so nodes need not keep it in their list of spendable coins. The bytes after it can carry data.

[Script](/glossary/script) explains how opcodes run together on the stack. [How Taproot Actually Works](/rabbit-hole/how-taproot-works) covers what Tapscript changed, and [The BIP Process](/rabbit-hole/bip-process) follows the proposals for new opcodes.
