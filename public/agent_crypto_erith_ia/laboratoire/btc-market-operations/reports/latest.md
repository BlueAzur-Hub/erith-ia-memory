# Seven Heaven — suivi public BTC : 2026-12-26T08:51:24Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-25T08:51:24Z au 2026-12-26T08:51:24Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-26T07:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 16 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 7 événements BTC ; relevé source 2026-12-26T02:40:12.842969+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 5 | 4 |
| binance | 11 | 4 |
| okx | 0 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-25T20:00:00Z | 49435.7 | 49369.9 | 23.81924658 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T21:00:00Z | 49372.6 | 49796.2 | 110.15938783 | 15 | SAMPLED_WITH_GAPS |
| 2026-12-25T22:00:00Z | 49796.1 | 49905.4 | 99.17246749 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T23:00:00Z | 49905.4 | 49881.1 | 85.6639876 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T00:00:00Z | 49880.6 | 49883.1 | 22.01819936 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T01:00:00Z | 49883.1 | 49985.7 | 14.06038615 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-26T02:00:00Z | 49985.7 | 49512 | 22.09709053 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T03:00:00Z | 49502.5 | 49000.3 | 35.93410084 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T04:00:00Z | 48995.6 | 49067.2 | 22.10300125 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T05:00:00Z | 49058.9 | 48976.4 | 13.13914156 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T06:00:00Z | 48978.7 | 48940.1 | 5.86300169 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T07:00:00Z | 48944.3 | 49191.9 | 17.50473792 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-23T09:00:00Z au 2026-12-26T07:00:00Z.
- Dernière clôture : 49191.9 USDC/BTC ; EMA 5 : 49151.57 ; EMA 13 : 49353.73 ; EMA 34 : 49273.75 USDC.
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
