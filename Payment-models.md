Implementation details of different payment models

In both cases, Ursula is staking and getting rewards from inflation: that doesn't change when switching between payment models

## Alice prepays ETH for policy

The main idea is that Alice distributes her payment (`msg.value`) over time. The time is split into daily payment periods.

Ursula gets her reward (from all Alices!) from each day she mines and confirms activity. When Ursula doesn't confirm activity, she doesn't get her payment for that day.

This process is implemented in [PolicyManager](https://github.com/nucypher/nucypher-kms-ethereum/blob/master/nkms_eth/project/contracts/PolicyManager.sol) smart contract.

## Alice holds NU to use the policy
