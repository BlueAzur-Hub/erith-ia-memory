# Seven Heaven — suivi public BTC : 2026-12-23T10:32:27Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-22T10:32:27Z au 2026-12-23T10:32:27Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-23T09:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 102 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 10 événements BTC ; relevé source 2026-12-23T07:54:51.615663+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 42 | 4 |
| binance | 34 | 4 |
| okx | 26 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-22T22:00:00Z | 47992.5 | 48710 | 375.95162074 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T23:00:00Z | 48719.4 | 47976.2 | 119.80458169 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T00:00:00Z | 47985.8 | 47454 | 110.79604835 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T01:00:00Z | 47441.8 | 47176.5 | 31.45573685 | 19 | SAMPLED_WITH_GAPS |
| 2026-12-23T02:00:00Z | 47178.8 | 47419.1 | 165.83208461 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T03:00:00Z | 47410.1 | 47008 | 14.89882234 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T04:00:00Z | 47002.4 | 47195.3 | 14.74583367 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T05:00:00Z | 47193.4 | 47057.8 | 16.11137728 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T06:00:00Z | 47065.5 | 47229.2 | 10.25596942 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T07:00:00Z | 47228.8 | 47393.1 | 76.17181801 | 4 | SAMPLED_WITH_GAPS |
| 2026-12-23T08:00:00Z | 47393.1 | 47250.2 | 16.49498941 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-23T09:00:00Z | 47246 | 47131 | 45.09040705 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-20T11:00:00Z au 2026-12-23T09:00:00Z.
- Dernière clôture : 47131.0 USDC/BTC ; EMA 5 : 47216.15 ; EMA 13 : 47070.94 ; EMA 34 : 46505.48 USDC.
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
