# Seven Heaven — suivi public BTC : 2026-12-18T00:50:14Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-17T00:50:14Z au 2026-12-18T00:50:14Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-17T23:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 289 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 11 événements BTC ; relevé source 2026-12-17T21:31:43.082362+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 165 | 5 |
| binance | 73 | 5 |
| okx | 51 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-17T12:00:00Z | 45720.5 | 45559 | 86.18878139 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T13:00:00Z | 45559.9 | 45521.2 | 43.99899219 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T14:00:00Z | 45514.9 | 45960.4 | 98.74056848 | 3 | SAMPLED_WITH_GAPS |
| 2026-12-17T15:00:00Z | 45960.5 | 45491.7 | 118.28921792 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T16:00:00Z | 45506.5 | 45729.2 | 59.54574287 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T17:00:00Z | 45722.2 | 46243 | 94.26873044 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T18:00:00Z | 46245.7 | 46168.3 | 33.9194058 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T19:00:00Z | 46167.5 | 45852 | 31.81326106 | 64 | SAMPLED_WITH_GAPS |
| 2026-12-17T20:00:00Z | 45852 | 46057.1 | 30.47014551 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T21:00:00Z | 46071.7 | 45933.2 | 47.17942792 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T22:00:00Z | 45941.2 | 45674.9 | 70.27155321 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-17T23:00:00Z | 45692.3 | 44786.3 | 89.92750214 | 28 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-15T01:00:00Z au 2026-12-17T23:00:00Z.
- Dernière clôture : 44786.3 USDC/BTC ; EMA 5 : 45501.63 ; EMA 13 : 45567.54 ; EMA 34 : 45181.5 USDC.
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
