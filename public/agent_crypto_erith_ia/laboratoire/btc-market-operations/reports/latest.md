# Seven Heaven — suivi public BTC : 2026-12-22T17:01:09Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-21T17:01:09Z au 2026-12-22T17:01:09Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-22T16:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 14 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 11 événements BTC ; relevé source 2026-12-22T16:13:54.157291+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 5 | 4 |
| binance | 5 | 4 |
| okx | 4 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-22T05:00:00Z | 45581.2 | 44750.1 | 39.72934021 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T06:00:00Z | 44754.1 | 44816.6 | 16.9635534 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T07:00:00Z | 44815.4 | 44921.3 | 13.69159659 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-22T08:00:00Z | 44916.3 | 45493.7 | 83.99840337 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T09:00:00Z | 45500.9 | 45329.9 | 28.52560483 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T10:00:00Z | 45345 | 45571 | 36.36808042 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T11:00:00Z | 45569.3 | 45228.5 | 20.84456372 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T12:00:00Z | 45236.2 | 45191.6 | 28.05412173 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T13:00:00Z | 45191.1 | 45111.3 | 23.96001976 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T14:00:00Z | 45113 | 45449.8 | 79.63009041 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T15:00:00Z | 45450.5 | 45527.9 | 20.34139143 | 11 | SAMPLED_WITH_GAPS |
| 2026-12-22T16:00:00Z | 45529.7 | 45332 | 11.71132392 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-19T18:00:00Z au 2026-12-22T16:00:00Z.
- Dernière clôture : 45332.0 USDC/BTC ; EMA 5 : 45358.46 ; EMA 13 : 45292.93 ; EMA 34 : 45378.37 USDC.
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
