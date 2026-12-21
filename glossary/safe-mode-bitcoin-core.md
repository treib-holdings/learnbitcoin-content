---
title: "Safe Mode (Bitcoin Core)"
searchTitle: "Bitcoin Core Safe Mode: What It Was, Why It Was Removed"
searchDescription: "Safe mode made a Bitcoin Core node refuse wallet commands when it saw signs of a network problem. Why it was switched off in 0.16.0 and removed in 0.17.0."
slug: safe-mode-bitcoin-core
draft: false
updated: "2026-12-21"
shortDefinition: "A former Bitcoin Core feature that made a node refuse certain RPC commands when it saw signs of a network problem. Off by default in 0.16.0, removed in 0.17.0."
keyTakeaways:
  - "Announced by Satoshi Nakamoto with version 0.3.11 on August 27, 2010, twelve days after the value overflow bug"
  - "In safe mode the node answered money-handling RPC commands with an error beginning 'Safe mode:'"
  - "At first a signed network alert could trigger it; from December 2010 only the node's own checks for a suspicious chain could"
  - "Switched off by default in Bitcoin Core 0.16.0 (February 26, 2018) and removed in 0.17.0 (October 3, 2018)"
  - "Bitcoin Core still raises warnings, in getblockchaininfo and getnetworkinfo, and leaves the response to the operator"
