Who pays the miners: what is in these files

They go with the LearnBitcoin rabbit hole "Who Pays the Miners?",
https://www.learnbitcoin.com/rabbit-hole/who-pays-the-miners

Everything was read on December 15, 2026 from the Bitcoin Core node powering
ChainQuery, through its index, for blocks 0 to 980,309 (time stamp 2026-12-15
18:17:05 UTC). Amounts in BTC unless a column says sats (1 BTC = 100,000,000
sats). Years and days follow each block's own time stamp, in UTC.

What we call fees

  What a block's miner claimed in the block's first transaction, less the new
  coins the rules allowed at that height. Where a miner left fees unclaimed,
  they are not in the figures. In three blocks the miner claimed less than the
  new coins allowed: 124,724 (1 sat less), 501,726 (12.5 BTC less) and 526,591
  (6.25 BTC less). They are in the totals as they stand.

miner-pay-by-year.csv and miner-pay-by-day.csv

  blocks                            blocks with that time stamp
  transactions                      without each block's first transaction
  fees_btc, new_coins_btc           totals
  fee_share_percent                 fees / (fees + new coins)
  median_fees_per_block_btc         the middle block
  mean_fees_per_block_btc           the average block
  mean_fee_per_transaction_sats     fees / transactions (empty with none)
  blocks_full_percent               average block weight, 100 = 4,000,000 units
  blocks_with_fees_above_new_coins  how many

  2026 runs to block 980,309. Before August 2017 the limit on a block was
  stated differently, so "full" is only a rough guide for those years. The
  average for 2009 is meaningless: there were 219 transactions all year.

miner-pay-fees-above-new-coins.csv

  The 351 blocks in which fees were larger than the new coins.

miner-pay-who-pays.csv and miner-pay-by-kind.csv

  From every transaction in the blocks read. blocks_read says how many: all
  blocks of 2026, 930,341 to 980,309, and one in fifty for earlier years,
  starting at 391,150. The median is the middle fee of all
  transactions read in that year.

  without_token_or_note_percent is the share of "plain" transactions: the last
  three kinds below. median_fee_without_token_or_note_sats is their middle fee.

  Sampled blocks were read in runs of 50, and a run counts for the year that
  most of it falls in. So at the turn of a year the edge can be off by about
  nine days, which is why these two files are for shares and not for totals.

  Kinds, each transaction counted once, first match wins:
    Runes tokens     an output script that begins with 6a5d (OP_RETURN OP_13)
    inscriptions     a witness that holds 0063036f7264 (an "ord" envelope)
    other data notes an output script that begins with 6a (OP_RETURN)
    payouts          20 or more outputs
    consolidations   10 or more inputs and 1 or 2 outputs
    everything else  the rest

  A kind describes the shape of a transaction. It doesn't say who sent it.
  The Runes rules began at block 840,000 (April 20, 2024).

How to make them again

  For each height read the block's time, transaction count and weight, and the
  outputs of its first transaction. New coins are 50 BTC halved every 210,000
  blocks, rounded down to a whole sat. For the last two files read every
  transaction of the blocks read with its fee, weight, inputs and outputs.
  As a check, the fees of each sampled block, added up one transaction at a
  time, should equal what its miner claimed above the new coins.
  It does in every block we read but two: the miner of block 534,500 left 78
  sats of fees unclaimed, and the miner of block 956,984 left 342,000.

Licence: CC BY-SA 4.0, LearnBitcoin.com
