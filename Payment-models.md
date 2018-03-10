Implementation details of different payment models

In both cases, Ursula is staking and getting rewards from inflation: that doesn't change when switching between payment models

## Alice prepays ETH for policy

The main idea is that Alice distributes her payment (`msg.value`) over time. The time is split into daily payment periods.

Ursula gets her reward (from all Alices!) from each day she mines and confirms activity. When Ursula doesn't confirm activity, she doesn't get her payment for that day.

This process is implemented in [PolicyManager](https://github.com/nucypher/nucypher-kms-ethereum/blob/master/nkms_eth/project/contracts/PolicyManager.sol) smart contract.

Currently, each Alice pre-deposits her funds for each payment period which covers the time while policy is active. Each payment period is approximately 1 day:
```
        for (uint256 i = policy.startPeriod; i <= policy.lastPeriod; i++) {
            node.rewardByPeriod[i] = node.rewardByPeriod[i].add(feeByPeriod);
        }
```
Any other Alice adds to exactly the same data structure, so Ursula doesn't spend more gas when she gets rewards from more Alices.
However, this cycle makes deployment of a new policy prohibitively expensive, having the gas usage proportional to `_numberOfPeriods`.



## Alice holds NU to use the policy
