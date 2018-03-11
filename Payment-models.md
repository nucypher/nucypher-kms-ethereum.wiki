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

## Alice holds NU to use the policy (bus pass model)

In this model, Alice needs to hold the coins to have access to certain `rate` by each Ursula (expressed in re-encryptions per second.
When Alice creates the policy, she tells the relavant nodes the Ethereum address they need to be tracking (and also she needs to prove that she owns the key
for this address). This doesn't have to necessarily happen on chain:
```
alice.create_policy(..., deposit_addr, deposit_addr_signature)
# signed by the same key as used to create deposit_addr
```
If this transaction happens on chain, however, the signature is paid automatically.

The actual `rate` should be proportional to both how many coins Alice holds:
```
rate = total_rate_capacity * alice_deposit / (supply - total_stake)
```
Here, `supply - total_stake` is the amount of NU tokens which can in principle be used by different Alices.
The `total_rate_capacity` is number re-encryptions per second the whole network can do.
The `rate` is the throttling which an Ursula should apply for re-encryption requests for a policy created by this Alice.

Alice's tokens in `deposit_addr` are not locked, so Alice can transfer tokens out (and, hence, reduce her rate) at any time.

### Estimating profitability in staking model

Fundamentally, in this model Alice pays by being diluted by Ursulas.
So, the inflation should be high enough to make serving Alices economical for Ursulas.
Imagine that Ursula uses a smallest, two-core AWS instance with guaranteed performance: [c5.large](https://aws.amazon.com/ec2/pricing/on-demand/):
it costs about $2/day, and it can do approximately 100 millions verifyable re-encryptions per day for that price.
So, price per re-encryption is approximetely `re_price = 2e-8` dollars.

Let's imagine (for the sake of an estimation) that there are 50k equal nodes in the network, and each one is as performant as that AWS node.
Then the total network's `total_rate_capacity` is 5 trillion re-encryptions per day, or 60 million re-encryptions per second.
Let's imagine that `total_stake = 0.6 * supply`, and daily inflation is `inflation`.

In this payment model we should consider the system as a whole, where the whole system is all Ursulas together.
Daily reward to all Ursulas:
```
daily_reward = inflation * (supply / total_stake - 1) * supply
```
Reward from one particular Alice, assuming that all the coins which are not staked belong to Alices:
```
reward_alice = daily_reward * alice_deposit / (supply - total_stake)
```
This all should pay for the re-encryption services which Alice wants to do. Suppose Alice wants to do `requested_performance` per day.
Then to be marginally profitable:
```
reward_alice * nu_price = requested_performance * re_price
```
Which turns into:
```
alice_deposit * nu_price = requested_performance * re_price * total_stake / (supply * inflation)
```
So, for example, when the inflation is `0.1%` per day and `total_stake = 0.6 * supply`, to do 1 re-encryption per second non-stop, Alice needs to hold $1 worth
of NU tokens.
