# Seven Heaven — suivi public BTC : 2026-12-25T14:56:58Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-24T14:56:58Z au 2026-12-25T14:56:58Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-25T13:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 19 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 2 événements BTC ; relevé source 2026-12-25T02:47:50.239843+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 5 | 4 |
| binance | 8 | 4 |
| okx | 6 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-25T02:00:00Z | 49528.2 | 49340.4 | 15.28848627 | 3 | SAMPLED_WITH_GAPS |
| 2026-12-25T03:00:00Z | 49352.1 | 49347.6 | 13.32551383 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T04:00:00Z | 49353.9 | 49334.9 | 37.6853887 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T05:00:00Z | 49330.9 | 49674.6 | 20.07953076 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T06:00:00Z | 49667.8 | 49710.3 | 10.71637575 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T07:00:00Z | 49712.2 | 49818.9 | 86.2405445 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T08:00:00Z | 49824.3 | 50055.7 | 48.49211037 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T09:00:00Z | 50047.7 | 50366.7 | 113.35176538 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-25T10:00:00Z | 50370.5 | 50402.2 | 97.83271338 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T11:00:00Z | 50401 | 50319.4 | 38.47064036 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T12:00:00Z | 50319.4 | 50250.8 | 21.44215889 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-25T13:00:00Z | 50247.5 | 49748 | 176.30577592 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-22T15:00:00Z au 2026-12-25T13:00:00Z.
- Dernière clôture : 49748.0 USDC/BTC ; EMA 5 : 50052.1 ; EMA 13 : 49827.06 ; EMA 34 : 49106.54 USDC.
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
