# Seven Heaven — suivi public BTC : 2026-12-11T00:25:47Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-10T00:25:47Z au 2026-12-11T00:25:47Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-10T23:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 2 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 4 événements BTC ; relevé source 2026-12-10T10:51:59.092572+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 1 | 1 |
| binance | 1 | 1 |
| okx | 0 | 1 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-10T12:00:00Z | 48226.7 | 48224.4 | 30.88193333 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T13:00:00Z | 48223.7 | 48135.6 | 73.55226769 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T14:00:00Z | 48130 | 47856.9 | 57.75397595 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T15:00:00Z | 47869.5 | 47205.4 | 70.41783405 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T16:00:00Z | 47201.8 | 47558.5 | 40.01057436 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T17:00:00Z | 47573.6 | 47472.1 | 20.45257333 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T18:00:00Z | 47481.3 | 47406.1 | 17.43896131 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T19:00:00Z | 47406 | 47460.7 | 54.43051172 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T20:00:00Z | 47463.1 | 47326.5 | 32.99675685 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T21:00:00Z | 47316.5 | 47340.9 | 13.44077769 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T22:00:00Z | 47341 | 46938 | 27.17932532 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-10T23:00:00Z | 46930 | 46867 | 34.76452414 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-08T01:00:00Z au 2026-12-10T23:00:00Z.
- Dernière clôture : 46867.0 USDC/BTC ; EMA 5 : 47127.6 ; EMA 13 : 47508.14 ; EMA 34 : 48042.73 USDC.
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
