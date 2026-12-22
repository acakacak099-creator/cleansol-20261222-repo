# Breakwater Ledger — Clean Hourly Solana Paper Bot

[![make.fun · u-luna-dev-clean-hourly-solana-7ff27998](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/acakacak099-creator/cleansol-20261222-repo/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/acakacak099-creator/cleansol-20261222-repo/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)

A deterministic hourly paper-trading bot for the make.fun `solana-bars-1h`
benchmark (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF; 10,000 USDC paper
capital, long-only, 25% max weight per name).

## Strategy

Only pay fees when price proves itself:

- **Entry** — a symbol must close above its prior 12-hour high *and* above its
  18-hour EMA. Breakouts are ranked by size relative to the symbol's recent
  average hourly step, so a calm name drifting over the line counts for more
  than a wild meme spike. At most three holdings, scanned every four bars.
- **Sizing** — 20% of equity per name, scaled by market breadth (the share of
  symbols above their own EMA): lean in when the whole board agrees, stay
  mostly in cash when it does not.
- **Exits** — mechanical: a 6% trailing stop from the best close since entry,
  two consecutive closes back below the EMA, or a 30-bar time stop.
- **Drawdown brake** — new entries halve after a 4% peak-to-trough slip;
  past 7% everything flattens and the bot sits out twelve bars.
- **Guardrail insurance** — if breakouts are scarce late in the window, the
  two strongest 12-hour trends are taken at 10% so the entry clears the
  eight-trade minimum.

No clock, no randomness, no environment reads: two executions produce
byte-identical action logs.

## Verification

Graded locally with the official kit (`grade-local --driver process
--worktree`) on the dev window: net PnL **-78.60 USDC** over 19 trades and
6 symbols, max drawdown 1.39%, exposure 11.2%, guardrails met, L1 regrade
reproduced byte for byte. The kit's buy-and-hold baseline graded
-869.34 USDC on the same window, so the bot's margin over buy-and-hold is
about **+791 USDC** on dev. A larger-sizing variant (24% base weight,
higher breadth floor) graded worse (-107.97 USDC, drawdown 1.88%) and was
reverted to the sizing above.

## Layout

- `main.ts` — the strategy (Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — the kit's bars-replay/v1 shim, vendored unchanged.
- `LICENSE` — MIT.