sources:
  - { label: "Satoshi Nakamoto - Development of alert system (BitcoinTalk, August 22, 2010): alerts 'are broadcast through the network' and 'signed with a private key that only I have'; a node can put a warning on the status bar and 'Make the money handling methods of the json-rpc interface return an error'; 'the json-rpc safe mode stops automated websites from making any more trades until they're upgraded'", url: "https://bitcointalk.org/index.php?topic=898.0" }
  - { label: "Satoshi Nakamoto - Version 0.3.11 with upgrade alerts (BitcoinTalk, August 27, 2010): 'In response to an alert, your node may also go into safe mode', which disables six json-rpc commands (sendtoaddress, getbalance, getreceivedbyaddress, getreceivedbylabel, listreceivedbyaddress, listreceivedbylabel); the switch -disablesafemode re-enables them", url: "https://bitcointalk.org/index.php?topic=941.0" }
  - { label: "Satoshi Nakamoto - Added some DoS limits, removed safe mode (0.3.19) (BitcoinTalk, December 12, 2010): safe mode alerts were 'a temporary measure after the 0.3.9 overflow bug'; 'it's better just not to have it for the sake of appearances'; 'Safe mode can still be triggered by seeing a longer (greater total PoW) invalid block chain'", url: "https://bitcointalk.org/index.php?topic=2228.0" }
  - { label: "Bitcoin source, version 0.8.0 - src/main.cpp, GetWarnings: the RPC warning is set by a 'Longer invalid proof-of-work chain' (invalid work more than six blocks' worth above the best chain) and no longer by alerts, which set only the status bar; the message ends 'You may need to upgrade, or other nodes may need to upgrade.'", url: "https://github.com/bitcoin/bitcoin/blob/v0.8.0/src/main.cpp" }
  - { label: "BIP 50 - March 2013 Chain Fork Post-Mortem, by Gavin Andresen, section Safe mode: 'Perhaps trigger an alert if there is a long enough side chain detected, even if it is not the main chain. Pools could use this to automatically suspend payouts'; the -alertnotify option, added so that services can get timely notification of alerts", url: "https://github.com/bitcoin/bips/blob/master/bip-0050.mediawiki" }
  - { label: "Bitcoin Core 0.9.0 release notes, Validation: 'Detect any sufficiently long fork and add a warning'; 'Call the -alertnotify script when we see a long or invalid fork'", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.9.0.md" }
  - { label: "Bitcoin Core source, version 0.16.0 - src/validation.cpp: the fork warning is for 'a fork of at least 7 blocks with a tip within 72 blocks (+/- 12 hours if no one mines it) of ours', or an invalid chain with six blocks' more work than the best chain", url: "https://github.com/bitcoin/bitcoin/blob/v0.16.0/src/validation.cpp" }
  - { label: "Bitcoin Core source, version 0.16.0 - src/rpc/safemode.cpp: when a warning is set and safe mode is not disabled, the call fails with the error RPC_FORBIDDEN_BY_SAFE_MODE and the message 'Safe mode: ' followed by the warning", url: "https://github.com/bitcoin/bitcoin/blob/v0.16.0/src/rpc/safemode.cpp" }
  - { label: "Bitcoin Core source, version 0.16.0 - src/warnings.cpp: the two warnings that set off safe mode, 'The network does not appear to fully agree! Some miners appear to be experiencing issues.' and 'We do not appear to fully agree with our peers!'", url: "https://github.com/bitcoin/bitcoin/blob/v0.16.0/src/warnings.cpp" }
  - { label: "Bitcoin Core pull request #11008 - Enable disablesafemode by default, by Gregory Maxwell (opened August 8, 2017): 'Safemode is almost useless as is-- it only triggers in limited cases most of which aren't even concerning'", url: "https://github.com/bitcoin/bitcoin/pull/11008" }
  - { label: "Bitcoin Core pull request #11179 - Push down safe mode checks (opened August 28, 2017): the check is put in 'all 23' individual calls that safe mode covered", url: "https://github.com/bitcoin/bitcoin/pull/11179" }
  - { label: "Bitcoin Core pull request #10563 - Remove safe mode, by Andrew Chow (opened June 9, 2017): 'It only disables some RPC commands when large work forks are detected'; 'In the GUI, transactions will still be made as normal; only a warning is displayed'; if functionality is disabled 'it should be done consistently, which safe mode is not'", url: "https://github.com/bitcoin/bitcoin/pull/10563" }
  - { label: "Bitcoin Core pull request #13090 - Remove Safe mode (opened April 26, 2018): 'Safe mode was disabled by default and deprecated in 0.16, so probably should be removed for 0.17'", url: "https://github.com/bitcoin/bitcoin/pull/13090" }
  - { label: "Bitcoin Core 0.16.0 release notes (published February 26, 2018), Safe mode disabled by default: a feature 'that disables a subset of RPC calls - mostly related to the wallet and sending'; 'developers have come to regard these checks as not reliable enough to act on automatically'; the checks still cause warnings and launch the -alertnotify command", url: "https://bitcoincore.org/en/releases/0.16.0/" }
  - { label: "Bitcoin Core 0.17.0 release notes (published October 3, 2018), change log, pull request #13090: 'Remove Safe mode (achow101, laanwj)'", url: "https://bitcoincore.org/en/releases/0.17.0/" }
  - { label: "Bitcoin Core 0.12.1 release notes (published April 15, 2016): 'The p2p alert system is off by default'", url: "https://bitcoincore.org/en/releases/0.12.1/" }
  - { label: "Bitcoin Core 0.13.0 release notes (published August 23, 2016): 'The P2P alert system has been removed in PR #7692 and the alert P2P message is no longer supported'", url: "https://bitcoincore.org/en/releases/0.13.0/" }
  - { label: "bitcoin.org - Alert System Retirement (November 1, 2016, with later updates): the holders of the alert key 'can at any time send an alert which could affect the entire network'; the key 'cannot be taken away from those who have left'; the final alert was broadcast on January 19, 2017", url: "https://bitcoin.org/en/alert/2016-11-01-alert-retirement" }
  - { label: "Bitcoin Core 28.0 release notes (published October 2, 2024): the warnings field of getblockchaininfo, getmininginfo and getnetworkinfo 'now returns all the active node warnings as an array of strings, instead of a single warning'; -alertnotify is also raised 'when an invalid chain with a large amount of work has been detected'", url: "https://bitcoincore.org/en/releases/28.0/" }
  - { label: "Bitcoin Core source - src/validation.cpp (read December 21, 2026): the warning 'Found invalid chain more than 6 blocks longer than our best chain. This could be due to database corruption or consensus incompatibility with peers.' and the warning 'Unknown new rules activated'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp" }
  - { label: "Bitcoin Core pull request #19905 - Remove dead CheckForkWarningConditionsOnNewFork (opened September 7, 2020; listed in the 22.0 release notes): 'The function has several code and logic bugs, which prevent it from working at all'", url: "https://github.com/bitcoin/bitcoin/pull/19905" }
  - { label: "Bitcoin Core 22.0 release notes (published September 13, 2021), change log: '#19905 Remove dead CheckForkWarningConditionsOnNewFork'", url: "https://bitcoincore.org/en/releases/22.0/" }
  - { label: "Bitcoin Core source - src/rpc/protocol.h: the error code RPC_FORBIDDEN_BY_SAFE_MODE, -2, 'Server is in safe mode, and command is not allowed in safe mode', still in the list of RPC error codes (read December 21, 2026)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/rpc/protocol.h" }
  - { label: "Bitcoin Core source - src/init.cpp, help text of -alertnotify: 'Execute command when an alert is raised (%s in cmd is replaced by message)'", url: "https://github.com/bitcoin/bitcoin/blob/master/src/init.cpp" }
  - { label: "ChainQuery - getblockchaininfo, with Bitcoin Core's help text: the warnings field is a list of 'any network and blockchain warnings'", url: "https://chainquery.com/rpc/getblockchaininfo" }
  - { label: "ChainQuery - getchaintips, with Bitcoin Core's help text: 'Return information about all known tips in the block tree, including the main chain as well as orphaned branches'", url: "https://chainquery.com/rpc/getchaintips" }
  - { label: "LearnBitcoin - The Inflation Bug Postmortem (rabbit hole): 'August 15, 2010: someone created 184 billion BTC out of thin air'", url: "https://www.learnbitcoin.com/rabbit-hole/inflation-bug-postmortem" }
  - { label: "LearnBitcoin - The 2013 Chain Fork (rabbit hole): the split of March 11 and 12, 2013, whose post-mortem is BIP 50", url: "https://www.learnbitcoin.com/rabbit-hole/2013-chain-fork" }
relatedTerms:
  - bitcoin-client
  - bitcoin-core
  - bitcoin-knots
  - corrupted-chain-state
  - bitcoin-core-rpc
  - chain-split
  - fork-detection
  - inflation-bug
  - bip-50
liveWidget: ~
---

Safe mode was a feature of Bitcoin Core, and of the original Bitcoin software before it, that made a node refuse certain commands when it saw signs that something was wrong with the network. The commands it blocked were mostly the ones other programs use to send money or read balances. It was switched off by default in version 0.16.0, published on February 26, 2018, and removed in version 0.17.0 on October 3, 2018.

## Where it came from

Satoshi Nakamoto announced safe mode with version 0.3.11 on August 27, 2010, twelve days after [a bug let one transaction create 184 billion bitcoin](/rabbit-hole/inflation-bug-postmortem). The same release introduced the alert system: messages signed with a key that Satoshi held, broadcast through the network, and shown to people running an affected version.

An alert could also "make the money handling methods of the json-rpc interface return an error." A person would notice a warning on screen, but a website paying out automatically would not, so safe mode "stops automated websites from making any more trades until they're upgraded." The first version blocked six commands, among them [`sendtoaddress`](https://chainquery.com/rpc/sendtoaddress) and [`getbalance`](https://chainquery.com/rpc/getbalance). An operator who judged the alarm false could start the node with `-disablesafemode`.

Satoshi removed safe mode by alert in version 0.3.19, on December 12, 2010, calling it "a temporary measure after the 0.3.9 overflow bug" that was better gone "for the sake of appearances". From then on only the node's own observations could trigger safe mode.

## What set it off after 2010

- **A stronger chain the node rejects.** If the node saw a chain it considered invalid with about six blocks' more work than its own, it warned that it might be the one out of step: "You may need to upgrade, or other nodes may need to upgrade."
- **A large fork.** [BIP 50](/glossary/bip-50), the post-mortem of the [March 2013 chain fork](/rabbit-hole/2013-chain-fork), proposed under the heading "Safe mode" an alert "if there is a long enough side chain detected, even if it is not the main chain", so that mining pools could suspend payouts automatically. Version 0.9.0 added the check, for forks at least 7 blocks long with a tip within 72 blocks of the node's own.

While either warning stood, each blocked command returned an error that began "Safe mode: " followed by the warning. By 2017 the list had grown to 23 commands.

## Why it was removed

Gregory Maxwell, proposing in August 2017 to switch safe mode off by default, wrote that it "only triggers in limited cases most of which aren't even concerning." Andrew Chow, who wrote the change that removed it, pointed out that it was applied unevenly: RPC commands were blocked while the graphical wallet went on sending payments with only a warning on screen.

The 0.16.0 release notes gave the verdict: developers "have come to regard these checks as not reliable enough to act on automatically." That version left safe mode available to anyone who set `-disablesafemode=0`, and version 0.17.0 deleted it.

The alert system, which after 2010 could no longer trigger safe mode, had gone two years earlier. Its single key was a point of central control: the retirement notice on bitcoin.org says its holders "can at any time send an alert which could affect the entire network." Bitcoin Core 0.12.1 turned alerts off by default in April 2016, and 0.13.0 removed them that August.

## What Bitcoin Core does instead

It warns, and the person running the node decides what to do.

- The `warnings` field of [`getblockchaininfo`](https://chainquery.com/rpc/getblockchaininfo) and [`getnetworkinfo`](https://chainquery.com/rpc/getnetworkinfo) lists the node's active warnings. Since version 28.0 it shows all of them, not only the latest.
- The `-alertnotify` option runs a command of the operator's choosing when a warning is raised.
- [`getchaintips`](https://chainquery.com/rpc/getchaintips) lists every chain tip the node knows of, side branches included.

In the source code as it stood on December 21, 2026, two things raise a chain warning. One is the old invalid-chain check, now worded as an invalid chain "more than 6 blocks longer than our best chain". The other is the activation of new rules the node does not recognize. The detector for long valid forks was taken out in version 22.0, after a developer showed that it had "several code and logic bugs, which prevent it from working at all."

## Questions people ask

### What was safe mode in Bitcoin Core?

It was an automatic lock on certain RPC commands, mostly wallet commands for sending money and reading balances. It closed when the node saw signs of a network problem, and any program that called those commands got an error back.

### Why was safe mode removed?

The developers came to regard its triggers as too unreliable to act on without a person deciding. Version 0.16.0 switched it off by default and version 0.17.0 removed it.

### What did a "Safe mode:" error mean?

It meant the node had refused the command because safe mode was active. The text after the colon was the warning that set it off, for example that the network did not appear to fully agree. No version since 0.17.0 produces the error, though its code number, -2, is still listed in Bitcoin Core's source.

### Does Bitcoin Core still warn about forks?

Yes, but narrowly. It raises a warning when it sees an invalid chain with much more work than its own, which the warning itself says could mean a damaged database or a disagreement with other nodes over the rules. It no longer looks for long valid side chains, and it never blocks commands in response.

[The 2013 Chain Fork](/rabbit-hole/2013-chain-fork) follows the split that led to the fork check, and the [chain split](/glossary/chain-split) entry explains why confirmations mean little while one is unresolved.
