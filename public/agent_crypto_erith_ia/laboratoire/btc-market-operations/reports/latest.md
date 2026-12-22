# Seven Heaven — suivi public BTC : 2026-12-22T09:15:42Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-21T09:15:42Z au 2026-12-22T09:15:42Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-22T08:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 3 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 11 événements BTC ; relevé source 2026-12-22T08:00:07.505501+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 1 | 3 |
| binance | 1 | 3 |
| okx | 1 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-21T21:00:00Z | 44665.4 | 44874.6 | 26.16910913 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T22:00:00Z | 44885.4 | 45086.9 | 30.4043456 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T23:00:00Z | 45085.1 | 45005.1 | 15.29537052 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T00:00:00Z | 45002.3 | 44991.5 | 8.21749753 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-22T01:00:00Z | 44989.7 | 45048.2 | 13.29454373 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T02:00:00Z | 45035.1 | 45429 | 44.46497878 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T03:00:00Z | 45426.4 | 45809.8 | 32.02992894 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T04:00:00Z | 45806.7 | 45579.4 | 8.80630267 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T05:00:00Z | 45581.2 | 44750.1 | 39.72934021 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T06:00:00Z | 44754.1 | 44816.6 | 16.9635534 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-22T07:00:00Z | 44815.4 | 44921.3 | 13.69159659 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-22T08:00:00Z | 44916.3 | 45493.7 | 83.99840337 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-19T10:00:00Z au 2026-12-22T08:00:00Z.
- Dernière clôture : 45493.7 USDC/BTC ; EMA 5 : 45181.02 ; EMA 13 : 45155.78 ; EMA 34 : 45392.31 USDC.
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
