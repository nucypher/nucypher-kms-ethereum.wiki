In order to become a participant of the network, a miner should lock tokens in the contract `Escrow`.
For that, the miner allows the [mining] contract to do a transaction using token's contract [ERC20 contracts allow to delegrate access to another address].
After that, the miner transfers some quantity of tokens (method `deposit`), locking them at the same time.

When blocking tokens, the miner sets thee maximum number of periods he can unlock the tokens in, but it should be no less than some minimal unblocking time (30 periods).
In order to unblock tokens, the miner should start unblocking (`switchLock`), and also to be active during the time of unblocking.

In order to confirm activity every period, the miner should call `confirmActivity` in the process of which activity for the next period us registered.
Aso the method `confirmActivity` is called every time when methods `deposit` or `lock` are called.
The minet gets a reward for every confirmed period.
After the period of activity has passed, the miner should call `mint` method which computes and transfers tokens to the miner's account.

The reward depends on the fraction of locked tokens for the period (only those who confirmed activity are accounted for).
Also, the reward dpenends on the number of periods in which the tokens will be unlocked:
if the tokens can be unlocked in half a year, the coefficient is 1.5.
Minimal coefficient is 1 (when tokens will get unlocked in the next period), and maximum is 2 (when the time is 1 year or more).

Вызывать mint каждый период не строго обязательно - максимальное количество периодов без получения награды равно 10. Но для получения максимальной награды рекомендуется вызывать mint, т.к. каждый период происходит уменьшение вознаграждения в зависимости от выплоченных наград, при этом порядок вызова mint среди майнеров за один период не имеет значения.
Также майнер получает вознаграждение за размещенные политики. Рассчет награды идет автоматически в каждый вызов mint.
Для того чтобы вывести награду майнеру необходимо вызвать метод withdraw контракта PolicyManager