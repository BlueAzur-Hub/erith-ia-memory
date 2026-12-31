# Seven Heaven — suivi public BTC : 2026-12-31T22:44:40Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-30T22:44:40Z au 2026-12-31T22:44:40Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-31T21:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 41 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 10 événements BTC ; relevé source 2026-12-31T21:34:55.911432+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 8 | 4 |
| binance | 26 | 4 |
| okx | 7 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-31T10:00:00Z | 50838.5 | 50836.5 | 22.77598082 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T11:00:00Z | 50843.7 | 51018.7 | 30.11956818 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T12:00:00Z | 51011.3 | 50953.4 | 17.46017118 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T13:00:00Z | 50949.7 | 50908.1 | 27.47998113 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T14:00:00Z | 50910.1 | 50681.4 | 88.66812746 | 13 | SAMPLED_WITH_GAPS |
| 2026-12-31T15:00:00Z | 50683.2 | 49595.8 | 171.6118761 | 12 | SAMPLED_WITH_GAPS |
| 2026-12-31T16:00:00Z | 49600 | 49113.8 | 161.94264204 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T17:00:00Z | 49109.5 | 49097.7 | 85.70023594 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T18:00:00Z | 49096.4 | 49073.5 | 49.21878712 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T19:00:00Z | 49070.4 | 49295 | 72.88333811 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T20:00:00Z | 49281.3 | 49223.4 | 46.3687892 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T21:00:00Z | 49223.5 | 49372 | 25.4898238 | 3 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-28T23:00:00Z au 2026-12-31T21:00:00Z.
- Dernière clôture : 49372.0 USDC/BTC ; EMA 5 : 49361.93 ; EMA 13 : 49755.19 ; EMA 34 : 49756.48 USDC.
- Structure horaire observée : **ALIGNEMENT_BAISSIER_HORAIRE**.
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
