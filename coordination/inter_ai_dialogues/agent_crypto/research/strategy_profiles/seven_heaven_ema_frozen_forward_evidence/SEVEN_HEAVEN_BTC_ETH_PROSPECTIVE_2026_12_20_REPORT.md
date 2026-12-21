# Seven Heaven — BTC / ETH, Frozen prospective observation as of 2026-12-20

**Status:** PROSPECTIVE_OBSERVATION_30_TO_89_DAYS. **No real orders.**

**UTC evaluation:** 2026-11-14 through 2026-12-20; 37 complete daily candles. USD, Bitstamp Spot only.

| Instrument / portfolio | HOLD % | FAST EMA5/13 % | SLOW EMA10/30 % |
|---|---:|---:|---:|
| BTC/USD | -32.187 | +0.000 | +0.000 |
| ETH/USD | -20.343 | -1.772 | +0.000 |
| 50/50 (two independent equal sleeves) | -26.265 | -0.886 | +0.000 |

All returns are **net of assumed fee 0.10% + slippage 0.05% per side**, not executed returns.

| Asset/portfolio and method | Max DD % | Orders | Cost ×2 return % |
|---|---:|---:|---:|
| BTC HOLD | -37.128 | 1 | -32.391 |
| BTC FAST | 0.000 | 0 | +0.000 |
| BTC SLOW | 0.000 | 0 | +0.000 |
| ETH HOLD | -31.337 | 1 | -20.582 |
| ETH FAST | -1.772 | 1 | -2.066 |
| ETH SLOW | 0.000 | 0 | +0.000 |
| 50/50 HOLD | -34.232 | 2 | -26.486 |
| 50/50 FAST | -0.886 | 1 | -1.033 |
| 50/50 SLOW | 0.000 | 0 | +0.000 |

## Evidence and validity
- Frozen protocol predates the retrieval performed by this workflow. For 1–12 Nov, price days still **predate protocol**: this is a **later-period retrospective diagnostic**, not a prospective trial.
- Forward cohort uses only **fully closed** UTC days on or after 2026-11-13, with EMA warmed from original historical sources, and no configuration changes.
- Frozen historical SHA256 and full 2024–October 2026 reference replay verified independently for BTC and ETH.
- Official Bitstamp public OHLC API responses, timestamps, source-body hashes, selected daily prices, strategy actions, liquidation valuations and stress tests are in the adjacent JSON.
- Unknown market impact, spread, connectivity, trade latency, minima and taxes prohibit any claim of actual execution.
- No intervention in Administrator, Operator, Trader, Bridge, or private accounts.

**Decision:** No method should be selected or promoted from fewer than 90 prospective complete daily candles. Even 90 observations would remain preliminary.
