# Seven Heaven — suivi public BTC : 2026-12-24T19:00:39Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-23T19:00:39Z au 2026-12-24T19:00:39Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-24T18:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 32 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 9 événements BTC ; relevé source 2026-12-24T16:52:57.343200+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 8 | 4 |
| binance | 14 | 4 |
| okx | 10 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-24T07:00:00Z | 47579.7 | 47772.1 | 62.87427586 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T08:00:00Z | 47772.2 | 48045.6 | 119.56121246 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-24T09:00:00Z | 48045.7 | 48208.7 | 36.62165889 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-24T10:00:00Z | 48205.1 | 48192.7 | 21.69685133 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T11:00:00Z | 48193.4 | 48280.1 | 25.28307228 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T12:00:00Z | 48282 | 48470.2 | 34.79610358 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T13:00:00Z | 48465.5 | 48547.1 | 35.6932945 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T14:00:00Z | 48547.1 | 49015.9 | 167.5191453 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T15:00:00Z | 49015.4 | 49333.7 | 221.23885408 | 5 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T16:00:00Z | 49350.1 | 49773.7 | 199.78727851 | 10 | SAMPLED_WITH_GAPS |
| 2026-12-24T17:00:00Z | 49772.8 | 49575.3 | 87.06211365 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T18:00:00Z | 49575.9 | 48668.2 | 174.4578767 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-21T20:00:00Z au 2026-12-24T18:00:00Z.
- Dernière clôture : 48668.2 USDC/BTC ; EMA 5 : 49076.48 ; EMA 13 : 48634.32 ; EMA 34 : 47806.81 USDC.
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
