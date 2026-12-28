# Seven Heaven — suivi public BTC : 2026-12-28T02:59:41Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-27T02:59:41Z au 2026-12-28T02:59:41Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-28T01:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 44 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 2 événements BTC ; relevé source 2026-12-27T23:18:30.708164+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 15 | 4 |
| binance | 17 | 4 |
| okx | 12 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-27T14:00:00Z | 49569.9 | 49820.4 | 35.13359881 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T15:00:00Z | 49820.4 | 49919.2 | 10.50729576 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T16:00:00Z | 49910.4 | 49874.8 | 22.79712984 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-27T17:00:00Z | 49879 | 50164.2 | 38.51733023 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T18:00:00Z | 50156.3 | 50190.2 | 23.38359356 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T19:00:00Z | 50170.3 | 50178.2 | 8.43806924 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T20:00:00Z | 50171.6 | 49740 | 64.32513901 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T21:00:00Z | 49729.6 | 49635.8 | 53.30957316 | 16 | SAMPLED_WITH_GAPS |
| 2026-12-27T22:00:00Z | 49635.8 | 49555 | 108.04182719 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T23:00:00Z | 49550.2 | 49261.3 | 42.4360501 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T00:00:00Z | 49261.2 | 49187.4 | 16.01894899 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T01:00:00Z | 49194.1 | 48780.4 | 51.81306128 | 18 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-25T03:00:00Z au 2026-12-28T01:00:00Z.
- Dernière clôture : 48780.4 USDC/BTC ; EMA 5 : 49230.54 ; EMA 13 : 49510.26 ; EMA 34 : 49560.23 USDC.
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
