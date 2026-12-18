# Seven Heaven — suivi public BTC : 2026-12-18T22:56:46Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-17T22:56:46Z au 2026-12-18T22:56:46Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-18T21:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 126 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 10 événements BTC ; relevé source 2026-12-18T19:19:09.312683+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 58 | 5 |
| binance | 43 | 5 |
| okx | 25 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-18T10:00:00Z | 44376.6 | 44584.3 | 41.17611114 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T11:00:00Z | 44576.2 | 44487.1 | 30.07808485 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T12:00:00Z | 44494 | 44284 | 21.09091209 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T13:00:00Z | 44287.1 | 44064.1 | 94.75170623 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T14:00:00Z | 44065.7 | 44735.9 | 123.99801796 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T15:00:00Z | 44731.3 | 45331 | 80.19160118 | 16 | SAMPLED_WITH_GAPS |
| 2026-12-18T16:00:00Z | 45343.9 | 45447.3 | 91.13829332 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T17:00:00Z | 45447.7 | 45620.4 | 38.36416764 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T18:00:00Z | 45640 | 45770.1 | 40.76056456 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T19:00:00Z | 45770.2 | 45741.6 | 94.58154797 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T20:00:00Z | 45741.7 | 45623.6 | 32.14622629 | 4 | SAMPLED_WITH_GAPS |
| 2026-12-18T21:00:00Z | 45649.9 | 45997 | 47.39169714 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-15T23:00:00Z au 2026-12-18T21:00:00Z.
- Dernière clôture : 45997.0 USDC/BTC ; EMA 5 : 45696.0 ; EMA 13 : 45338.58 ; EMA 34 : 45089.78 USDC.
- Structure horaire observée : **ALIGNEMENT_HAUSSIER_HORAIRE**.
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
