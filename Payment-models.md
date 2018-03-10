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

### Making it more scalable

To fix that, we could just have a data structure which contains _increments_ (or decrements) of Ursula's daily rewards. E.g. (it's pseudo-code not using safemath!):
```
node.rewardDelta[policy.startPeriod] += feeByperiod;
node.rewardDelta[policy.lastPeriod] -= feeByperiod;  // could be negative!
```
When Alice revokes access, she should modify the data structure accordingly.
For Ursula to get these rewards, we need her to cycle through all "missed" periods (if any) to update the daily reward:
```
for (uint256 i = node.lastMinedPeriod; i <= currentPeriod; i++) {
    node.rewardRate += node.rewardDelta[i];
}
node.lastMinedPeriod = currentPeriod;
node.reward += node.rewardRate;
```

## Alice holds NU to use the policy
