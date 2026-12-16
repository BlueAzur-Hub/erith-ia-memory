# Seven Heaven — suivi public BTC : 2026-12-16T19:59:59Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-15T19:59:59Z au 2026-12-16T19:59:59Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-16T18:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 8 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 4 événements BTC ; relevé source 2026-12-16T12:55:30.053915+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 0 | 2 |
| binance | 6 | 2 |
| okx | 2 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-16T07:00:00Z | 44350.1 | 44526 | 46.54829096 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T08:00:00Z | 44525.9 | 44201.9 | 70.93222313 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-16T09:00:00Z | 44205.7 | 43771.6 | 74.29876043 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T10:00:00Z | 43770.4 | 43689.1 | 88.28383728 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T11:00:00Z | 43678.6 | 43922.5 | 19.30929208 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T12:00:00Z | 43934.3 | 44045 | 25.99100456 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T13:00:00Z | 44052.6 | 43752.3 | 40.86548307 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T14:00:00Z | 43752 | 43405.6 | 110.61858864 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T15:00:00Z | 43415.9 | 42800.1 | 244.26979638 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T16:00:00Z | 42801.1 | 42826.1 | 151.8802929 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T17:00:00Z | 42826.1 | 42659 | 41.97415272 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T18:00:00Z | 42659 | 43374.6 | 127.97741675 | 2 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-13T20:00:00Z au 2026-12-16T18:00:00Z.
- Dernière clôture : 43374.6 USDC/BTC ; EMA 5 : 43153.01 ; EMA 13 : 43575.81 ; EMA 34 : 44373.08 USDC.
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
