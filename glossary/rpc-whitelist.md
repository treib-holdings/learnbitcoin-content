---
title: "RPC Whitelist"
searchTitle: "What Is rpcwhitelist? Limiting RPC Commands in Bitcoin Core"
searchDescription: "rpcwhitelist limits which commands each RPC user of a Bitcoin Core node may run. How to set it, how it differs from rpcallowip, and what it cannot protect."
slug: rpc-whitelist
draft: false
updated: "2026-12-21"
shortDefinition: "A Bitcoin Core setting, rpcwhitelist, that limits which RPC commands each user of a node may run. A separate setting, rpcallowip, limits who may connect."
keyTakeaways:
  - "rpcwhitelist names the RPC commands one user may call; the node refuses that user every other command"
  - "Once any whitelist is set, users without a list can call nothing, unless rpcwhitelistdefault=0"
  - "rpcallowip is a different control: it decides which computers may connect to the RPC port at all"
  - "Added in Bitcoin Core 0.20.0 (June 2020); the documentation says not to rely on it as a robust boundary between users"
sources:
  - { label: "Bitcoin Core documentation - doc/JSON-RPC-interface.md, section Security (read December 21, 2026): the RPC interface lets other programs control Bitcoin Core, 'including the ability to spend funds from your wallets'; by default it 'can only be accessed by a client running on the same computer'; a client with valid credentials 'should be treated as having significant control over both the Bitcoin Core node and the filesystem resources'; -rpcwhitelist and -rpcwhitelistdefault 'should not be considered robust security boundaries'; 'Do not enable RPC connections over the public Internet'; remote access only over secure private networks, a VPN, or port forwarding with SSH or stunnel", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/JSON-RPC-interface.md" }
  - { label: "Bitcoin Core source - src/init.cpp, the help text of the options: -rpcwhitelist ('Set a whitelist to filter incoming RPC calls for a specific user', in the format USERNAME:rpc 1,rpc 2; several lists for one user 'are set-intersected'), -rpcwhitelistdefault, -rpcauth ('Username and HMAC-SHA-256 hashed password'), -rpcallowip ('Allow JSON-RPC connections from specified source'), -rpcbind ('Do not expose the RPC server to untrusted networks such as the public internet!'; ignored unless -rpcallowip is also passed) and -whitelist ('Add permission flags to the peers using the given IP address')", url: "https://github.com/bitcoin/bitcoin/blob/master/src/init.cpp" }
  - { label: "Bitcoin Core source - src/httprpc.cpp: the whitelist check (a user with no list is refused everything when the default is on; a refusal is logged as 'RPC User %s not allowed to call method %s'), and the default, which is on as soon as any -rpcwhitelist is set", url: "https://github.com/bitcoin/bitcoin/blob/master/src/httprpc.cpp" }
  - { label: "Bitcoin Core source - src/httpserver.cpp: 'To prevent misconfiguration and accidental exposure of the RPC interface, require -rpcallowip and -rpcbind to both be specified together'; if either is missing the server binds to localhost", url: "https://github.com/bitcoin/bitcoin/blob/master/src/httpserver.cpp" }
  - { label: "Bitcoin Core 0.20.0 release notes (published June 3, 2020), New settings: 'New rpcwhitelist and rpcwhitelistdefault configuration parameters allow giving certain RPC users permissions to only some RPC calls'", url: "https://bitcoincore.org/en/releases/0.20.0/" }
  - { label: "Bitcoin Core pull request #12763 - Add RPC Whitelist Feature from #12248, by Jeremy Rubin (opened March 23, 2018, merged December 13, 2019): 'RPC Whitelists help enforce application policies for services being built on top of Bitcoin Core'; the worked example with rpcwhitelistdefault=0; spelling errors 'fail towards the RPC call being blocked, which is safer'; the lists are cached on startup", url: "https://github.com/bitcoin/bitcoin/pull/12763" }
  - { label: "Bitcoin Core documentation - doc/init.md: with no rpcpassword set the node 'will use a special cookie file for authentication', generated with random content when the daemon starts; the rpcauth setting in bitcoin.conf overrides that default", url: "https://github.com/bitcoin/bitcoin/blob/master/doc/init.md" }
  - { label: "LearnBitcoin - Run Your Own Node (rabbit hole), section on connecting a wallet: RPC is Bitcoin Core's control channel, 'through which other programs give it commands', and it answers only programs on the same computer", url: "https://www.learnbitcoin.com/rabbit-hole/run-your-own-node" }
relatedTerms:
  - exchange-api-key
  - bitcoin-core-rpc
  - bitcoin-core
  - json-rpc-over-tor
  - node-operator
liveWidget: ~
---

An RPC whitelist is a list of the commands that one user of a Bitcoin Core node's control interface is allowed to run. It is set with the `rpcwhitelist` option, which arrived in version 0.20.0 in June 2020. A program that logs in as that user can call the commands on its list and no others. A separate option, `rpcallowip`, decides which computers may connect in the first place.

## Why limit a login

Other programs control a Bitcoin Core node through its [RPC interface](/glossary/bitcoin-core-rpc): a wallet, for instance, or a block explorer. Unless a whitelist says otherwise, every login can call every command, and by the documentation's own account that includes spending from the node's wallets and reading private data.

Most programs need only a few commands. Jeremy Rubin, who proposed the feature in 2018, gave this example: "your Lightning Node maybe shouldn't be adding new peers". The release notes for 0.20.0 describe the new options as "giving certain RPC users permissions to only some RPC calls."

## How it is set

Named users are created with `rpcauth` lines, which store a salted hash of each password. (Without them, Bitcoin Core uses a random login that it writes to a cookie file each time it starts.) An `rpcwhitelist` line gives one user's name, a colon, and the commands that user may call. Both go in the configuration file, `bitcoin.conf`:

```
rpcauth=explorer:<salt>$<hash>
rpcauth=backup:<salt>$<hash>
rpcwhitelist=explorer:getblockchaininfo,getblock,getrawtransaction
```

With these lines the user `explorer` can call [`getblockchaininfo`](https://chainquery.com/rpc/getblockchaininfo), [`getblock`](https://chainquery.com/rpc/getblock) and [`getrawtransaction`](https://chainquery.com/rpc/getrawtransaction). If it asks for anything else, [`stop`](https://chainquery.com/rpc/stop) for instance, the node refuses and writes a warning to its log. The lists are read when the node starts, so a change needs a restart.

A few details of the rules are easy to get wrong.

- **Users with no list.** As soon as one whitelist exists, every user without a list can call nothing. In the example, `backup` is locked out. Adding `rpcwhitelistdefault=0` reverses that: users without a list keep full access, and only the listed users are limited.
- **Two lists for one user.** The help text says they are "set-intersected": only commands on both lists are allowed.
- **Spelling.** A misspelled command name raises no error and simply never matches. Rubin's notes say spelling errors "fail towards the RPC call being blocked, which is safer."

## rpcwhitelist and rpcallowip

| Option | What it limits | With nothing set |
|---|---|---|
| `rpcwhitelist` | Which commands a named user may call | Every user may call every command |
| `rpcallowip` | Which computers may connect to the RPC port, by IP | Only programs on the same computer |

`rpcallowip` works together with `rpcbind`, which sets where the node listens for RPC connections. If either is missing, Bitcoin Core ignores the other and listens only to its own machine. A comment in the source code gives the reason: "To prevent misconfiguration and accidental exposure of the RPC interface".

A third option with a similar name, `whitelist`, has nothing to do with RPC. It gives extra permissions to other Bitcoin nodes that connect from chosen IPs.

## What it does not protect

Bitcoin Core's documentation is blunt about the limits. Any program with a valid login, it says, "should be treated as having significant control over both the Bitcoin Core node and the filesystem resources" that the node's process can reach. The whitelist options are not a robust boundary between users, it adds, because someone allowed certain commands "may still be able to exploit functionality in unexpected ways." For sensitive work it points to isolation by the operating system: containers, virtual machines, or separate user accounts.

A whitelist also changes nothing about who can reach the port. [JSON-RPC over Tor](/glossary/json-rpc-over-tor) looks at one way people reach a node from elsewhere, and at what the documentation says about it.

## Questions people ask

### What is rpcwhitelist in Bitcoin Core?

It is a configuration option that limits one RPC user to a named list of commands. The node refuses that user every other command. It was added in version 0.20.0, published on June 3, 2020.

### How do I restrict which RPC commands a user can run?

Give the program its own user with an `rpcauth` line, add `rpcwhitelist=<user>:<command>,<command>` to `bitcoin.conf`, and restart the node. Every user without a list is then locked out too, unless you also set `rpcwhitelistdefault=0`.

### What is the difference between rpcwhitelist and rpcallowip?

`rpcwhitelist` limits what a logged-in user may do. `rpcallowip` limits which computers may connect at all, before anyone logs in. By default Bitcoin Core accepts RPC connections only from the computer it runs on.

### Is it safe to expose Bitcoin Core's RPC port to the internet?

No. The help text for `rpcbind` says: "Do not expose the RPC server to untrusted networks such as the public internet!" The login travels unencrypted, and the documentation says the interface has not been hardened against traffic from strangers. It allows remote access only over a private network or a connection secured some other way, such as a VPN or an SSH tunnel.

[Run Your Own Node](/rabbit-hole/run-your-own-node) shows where RPC fits in a home node and how a wallet connects to it.
