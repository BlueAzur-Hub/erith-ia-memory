# Seven Heaven — suivi public BTC : 2026-12-03T05:25:52Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-02T05:25:52Z au 2026-12-03T05:25:52Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-03T04:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 2 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 0 événements BTC ; relevé source 2026-12-02T05:02:42.272473+00:00.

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
| 2026-12-02T17:00:00Z | 59694.4 | 59517.5 | 69.87132424 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T18:00:00Z | 59510.3 | 59361.3 | 19.9328962 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T19:00:00Z | 59355.4 | 59748.5 | 34.7980767 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T20:00:00Z | 59748.5 | 59601.9 | 91.39064839 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T21:00:00Z | 59593.5 | 59110.1 | 61.96660805 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T22:00:00Z | 59102.3 | 59149 | 64.8740755 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T23:00:00Z | 59148 | 58872.6 | 91.77267216 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-03T00:00:00Z | 58872.7 | 59200.2 | 34.15411435 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-03T01:00:00Z | 59212.4 | 59462.3 | 27.49149227 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-03T02:00:00Z | 59465.2 | 59254.6 | 21.86105377 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-03T03:00:00Z | 59254.7 | 59313.9 | 28.71337153 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-03T04:00:00Z | 59315.4 | 58636.5 | 38.98554686 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-11-30T06:00:00Z au 2026-12-03T04:00:00Z.
- Dernière clôture : 58636.5 USDC/BTC ; EMA 5 : 59069.95 ; EMA 13 : 59279.73 ; EMA 34 : 59546.9 USDC.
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
