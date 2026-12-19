# Seven Heaven — suivi public BTC : 2026-12-19T19:11:52Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-18T19:11:52Z au 2026-12-19T19:11:52Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-19T18:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 44 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 0 événements BTC ; relevé source 2026-12-18T19:19:09.312683+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 12 | 5 |
| binance | 21 | 5 |
| okx | 11 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-19T07:00:00Z | 47028.9 | 47216.3 | 31.99650668 | 8 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T08:00:00Z | 47218.9 | 46996.7 | 123.8550726 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T09:00:00Z | 46996.1 | 47043.2 | 21.61001977 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T10:00:00Z | 47041.1 | 47140.8 | 72.75695271 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T11:00:00Z | 47134.7 | 47191.6 | 77.91866165 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-19T12:00:00Z | 47191.5 | 47170.9 | 20.3795169 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T13:00:00Z | 47170.9 | 47274.8 | 19.5751498 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T14:00:00Z | 47268 | 47259.8 | 23.89876891 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T15:00:00Z | 47270.2 | 47219.9 | 33.71620258 | 9 | SAMPLED_WITH_GAPS |
| 2026-12-19T16:00:00Z | 47219.7 | 47151.1 | 39.16970937 | 16 | SAMPLED_WITH_GAPS |
| 2026-12-19T17:00:00Z | 47149.5 | 46810.7 | 61.90938896 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-19T18:00:00Z | 46824.7 | 46835.9 | 29.22978291 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-16T20:00:00Z au 2026-12-19T18:00:00Z.
- Dernière clôture : 46835.9 USDC/BTC ; EMA 5 : 46987.28 ; EMA 13 : 46963.32 ; EMA 34 : 46434.89 USDC.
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
