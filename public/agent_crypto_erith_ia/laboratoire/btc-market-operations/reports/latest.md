# Seven Heaven — suivi public BTC : 2026-12-06T13:45:38Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-05T13:45:38Z au 2026-12-06T13:45:38Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-06T12:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 164 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-12-06T10:57:42.859156+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 58 | 3 |
| binance | 61 | 3 |
| okx | 45 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-06T01:00:00Z | 43099.3 | 43495.5 | 31.73483901 | 52 | SAMPLED_WITH_GAPS |
| 2026-12-06T02:00:00Z | 43497.2 | 43702.9 | 26.47845699 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T03:00:00Z | 43698.4 | 44102.7 | 33.23916476 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T04:00:00Z | 44098.5 | 44001.1 | 29.58557287 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T05:00:00Z | 44002.9 | 43947.7 | 15.29998329 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T06:00:00Z | 43939.3 | 43584.8 | 23.55189098 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T07:00:00Z | 43586.3 | 43970.9 | 47.8180024 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T08:00:00Z | 43970.9 | 43936.6 | 32.1948404 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-06T09:00:00Z | 43930.9 | 44585.3 | 150.61740058 | 78 | SAMPLED_WITH_GAPS |
| 2026-12-06T10:00:00Z | 44583.7 | 44920.9 | 94.22856595 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T11:00:00Z | 44915.8 | 44951.1 | 82.43503391 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T12:00:00Z | 44951.2 | 46456.3 | 365.16369458 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-03T14:00:00Z au 2026-12-06T12:00:00Z.
- Dernière clôture : 46456.3 USDC/BTC ; EMA 5 : 45196.23 ; EMA 13 : 44464.88 ; EMA 34 : 44814.76 USDC.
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
