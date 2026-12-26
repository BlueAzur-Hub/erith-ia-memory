# Seven Heaven — suivi public BTC : 2026-12-26T15:48:09Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-25T15:48:09Z au 2026-12-26T15:48:09Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-26T14:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 18 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 4 événements BTC ; relevé source 2026-12-26T09:07:55.488671+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 6 | 5 |
| binance | 12 | 5 |
| okx | 0 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-26T03:00:00Z | 49502.5 | 49000.3 | 35.93410084 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T04:00:00Z | 48995.6 | 49067.2 | 22.10300125 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T05:00:00Z | 49058.9 | 48976.4 | 13.13914156 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T06:00:00Z | 48978.7 | 48940.1 | 5.86300169 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T07:00:00Z | 48944.3 | 49191.9 | 17.50473792 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T08:00:00Z | 49184.2 | 49095.3 | 24.31223715 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-26T09:00:00Z | 49104.6 | 48800.6 | 61.72902495 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T10:00:00Z | 48801.9 | 49357.5 | 81.96327796 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T11:00:00Z | 49349.2 | 49246.6 | 13.68961226 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T12:00:00Z | 49243.2 | 49221.2 | 10.17194094 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T13:00:00Z | 49217 | 49413 | 21.01775382 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T14:00:00Z | 49409.2 | 49300 | 15.69372196 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-23T16:00:00Z au 2026-12-26T14:00:00Z.
- Dernière clôture : 49300.0 USDC/BTC ; EMA 5 : 49275.35 ; EMA 13 : 49278.85 ; EMA 34 : 49249.05 USDC.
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
