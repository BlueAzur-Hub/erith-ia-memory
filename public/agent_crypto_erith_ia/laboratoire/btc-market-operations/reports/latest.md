# Seven Heaven — suivi public BTC : 2026-12-09T17:04:51Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-08T17:04:51Z au 2026-12-09T17:04:51Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-09T16:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 0 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 7 événements BTC ; relevé source 2026-12-09T07:15:03.737260+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 0 | 2 |
| binance | 0 | 2 |
| okx | 0 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-09T05:00:00Z | 47521.7 | 47533.9 | 8.65730689 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-09T06:00:00Z | 47539.1 | 47593.7 | 14.37527518 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T07:00:00Z | 47579.9 | 48229.5 | 96.99584166 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T08:00:00Z | 48242.2 | 48525.9 | 31.79428856 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T09:00:00Z | 48514.2 | 48153.8 | 28.72718666 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T10:00:00Z | 48155.8 | 48552.4 | 64.758989 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T11:00:00Z | 48550.8 | 48560.1 | 34.13099624 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T12:00:00Z | 48565.9 | 49619.1 | 85.9701966 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T13:00:00Z | 49613.1 | 49585 | 79.35813495 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T14:00:00Z | 49590.6 | 50565.5 | 200.46661421 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T15:00:00Z | 50545.3 | 50554.7 | 88.97224548 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-09T16:00:00Z | 50556 | 50670 | 61.47830825 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-06T18:00:00Z au 2026-12-09T16:00:00Z.
- Dernière clôture : 50670.0 USDC/BTC ; EMA 5 : 50144.81 ; EMA 13 : 49211.72 ; EMA 34 : 48280.38 USDC.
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
