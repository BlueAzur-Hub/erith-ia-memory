# Seven Heaven — suivi public BTC : 2026-12-24T03:32:23Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-23T03:32:23Z au 2026-12-24T03:32:23Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-24T02:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 54 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 11 événements BTC ; relevé source 2026-12-24T01:58:22.611589+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 22 | 4 |
| binance | 22 | 4 |
| okx | 10 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-23T15:00:00Z | 46547.3 | 46627.7 | 71.83170936 | 32 | SAMPLED_WITH_GAPS |
| 2026-12-23T16:00:00Z | 46617.8 | 46709.7 | 42.23333551 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T17:00:00Z | 46708 | 46899.6 | 80.44445126 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T18:00:00Z | 46897.3 | 46882.3 | 10.50225296 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T19:00:00Z | 46873.4 | 47040.1 | 19.67002851 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T20:00:00Z | 47051.7 | 47154.1 | 21.64261455 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T21:00:00Z | 47148.9 | 46913.5 | 31.14141186 | 3 | SAMPLED_WITH_GAPS |
| 2026-12-23T22:00:00Z | 46922.1 | 47016.6 | 32.35401416 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-23T23:00:00Z | 47010.7 | 46999.3 | 9.45898323 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T00:00:00Z | 47013.6 | 46979.1 | 24.49662265 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T01:00:00Z | 46971.8 | 47075.3 | 7.96265823 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-24T02:00:00Z | 47067.9 | 47130.5 | 10.80847132 | 14 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-21T04:00:00Z au 2026-12-24T02:00:00Z.
- Dernière clôture : 47130.5 USDC/BTC ; EMA 5 : 47053.4 ; EMA 13 : 47004.82 ; EMA 34 : 46776.95 USDC.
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
