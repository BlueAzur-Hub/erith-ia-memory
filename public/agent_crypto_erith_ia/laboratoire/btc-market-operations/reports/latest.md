# Seven Heaven — suivi public BTC : 2026-12-29T04:46:39Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-28T04:46:39Z au 2026-12-29T04:46:39Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-29T03:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 24 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 11 événements BTC ; relevé source 2026-12-28T23:01:29.024132+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 3 | 3 |
| binance | 10 | 3 |
| okx | 11 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-28T16:00:00Z | 48517 | 48612.9 | 122.1076846 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T17:00:00Z | 48607.2 | 48566.9 | 24.78204726 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T18:00:00Z | 48572.8 | 48424.3 | 28.3135791 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T19:00:00Z | 48426.8 | 48562.8 | 15.64988763 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-28T20:00:00Z | 48555.4 | 48636.7 | 116.657019 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T21:00:00Z | 48633.4 | 48600.4 | 80.03727217 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T22:00:00Z | 48600.2 | 48677.2 | 43.39975393 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T23:00:00Z | 48676.1 | 48983.7 | 92.48937525 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T00:00:00Z | 48980.2 | 48903.6 | 55.08376444 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T01:00:00Z | 48908.1 | 48933.3 | 81.84952923 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T02:00:00Z | 48934.8 | 48861.3 | 156.2845581 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-29T03:00:00Z | 48855.4 | 49110.9 | 255.86712059 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-26T05:00:00Z au 2026-12-29T03:00:00Z.
- Dernière clôture : 49110.9 USDC/BTC ; EMA 5 : 48933.7 ; EMA 13 : 48778.68 ; EMA 34 : 48807.4 USDC.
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
