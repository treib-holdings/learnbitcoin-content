---
title: "Satoshi (Unit)"
searchTitle: "How Many Satoshis Are in a Bitcoin? 100 Million Sats"
searchDescription: "One bitcoin is 100,000,000 satoshis, the smallest unit the protocol records. Where the unit comes from, how to convert, and what a millisatoshi is."
slug: satoshi-unit
draft: false
updated: "2026-12-20"
shortDefinition: "The smallest unit of bitcoin. One bitcoin is 100,000,000 satoshis (sats), so 1 sat is 0.00000001 BTC."
keyTakeaways:
  - "1 BTC = 100,000,000 sats; 1 sat = 0.00000001 BTC"
  - "Bitcoin's software counts every amount as a whole number of sats; BTC is a display format"
  - "No on-chain amount can be smaller than 1 sat"
  - "Lightning counts in millisatoshis, a thousandth of a sat, but settles on-chain in whole sats"
sources:
  - { label: "Bitcoin Units rabbit hole", url: "https://www.learnbitcoin.com/rabbit-hole/bitcoin-units" }
  - { label: "Bitcoin Core - src/consensus/amount.h (CAmount is a 64-bit integer, an 'Amount in satoshis'; COIN = 100,000,000, 'The amount of satoshis in one BTC'; MAX_MONEY = 21,000,000 * COIN is a sanity check, not the total money supply)", url: "https://github.com/bitcoin/bitcoin/blob/master/src/consensus/amount.h" }
  - { label: "original-bitcoin - a historical copy of Satoshi Nakamoto's original source code, src/main.h (static const int64 COIN = 100000000)", url: "https://github.com/trottier/original-bitcoin/blob/master/src/main.h" }
  - { label: "BitcoinTalk - Terminology for Fractional Bitcoins (December 30, 2010 onward, print view): members suggest 'satoshi' for a small fraction; on December 31, 2010 kiba asks 'Ok, we will have 0.00000001 BTC a satoshi?'", url: "https://bitcointalk.org/index.php?action=printpage;topic=2536.0" }
  - { label: "BIP 176 - Bits Denomination (1 bit = 100 satoshis)", url: "https://github.com/bitcoin/bips/blob/master/bip-0176.mediawiki" }
  - { label: "BOLT 11 - Invoice Protocol for Lightning Payments (sub-millisatoshi amounts cannot be transferred, since HTLCs are denominated in millisatoshis)", url: "https://github.com/lightning/bolts/blob/master/11-payment-encoding.md" }
  - { label: "BOLT 7 - P2P Node and Channel Discovery (fee_base_msat is the base fee in millisatoshi)", url: "https://github.com/lightning/bolts/blob/master/07-routing-gossip.md" }
  - { label: "BOLT 3 - Bitcoin Transaction and Script Formats (the amounts for each output must be rounded down to whole satoshis)", url: "https://github.com/lightning/bolts/blob/master/03-transactions.md" }
  - { label: "Bitcoin Core 32.1 - src/rpc/fees.cpp (estimatesmartfee reports its fee rate in BTC/kvB)", url: "https://github.com/bitcoin/bitcoin/blob/v32.1/src/rpc/fees.cpp" }
relatedTerms:
  - bitcoin-pizza-day
  - satoshi-nakamoto
  - transaction
  - bip-176-bits-denomination
  - lightning-network
  - transaction-fee
liveWidget: ~
---

There are 100,000,000 satoshis in one bitcoin. A satoshi, or sat, is the smallest amount of bitcoin there is: 0.00000001 BTC, a hundred-millionth of a coin. It is named after [Satoshi Nakamoto](/glossary/satoshi-nakamoto), the pseudonymous creator of Bitcoin.

## Where the eight decimal places live

Bitcoin's software has no decimal point inside it. Every amount in every transaction is stored as a whole number of satoshis, and "BTC" is only how a wallet chooses to show that number. In Bitcoin Core, the reference software, the file `src/consensus/amount.h` defines an amount as a 64-bit integer with the comment "Amount in satoshis", and sets one constant:

