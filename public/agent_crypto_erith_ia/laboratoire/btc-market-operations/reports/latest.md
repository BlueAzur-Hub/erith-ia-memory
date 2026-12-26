# Seven Heaven — suivi public BTC : 2026-12-26T23:49:36Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-25T23:49:36Z au 2026-12-26T23:49:36Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-26T22:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 6 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-12-26T20:30:36.293091+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 1 | 5 |
| binance | 2 | 5 |
| okx | 3 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-26T11:00:00Z | 49349.2 | 49246.6 | 13.68961226 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T12:00:00Z | 49243.2 | 49221.2 | 10.17194094 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T13:00:00Z | 49217 | 49413 | 21.01775382 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T14:00:00Z | 49409.2 | 49300 | 15.69372196 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T15:00:00Z | 49298.5 | 49345.7 | 15.17623067 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-26T16:00:00Z | 49346.8 | 49326.9 | 17.15536863 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T17:00:00Z | 49321.5 | 49342.3 | 8.96418885 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T18:00:00Z | 49354.4 | 49600.2 | 59.3659819 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T19:00:00Z | 49592.3 | 49464.9 | 51.5077139 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-26T20:00:00Z | 49464.9 | 49404.2 | 7.67563875 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T21:00:00Z | 49417.2 | 49191.7 | 18.37838643 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T22:00:00Z | 49191.8 | 49226.8 | 32.21076179 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-24T00:00:00Z au 2026-12-26T22:00:00Z.
- Dernière clôture : 49226.8 USDC/BTC ; EMA 5 : 49305.6 ; EMA 13 : 49325.56 ; EMA 34 : 49289.46 USDC.
- Structure horaire observée : **STRUCTURE_HORAIRE_MIXTE**.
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
