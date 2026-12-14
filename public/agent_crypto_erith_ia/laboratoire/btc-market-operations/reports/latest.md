# Seven Heaven — suivi public BTC : 2026-12-14T05:47:11Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-13T05:47:11Z au 2026-12-14T05:47:11Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-14T04:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 3 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 2 événements BTC ; relevé source 2026-12-13T18:31:44.041557+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 0 | 1 |
| binance | 3 | 1 |
| okx | 0 | 1 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-13T17:00:00Z | 47636.6 | 47972.7 | 59.37704909 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T18:00:00Z | 47973.4 | 47958.5 | 50.66917974 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T19:00:00Z | 47962.7 | 47950 | 71.6791376 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T20:00:00Z | 47950.1 | 47923 | 18.80295878 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T21:00:00Z | 47923 | 47873.8 | 13.06909795 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T22:00:00Z | 47874.1 | 47812.3 | 28.77750474 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T23:00:00Z | 47813.6 | 47581.9 | 16.36526346 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T00:00:00Z | 47579.6 | 47695.7 | 16.49560801 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T01:00:00Z | 47694.3 | 47136.3 | 37.31560308 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T02:00:00Z | 47155.1 | 47655.8 | 29.62967852 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T03:00:00Z | 47666.6 | 47340.1 | 63.3804216 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T04:00:00Z | 47333.3 | 47273.3 | 29.83815759 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-11T06:00:00Z au 2026-12-14T04:00:00Z.
- Dernière clôture : 47273.3 USDC/BTC ; EMA 5 : 47425.13 ; EMA 13 : 47609.63 ; EMA 34 : 47686.66 USDC.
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
