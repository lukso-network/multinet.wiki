`deposit.json` or `deposit_data.json` is not compatible with `nimbus` client. Code for converting to `nimbus`:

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

Prysm is a special case, they are centric around the Ethdo wallet system. Instead of using the EIP 2335 key files directly, like all the other clients.

In the output directory, a `prysm` dir is placed, with the following contents:

- `keymanager_opts.json`: JSON file describing accounts and their passphrases. And the "Location" part can be configured with `--key-man-loc`,
 which will point to some "wallets" directory: where the actual wallets can be found.
  - Prysm requires Account names listed in the JSON to be prefixied with the wallet name, separated by a `/`. Like `Assigned/foobarvalidator`.
  - Ethdo wallets are in the same big store, and only one directory in this store per wallet. The directory must be named as UUID, and in the directory there must be a file with the same UUID name to describe the wallet.
  - Ethdo key files in the wallet must also be named as a UUID, so that they can be parsed in the `.Accounts()` call
- `wallets`: a directory which is an Ethdo store with a single non-deterministic wallet in it, covering all keys.
  - The wallet name is called `Assigned`, and the keys are `Assigned/val_<pubkey here>` (excluding `<` and `>`) The pubkey is hex encoded, without `0x`.
  - The wallet also contains an `index` file and all other ethdo-specific things

Example `deposit_data.json` file content:

```
[
    {
        "amount": 32000000000,
        "deposit_cli_version": "1.1.0",
        "deposit_data_root": "43bf27e6ef0a988915ad844d54d79638d40dc3ff7d0b324a8358930ba468da4c",
        "deposit_message_root": "f2230f353bb8b909629a59a8492484b9552c90c6349fbaeaa28b67b416045365",
        "eth2_network_name": "mainnet",
        "fork_version": "00000000",
        "pubkey": "80e4d51dd577f8d21abb919c1207ef46b53075217a67b45f027574a28d0a819f7cf84abdf2df884c43b2c719b9d128bc",
        "signature": "a31af33d25ef778372f5692da2c203a2d33427c49657abf8e4fddbc9a4e9ecf0d0bfb79c0609c87bc552627857fb4b6803f4b31d4bfbea0d1167b4ccae71f5211a7b00a414bc7e6151c36bb8372d60bec9bd98964bbb6a9aac786fee80fa0132",
        "withdrawal_credentials": "002a01ac03ebc4e37b3847125f47a865d8ef74bd86307cb8b639afcf6281070c"
    }
]
```