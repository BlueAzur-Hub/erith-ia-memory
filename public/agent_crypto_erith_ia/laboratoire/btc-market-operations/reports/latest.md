# Seven Heaven — suivi public BTC : 2026-12-25T20:43:26Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-24T20:43:26Z au 2026-12-25T20:43:26Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-25T19:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 5 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 0 événements BTC ; relevé source 2026-12-25T02:47:50.239843+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 1 | 4 |
| binance | 3 | 4 |
| okx | 1 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-25T08:00:00Z | 49824.3 | 50055.7 | 48.49211037 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T09:00:00Z | 50047.7 | 50366.7 | 113.35176538 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-25T10:00:00Z | 50370.5 | 50402.2 | 97.83271338 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T11:00:00Z | 50401 | 50319.4 | 38.47064036 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T12:00:00Z | 50319.4 | 50250.8 | 21.44215889 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T13:00:00Z | 50247.5 | 49748 | 176.30577592 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T14:00:00Z | 49754.8 | 49455 | 44.41545517 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T15:00:00Z | 49462 | 49451.4 | 41.01389591 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T16:00:00Z | 49446.5 | 49525.3 | 19.90290914 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-25T17:00:00Z | 49525.2 | 49380.1 | 15.9176918 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T18:00:00Z | 49380.1 | 49477.6 | 17.17306535 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T19:00:00Z | 49464.5 | 49435.6 | 9.02427007 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-22T21:00:00Z au 2026-12-25T19:00:00Z.
- Dernière clôture : 49435.6 USDC/BTC ; EMA 5 : 49501.59 ; EMA 13 : 49600.79 ; EMA 34 : 49229.83 USDC.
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
