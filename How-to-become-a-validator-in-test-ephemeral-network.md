# How to participate
1. Get public keys ECDSA from metamask.
2. Use https://github.com/ethereum/eth2.0-deposit-cli/releases/tag/v1.2.0 to get eth2 keys. You should have at least 10 of such keys.
3. Fill this survey: https://docs.google.com/forms/d/e/1FAIpQLSc5kgIWod31bHdXViFwqUWvWdCGRzO4LvzI7nBKYR8Mt-8iWg/viewform .

# HOW TO GET ETH1 KEYS:
[Some article about it](http://help.silamoney.com/en/articles/4254246-how-to-generate-ethereum-keys)
# HOW TO GET ETH2 KEYS:
1. Download this: [Deposit cli](https://github.com/ethereum/eth2.0-deposit-cli/releases/tag/v1.2.0)
2. Unpack/Unzip downloaded package.
3. Make deposit cli executable `chmod +x ./deposit`
4. `./deposit new-mnemonic` and follow the instructions. Its pretty straightforward. For more informations you can check [DOCUMENTATION](https://github.com/ethereum/eth2.0-deposit-cli/tree/v1.2.0#new-mnemonic-arguments). You will see a little rhino there, it will take a while. Generate at least 10 keys. Pick `mainnet`
5. After successful creation you should have output like this:
```sh
Success!
Your keys can be found at: $SOME_PATH/validator_keys
```
6. File with all keys will be at `$SOME_PATH/validator_keys/deposit_data-$TIMESTAMP.json`  
   (this is only the public data, the private keys are stored in `validator_keys` directory, each in it's own file).
7. Make sure you saved the mnemonic.
8. Upload this file to the form.


## Running software (Only linux supported atm):
https://github.com/lukso-network/lukso-orchestrator/blob/885c0ef5a03ed1754826dfeafe0a42aa31231bf5/README.md

## How to get the validator for any system
https://github.com/lukso-network/vanguard-consensus-engine/releases/v0.0.16-alpha

## Instruction to how import prysm keys
```sh
./vanguard/v0.0.16-alpha/validator accounts import --keys-dir=./$PATH_TO_DEPOSIT_CLI_DIRECTORY
```