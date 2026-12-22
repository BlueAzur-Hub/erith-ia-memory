# Seven Heaven — suivi public BTC : 2026-12-22T22:14:46Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-21T22:14:46Z au 2026-12-22T22:14:46Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-22T21:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 81 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 13 événements BTC ; relevé source 2026-12-22T21:42:45.303368+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 36 | 4 |
| binance | 25 | 4 |
| okx | 20 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-22T10:00:00Z | 45345 | 45571 | 36.36808042 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T11:00:00Z | 45569.3 | 45228.5 | 20.84456372 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T12:00:00Z | 45236.2 | 45191.6 | 28.05412173 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T13:00:00Z | 45191.1 | 45111.3 | 23.96001976 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T14:00:00Z | 45113 | 45449.8 | 79.63009041 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T15:00:00Z | 45450.5 | 45527.9 | 20.34139143 | 11 | SAMPLED_WITH_GAPS |
| 2026-12-22T16:00:00Z | 45529.7 | 45332 | 11.71132392 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T17:00:00Z | 45328.8 | 45008.6 | 36.85650721 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T18:00:00Z | 45023.3 | 45259.7 | 15.79345553 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T19:00:00Z | 45268 | 45412.9 | 16.01583185 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T20:00:00Z | 45410.5 | 47010.6 | 309.17592887 | 67 | SAMPLED_WITH_GAPS |
| 2026-12-22T21:00:00Z | 47012.4 | 47992.4 | 441.26759831 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-19T23:00:00Z au 2026-12-22T21:00:00Z.
- Dernière clôture : 47992.4 USDC/BTC ; EMA 5 : 46578.86 ; EMA 13 : 45876.57 ; EMA 34 : 45598.04 USDC.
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
