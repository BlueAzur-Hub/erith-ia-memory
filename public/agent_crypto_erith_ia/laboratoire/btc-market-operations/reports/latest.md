# Seven Heaven — suivi public BTC : 2026-12-06T21:59:16Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-05T21:59:16Z au 2026-12-06T21:59:16Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-06T20:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 139 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 4 événements BTC ; relevé source 2026-12-06T19:30:53.113665+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 53 | 3 |
| binance | 51 | 3 |
| okx | 35 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-06T09:00:00Z | 43930.9 | 44585.3 | 150.61740058 | 78 | SAMPLED_WITH_GAPS |
| 2026-12-06T10:00:00Z | 44583.7 | 44920.9 | 94.22856595 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T11:00:00Z | 44915.8 | 44951.1 | 82.43503391 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T12:00:00Z | 44951.2 | 46456.3 | 365.16369458 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T13:00:00Z | 46454.4 | 46025.5 | 200.53238483 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T14:00:00Z | 46023.7 | 45958.4 | 64.32154472 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T15:00:00Z | 45957.5 | 46386.3 | 214.83687878 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T16:00:00Z | 46386.3 | 46672.3 | 227.0685494 | 1 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T17:00:00Z | 46670.6 | 46427.8 | 73.94588727 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-06T18:00:00Z | 46417.4 | 46038.3 | 60.75109833 | 8 | SAMPLED_WITH_GAPS |
| 2026-12-06T19:00:00Z | 46048.4 | 46667.2 | 35.34465196 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T20:00:00Z | 46666.4 | 46765.6 | 53.6846188 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-03T22:00:00Z au 2026-12-06T20:00:00Z.
- Dernière clôture : 46765.6 USDC/BTC ; EMA 5 : 46480.53 ; EMA 13 : 45862.59 ; EMA 34 : 45470.31 USDC.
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
