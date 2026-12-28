# Seven Heaven — BTC / ETH, Frozen prospective observation as of 2026-12-27

**Status:** PROSPECTIVE_OBSERVATION_30_TO_89_DAYS. **No real orders.**

**UTC evaluation:** 2026-11-14 through 2026-12-27; 44 complete daily candles. USD, Bitstamp Spot only.

| Instrument / portfolio | HOLD % | FAST EMA5/13 % | SLOW EMA10/30 % |
|---|---:|---:|---:|
| BTC/USD | -28.030 | -0.196 | +0.000 |
| ETH/USD | -18.396 | +0.629 | +0.000 |
| 50/50 (two independent equal sleeves) | -23.213 | +0.217 | +0.000 |

All returns are **net of assumed fee 0.10% + slippage 0.05% per side**, not executed returns.

| Asset/portfolio and method | Max DD % | Orders | Cost ×2 return % |
|---|---:|---:|---:|
| BTC HOLD | -37.128 | 1 | -28.246 |
| BTC FAST | -1.252 | 1 | -0.495 |
| BTC SLOW | 0.000 | 0 | +0.000 |
| ETH HOLD | -31.337 | 1 | -18.641 |
| ETH FAST | -5.267 | 1 | +0.327 |
| ETH SLOW | 0.000 | 0 | +0.000 |
| 50/50 HOLD | -34.232 | 2 | -23.443 |
| 50/50 FAST | -2.634 | 2 | -0.084 |
| 50/50 SLOW | 0.000 | 0 | +0.000 |

## Evidence and validity
- Frozen protocol predates the retrieval performed by this workflow. For 1–12 Nov, price days still **predate protocol**: this is a **later-period retrospective diagnostic**, not a prospective trial.
- Forward cohort uses only **fully closed** UTC days on or after 2026-11-13, with EMA warmed from original historical sources, and no configuration changes.
- Frozen historical SHA256 and full 2024–October 2026 reference replay verified independently for BTC and ETH.
- Official Bitstamp public OHLC API responses, timestamps, source-body hashes, selected daily prices, strategy actions, liquidation valuations and stress tests are in the adjacent JSON.
- Unknown market impact, spread, connectivity, trade latency, minima and taxes prohibit any claim of actual execution.
- No intervention in Administrator, Operator, Trader, Bridge, or private accounts.

**Decision:** No method should be selected or promoted from fewer than 90 prospective complete daily candles. Even 90 observations would remain preliminary.
