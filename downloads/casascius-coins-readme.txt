Casascius coins: what is in these files

They go with the LearnBitcoin rabbit hole "Casascius: A Bitcoin You Can Hold",
https://www.learnbitcoin.com/rabbit-hole/casascius-physical-bitcoins

Casascius coins and bars are metal pieces sold from 2011 to 2013, each with
the private key to one Bitcoin address sealed under a hologram. The files
follow every such address on the chain. Everything was read on December 12,
2026 from the Bitcoin Core node powering ChainQuery, while the chain stood
at block 979,882 (hash 00000000000000000000610743f113d3e451b382a26b7e640154
cbded518ea46, time stamp 2026-12-12 23:08:18 UTC). Amounts are in bitcoin
(BTC). Times are UTC, and for a transaction they are the time stamped on
its block.

Where the addresses come from

  The maker's own list, "fulllist.txt", a signed text file of 61,560
  addresses published on casascius.com. We used the copy the Internet
  Archive saved on September 15, 2013:
  https://web.archive.org/web/20130915211225/https://www.casascius.com/fulllist.txt
  Its SHA-256 is 06fd9465acf5e70053f964efc461c9140599f6b1c6722b46b22fab34a1
  80d4b6, and the copy saved on July 11, 2026 is the same file. The file
  carries a PGP signature made on July 28, 2013. It checks (GnuPG: "Good
  signature") against the key in pgp.txt on the same site, as the Internet
  Archive saved it on August 14, 2025 (key id 5A2EE8F1F1175A23). That the key
  is the maker's rests on its being served from the maker's site.

  The notes at the head of that file divide it into sections, in order:
    addresses 1 to 11,000        series 1 (the first holograms)
    the next 1,000               series 2, the first run
    the next 17,000              series 2, addresses with chosen prefixes
    the next 9,900 (prefix 12)   2013 coins of 0.5 BTC
    the next 9,900 (prefix 13)   2013 coins of 1 BTC
    the next 12,760 (prefix 1Ag) 2013 fine silver coins

Where the denominations come from

  The fans' tracker, the Casascius Bitcoin Analyzer by Uberbills,
  https://casascius.uberbills.com/ . Its twenty list pages (ten kinds of
  piece, each as "active" and "opened") were fetched on December 12, 2026 at
  23:01 UTC. They hold 27,834 addresses, every one of them in the maker's
  list. The tracker's status agreed with the node for all but two, both
  first spent from that evening, after the tracker's last update. The kinds
  are the tracker's and seem to follow the amount at an address: four of its
  bars of 100 BTC sit on addresses the maker's list gives to 1 BTC coins.

What was read from the node

  For each of the 61,560 addresses, from an Esplora (electrs) index beside
  the node: /address/<address> and every page of /address/<address>/txs/chain.
  From those, every confirmed payment into the address and every confirmed
  spend from it, each with its block. The sums were held against the
  index's own totals for the address, and they agreed for every address.
  No address had an unconfirmed transaction waiting.

  28,148 of the 61,560 addresses have ever been paid into. 27,834 of those
  are on the tracker's lists, with a kind and a face value, and they are
  what the counts cover. The other 314 are not on its lists. 114 of them
  first received 0.001 BTC. 114 others first received a round face amount
  in a transaction that also loaded listed pieces (90 of them in 2015 and
  2016), so they look like loaded pieces the lists never picked up.

The rules, exactly

  first paid        the earliest confirmed transaction that pays the address.
                    Where a block holds several, the one that stands first
                    in the block. A piece counts as loaded from this
                    payment even where it was a token amount: 21 listed
                    pieces first received less than their face value.
  spent from        at least one confirmed transaction spends an output of
                    the address. The earliest is the "first spend" (where
                    a block holds several, the one that stands first in
                    the block), and we take its block's time stamp as the
                    day the piece was opened.
  never spent from  no confirmed transaction spends from the address. This
                    is what the page calls sealed. The chain cannot show a
                    hologram: a piece could have been peeled and its bitcoin
                    left where it was.
  face value        the denomination the tracker gives the piece
  balance           everything ever paid in, less everything ever spent

casascius-coins-addresses.csv    28,148 rows, one per address ever paid into

  address              the address
  piece                the tracker's kind (0.1 BTC coin ... 1,000 BTC bar),
                       or "not on the tracker lists" for the 314
  face_btc             the face value; empty for the 314
  makers_list_section  the section of the maker's list the address is in
  first_paid_utc       time stamp of the block of its first payment
  first_paid_block     that block's height
  payments_in          how many confirmed transactions have paid it
  received_btc         the total they paid
  first_spent_utc      time stamp of the block of its first spend, if any
  first_spent_block    that block's height
  first_spend_txid     the transaction
  balance_btc          what the address holds at block 979,882
  state                "never spent from" or "spent from"

casascius-coins-by-month.csv     184 rows, September 2011 to December 2026
                                 (the 27,834 pieces with a face value)

  month                         the month, UTC
  first_loaded                  pieces first paid in that month
  first_loaded_face_btc         their face value
  first_spent_from              pieces first spent from in that month
  first_spent_from_face_btc     their face value
  never_spent_from_at_month_end pieces paid into by then and not yet spent
                                from. December 2026 runs to block 979,882.

casascius-coins-by-denomination.csv   ten rows and a total

  piece, face_btc               the kind of piece and its face value
  listed                        pieces of that kind ever paid into
  never_spent_from, spent_from  how many of each
  never_spent_from_percent      the first as a share of listed
  never_spent_from_face_btc     face value of those never spent from
  never_spent_from_balance_btc  what their addresses hold. More than the
                                face value where later payments arrived.

casascius-coins-days-2026.csv    103 rows, September 1 to December 12, 2026

  day_utc                the day
  first_spent_from       pieces first spent from on that day
  face_btc               their face value
  spending_transactions  how many separate transactions did the spending

To make the files again

  1. Take the 61,560 addresses from the maker's file.
  2. For each, read every confirmed transaction from a node with an address
     index (Esplora, electrs or similar). Note the tip before and after and
     keep only what is at or below the first.
  3. Apply the rules above. Take denominations from the tracker's lists.
  A later block gives later numbers: pieces are still being opened.

The files name addresses and transactions. They name no owners, because
the chain does not.
