# Seven Heaven — suivi public BTC : 2026-12-11T16:37:01Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-10T16:37:01Z au 2026-12-11T16:37:01Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-11T15:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 36 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-12-11T04:48:20.197465+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 10 | 1 |
| binance | 16 | 1 |
| okx | 10 | 1 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-11T04:00:00Z | 46611.1 | 46662.5 | 6.31279478 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T05:00:00Z | 46662.5 | 46582.8 | 8.6469571 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T06:00:00Z | 46574.1 | 46814.1 | 12.34141599 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T07:00:00Z | 46807.1 | 46259.5 | 24.91357878 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T08:00:00Z | 46259.5 | 46483.2 | 28.59284875 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T09:00:00Z | 46484.7 | 46834.5 | 15.69462954 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T10:00:00Z | 46814.8 | 46817.3 | 32.97222037 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T11:00:00Z | 46817.3 | 46916.9 | 23.06011257 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T12:00:00Z | 46902.8 | 46726.7 | 16.41903364 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T13:00:00Z | 46715 | 46554.9 | 22.89428129 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T14:00:00Z | 46562.6 | 45684.9 | 105.64346469 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T15:00:00Z | 45694.2 | 46689.1 | 72.13728766 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-08T17:00:00Z au 2026-12-11T15:00:00Z.
- Dernière clôture : 46689.1 USDC/BTC ; EMA 5 : 46467.07 ; EMA 13 : 46648.82 ; EMA 34 : 47157.77 USDC.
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
