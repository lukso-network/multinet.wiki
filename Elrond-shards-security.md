# Secure Proof of Stake
Elrond in addition to stake-based consensus provides it's own way of proposing blocks.

At the beginning of every round *validator* with numerically smallest combination of public key hash and **randomness source**
becomes the **consensus leader** (block proposer).

Then, consensus leader can sign current block and signature becomes randomness source for the next round.

Block proposer broadcast new block to all validators, after successful validation nodes return signatures to be aggregated.
Valid block is broadcasted, hash, signature, inclusion proof and shard number are sent to the metachain.

![](https://gblobscdn.gitbook.com/assets%2F-LhHlNldCYgbyqXEGXUS%2F-LiMxIign95mclxNqYGx%2F-LiMxWSVhwOjpz3wB71V%2Fspos.gif?alt=media)