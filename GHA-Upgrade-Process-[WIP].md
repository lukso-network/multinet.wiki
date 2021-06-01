* Each of the 4 repositories will have it's own binary build workflow. (currently only `orchestrator` is fully set up)
* After any of them will (successfuly) finish binary build, the following step will send POST request to `l16-multinet` webhook containing `tag` of binary and `repository name` in it's payload.
* `l16-multinet` will listen for the request on webhook and perform an upgrade of kubernetes cluster requesting spinup with freshly built binary.
* After that it will recommit `values.yaml` with most recent tag, that is to avoid unintended regression.
* In any moment this workflow can be disabled from `Actions` tab

Auto upgrade is set only for `dev` namespace.