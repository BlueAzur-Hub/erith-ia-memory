# Seven Heaven — suivi public BTC : 2026-12-12T08:52:42Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-11T08:52:42Z au 2026-12-12T08:52:42Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-12T07:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 17 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 5 événements BTC ; relevé source 2026-12-11T21:30:09.950303+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 3 | 1 |
| binance | 12 | 1 |
| okx | 2 | 1 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-11T20:00:00Z | 46617.6 | 46491.1 | 21.1090261 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T21:00:00Z | 46486.4 | 46695.6 | 15.85215885 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T22:00:00Z | 46711.9 | 46756 | 9.53940641 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-11T23:00:00Z | 46756.1 | 46933.5 | 60.56235639 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T00:00:00Z | 46939.8 | 47162.8 | 25.0263219 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T01:00:00Z | 47150.1 | 47443.6 | 13.9796437 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T02:00:00Z | 47451.9 | 47394.2 | 7.58011873 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T03:00:00Z | 47378.7 | 47445.9 | 6.06418511 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T04:00:00Z | 47451.4 | 47567.7 | 6.97460298 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T05:00:00Z | 47558 | 47458.5 | 12.44785651 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T06:00:00Z | 47459.9 | 47553.1 | 16.82607597 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-12T07:00:00Z | 47557.9 | 47462.1 | 8.51992827 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-09T09:00:00Z au 2026-12-12T07:00:00Z.
- Dernière clôture : 47462.1 USDC/BTC ; EMA 5 : 47454.6 ; EMA 13 : 47244.64 ; EMA 34 : 47251.12 USDC.
- Structure horaire observée : **STRUCTURE_HORAIRE_MIXTE**.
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
