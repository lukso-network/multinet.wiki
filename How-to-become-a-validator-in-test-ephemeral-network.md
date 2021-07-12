# How to participate
1. Ask for permission to this file [LUKSO VALIDATORS EPHEMERAL](https://docs.google.com/spreadsheets/d/1dz3ZPZSWwJq8b-eDcnz84NVx-567l3VpXm15sueoYY8/edit?usp=sharing)
2. Fill public keys ECDSA from metamask. Each column is a different person so next people should go from left to right
3. Use https://github.com/ethereum/eth2.0-deposit-cli/releases/tag/v1.2.0 to get eth2 keys. You should have at least 100 of such keys.

# HOW TO GET ETH1 KEYS:
[Some article about it](http://help.silamoney.com/en/articles/4254246-how-to-generate-ethereum-keys)
# HOW TO GET ETH2 KEYS:
1. Download this: [Deposit cli](https://github.com/ethereum/eth2.0-deposit-cli/releases/tag/v1.2.0)
2. Unpack/Unzip downloaded package.
3. Make deposit cli executable `chmod +x ./deposit`
4. `./deposit new-mnemonic` and follow the instructions. Its pretty straightforward. For more informations you can check [DOCUMENTATION](https://github.com/ethereum/eth2.0-deposit-cli/tree/v1.2.0#new-mnemonic-arguments). You will see a little rhino there, it will take a while. Generate at least 10 keys
5. After successful creation you should have output like this:
```sh
Success!
Your keys can be found at: $SOME_PATH/validator_keys
```
6. List of all keys will be at `$SOME_PATH/validator_keys/deposit_data-$TIMESTAMP.json`
7. Copy 10 first public keys field into spreadsheet. 
8. If you can automate that public key extraction, provide some script.

## Hacky way to extract keys quickly from deposit CLI.
1. Copy content of json file:
`cat $SOME_PATH/validator_keys/deposit_data-$TIMESTAMP.json`
2. Put it in [regex online](https://regex101.com/)
3. In field regex type: `"[a-fA-F0-9]{96}"`
4. click `export matches` at `Match Information`. Click `plain text`
