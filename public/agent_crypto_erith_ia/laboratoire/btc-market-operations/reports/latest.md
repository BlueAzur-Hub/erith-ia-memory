# Seven Heaven — suivi public BTC : 2026-12-15T02:18:45Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-14T02:18:45Z au 2026-12-15T02:18:45Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-15T01:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 5 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 2 événements BTC ; relevé source 2026-12-14T08:19:36.154208+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 1 | 2 |
| binance | 4 | 2 |
| okx | 0 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-14T14:00:00Z | 46864.9 | 46626.7 | 32.42054226 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T15:00:00Z | 46625.3 | 46972.5 | 50.23904168 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T16:00:00Z | 46975.8 | 46826.9 | 52.25987647 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T17:00:00Z | 46826.2 | 46516 | 40.98898013 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T18:00:00Z | 46525.3 | 46694.5 | 55.95698222 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T19:00:00Z | 46703.5 | 46777.8 | 28.55831921 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T20:00:00Z | 46783.7 | 46466.6 | 26.85920836 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T21:00:00Z | 46488.8 | 46361.7 | 30.79285884 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T22:00:00Z | 46374.4 | 45298.1 | 205.69431217 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-14T23:00:00Z | 45299.8 | 45700.9 | 103.88385419 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-15T00:00:00Z | 45709.8 | 45683.1 | 22.62122622 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T01:00:00Z | 45677.5 | 45552.5 | 22.56476316 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-12T03:00:00Z au 2026-12-15T01:00:00Z.
- Dernière clôture : 45552.5 USDC/BTC ; EMA 5 : 45776.27 ; EMA 13 : 46213.9 ; EMA 34 : 46808.54 USDC.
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
