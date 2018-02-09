The order of placing tokens in Escrow:
* Transfer reward tokens to Escrow contract. This tokens is only reward for mining;
* Execute method `initialize()` for `Escrow` initialization;
* For each tokens buyer or group of buyers:
	* Approve for transfer tokens for `Escrow` contract using `approve(address, uint)` method. The parameters are address of `Escrow` and amount of tokens for buyer or group of buyers;
	* Deposit tokens to `Escrow` contract using `preDeposit(address[], uint[], uint[])` method. Here parameters are addresses of token buyers, amount of token for each buyer and periods during which tokens will be locked for each buyer 