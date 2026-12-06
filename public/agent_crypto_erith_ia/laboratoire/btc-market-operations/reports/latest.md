# Seven Heaven — suivi public BTC : 2026-12-06T04:07:06Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-05T04:07:06Z au 2026-12-06T04:07:06Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-06T03:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 433 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-12-06T02:48:26.881286+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 225 | 3 |
| binance | 115 | 3 |
| okx | 93 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-05T16:00:00Z | 42215.8 | 43308.2 | 134.59497529 | 4 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T17:00:00Z | 43310.4 | 44354.9 | 163.4253575 | 2 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T18:00:00Z | 44361.1 | 43541 | 160.85619592 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T19:00:00Z | 43515 | 43153.5 | 59.0472754 | 28 | SAMPLED_WITH_GAPS |
| 2026-12-05T20:00:00Z | 43163.6 | 43196 | 93.82129185 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T21:00:00Z | 43185.9 | 43619.9 | 48.08136242 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T22:00:00Z | 43629.5 | 42854 | 48.9165454 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T23:00:00Z | 42846.3 | 43018.3 | 46.74756857 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T00:00:00Z | 43043.2 | 43072.5 | 31.67090584 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T01:00:00Z | 43099.3 | 43495.5 | 31.73483901 | 52 | SAMPLED_WITH_GAPS |
| 2026-12-06T02:00:00Z | 43497.2 | 43702.9 | 26.47845699 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-06T03:00:00Z | 43698.4 | 44102.7 | 33.23916476 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-03T05:00:00Z au 2026-12-06T03:00:00Z.
- Dernière clôture : 44102.7 USDC/BTC ; EMA 5 : 43634.16 ; EMA 13 : 43523.67 ; EMA 34 : 44911.45 USDC.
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
