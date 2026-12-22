# Seven Heaven — suivi public BTC : 2026-12-22T02:18:01Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-21T02:18:01Z au 2026-12-22T02:18:01Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-22T01:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 10 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 11 événements BTC ; relevé source 2026-12-22T01:02:20.438209+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 3 | 3 |
| binance | 7 | 3 |
| okx | 0 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-21T14:00:00Z | 45133.8 | 45022.7 | 173.50277591 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T15:00:00Z | 45032.9 | 45144.9 | 57.08937251 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T16:00:00Z | 45149 | 45200.3 | 55.38322814 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T17:00:00Z | 45203.1 | 44832.4 | 27.83625122 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-21T18:00:00Z | 44831.4 | 44798.4 | 18.74715742 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-21T19:00:00Z | 44795.5 | 44776.1 | 29.33653554 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T20:00:00Z | 44778.9 | 44671 | 65.22414757 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T21:00:00Z | 44665.4 | 44874.6 | 26.16910913 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T22:00:00Z | 44885.4 | 45086.9 | 30.4043456 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T23:00:00Z | 45085.1 | 45005.1 | 15.29537052 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T00:00:00Z | 45002.3 | 44991.5 | 8.21749753 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-22T01:00:00Z | 44989.7 | 45048.2 | 13.29454373 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-19T03:00:00Z au 2026-12-22T01:00:00Z.
- Dernière clôture : 45048.2 USDC/BTC ; EMA 5 : 44992.24 ; EMA 13 : 45041.51 ; EMA 34 : 45471.58 USDC.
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
