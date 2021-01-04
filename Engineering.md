## Questions

1. `eth2.0-deposit` - is network name significant in `deposit.json` for eth2.0 clients?
2. `eth2.0-deposit` CLI compatibility with `nimbus`
3. Can `prysm` client validator decode Parity header? `prysm` <-> `l14` testnet communication about deposit contract state
4. Can `eth2.0` testnet (`multinet`) work with both `genesis.ssz` and `deposit contract` validators list?

## Links

https://github.com/ethereum/eth2.0-deposit-cli/

https://github.com/ethereum/eth2.0-specs

## Answers

2. `deposit.json` or `deposit_data.json` is not compatible with `nimbus` client. Code for converting to `nimbus`:

```
# redo assigments on all 96 to convert it into nimbus deposits.json

$GO_PATH/bin/eth2-val-tools deposit-data \
--source-min=0 \
--source-max=$VALIDATOR_OFFSET \
--amount="$DEPOSIT_AMOUNT" \
--fork-version="$FORK_VERSION" \
--withdrawals-mnemonic="$WITHDRAWALS_MNEMONIC" \
--validators-mnemonic="$VALIDATORS_MNEMONIC" > /root/multinet/repo/deposits/assignments.json 2>&1

cat /root/multinet/repo/deposits/assignments.json \
| jq -s '.' \
| jq 'map({pubkey:.pubkey, signature:.signature,withdrawal_credentials:.withdrawal_credentials,amount:.value})' \
> /root/multinet/repo/deposits/deposits.json

echo "Deposits done."
```