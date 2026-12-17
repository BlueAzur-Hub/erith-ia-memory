# Seven Heaven — suivi public BTC : 2026-12-17T01:29:19Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-16T01:29:19Z au 2026-12-17T01:29:19Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-17T00:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 167 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 9 événements BTC ; relevé source 2026-12-16T21:57:11.697784+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 109 | 3 |
| binance | 37 | 3 |
| okx | 21 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-16T13:00:00Z | 44052.6 | 43752.3 | 40.86548307 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T14:00:00Z | 43752 | 43405.6 | 110.61858864 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T15:00:00Z | 43415.9 | 42800.1 | 244.26979638 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T16:00:00Z | 42801.1 | 42826.1 | 151.8802929 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T17:00:00Z | 42826.1 | 42659 | 41.97415272 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T18:00:00Z | 42659 | 43374.6 | 127.97741675 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-16T19:00:00Z | 43367.7 | 43741.8 | 121.38545528 | 4 | SAMPLED_WITH_GAPS |
| 2026-12-16T20:00:00Z | 43735.9 | 43768.2 | 166.39412573 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T21:00:00Z | 43781.5 | 43910.8 | 204.98447782 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T22:00:00Z | 43920.9 | 43861.4 | 152.7791321 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-16T23:00:00Z | 43857.6 | 43986.8 | 76.12335166 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T00:00:00Z | 43992 | 44318.3 | 42.49926221 | 0 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-14T02:00:00Z au 2026-12-17T00:00:00Z.
- Dernière clôture : 44318.3 USDC/BTC ; EMA 5 : 43972.87 ; EMA 13 : 43818.13 ; EMA 34 : 44252.64 USDC.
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
