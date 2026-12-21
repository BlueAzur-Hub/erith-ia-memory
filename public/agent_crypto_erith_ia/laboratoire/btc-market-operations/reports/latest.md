# Seven Heaven — suivi public BTC : 2026-12-21T20:21:20Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-20T20:21:20Z au 2026-12-21T20:21:20Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-21T19:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 199 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 10 événements BTC ; relevé source 2026-12-21T18:15:14.755303+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 121 | 4 |
| binance | 50 | 4 |
| okx | 28 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-21T08:00:00Z | 45949.8 | 45272 | 63.14979617 | 9 | SAMPLED_WITH_GAPS |
| 2026-12-21T09:00:00Z | 45289.1 | 45312.3 | 21.49016396 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T10:00:00Z | 45310.8 | 45097.6 | 38.32587918 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T11:00:00Z | 45092.1 | 45126.6 | 36.44979989 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T12:00:00Z | 45128.3 | 45018.6 | 10.98765629 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T13:00:00Z | 45039.5 | 45137.3 | 16.77479683 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T14:00:00Z | 45133.8 | 45022.7 | 173.50277591 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T15:00:00Z | 45032.9 | 45144.9 | 57.08937251 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T16:00:00Z | 45149 | 45200.3 | 55.38322814 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T17:00:00Z | 45203.1 | 44832.4 | 27.83625122 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-21T18:00:00Z | 44831.4 | 44798.4 | 18.74715742 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-21T19:00:00Z | 44795.5 | 44776.1 | 29.33653554 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-18T21:00:00Z au 2026-12-21T19:00:00Z.
- Dernière clôture : 44776.1 USDC/BTC ; EMA 5 : 44902.3 ; EMA 13 : 45148.05 ; EMA 34 : 45665.75 USDC.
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
