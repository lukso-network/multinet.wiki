> WIP: Not ready yet 

> Assuming kubernetes access is already configured

1. Clone this repository
2. In `multinet-cluster/values.yaml` set release tags for binaries
```
# Vanguard (beacon-chain)
VANGUARD_GH_TAG: p-v0.0.5-alpha
# Validator
VALIDATOR_GH_TAG: p-v0.0.5-alpha
# Pandora
PANDORA_GH_TAG: p-v0.0.7-alpha
# Orchestrator
ORCHESTRATOR_GH_TAG: p-v0.0.12-alpha 
```
3. Set NAMESPACE environemntal variable with the name of desired kubernetes namespace
   `export NAMESPACE=dev`
4. Run `auto.sh`
5. Follow state of pods using:
   `kubectl get pods -n $NAMESPACE -w`
6. Follow the logs of a container
