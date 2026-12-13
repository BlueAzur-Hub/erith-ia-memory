# Seven Heaven — suivi public BTC : 2026-12-13T01:22:35Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-12T01:22:35Z au 2026-12-13T01:22:35Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-13T00:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 2 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 1 événements BTC ; relevé source 2026-12-12T11:32:23.726113+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 0 | 1 |
| binance | 2 | 1 |
| okx | 0 | 1 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-12T13:00:00Z | 47740.5 | 47834.5 | 20.78343608 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T14:00:00Z | 47834.6 | 48010.9 | 49.03713886 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T15:00:00Z | 48011 | 48097.6 | 18.33779757 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T16:00:00Z | 48086.2 | 47963.1 | 17.04310882 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T17:00:00Z | 47967.7 | 47887.4 | 19.79512551 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T18:00:00Z | 47871.8 | 47658.8 | 13.26714166 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T19:00:00Z | 47664.7 | 47763.9 | 8.36823891 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T20:00:00Z | 47763.9 | 47798.1 | 6.98284366 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T21:00:00Z | 47806.7 | 47994.8 | 10.88972496 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T22:00:00Z | 47994.5 | 48033 | 13.31045549 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T23:00:00Z | 48031.8 | 47608.5 | 28.19819395 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T00:00:00Z | 47613.2 | 47714.4 | 6.5810664 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-10T02:00:00Z au 2026-12-13T00:00:00Z.
- Dernière clôture : 47714.4 USDC/BTC ; EMA 5 : 47783.45 ; EMA 13 : 47772.99 ; EMA 34 : 47592.04 USDC.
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