```
/** The amount of satoshis in one BTC. */
inline constexpr CAmount COIN{100'000'000};
```

That one line is where the eight decimal places come from. A wallet that shows 0.5 BTC is holding the integer 50,000,000 and dividing by `COIN` for display. Because amounts are whole numbers, there is nothing on-chain smaller than 1 sat. The same constant, written `COIN = 100000000`, appears in a preserved copy of Satoshi Nakamoto's original source code.

The same file sets `MAX_MONEY` to 21,000,000 times `COIN`, so no single amount may be larger than 21 million BTC. Its comment says plainly that this is a sanity check, not the total money supply, which is less than 21 million.

## How the unit got its name

Nakamoto's code named the whole coin `COIN` and a hundredth of it `CENT`. The name for the smallest unit grew out of the forum. In a BitcoinTalk thread titled "Terminology for Fractional Bitcoins", started on December 30, 2010, one member, taking up an idea from another thread, suggested calling a small fraction such as 0.0001 bitcoin a "Satoshi" to honor the founder, and on December 31, 2010 another asked, "Ok, we will have 0.00000001 BTC a satoshi?" That smallest fraction is the one the name ended up on.

## Sats in everyday use

Sats are handy for amounts where BTC would need a row of zeros. "2,100 sats" is easier to read and say than "0.000021 BTC", and the two are the same amount. Fee rates are usually quoted in sats per virtual byte (sat/vB), the size unit fees are charged by. Bitcoin Core's own fee estimate, the [`estimatesmartfee`](https://chainquery.com/rpc/estimatesmartfee) command, still reports in BTC per 1,000 virtual bytes, so check the unit before copying a number from one tool to another.

Between the sat and the whole coin sit the in-between names: the bit or micro-bitcoin (100 sats, from BIP 176), the millibitcoin (100,000 sats) and a few more that are rarely used. The [Bitcoin Units rabbit hole](/rabbit-hole/bitcoin-units) walks through each one.

| Sats | BTC | Other name |
|---|---|---|
| 1 | 0.00000001 | satoshi |
| 100 | 0.000001 | bit, µBTC |
| 1,000 | 0.00001 | |
| 10,000 | 0.0001 | |
| 100,000 | 0.001 | mBTC |
| 1,000,000 | 0.01 | |
| 10,000,000 | 0.1 | |
| 100,000,000 | 1 | bitcoin |

## Millisatoshis on Lightning

The [Lightning Network](/glossary/lightning-network) counts in millisatoshis (msat), each a thousandth of a sat. Lightning payments are denominated in msat, and a routing node's base fee is set in msat too, which lets very small fees be charged. Those fractions exist only inside Lightning's own bookkeeping. When a channel's balances are written back to the blockchain, the Lightning specification says each amount must be rounded down to whole satoshis, because a Bitcoin transaction cannot hold less.

## Questions people ask

### How many satoshis are in one bitcoin?

One bitcoin is exactly 100,000,000 satoshis. Bitcoin Core writes this as a constant, `COIN`, set to 100,000,000. So 1 sat is 0.00000001 BTC, and 1,000 sats is 0.00001 BTC.

### What is the smallest unit of bitcoin?

The satoshi, 0.00000001 BTC. Bitcoin's software stores every amount as a whole number of satoshis, so no transaction can send a fraction of one. Lightning tracks thousandths of a sat (millisatoshis) inside its channels, but rounds down to whole sats whenever money settles on the blockchain.

### How many decimal places does bitcoin have?

Eight. A bitcoin amount can go down to the eighth decimal place, 0.00000001 BTC, which is one satoshi. The eight places are not a display setting: they come from the software counting in satoshis and treating 100,000,000 of them as one coin.

### How do I convert sats to BTC?

Divide the number of sats by 100,000,000, which moves the decimal point eight places to the left. 50,000 sats is 0.0005 BTC. To go the other way, multiply BTC by 100,000,000: 0.025 BTC is 2,500,000 sats.

The [Bitcoin Units rabbit hole](/rabbit-hole/bitcoin-units) has the full scale of units and a converter you can type into.
