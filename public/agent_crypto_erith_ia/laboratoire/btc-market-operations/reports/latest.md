# Seven Heaven — suivi public BTC : 2026-12-08T05:14:37Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-07T05:14:37Z au 2026-12-08T05:14:37Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-08T04:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 130 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 22 événements BTC ; relevé source 2026-12-08T00:04:44.512984+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 60 | 2 |
| binance | 34 | 2 |
| okx | 36 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-07T17:00:00Z | 47452.4 | 47304.5 | 49.92859797 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T18:00:00Z | 47300.8 | 47460.7 | 69.05154232 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T19:00:00Z | 47460.4 | 47650.9 | 40.60156442 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T20:00:00Z | 47650.5 | 47673.6 | 34.75000267 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T21:00:00Z | 47670.2 | 47681.2 | 80.35053282 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T22:00:00Z | 47674.7 | 47679.2 | 21.39236196 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-07T23:00:00Z | 47691.4 | 47410.9 | 34.30628915 | 57 | SAMPLED_WITH_GAPS |
| 2026-12-08T00:00:00Z | 47397.7 | 46929.5 | 44.22178962 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T01:00:00Z | 46931.3 | 46870.8 | 16.38684726 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T02:00:00Z | 46858.9 | 46802.6 | 23.48993293 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T03:00:00Z | 46802.4 | 47029.2 | 15.10143934 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T04:00:00Z | 47019.9 | 47282.8 | 9.18059657 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-05T06:00:00Z au 2026-12-08T04:00:00Z.
- Dernière clôture : 47282.8 USDC/BTC ; EMA 5 : 47125.63 ; EMA 13 : 47216.57 ; EMA 34 : 46871.06 USDC.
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
