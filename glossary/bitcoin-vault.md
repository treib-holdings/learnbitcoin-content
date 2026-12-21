---
title: "Bitcoin Vault"
searchTitle: "What Is a Bitcoin Vault? A Delay That Can Stop a Theft"
searchDescription: "A Bitcoin vault makes every withdrawal wait out a delay, so the owner can cancel a theft in progress. How it works, what runs today and what is only proposed."
slug: bitcoin-vault
draft: false
updated: "2026-12-21"
shortDefinition: "A way of holding bitcoin so that every withdrawal is announced on the chain and must wait out a delay, during which the owner can pull the coins back."
keyTakeaways:
  - "A withdrawal takes two transactions: the first announces it and starts a delay, the second completes it"
  - "During the delay the owner can send the coins to a recovery address, so a stolen key alone does not get the coins"
  - "On today's Bitcoin a vault can only be built from transactions signed in advance, which is hard to operate"
  - "BIP 119 (CTV) is a draft and BIP 345 (OP_VAULT) was withdrawn in May 2025; neither is part of Bitcoin"
  - "A vault helps only if someone is watching the chain and the recovery key is kept safe"
sources:
  - { label: "Bitcoin Optech - Vaults topic: a vault requires 'two separate transactions to appear in two different blocks'; the first signals the attempt to spend and gives the user a chance to block the second; some designs need consensus changes, others use transactions signed long in advance with the signing key deleted or split by multisig", url: "https://bitcoinops.org/en/topics/vaults/" }
  - { label: "Malte Moser, Ittay Eyal and Emin Gun Sirer - Bitcoin Covenants (paper, 2016), section 4, Vaults: a spend is locked for a set time, during which a recovery key can abort it; covenants let transactions 'restrict how the value they transfer is used in the future'; multisig schemes 'all rely on the secrecy of the signing keys'", url: "https://maltemoeser.de/paper/covenants.pdf" }
  - { label: "Bryan Bishop - Bitcoin vaults with anti-theft recovery/clawback mechanisms (bitcoin-dev mailing list, August 7, 2019): pre-signed vaults that do 'not require any soft-forks or other software upgrades'; sign the permitted transactions in advance, then delete the private key", url: "https://gnusha.org/pi/bitcoindev/CABaSBawe_oF_zoso2RQBX+7OWDoCwC7T2MeKSX9fYRUQaY_xmg@mail.gmail.com/" }
  - { label: "BIP 345 - OP_VAULT, by James O'Beirne and Greg Sanders (assigned February 3, 2023; announced on bitcoin-dev January 9, 2023). Header read December 21, 2026: 'Status: Closed', 'Proposed-Replacement: 443'. The vault, trigger, withdrawal and recovery transactions; the shortcomings of presigned vaults; why monitoring is needed; to be deployed together with BIP 119", url: "https://github.com/bitcoin/bips/blob/master/bip-0345.mediawiki" }
  - { label: "bitcoin/bips - commit 'BIP-345: withdraw', by James O'Beirne (dated May 6, 2025): the status line changes from Draft to Withdrawn and 'Superseded-By: 443' is added", url: "https://github.com/bitcoin/bips/commit/b771054d4d5f9c7362c2e338c9161a0f48b3dcf0" }
  - { label: "BIP 119 - CHECKTEMPLATEVERIFY, by Jeremy Rubin (assigned January 6, 2020). Header read December 21, 2026: 'Status: Draft'. A proposed opcode that makes a coin spendable only by a transaction matching a hash fixed in advance", url: "https://github.com/bitcoin/bips/blob/master/bip-0119.mediawiki" }
  - { label: "BIP 443 - OP_CHECKCONTRACTVERIFY, by Salvatore Ingala (assigned May 8, 2025). Header read December 21, 2026: 'Status: Draft'. It describes OP_VAULT as 'a proposed opcode to implement a 2-step withdrawal process'", url: "https://github.com/bitcoin/bips/blob/master/bip-0443.mediawiki" }
  - { label: "BIP 3 - Updated BIP Process: the statuses 'Deferred, Obsolete, Rejected, Replaced, and Withdrawn are gathered up into Closed'", url: "https://github.com/bitcoin/bips/blob/master/bip-0003.md" }
  - { label: "ChainQuery - getdeploymentinfo on the Bitcoin Core node powering ChainQuery (read December 21, 2026, block 981,095): the deployments listed are bip34, bip66, bip65, csv, segwit and taproot, all active", url: "https://chainquery.com/rpc/getdeploymentinfo" }
  - { label: "LearnBitcoin - The BIP Process (rabbit hole): the four BIP statuses, with Closed for proposals that were withdrawn, rejected or superseded, and the covenant debate", url: "https://www.learnbitcoin.com/rabbit-hole/bip-process" }
  - { label: "LearnBitcoin - Wallets: A Short, Dated List (rabbit hole): a wallet app's 'Multisig Vault' is 'a wallet with several keys'", url: "https://www.learnbitcoin.com/rabbit-hole/wallets" }
relatedTerms:
  - bitcoin-inheritance-planning
  - coin-control
  - covenants
  - deterministic-wallet
  - hardware-security-module-hsm
  - hardware-wallet
  - hd-wallet-hierarchical-deterministic-wallet
  - hierarchical-multisig
  - inheritance-seed-backup
  - m-n
  - security
  - multisig
  - checksequenceverify-csv
  - checktemplateverify-ctv
  - bip-119-ctv
  - time-locked-contract
  - private-key
