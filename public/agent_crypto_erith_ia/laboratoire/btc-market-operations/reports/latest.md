# Seven Heaven — suivi public BTC : 2027-01-01T20:57:24Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-31T20:57:24Z au 2027-01-01T20:57:24Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2027-01-01T19:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 20 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 7 événements BTC ; relevé source 2027-01-01T18:34:54.532281+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 3 | 4 |
| binance | 9 | 4 |
| okx | 8 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2027-01-01T08:00:00Z | 49366.3 | 49349.1 | 4.29895416 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T09:00:00Z | 49346.2 | 49446.7 | 10.69975438 | 3 | SAMPLED_WITH_GAPS |
| 2027-01-01T10:00:00Z | 49450.4 | 49525.5 | 7.08931702 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T11:00:00Z | 49525.5 | 49418 | 8.16333182 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T12:00:00Z | 49418 | 49334 | 12.67963578 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T13:00:00Z | 49335.4 | 49484.9 | 7.26852599 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T14:00:00Z | 49482.3 | 48907.4 | 74.30159391 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T15:00:00Z | 48900 | 49045.3 | 23.31249948 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T16:00:00Z | 49044.8 | 49112.2 | 14.59443119 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T17:00:00Z | 49112.3 | 49160.1 | 77.94182565 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T18:00:00Z | 49160 | 48968.2 | 96.34761975 | 14 | SAMPLED_WITH_GAPS |
| 2027-01-01T19:00:00Z | 48968 | 49051.9 | 22.5774024 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-29T21:00:00Z au 2027-01-01T19:00:00Z.
- Dernière clôture : 49051.9 USDC/BTC ; EMA 5 : 49080.68 ; EMA 13 : 49187.26 ; EMA 34 : 49319.8 USDC.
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
