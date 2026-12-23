# Seven Heaven — suivi public BTC : 2026-12-23T02:39:32Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-22T02:39:32Z au 2026-12-23T02:39:32Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-23T01:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 99 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 14 événements BTC ; relevé source 2026-12-23T01:48:22.508941+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 40 | 4 |
| binance | 32 | 4 |
| okx | 27 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-22T14:00:00Z | 45113 | 45449.8 | 79.63009041 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T15:00:00Z | 45450.5 | 45527.9 | 20.34139143 | 11 | SAMPLED_WITH_GAPS |
| 2026-12-22T16:00:00Z | 45529.7 | 45332 | 11.71132392 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T17:00:00Z | 45328.8 | 45008.6 | 36.85650721 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T18:00:00Z | 45023.3 | 45259.7 | 15.79345553 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T19:00:00Z | 45268 | 45412.9 | 16.01583185 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T20:00:00Z | 45410.5 | 47010.6 | 309.17592887 | 67 | SAMPLED_WITH_GAPS |
| 2026-12-22T21:00:00Z | 47012.4 | 47992.4 | 441.26759831 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T22:00:00Z | 47992.5 | 48710 | 375.95162074 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T23:00:00Z | 48719.4 | 47976.2 | 119.80458169 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T00:00:00Z | 47985.8 | 47454 | 110.79604835 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T01:00:00Z | 47441.8 | 47176.5 | 31.45573685 | 19 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-20T03:00:00Z au 2026-12-23T01:00:00Z.
- Dernière clôture : 47176.5 USDC/BTC ; EMA 5 : 47390.04 ; EMA 13 : 46730.69 ; EMA 34 : 46063.48 USDC.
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
