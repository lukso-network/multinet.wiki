1 Shut down ALL pods using given volume (`PRYSM_NODES: 0`).  
2. Go here: https://console.cloud.google.com/kubernetes/persistentvolumeclaim?project=l15-testnet  
3 Remove all PVC per namespace.  
4 `gcloud compute disks create --size=200GB --zone=europe-west4-a default-nfs-data`
