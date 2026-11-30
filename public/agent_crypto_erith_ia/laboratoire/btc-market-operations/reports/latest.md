# Seven Heaven — suivi public BTC : 2026-11-30T03:35:36Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-11-29T03:35:36Z au 2026-11-30T03:35:36Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-11-30T02:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 35 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 2 événements BTC ; relevé source 2026-11-29T23:21:49.915596+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 10 | 3 |
| binance | 21 | 3 |
| okx | 4 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-11-29T15:00:00Z | 59880.3 | 59930.7 | 13.98132456 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T16:00:00Z | 59940.5 | 60062.8 | 6.78821363 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T17:00:00Z | 60077.8 | 60008.7 | 93.34418681 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T18:00:00Z | 60010.6 | 60589.4 | 121.35705402 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T19:00:00Z | 60579.1 | 60409.8 | 16.14866965 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T20:00:00Z | 60421.6 | 60187.3 | 7.07528417 | 18 | SAMPLED_WITH_GAPS |
| 2026-11-29T21:00:00Z | 60181.7 | 59454.5 | 39.47927864 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T22:00:00Z | 59447.4 | 59343.2 | 11.13873965 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T23:00:00Z | 59346.6 | 59957.2 | 39.56793353 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T00:00:00Z | 59944.7 | 60136.6 | 23.73576404 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T01:00:00Z | 60111.3 | 59860 | 24.16320677 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T02:00:00Z | 59865.5 | 60365.4 | 11.38893533 | 13 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-11-27T04:00:00Z au 2026-11-30T02:00:00Z.
- Dernière clôture : 60365.4 USDC/BTC ; EMA 5 : 60056.06 ; EMA 13 : 59893.13 ; EMA 34 : 59741.97 USDC.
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
