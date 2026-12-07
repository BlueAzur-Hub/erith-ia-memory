# Seven Heaven — suivi public BTC : 2026-12-07T15:50:41Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-06T15:50:41Z au 2026-12-07T15:50:41Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-07T14:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 89 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 5 événements BTC ; relevé source 2026-12-07T10:33:41.549691+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 41 | 3 |
| binance | 28 | 3 |
| okx | 20 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-07T03:00:00Z | 47205.3 | 47164.7 | 56.32645372 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T04:00:00Z | 47175.7 | 47483.7 | 28.14791099 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T05:00:00Z | 47502.7 | 47809.5 | 81.72515342 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T06:00:00Z | 47805.8 | 48094 | 68.11230193 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T07:00:00Z | 48097.3 | 47843.2 | 67.71847586 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T08:00:00Z | 47845 | 48560.9 | 154.97119911 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T09:00:00Z | 48574.8 | 48078.5 | 117.34548445 | 67 | SAMPLED_WITH_GAPS |
| 2026-12-07T10:00:00Z | 48072.7 | 47591.4 | 50.08180165 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T11:00:00Z | 47591.4 | 47574.4 | 58.3808904 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T12:00:00Z | 47570.8 | 46853.6 | 183.79089652 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T13:00:00Z | 46857.3 | 46595.7 | 120.63089615 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T14:00:00Z | 46607.3 | 46514.6 | 91.96495897 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-04T16:00:00Z au 2026-12-07T14:00:00Z.
- Dernière clôture : 46514.6 USDC/BTC ; EMA 5 : 46953.75 ; EMA 13 : 47140.55 ; EMA 34 : 46546.96 USDC.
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
