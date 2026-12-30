# Seven Heaven — suivi public BTC : 2026-12-30T18:36:17Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-29T18:36:17Z au 2026-12-30T18:36:17Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-30T17:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 57 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 15 événements BTC ; relevé source 2026-12-30T18:06:40.682090+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 15 | 3 |
| binance | 22 | 3 |
| okx | 20 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-30T06:00:00Z | 48636.5 | 48608.7 | 18.1556431 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T07:00:00Z | 48623.4 | 48583.7 | 22.28690943 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T08:00:00Z | 48585 | 48793.2 | 15.15788809 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T09:00:00Z | 48793.5 | 48620.8 | 19.709024 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T10:00:00Z | 48616.5 | 48796.1 | 10.05179526 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T11:00:00Z | 48794.6 | 48631.6 | 34.23588737 | 24 | SAMPLED_WITH_GAPS |
| 2026-12-30T12:00:00Z | 48641.7 | 48639.3 | 21.78951358 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T13:00:00Z | 48637.3 | 48770.9 | 16.1580205 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T14:00:00Z | 48771.3 | 49078 | 59.33652996 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T15:00:00Z | 49084.7 | 48845.8 | 41.97199365 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T16:00:00Z | 48848.3 | 48647.4 | 14.56232112 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T17:00:00Z | 48647.4 | 48377.1 | 29.6886431 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-27T19:00:00Z au 2026-12-30T17:00:00Z.
- Dernière clôture : 48377.1 USDC/BTC ; EMA 5 : 48636.43 ; EMA 13 : 48608.14 ; EMA 34 : 48507.28 USDC.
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
