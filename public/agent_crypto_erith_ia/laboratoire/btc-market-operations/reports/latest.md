# Seven Heaven — suivi public BTC : 2026-12-05T22:25:11Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-04T22:25:11Z au 2026-12-05T22:25:11Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-05T21:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 696 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 7 événements BTC ; relevé source 2026-12-05T21:34:54.679192+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 367 | 3 |
| binance | 153 | 3 |
| okx | 176 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-05T10:00:00Z | 44308.9 | 44062 | 303.52607846 | 342 | SAMPLED_WITH_GAPS |
| 2026-12-05T11:00:00Z | 44060.5 | 43416.5 | 104.10514003 | 4 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T12:00:00Z | 43415 | 41286.7 | 475.01244763 | 1 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T13:00:00Z | 41291 | 42228.1 | 206.62558878 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T14:00:00Z | 42220.9 | 42904.7 | 249.67934235 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T15:00:00Z | 42904.7 | 42230 | 116.06226587 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T16:00:00Z | 42215.8 | 43308.2 | 134.59497529 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T17:00:00Z | 43310.4 | 44354.9 | 163.4253575 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T18:00:00Z | 44361.1 | 43541 | 160.85619592 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T19:00:00Z | 43515 | 43153.5 | 59.0472754 | 28 | SAMPLED_WITH_GAPS |
| 2026-12-05T20:00:00Z | 43163.6 | 43196 | 93.82129185 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T21:00:00Z | 43185.9 | 43619.9 | 48.08136242 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-02T23:00:00Z au 2026-12-05T21:00:00Z.
- Dernière clôture : 43619.9 USDC/BTC ; EMA 5 : 43398.95 ; EMA 13 : 43579.64 ; EMA 34 : 45637.32 USDC.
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
