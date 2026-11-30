# Seven Heaven — suivi public BTC : 2026-11-30T15:52:01Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-11-29T15:52:01Z au 2026-11-30T15:52:01Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-11-30T14:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 79 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-11-30T04:32:22.838544+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 26 | 3 |
| binance | 44 | 3 |
| okx | 9 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-11-30T03:00:00Z | 60355.5 | 60375.4 | 10.21312225 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T04:00:00Z | 60376.5 | 60269.6 | 6.50613506 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T05:00:00Z | 60272.6 | 60045.4 | 12.6827144 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T06:00:00Z | 60049.4 | 60020.7 | 7.04163269 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T07:00:00Z | 60028.3 | 59641.1 | 17.35400307 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T08:00:00Z | 59640.8 | 59499.4 | 34.17230718 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T09:00:00Z | 59494 | 59203.6 | 27.2403649 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T10:00:00Z | 59209.9 | 59638.8 | 9.6277039 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T11:00:00Z | 59631.4 | 59322.3 | 20.26084004 | 48 | SAMPLED_WITH_GAPS |
| 2026-11-30T12:00:00Z | 59314.2 | 59542.4 | 35.60071103 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T13:00:00Z | 59534.5 | 59097.2 | 32.11476623 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T14:00:00Z | 59108.8 | 59055.4 | 104.87691642 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-11-27T16:00:00Z au 2026-11-30T14:00:00Z.
- Dernière clôture : 59055.4 USDC/BTC ; EMA 5 : 59273.49 ; EMA 13 : 59522.96 ; EMA 34 : 59629.06 USDC.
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
