In order to become a participant of the network, a miner should lock tokens in the contract `Escrow`.
For that, the miner allows the [mining] contract to do a transaction using token's contract [ERC20 contracts allow to delegrate access to another address].
After that, the miner transfers some quantity of tokens (method `deposit`), locking them at the same time.

When blocking tokens, the miner sets thee maximum number of periods he can unlock the tokens in, but it should be no less than some minimal unblocking time (30 periods).
In order to unblock tokens, the miner should start unblocking (`switchLock`), and also to be active during the time of unblocking.

Для подтверждения активности каждый период майнеру следует вызывать confirmActivity, в процессе которого регистрируется активность на следующий период.
Также метод confirmActivity вызывается каждый раз, когда вызывается метод deposit или lock.
За каждый подтвержденный период майнер получает награду. Для этого после прошествия периода активности майнер должен вызвать метод mint, который рассчитает и перечислит токены на счет майнера. Вознаграждение зависит от доли заблокированных токенов за рассчетный период (учитываются только подтвердившие активность). Также награда зависит от количество периодов, за которое может быть разблокированы токены майнера: если токены могут быть разблокированы за пол года, то коэффициент будет равен 1,5. Минимальный коэффициент 1 (когда на следующий период за рассчетным токены будут разблокирвоаны, а макисмальный 2, при времени разблокировки в 1 год и более.
Вызывать mint каждый период не строго обязательно - максимальное количество периодов без получения награды равно 10. Но для получения максимальной награды рекомендуется вызывать mint, т.к. каждый период происходит уменьшение вознаграждения в зависимости от выплоченных наград, при этом порядок вызова mint среди майнеров за один период не имеет значения.
Также майнер получает вознаграждение за размещенные политики. Рассчет награды идет автоматически в каждый вызов mint.
Для того чтобы вывести награду майнеру необходимо вызвать метод withdraw контракта PolicyManager