liveWidget: ~
---

A Bitcoin vault is a way of holding coins so that no withdrawal can happen in one step. Spending takes two transactions in two different blocks: the first announces the withdrawal on the blockchain and starts a waiting period, and the second completes it once the wait is over. If the owner sees a withdrawal they did not start, they have that period to move the coins to safety before the thief can finish.

## How a vault delays a theft

With an ordinary wallet, whoever holds the key can move the coins in a single transaction. BIP 345, the proposal that would have added vaults to Bitcoin, describes what follows: users "have little means to intervene once a compromise is detected."

A vault puts a public step between holding the key and getting the coins. The stages below use BIP 345's names.

1. **Deposit.** Coins are locked under a script with two ways out. One starts a withdrawal and the other is recovery.
2. **Trigger.** To withdraw, the owner broadcasts a trigger transaction, also called unvaulting. It "publicly broadcasts the intent to withdraw" and moves the coins into a holding output that cannot be spent onward until a set delay has passed. The delay is a relative timelock, counted from the block that confirms the trigger. BIP 345's examples are a day and a week.
3. **Withdrawal.** When the delay is over, a second transaction sends the coins to their destination.
4. **Recovery.** At any point before the withdrawal confirms, the coins can be swept to a recovery address chosen when the vault was set up. Its key is kept somewhere much harder to reach than the everyday one.

A thief who has copied the everyday key can start a withdrawal but cannot complete it before the delay ends, and the start is public. The owner has that long to answer with the recovery transaction.

## Where the idea comes from

Malte Moser, Ittay Eyal and Emin Gun Sirer described vaults in a paper called "Bitcoin Covenants", which BIP 345 dates to 2016. Their design needed a new kind of script rule, a [covenant](/glossary/covenants), that lets a coin restrict where it may be sent next. Bitcoin had no such rule.

On August 7, 2019, Bryan Bishop posted a way around that to the bitcoin-dev mailing list: pre-signed vaults, a design that, the post says, "does not require any soft-forks or other software upgrades". The owner signs the few permitted transactions ahead of time and then deletes the key that signed them, so no other transaction can ever be made for those coins.

## What runs today, and what is only proposed

**Runs today: pre-signed transactions.** BIP 345 says that under Bitcoin's existing rules, apart from "emulating vaults with large multisig configurations", the only way to build a vault "is to use presigned transactions created with a one-time-use key." It also lists the costs: the key has to be securely deleted, amounts are fixed in advance, and the signed transactions must be stored for good, "otherwise value is lost".

**Proposed: BIP 119.** [OP_CHECKTEMPLATEVERIFY](/glossary/checktemplateverify-ctv) (CTV) would let a coin be spent only by a transaction that matches a template fixed in advance. Nodes would enforce the restriction, so no key would have to be deleted. The header of BIP 119 reads "Status: Draft".

**Proposed, then withdrawn: BIP 345.** OP_VAULT, by James O'Beirne and Greg Sanders, was first announced in January 2023. The BIP proposes two opcodes made for vaults and says it should be deployed together with BIP 119. O'Beirne withdrew it in May 2025. The header now reads "Status: Closed" and names BIP 443, OP_CHECKCONTRACTVERIFY, as the proposed replacement. BIP 443 is a draft.

None of these opcodes is part of Bitcoin. Asked on December 21, 2026 which rule changes it enforces, the Bitcoin Core node powering ChainQuery listed nothing newer than Taproot ([getdeploymentinfo](https://chainquery.com/rpc/getdeploymentinfo)).

## What to watch out for

A vault only works if someone is watching the chain. BIP 345 says its value "is contingent upon having monitoring in place that will alert the owner when unexpected spends are taking place."

The recovery key is meant to be far better protected than the everyday one. BIP 345 suggests a key kept only on paper, or a 2-of-3 [multisig](/glossary/multisig) "using devices from different manufacturers".

Some wallet software uses the word "vault" for an ordinary multisig wallet. That is a wallet with several keys, with no delay and no recovery step.

## Questions people ask

### What is a Bitcoin vault?

A vault is a setup in which coins can leave only through a two-step withdrawal with a waiting period in the middle. During the wait, the owner can cancel by sending the coins to a recovery address fixed in advance.

### Can you build a vault on Bitcoin today?

Only in a limited form. Without any change to Bitcoin, a vault can be made from transactions signed in advance, with the signing key then deleted or split among several parties. The opcodes meant to make vaults simpler to run are proposals, and none is active on the network.

### What is OP_VAULT?

OP_VAULT is the opcode proposed in BIP 345, alongside OP_VAULT_RECOVER, to enforce "a delay period before designated coins may be spent" while a recovery path stays open until the withdrawal is final. It was never activated. The proposal's status is Closed, the BIP repository's label for proposals that were withdrawn, rejected or replaced.

### What is the difference between a vault and multisig?

Multisig raises the number of keys a thief must get, and once enough keys are stolen the coins can move at once. In a vault, a valid signature only starts a withdrawal, which the owner can still stop. The two can be combined, since a vault's recovery address can itself be a multisig.

The [BIP Process](/rabbit-hole/bip-process) rabbit hole follows the covenant proposals that vault opcodes depend on. [Multisig and Inheritance](/rabbit-hole/multisig-and-inheritance) covers the several-key wallets people use now.
