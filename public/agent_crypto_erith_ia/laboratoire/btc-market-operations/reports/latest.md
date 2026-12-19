# Seven Heaven — suivi public BTC : 2026-12-19T08:20:15Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-18T08:20:15Z au 2026-12-19T08:20:15Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-19T07:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 35 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 7 événements BTC ; relevé source 2026-12-18T19:19:09.312683+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 6 | 5 |
| binance | 19 | 5 |
| okx | 10 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-18T20:00:00Z | 45741.7 | 45623.6 | 32.14622629 | 4 | SAMPLED_WITH_GAPS |
| 2026-12-18T21:00:00Z | 45649.9 | 45997 | 47.39169714 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T22:00:00Z | 45997 | 45697.7 | 41.03329726 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T23:00:00Z | 45682.5 | 45715 | 13.9826632 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-19T00:00:00Z | 45712.5 | 46231 | 39.48725917 | 3 | SAMPLED_WITH_GAPS |
| 2026-12-19T01:00:00Z | 46240.7 | 46995.3 | 153.59421127 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T02:00:00Z | 47006.2 | 46746.3 | 105.72036608 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T03:00:00Z | 46745.9 | 46908.6 | 55.6686566 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T04:00:00Z | 46908.2 | 46871 | 12.9942681 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T05:00:00Z | 46883.2 | 47021.6 | 18.69856083 | 4 | SAMPLED_WITH_GAPS |
| 2026-12-19T06:00:00Z | 47021.6 | 47032.4 | 45.65548117 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T07:00:00Z | 47028.9 | 47216.3 | 31.99650668 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-16T09:00:00Z au 2026-12-19T07:00:00Z.
- Dernière clôture : 47216.3 USDC/BTC ; EMA 5 : 46986.85 ; EMA 13 : 46508.5 ; EMA 34 : 45775.65 USDC.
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
