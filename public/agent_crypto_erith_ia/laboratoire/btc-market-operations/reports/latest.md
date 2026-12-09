# Seven Heaven — suivi public BTC : 2026-12-09T02:48:52Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-08T02:48:52Z au 2026-12-09T02:48:52Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-09T01:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 59 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 14 événements BTC ; relevé source 2026-12-08T22:40:01.818426+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 28 | 2 |
| binance | 21 | 2 |
| okx | 10 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-08T14:00:00Z | 47623.3 | 46684.5 | 50.96709019 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T15:00:00Z | 46689.4 | 46353.1 | 79.28575678 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T16:00:00Z | 46349.5 | 46254.5 | 56.17018171 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T17:00:00Z | 46254.5 | 46889.8 | 38.87597477 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T18:00:00Z | 46893.3 | 47595.2 | 55.04872468 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T19:00:00Z | 47586.8 | 47662.4 | 25.34273598 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T20:00:00Z | 47658.7 | 47468.9 | 26.40449674 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-08T21:00:00Z | 47449.3 | 47408.9 | 18.69148197 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T22:00:00Z | 47407.2 | 47532.4 | 12.75434231 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-08T23:00:00Z | 47532.4 | 47298.4 | 12.00493044 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T00:00:00Z | 47296.8 | 47338.1 | 12.40653112 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T01:00:00Z | 47348.6 | 47689.3 | 13.83491922 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-06T03:00:00Z au 2026-12-09T01:00:00Z.
- Dernière clôture : 47689.3 USDC/BTC ; EMA 5 : 47472.22 ; EMA 13 : 47372.52 ; EMA 34 : 47207.57 USDC.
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
