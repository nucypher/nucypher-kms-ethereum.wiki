A client use the net of miners to deploy policies. In order to take advantage of network the client should choose miners and deploy policies with fees for that miners.  

The client can choose miners by himself or by `findCumSum` method of the contract `Escrow`.

In order to place fee for policy client should call method `createPolicy` of the contract `PolicyManager` by specifying the miner address, the policy id (off-chain generation), duration in periods and add payment by ETH for all periods in transaction. 
  
In case the client want to cancel policy then he should to call `revokePolicy` method of  the contract `PolicyManager`. While executing this method the client get all fee for future periods and for periods when the miner was inactive. Also the client can refund ETH for inactive miners periods without revoking policy by using method `refund` of the contract `PolicyManager`.