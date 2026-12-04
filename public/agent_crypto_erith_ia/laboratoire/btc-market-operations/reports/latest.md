# Seven Heaven — suivi public BTC : 2026-12-04T22:39:01Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-03T22:39:01Z au 2026-12-04T22:39:01Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-04T21:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 123 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 11 événements BTC ; relevé source 2026-12-04T15:24:34.986139+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 31 | 2 |
| binance | 61 | 2 |
| okx | 31 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-04T10:00:00Z | 50432.1 | 51194.4 | 140.86038869 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T11:00:00Z | 51200.8 | 51061.4 | 45.03881742 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T12:00:00Z | 51056.3 | 51915.2 | 78.10795309 | 2 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T13:00:00Z | 51913.2 | 51841.8 | 100.34120219 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T14:00:00Z | 51842.6 | 51419.3 | 148.90979148 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T15:00:00Z | 51429.6 | 51104.5 | 120.83785412 | 6 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T16:00:00Z | 51090.3 | 50632 | 56.50255322 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T17:00:00Z | 50646.6 | 50119.9 | 91.48676807 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T18:00:00Z | 50117.9 | 48940.1 | 441.54105565 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T19:00:00Z | 48948.4 | 48699.3 | 268.88623944 | 65 | SAMPLED_WITH_GAPS |
| 2026-12-04T20:00:00Z | 48711.9 | 48713.9 | 427.39957552 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T21:00:00Z | 48712 | 48000 | 98.55774943 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-01T23:00:00Z au 2026-12-04T21:00:00Z.
- Dernière clôture : 48000.0 USDC/BTC ; EMA 5 : 48904.68 ; EMA 13 : 49987.85 ; EMA 34 : 51845.58 USDC.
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
