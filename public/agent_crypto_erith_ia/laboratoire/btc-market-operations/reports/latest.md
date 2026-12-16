# Seven Heaven — suivi public BTC : 2026-12-16T09:55:05Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-15T09:55:05Z au 2026-12-16T09:55:05Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-16T08:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 12 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 8 événements BTC ; relevé source 2026-12-16T01:36:46.367078+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 1 | 2 |
| binance | 4 | 2 |
| okx | 7 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-15T21:00:00Z | 45377.6 | 45188.7 | 20.4172409 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T22:00:00Z | 45188.7 | 45016.8 | 96.43088187 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T23:00:00Z | 45023.9 | 44247.5 | 52.81386676 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T00:00:00Z | 44246.6 | 44417.1 | 53.42706008 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T01:00:00Z | 44424.7 | 44567.2 | 23.13192216 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T02:00:00Z | 44557.4 | 44790 | 32.62852732 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T03:00:00Z | 44790 | 44776.7 | 16.0136777 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T04:00:00Z | 44779.7 | 45003.5 | 13.75129406 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T05:00:00Z | 45000.3 | 44713.8 | 15.91945023 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T06:00:00Z | 44714.5 | 44350 | 30.61278644 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T07:00:00Z | 44350.1 | 44526 | 46.54829096 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T08:00:00Z | 44525.9 | 44201.9 | 70.93222313 | 2 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-13T10:00:00Z au 2026-12-16T08:00:00Z.
- Dernière clôture : 44201.9 USDC/BTC ; EMA 5 : 44468.84 ; EMA 13 : 44677.45 ; EMA 34 : 45141.02 USDC.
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
