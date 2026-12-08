# Seven Heaven — suivi public BTC : 2026-12-08T16:57:45Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-07T16:57:45Z au 2026-12-08T16:57:45Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-08T15:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 117 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 14 événements BTC ; relevé source 2026-12-08T11:19:23.723764+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 52 | 2 |
| binance | 38 | 2 |
| okx | 27 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-08T04:00:00Z | 47019.9 | 47282.8 | 9.18059657 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T05:00:00Z | 47274.1 | 47523.7 | 21.56273681 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T06:00:00Z | 47523.6 | 47578.7 | 17.97155888 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T07:00:00Z | 47576.3 | 47593 | 12.49727422 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T08:00:00Z | 47590.6 | 47783.6 | 29.73918179 | 59 | SAMPLED_WITH_GAPS |
| 2026-12-08T09:00:00Z | 47781.1 | 47513.4 | 66.59668381 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T10:00:00Z | 47513.3 | 47548.7 | 17.8675083 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T11:00:00Z | 47536 | 47850.2 | 18.4674957 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T12:00:00Z | 47853.6 | 47620.3 | 21.70794416 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T13:00:00Z | 47621.4 | 47623.3 | 70.98232955 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T14:00:00Z | 47623.3 | 46684.5 | 50.96709019 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T15:00:00Z | 46689.4 | 46353.1 | 79.28575678 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-05T17:00:00Z au 2026-12-08T15:00:00Z.
- Dernière clôture : 46353.1 USDC/BTC ; EMA 5 : 46995.45 ; EMA 13 : 47260.21 ; EMA 34 : 47082.74 USDC.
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
