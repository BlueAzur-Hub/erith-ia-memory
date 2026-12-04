# Seven Heaven — suivi public BTC : 2026-12-04T06:12:35Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-03T06:12:35Z au 2026-12-04T06:12:35Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-04T05:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 330 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 0 événements BTC ; relevé source 2026-12-03T05:41:39.437051+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 180 | 1 |
| binance | 69 | 1 |
| okx | 81 | 1 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-03T18:00:00Z | 52769.4 | 51806.6 | 179.13977277 | 292 | SAMPLED_WITH_GAPS |
| 2026-12-03T19:00:00Z | 51829.6 | 51289.2 | 171.73447558 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-03T20:00:00Z | 51297.9 | 52481.9 | 246.77112915 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-03T21:00:00Z | 52481.9 | 53678.4 | 393.68178381 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-03T22:00:00Z | 53679.6 | 53652.6 | 236.89044194 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-03T23:00:00Z | 53647.3 | 52779.9 | 114.8496085 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T00:00:00Z | 52777 | 52794.9 | 41.58646166 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T01:00:00Z | 52801.1 | 52453.7 | 45.06525224 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T02:00:00Z | 52458.9 | 51936.9 | 92.05613112 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T03:00:00Z | 51931.8 | 51962 | 23.93526703 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T04:00:00Z | 51973.3 | 51583.1 | 57.77631751 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T05:00:00Z | 51596.3 | 51450.6 | 41.49096721 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-01T07:00:00Z au 2026-12-04T05:00:00Z.
- Dernière clôture : 51450.6 USDC/BTC ; EMA 5 : 51863.55 ; EMA 13 : 52489.52 ; EMA 34 : 54372.98 USDC.
- Structure horaire observée : **ALIGNEMENT_BAISSIER_HORAIRE**.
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
