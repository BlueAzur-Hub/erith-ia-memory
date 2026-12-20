# Seven Heaven — suivi public BTC : 2026-12-20T06:42:29Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-19T06:42:29Z au 2026-12-20T06:42:29Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-20T05:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 40 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 0 événements BTC ; relevé source 2026-12-18T19:19:09.312683+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 11 | 5 |
| binance | 19 | 5 |
| okx | 10 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-19T18:00:00Z | 46824.7 | 46835.9 | 29.22978291 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T19:00:00Z | 46836 | 46888.9 | 16.15729604 | 4 | SAMPLED_WITH_GAPS |
| 2026-12-19T20:00:00Z | 46899.1 | 46952.5 | 24.15744678 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T21:00:00Z | 46961.2 | 47193.7 | 28.77124406 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T22:00:00Z | 47193.6 | 47140.5 | 16.47807237 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T23:00:00Z | 47140.2 | 47063.6 | 21.24745508 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-20T00:00:00Z | 47053.6 | 46956.7 | 10.44981276 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T01:00:00Z | 46951.3 | 46965 | 6.98046451 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-20T02:00:00Z | 46982.1 | 46637.5 | 13.7761386 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-20T03:00:00Z | 46639.4 | 46492.2 | 93.36600571 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T04:00:00Z | 46475.3 | 46358.6 | 6.7290737 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T05:00:00Z | 46377 | 46446 | 13.55204475 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-17T07:00:00Z au 2026-12-20T05:00:00Z.
- Dernière clôture : 46446.0 USDC/BTC ; EMA 5 : 46563.48 ; EMA 13 : 46757.51 ; EMA 34 : 46628.39 USDC.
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
