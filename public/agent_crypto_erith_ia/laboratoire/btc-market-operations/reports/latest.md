# Seven Heaven — suivi public BTC : 2026-12-07T03:39:36Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-06T03:39:36Z au 2026-12-07T03:39:36Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-07T02:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 100 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 4 événements BTC ; relevé source 2026-12-07T01:30:15.081444+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 30 | 3 |
| binance | 41 | 3 |
| okx | 29 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-06T15:00:00Z | 45957.5 | 46386.3 | 214.83687878 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T16:00:00Z | 46386.3 | 46672.3 | 227.0685494 | 1 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T17:00:00Z | 46670.6 | 46427.8 | 73.94588727 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-06T18:00:00Z | 46417.4 | 46038.3 | 60.75109833 | 8 | SAMPLED_WITH_GAPS |
| 2026-12-06T19:00:00Z | 46048.4 | 46667.2 | 35.34465196 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T20:00:00Z | 46666.4 | 46765.6 | 53.6846188 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T21:00:00Z | 46765.6 | 46493.7 | 90.66895113 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T22:00:00Z | 46509.1 | 45783.1 | 51.64378074 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T23:00:00Z | 45783.1 | 46400.3 | 57.72725536 | 2 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T00:00:00Z | 46398.6 | 46160.6 | 49.16722092 | 11 | SAMPLED_WITH_GAPS |
| 2026-12-07T01:00:00Z | 46162.4 | 46571.4 | 26.92476168 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-07T02:00:00Z | 46584.5 | 47213.8 | 44.68764985 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-04T04:00:00Z au 2026-12-07T02:00:00Z.
- Dernière clôture : 47213.8 USDC/BTC ; EMA 5 : 46644.48 ; EMA 13 : 46257.61 ; EMA 34 : 45780.2 USDC.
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
