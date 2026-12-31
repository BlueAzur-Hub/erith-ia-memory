# Seven Heaven — suivi public BTC : 2026-12-31T00:32:38Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-30T00:32:38Z au 2026-12-31T00:32:38Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-30T23:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 62 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 15 événements BTC ; relevé source 2026-12-31T00:07:32.647291+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 15 | 4 |
| binance | 24 | 4 |
| okx | 23 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-30T12:00:00Z | 48641.7 | 48639.3 | 21.78951358 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T13:00:00Z | 48637.3 | 48770.9 | 16.1580205 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T14:00:00Z | 48771.3 | 49078 | 59.33652996 | 3 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T15:00:00Z | 49084.7 | 48845.8 | 41.97199365 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T16:00:00Z | 48848.3 | 48647.4 | 14.56232112 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T17:00:00Z | 48647.4 | 48377.1 | 29.6886431 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T18:00:00Z | 48373.5 | 48284.9 | 25.36052329 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-30T19:00:00Z | 48295.5 | 48372.9 | 30.08390729 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T20:00:00Z | 48364.9 | 48242.4 | 29.15991091 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T21:00:00Z | 48233.5 | 48827.3 | 43.54314123 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T22:00:00Z | 48821.5 | 49586.1 | 125.86070596 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T23:00:00Z | 49600.2 | 49949 | 64.72109723 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-28T01:00:00Z au 2026-12-30T23:00:00Z.
- Dernière clôture : 49949.0 USDC/BTC ; EMA 5 : 49241.57 ; EMA 13 : 48870.01 ; EMA 34 : 48620.52 USDC.
- Structure horaire observée : **ALIGNEMENT_HAUSSIER_HORAIRE**.
- **Stratégie Swing Trading NON validée** : cet échantillon horaire ne démontre ni rentabilité, ni règles de sortie, ni tenue sur plusieurs jours. Aucun conseil d'achat ou de vente.

## Restrictions

- GitHub cron may be delayed or dropped; no 24/7 claim
- Derivatives subscriptions are partial or venue-sampled; not market totals
- No recorded feed event does not imply no liquidation
- News event timestamp is not proof of a price catalyst
- Exchange original market samples not cryptographically signed
- Spot quote USDC is not derivatives notional USDT
- Not personal financial advice and never an order

Fichiers sources : `../spot-hourly/`, `../../liquidation-monitor/observations/` et `../../../data/news/latest.json`.
