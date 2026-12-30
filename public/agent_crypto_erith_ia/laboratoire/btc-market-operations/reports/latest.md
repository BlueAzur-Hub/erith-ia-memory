# Seven Heaven — suivi public BTC : 2026-12-30T10:59:04Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-29T10:59:04Z au 2026-12-30T10:59:04Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-30T09:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 41 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 15 événements BTC ; relevé source 2026-12-30T09:56:20.281652+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 9 | 3 |
| binance | 18 | 3 |
| okx | 14 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-29T22:00:00Z | 48094.3 | 48117.5 | 12.29641033 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T23:00:00Z | 48127.4 | 48054.4 | 25.96415244 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-30T00:00:00Z | 48042.6 | 48154.1 | 9.80046637 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T01:00:00Z | 48138 | 48136.7 | 15.65887272 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T02:00:00Z | 48157 | 48185.4 | 30.01622627 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T03:00:00Z | 48197.6 | 47866.3 | 8.50214557 | 33 | SAMPLED_WITH_GAPS |
| 2026-12-30T04:00:00Z | 47856.6 | 47891.1 | 21.74379714 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T05:00:00Z | 47891.1 | 48634 | 50.38890638 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T06:00:00Z | 48636.5 | 48608.7 | 18.1556431 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T07:00:00Z | 48623.4 | 48583.7 | 22.28690943 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T08:00:00Z | 48585 | 48793.2 | 15.15788809 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T09:00:00Z | 48793.5 | 48620.8 | 19.709024 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-27T11:00:00Z au 2026-12-30T09:00:00Z.
- Dernière clôture : 48620.8 USDC/BTC ; EMA 5 : 48570.44 ; EMA 13 : 48388.13 ; EMA 34 : 48421.88 USDC.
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
