1. Faucet is deployed from branch `namespace/default`
2. Faucet must have: - twitter token, - eth (ecdsa) pandora account, - password to that account, - pandora genesis.json. Those values comes from GH secrets. More descriptive image of the process is here:
![Process of faucet secret management](https://media.discordapp.net/attachments/872040424670380063/885103691521228850/Screenshot_from_2021-09-07_16-40-29.png)
3. Deploy particular image pointing to running orchestrator client in `--miner.notify` flag. Faucet acts like a consumer-only connection to orc.
4. If secret was already present and have changed you must delete previous one in cluster (you must have kubectl installed)
`kubectl delete secret faucet` 
then you must update gh secrets in l16-multinet repo,
then you must push something to `master` branch to trigger the action, or manually rerun this job https://github.com/lukso-network/l16-multinet/actions/runs/1212920537
