# Неделя 13 — Позиция в CLMM-пуле Raydium

Vault сам становится провайдером ликвидности: открывает позицию в диапазоне, собирает комиссии, закрывает её и делает ребалансировку, когда цена выходит из диапазона.

## Сценарий в devnet (`scripts/raydium-devnet.ts`)

| Шаг | Транзакция |
|---|---|
| Программа vault | [`12FLqpW7…`](https://explorer.solana.com/address/BcLsoNotWG4fGDxi9p2tPFYT7evB1FZVKjCWpTfyaBbQ?cluster=devnet) |
| Пул Raydium CLMM | [`55Di1qfn…`](https://explorer.solana.com/address/F8CzJvaUcqSygsJ2Y6oLBT1RPgefNjrqC4tFMV7m59jy?cluster=devnet) (TOKEN_A [`235PZ1pm…`](https://explorer.solana.com/address/8R2pKDrD4c83B3qum9UMPwvAagjW2zTaELVxYcFM76XT?cluster=devnet), TOKEN_B [`9D6H4124…`](https://explorer.solana.com/address/BELHsHmaNe9fqUpiPyHMvZVpfZDK3fFKQZUZSFwJLE4E?cluster=devnet)) |
| VaultState | [`3SjmyRNR…`](https://explorer.solana.com/address/FPdwX8C6KRt4r5tBTUPm1tFSLpbYeeZc7kcuFMhgZne?cluster=devnet) |
| `add_pair_token` | [tx](https://explorer.solana.com/tx/gHWGqKApvJwXaEUM3WFa6cpodtPp6Y1UhyfnjqVcFu6bEsmL8q2NKZQPKK8fXcSYhipCNimq7d4V2cKCC3rKa9v?cluster=devnet) |
| `deposit` 1 000 A | [tx](https://explorer.solana.com/tx/DBR1xoLd3tPD3bdvooLrBnzgNoGJzn8VhvftXhj4CvYVy1wLQdYNaqPidfkC5gdkesc5LqWrx2tyoHwBQNCipeN?cluster=devnet) |
| swap 300 A → B (неделя 12) · отклонённый по slippage | [tx](https://explorer.solana.com/tx/5v5BD63KM7ceWNuTygPTWgRgN4dDcVffutA2jepybkWM1zbDxWYk1mB61G5MFSnFmndKrJVgCDN5ymXEeFwx3PsZ?cluster=devnet) · [tx](https://explorer.solana.com/tx/3T9qsWzzM1hRN77hWMZSEWHcFeFkQXuJ7tRf4EyhoQutMMKeNGc2mbMEH6qzejfGA1EeKGFz4cfEJEyYZcYXj2dj?cluster=devnet) |
| **open_position**, диапазон 0.9497 – 1.0497 (тики −540…540) | [tx](https://explorer.solana.com/tx/3zBEcbrPHKHNcxJMUw1Y9SuuojqQ78XsFjAVeU9noBfAvcJTMwUEUXVo2tYhefd7qVTm9PHjv4VPWRqk1P3tb33J?cluster=devnet) · NFT [`ofgABVHg…`](https://explorer.solana.com/address/DMDXgbN6tRL13R1FNNudoRtLAWcBQ8ktmhwe2CwQ2cPM?cluster=devnet) |
| 8 обменов по 5 000 с другого кошелька | — |
| **collect_fees** | [tx](https://explorer.solana.com/tx/3srjcMqUpRTewuNb4CvR8WGpPa2GukXq1FNpN7TfLRSvu3pXjYifL9Nz81H4UmMthbYy2wMycc9XwGh51iSLn52k?cluster=devnet) |
| цена уведена до 1.0563 — вне диапазона, **close_position** | [tx](https://explorer.solana.com/tx/5TuYCAAJmZBG1SotP8TKYZ9aNZzyueLQhKCTytBab5T4Ho4FsW67ibSSZGDhexjDF7gS2UUdKqEt51UdtVSyZSDs?cluster=devnet) |
| ребалансировка: swap половины B → A | [tx](https://explorer.solana.com/tx/2HHmyusQX4oALiMtfmT8RK9M2tJkTKLHAJttVrt1HWSGFsZVzxWWBfibL3C4PpFnddSKbX8jjuXfAMgsJueNrGV1?cluster=devnet) |
| **open_position** вокруг новой цены: 1.0035 – 1.1092 | [tx](https://explorer.solana.com/tx/m75ygshVmPgxWh3tNnM1sVUC2ZHhWC71xbVg2oopyHyM86skXKLHJTQsRoAzuuHL3uEDBdZoLT2VrJzn68rsPc7?cluster=devnet) |
| **close_position** | [tx](https://explorer.solana.com/tx/3DaTRj31zgeSjSL5WJicBu44Scc9vAhFdaDbvR6MuyihHt4DHpciBZvEa2KxiGBqbaqxHoyz7DHNMJSh749U2u2?cluster=devnet) |
| swap всего B → A + `sync_vault` | [tx](https://explorer.solana.com/tx/26T8b5CNZsccHuQg4qCaFHJnq44F8bTbczvcV1RhDsHfBpupX5zQLDbvVCXTPkXBerNFVsopQUiMwo7kjaGT58U7?cluster=devnet) |
| withdraw всех shares | [tx](https://explorer.solana.com/tx/5JVowfDQKfaexrHPqyN6R37Dz2cpkoyaWYbsVaJesy3NX5WbvQhd6Bdom8oxVdJU2T9txms1bLyKq3piWhKqjstZ?cluster=devnet) |

## Результаты

**Диапазон 1: 0.9497 – 1.0497** (±5% от цены 0.9997). По методичке — текущая цена ± обычное колебание. ±5% — компромисс: уже, чем у моей позиции из недели 11 (±10%), значит больше комиссий на тот же объём, но запас на обмены сценария остаётся.

| | TOKEN_A | TOKEN_B |
|---|---|---|
| Положено в позицию 1 | 302.375 | 299.208 |
| **Комиссии за 8 обменов (`collect_fees`)** | **+0.2211** | **+0.2211** |
| Вернулось при закрытии позиции 1 (цена 1.0563, выше диапазона) | 0 | 610.468 |
| Вернулось при закрытии позиции 2 | 312.032 | 304.439 |

Когда цена ушла **выше** верхней границы, позиция целиком перешла в TOKEN_B: по пути пул продавал наш A покупателям. Поэтому при закрытии вернулся только B, и перед новой позицией пришлось обменять половину B обратно в A (для этого и нужен swap недели 12).

**Итог:** внесено 1 000 A → после всего `total_tokens = 974.47`, пользователь вывел 974.47 A. Убыток 2.6%: ребалансировка продала дешёвый B по худшей цене (impermanent loss + комиссии обменов 0.25%), а комиссий за 8 сделок набралось немного. Shares не менялись, поменялся `total_tokens`, и убыток честно разделился между всеми держателями shares. Ровно так же разделилась бы и прибыль.

## Как устроено

- **open_position** → CPI `open_position_with_token22_nft`. **NFT позиции принадлежит PDA vault.** Ренту за NFT и аккаунты Raydium платит админ (у PDA с данными нельзя списывать лампорты через System Program). Raydium списывает токены от имени того, кто платит, поэтому на время вызова vault делает `approve` админу ровно на `amount_*_max` и сразу после — `revoke`. Одновременно одна позиция (`PositionAlreadyOpen`).
- Ликвидность считает Raydium от `amount_max` базового токена. Скрипт сам выбирает базу: если на весь A нужно больше B, чем есть, считает от B.
- **collect_fees** → `decrease_liquidity_v2` с ликвидностью 0: Raydium отдаёт только накопленные комиссии, позиция остаётся.
- **close_position(amount_a_min, amount_b_min)** → `decrease_liquidity_v2` на всю ликвидность (читается из аккаунта позиции) + `close_position`. Минимумы — защита от проскальзывания. Рента закрытых аккаунтов приходит на PDA vault, и программа сразу возвращает админу всё сверх минимума для хранения `VaultState`.
- Проверки: пул — Raydium CLMM нужной пары (`WrongPool`), позиция — именно та, что открыл vault (`NoOpenPosition`), всё только для админа (`Unauthorized`), `sync_vault` не пройдёт при открытой позиции (`PositionOpen`) или остатке B (`TokenBNotZero`).

### Swap (из недели 12)

- `add_pair_token` — админ один раз задаёт второй токен пары; vault создаёт хранилище B (PDA `["vault_tokens_b", token_mint]`, владелец — PDA vault).
- `swap(amount_in, min_amount_out, a_to_b)` — **CPI в Raydium `swap_v2`**. Платит и подписывает **PDA vault** (`invoke_signed`): токены его, а у PDA нет приватного ключа, поэтому обмен может подписать только программа. Админ лишь даёт команду.
- Вызов Raydium собран вручную в `src/raydium.rs`: 8 байт дискриминатора `sha256("global:swap_v2")[..8]` + аргументы в Borsh, аккаунты в порядке Raydium. Отдельный крейт не нужен.
- **Защита от slippage**: перед обменом скрипт считает ожидаемую сумму через Raydium SDK (`PoolUtils.computeAmountOutFormat`) и передаёт `min_amount_out` на 1% меньше. Если пул отдаст меньше, Raydium откатит всю транзакцию.
- **Проверка пула** (`WrongPool`): владелец аккаунта пула — программа Raydium CLMM, а пара токенов и хранилища пула совпадают с A/B vault. Подсунуть чужой пул нельзя.
- `amount_in = u64::MAX` — обменять весь баланс на момент выполнения (нужно для возврата в A без «пыли»).
- Пока деньги «в рынке», `in_market = true` → `deposit` и `withdraw` возвращают `InMarket`. Когда всё снова в A, `sync_vault` берёт `total_tokens` из реального баланса и снимает паузу. Прибыль или убыток делится между держателями shares автоматически.
- Все действия с пулом — только админ (`Unauthorized`).

## Запуск

```bash
npm install
anchor build && anchor deploy --provider.cluster devnet
# devnet-pool.json — пул из недели 11
ANCHOR_PROVIDER_URL=https://api.devnet.solana.com ANCHOR_WALLET=~/.config/solana/id.json npx tsx scripts/raydium-devnet.ts
npm test     # тесты недель 8–10 на локальном валидаторе
```

Программа больше 400 КБ, поэтому перед обновлением в devnet может понадобиться `solana program extend <PROGRAM_ID> 200000`.
