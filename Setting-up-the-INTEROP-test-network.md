DISCLAIMER: This is written in 20.01.2020r. State may change drastically.
# Special thanx to:
1. Fabian Vogelsteller https://github.com/frozeman for supervising and leading the coop
2. Atif Anowar https://github.com/atif-konasl for gathering knowledge about current state of Eth2.0 migration
3. Mikhail Kalinin https://github.com/mkalinin for implementation and guidance
4. Guillaume Ballet https://github.com/gballet for implementation and guidance
5. Matt Marciniak https://github.com/mxmar for making this repo work as a charm
6. Patrick Krakos A.K.A patred20 https://github.com/patred20 for making this repo work as a charm
7. All the other guys involved in making ethereum 2.0 happen!

### Great work! Thanx, B.

# Clients used within this repository:
1. Teku phase1 commit: `d7fec811ab1843fcb900d622389d64dcf414f3b3` from repo `ssh://git@github.com/txrx-research/teku.git`
2. Catalyst (go-ethereum) phase1 commit: `67100e4ac7778c573e3ae57099426787e3e1bea5` from repo `git@github.com:mkalinin/go-ethereum.git`
# What it really solves on the eth2.0 roadmap?
## look for `Execution Model`
![Roadmap of ethereum 2.0 via Vitalik Buterin](https://pbs.twimg.com/media/EoMLYGdVQAAv1q1?format=jpg&name=small)
# How does it look like?
![Infrastructure](https://swarm-gateways.net/bzz:/78a33de7ba633d7aa2bbcbbd46fd0758d07cae4cf73ddfe190b9d2da1c19a2c7/infrastructure.png)


# How to setup
You need to have google cloud account and billing enabled to perform this operation. It is good to know that google offers some cash to burn at trial.

You need to have kubernetes and helm installed in your environment.

### May be helpful:
1. [Kubernetes install and config](https://cloud.google.com/kubernetes-engine/docs/quickstart)
2. [Helm install](https://helm.sh/docs/intro/install/)

 