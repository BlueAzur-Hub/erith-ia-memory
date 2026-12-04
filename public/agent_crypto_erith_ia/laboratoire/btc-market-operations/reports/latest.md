# Seven Heaven — suivi public BTC : 2026-12-04T15:08:51Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-03T15:08:51Z au 2026-12-04T15:08:51Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-04T14:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 357 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 10 événements BTC ; relevé source 2026-12-04T06:23:35.126719+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 191 | 2 |
| binance | 97 | 2 |
| okx | 69 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-04T03:00:00Z | 51931.8 | 51962 | 23.93526703 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T04:00:00Z | 51973.3 | 51583.1 | 57.77631751 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T05:00:00Z | 51596.3 | 51450.6 | 41.49096721 | 1 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T06:00:00Z | 51437.9 | 51399.6 | 70.04894116 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T07:00:00Z | 51399.6 | 50558.4 | 283.16765552 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T08:00:00Z | 50558.4 | 51110.2 | 239.97442061 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T09:00:00Z | 51107.4 | 50442.2 | 53.37264833 | 49 | SAMPLED_WITH_GAPS |
| 2026-12-04T10:00:00Z | 50432.1 | 51194.4 | 140.86038869 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T11:00:00Z | 51200.8 | 51061.4 | 45.03881742 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T12:00:00Z | 51056.3 | 51915.2 | 78.10795309 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T13:00:00Z | 51913.2 | 51841.8 | 100.34120219 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T14:00:00Z | 51842.6 | 51419.3 | 148.90979148 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-01T16:00:00Z au 2026-12-04T14:00:00Z.
- Dernière clôture : 51419.3 USDC/BTC ; EMA 5 : 51479.07 ; EMA 13 : 51616.1 ; EMA 34 : 53086.15 USDC.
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
