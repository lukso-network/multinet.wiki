> NOTE: Assuming build binaries are placed in project root directory with according names, if they are not, please modify value after `gsutil cp` Ex. `gsutil cp ./build/beacon-node`
# Pandora
1. Build binary
2. Enter this command:
  ```PANDORA_COMMIT=$(git rev-parse HEAD) && gsutil cp ./pandora gs://l16-common/pandora/pandora_"$PANDORA_COMMIT" && gsutil acl ch -u AllUsers:R gs://l16-common/pandora/pandora_"$PANDORA_COMMIT" && echo "URL "https://storage.googleapis.com/l16-common/pandora/pandora_"$PANDORA_COMMIT"```   
  It will upload binary to google cloud storage with name of current **git commit** hash 
3. In the multinet project change value of PANDORA_COMMIT in `values.yaml` 
4. Do a helm upgrade: 
  `helm upgrade -f multinet-cluster/values.yaml eth20 ./multinet-cluster/`
5. Delete pods so they will recreate: 
  `kubectl delete pods prysm-0 prysm-1 prysm-2 prysm-3`
  
# Vanguard
1. Build binary
2. Enter this command:
  ```VANGUARD_COMMIT=$(git rev-parse HEAD) && gsutil cp ./vanguard gs://l16-common/vanguard/prysm_"$VANGUARD_COMMIT" && gsutil acl ch -u AllUsers:R gs://l16-common/vanguard/prysm_"$VANGUARD_COMMIT" && echo "URL "https://storage.googleapis.com/l16-common/vanguard/prysm_"$VANGUARD_COMMIT"```   
  It will upload binary to google cloud storage with name of current **git commit** hash 
3. In the multinet project change value of VANGUARD_COMMIT in `values.yaml` 
4. Do a helm upgrade: 
  `helm upgrade -f multinet-cluster/values.yaml eth20 ./multinet-cluster/`
5. Delete pods so they will recreate: 
  `kubectl delete pods prysm-0 prysm-1 prysm-2 prysm-3`