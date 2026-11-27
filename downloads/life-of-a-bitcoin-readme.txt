The Life of a Bitcoin: what is in these files

They go with the LearnBitcoin chapter "The Life of a Bitcoin",
https://www.learnbitcoin.com/rabbit-hole/life-of-a-bitcoin

The files follow three block rewards forward from the block that paid them:
block 9 (January 9, 2009), whose 50 BTC made the first payment between two
people; block 59,964 (June 8, 2010), one of two rewards won by the wallet of
the 2010 Bitcoin Faucet; and block 3,654 (February 9, 2009), which was not
spent until May 20, 2020. Everything was read from the Bitcoin Core node
powering ChainQuery in November 2026. Amounts are in bitcoin (BTC). Times
are UTC, and for a transaction they are the time stamped on its block.

A transaction destroys the outputs it spends and makes new ones. The chain
does not say which new output holds which old coin. Each file applies a rule
that does. The rules, exactly:

  biggest output       At every transaction, move to the output with the
                       largest value. A tie goes to the lower output number.

  first in first out   Line the satoshis of a transaction's inputs up in
                       input order (all of input 0, then input 1, and so
                       on). Fill the outputs in output order. What is left
                       over is the fee. One satoshi is followed: the first
                       satoshi of the reward. A satoshi is a hundred
                       millionth of a bitcoin.

  by share             Every output of a transaction takes a share of the
                       followed coin equal to its share of the transaction's
                       inputs, and the fee takes its share too. A share
                       smaller than 0.001 BTC is counted as a speck and not
                       followed further.

life-of-a-bitcoin-paths.csv    1,021 rows: the reward as mined (hop 0) at the
                               head of each of the six paths, then 1,015 steps

  reward_block         9, 59964 or 3654: the block whose reward is followed
  rule                 biggest output, or first in first out
  hop                  0 is the reward as mined; 1 is the first transaction
                       that spends it, and so on
  block, time_utc      the block the transaction is in, and its time stamp
  txid                 the transaction
  inputs, outputs      how many of each it has
  inputs_total_btc     the sum of the outputs it spends
  fee_btc              what it left for the miner
  arrived_at_input     which of its inputs (counted from 0) spends the
                       output the path stood on
  output_followed      which of its outputs (counted from 0) the rule moves
                       to
  output_btc           that output's amount
  output_type          p2pk (paid to a public key, no address), p2pkh (an
                       address that begins with 1), p2sh (begins with 3),
                       p2wpkh or p2wsh (begins with bc1q), p2tr (begins
                       with bc1p)
  satoshi_position_in_output
                       first in first out only: how many satoshis of the
                       output come before the one followed. 0 means it is
                       the output's first satoshi.
  state                "the reward as mined" on a path's first row (hop 0),
                       "spent by the next row", or, on a path's last row,
                       "unspent at block 977854"

  To check a row: open its transaction in any block explorer. The input
  numbered arrived_at_input spends the output named on the row above. An
  output can be spent only once, so the row is then the one next step.

life-of-a-bitcoin-cloud-by-year.csv    the block 9 reward by share; one row
                                       for the end of each year, 2009 to 2025,
                                       and one for block 977,859

  pieces_of_0.001_btc_or_more
                       outputs in existence at that moment that hold at
                       least 0.001 BTC of the reward
  of_them_spent_later, of_them_unspent_today
                       the same pieces, divided by what became of them
  btc_in_those_pieces, largest_piece_btc, pieces_of_1_btc_or_more
                       how much of the reward they hold, and how it is
                       spread
  specks_under_0.001_btc, btc_in_specks
                       shares that fell under the floor up to that moment,
                       and their sum
  btc_paid_to_miners_as_fees
                       the reward's share of the fees paid up to that moment
  transactions_followed_so_far
                       53,424 by the end

life-of-a-bitcoin-resting.csv    the 129 outputs that held at least 0.001 BTC
                                 of the block 9 reward, by share, at block
                                 977,859; largest share first

  txid, output         the output
  btc_of_the_block_9_reward_in_it
                       its share of the reward
  output_btc           the output's own amount
  output_type          as above
  created_in_block, created_utc
                       when the output was made

What the files do not hold: an address, or a word about whose any output
is. The chain does not say, and neither do we. They also do not hold the
53,424 transactions of the by-share count, or its 87,889 specks.

A path is a reading of the chain under one rule. Another rule gives another
path, which is the point of the chapter.
