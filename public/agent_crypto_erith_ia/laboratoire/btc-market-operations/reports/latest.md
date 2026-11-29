# Seven Heaven — suivi public BTC : 2026-11-29T13:37:36Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-11-28T13:37:36Z au 2026-11-29T13:37:36Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-11-29T12:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 22 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 2 événements BTC ; relevé source 2026-11-29T08:00:01.573376+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 8 | 4 |
| binance | 11 | 4 |
| okx | 3 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-11-29T01:00:00Z | 59193.8 | 59197.8 | 4.79614702 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T02:00:00Z | 59208.2 | 59305.5 | 4.72074013 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T03:00:00Z | 59300.7 | 59246.2 | 4.45074879 | 1 | SAMPLED_WITH_GAPS |
| 2026-11-29T04:00:00Z | 59263.4 | 59284.4 | 4.71329405 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T05:00:00Z | 59274.3 | 59528.9 | 4.81332458 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T06:00:00Z | 59526.1 | 59428.5 | 5.53787335 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T07:00:00Z | 59434.4 | 59337.9 | 10.16511455 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T08:00:00Z | 59334.5 | 58675.4 | 110.49578992 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T09:00:00Z | 58675.8 | 58592 | 50.55801323 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T10:00:00Z | 58589.9 | 58453.2 | 46.71168433 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T11:00:00Z | 58466.8 | 59036.5 | 67.19552389 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T12:00:00Z | 59036.6 | 58898.9 | 72.57298284 | 4 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-11-26T14:00:00Z au 2026-11-29T12:00:00Z.
- Dernière clôture : 58898.9 USDC/BTC ; EMA 5 : 58879.99 ; EMA 13 : 59034.2 ; EMA 34 : 59368.33 USDC.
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
