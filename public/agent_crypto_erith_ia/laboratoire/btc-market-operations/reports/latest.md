# Seven Heaven — suivi public BTC : 2026-11-28T17:00:43Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-11-27T17:00:43Z au 2026-11-28T17:00:43Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-11-28T16:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 67 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 2 événements BTC ; relevé source 2026-11-28T10:55:45.846955+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 20 | 3 |
| binance | 32 | 3 |
| okx | 15 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-11-28T05:00:00Z | 59930.1 | 59683.8 | 4.60702213 | 47 | SAMPLED_WITH_GAPS |
| 2026-11-28T06:00:00Z | 59680.5 | 59695.9 | 14.20313026 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T07:00:00Z | 59684.5 | 59785.6 | 58.18861681 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T08:00:00Z | 59790.7 | 59533.4 | 12.22133379 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T09:00:00Z | 59533.3 | 59538.4 | 7.97705046 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T10:00:00Z | 59535.7 | 59219.1 | 21.23680915 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T11:00:00Z | 59213 | 59199.2 | 9.99029238 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T12:00:00Z | 59194.4 | 59166.5 | 7.38989675 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T13:00:00Z | 59160 | 59061 | 15.28920145 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T14:00:00Z | 59061 | 59275.9 | 13.55235652 | 17 | SAMPLED_WITH_GAPS |
| 2026-11-28T15:00:00Z | 59277.4 | 59459.3 | 15.05860498 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T16:00:00Z | 59440.1 | 59537.5 | 20.37589649 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-11-25T18:00:00Z au 2026-11-28T16:00:00Z.
- Dernière clôture : 59537.5 USDC/BTC ; EMA 5 : 59392.45 ; EMA 13 : 59485.9 ; EMA 34 : 59867.22 USDC.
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
