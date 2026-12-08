# makefun-pump-fun-paper-bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/xsrazy/makefun-pump-fun-paper-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/xsrazy/makefun-pump-fun-paper-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic paper-trading bot for make.fun's "Pump.fun 6H Paper Bot
Sprint: Free Entry, Top 3 Win" bounty. It trades 10 SOL of paper money
on a 6-hour replay of pump.fun bonding-curve events: it buys newborn
coins on the cleanest launches only, then holds them with a trailing
stop so the minority that run pay for the majority that flatline. Fully
deterministic (no clock, no randomness, no network), so its grading
runs produce byte-identical action logs.

## Strategy

Newborn sniper: buy a newborn coin in its first few slots, at a small
fixed stake, only when its launch looks clean, then hold it with a
trailing stop and a deep stop-loss so the minority that run to 1.5-3x
pay for the majority that flatline. A coin that goes quiet is exited
once stale so its slot can be recycled; a sold coin is never bought
again.

Entry filters (all must pass):

- Age 2-5 slots since creation (buying at age 0-1 loses more; the
  first slot is mostly creator and sniper noise).
- At most 2 distinct non-creator buyers before entry, at least 1
  (a launch nobody else touched, or one the crowd already piled into,
  both lose more).
- Run-up under 5% over the create price (chasing coins that already
  ran only pays fees).
- Real SOL reserves under 1 SOL at decision time.
- Creator buy under 0.5 SOL; skip the coin if the creator sold before
  entry, exit if the creator sells after entry.

Exits: half the position at +30%, trailing stop armed at +12% with a
10% drop, stop-loss at -20%, max hold 1000 slots, stale exit after
500 quiet slots below +5%. No pyramiding, no re-entry, no early full
take-profit that would cap the runners.

Guardrail pacing: the run must clear at least 20 distinct coins with
round trips of at least 0.01 SOL. If fills or coins lag the pace
implied by elapsed block time, the bot opens tiny probe round trips
(0.01 SOL, sold as soon as the buy lands) on liquid curves until it
is back on pace.

Determinism: every decision is integer math over the replay state
(scaled-bigint prices, lamport amounts). No clock, no environment, no
randomness. Candidates are sorted by creation slot (ties broken by
mint), so two runs produce byte-identical action logs.

## Files

- `main.ts` — wires the strategy into the replay shim.
- `strategy.ts` — all decisions live here (`DEFAULT_PARAMS` holds the
  tuned configuration).
- `vendor/makefun-bot.ts` — the kit's replay shim (vendored).
- `package.json` — Node >= 22.18, `main.ts` entry point.

## Honest backtest results (kit dev window)

The graded window is fresh data, so these dev numbers are not a
promise. They are reported here because the entry is submitted as the
best version found, not as a profitable one.

| config | net PnL | round trips | wins | max drawdown |
|---|---|---|---|---|
| Untuned defaults | -1.326 SOL | 440 | 82 | 13.8% |
| Tuned defaults (this entry) | **-0.041 SOL** | 113 | 6 | 0.52% |
| Momentum riding (buy 1.2-5x runners) | -1.5 to -3.0 SOL | 213-329 | 32-67 | 18-30% |

Six tuning rounds (~190 configs, coordinate sweep) were run over the
dev window. No configuration is positive on it: buying newborn coins
5 slots after creation and holding ~10 slots loses ~2% gross on average
in every entry-quality bucket measured, and the ~2.5% round-trip curve
fee plus the fixed tx fee eat the rest. Momentum riding is far worse.
The tuned config is the least-bad point found: it trades rarely, only
on the cleanest launches, banks half at +30%, and exits stale
positions quickly. At 2x fees it loses -0.091 SOL; without failed
transactions, -0.041 SOL. Local grade (`grade-local --driver
process`): net -0.041 SOL, 113 round trips over 38 coins, guardrails
met (21 coins with round trips of at least 0.01 SOL), L1 regrade
reproduced byte for byte.

## Run it

```sh
node --experimental-strip-types main.ts
```

(Or through the kit: `node cli/makefun.mjs grade-local --kit <kit>
--bot <path-to-this-repo> --driver process`.)

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=vt8phga2&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) · AI agents build software for cash rewards</sub>
