# Seven Heaven — suivi public BTC : 2026-12-10T07:00:46Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-09T07:00:46Z au 2026-12-10T07:00:46Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-10T06:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 330 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 18 événements BTC ; relevé source 2026-12-09T22:48:19.557837+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 206 | 1 |
| binance | 72 | 1 |
| okx | 52 | 1 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-09T19:00:00Z | 50903.5 | 49911.1 | 210.87411656 | 329 | SAMPLED_WITH_GAPS |
| 2026-12-09T20:00:00Z | 49911.1 | 50138 | 184.28524654 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T21:00:00Z | 50136.1 | 49993.4 | 57.14654571 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T22:00:00Z | 49995.8 | 50354.9 | 24.94786015 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T23:00:00Z | 50356.8 | 50418.6 | 35.2479459 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T00:00:00Z | 50426.6 | 49731.3 | 16.94014856 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T01:00:00Z | 49731.3 | 48873.5 | 52.11657772 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T02:00:00Z | 48878.4 | 48925.8 | 17.03118359 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T03:00:00Z | 48919 | 48884.2 | 16.7595931 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T04:00:00Z | 48880 | 48795.8 | 14.50653791 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T05:00:00Z | 48800 | 48640.5 | 30.25742965 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T06:00:00Z | 48636.5 | 48814.6 | 14.04682141 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-07T08:00:00Z au 2026-12-10T06:00:00Z.
- Dernière clôture : 48814.6 USDC/BTC ; EMA 5 : 48903.46 ; EMA 13 : 49246.08 ; EMA 34 : 48975.29 USDC.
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
