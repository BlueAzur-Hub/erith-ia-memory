# Seven Heaven — suivi public BTC : 2026-12-17T08:39:15Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-16T08:39:15Z au 2026-12-17T08:39:15Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-17T07:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 200 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 9 événements BTC ; relevé source 2026-12-17T02:51:50.235673+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 131 | 3 |
| binance | 43 | 3 |
| okx | 26 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-16T20:00:00Z | 43735.9 | 43768.2 | 166.39412573 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T21:00:00Z | 43781.5 | 43910.8 | 204.98447782 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T22:00:00Z | 43920.9 | 43861.4 | 152.7791321 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T23:00:00Z | 43857.6 | 43986.8 | 76.12335166 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T00:00:00Z | 43992 | 44318.3 | 42.49926221 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-17T01:00:00Z | 44321 | 44994.5 | 82.5761984 | 159 | SAMPLED_WITH_GAPS |
| 2026-12-17T02:00:00Z | 44980 | 44703.5 | 39.80769196 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T03:00:00Z | 44719.9 | 45075.1 | 32.22098865 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T04:00:00Z | 45059.8 | 44973 | 22.42176551 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T05:00:00Z | 44972.3 | 45051.5 | 42.70112801 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T06:00:00Z | 45044.6 | 45061.7 | 138.41069348 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T07:00:00Z | 45064.5 | 45179.9 | 85.80048505 | 35 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-14T09:00:00Z au 2026-12-17T07:00:00Z.
- Dernière clôture : 45179.9 USDC/BTC ; EMA 5 : 45010.29 ; EMA 13 : 44620.37 ; EMA 34 : 44495.81 USDC.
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
