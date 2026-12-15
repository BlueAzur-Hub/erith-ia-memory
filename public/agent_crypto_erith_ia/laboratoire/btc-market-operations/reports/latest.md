# Seven Heaven — suivi public BTC : 2026-12-15T21:54:11Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-14T21:54:11Z au 2026-12-15T21:54:11Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-15T20:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 12 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 1 événements BTC ; relevé source 2026-12-15T05:43:45.939834+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 1 | 2 |
| binance | 4 | 2 |
| okx | 7 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-15T09:00:00Z | 44548 | 44898.8 | 30.62352161 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T10:00:00Z | 44894.1 | 45294 | 95.58120059 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T11:00:00Z | 45294.8 | 45315.6 | 57.13895054 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T12:00:00Z | 45326.2 | 45846.9 | 36.25045471 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T13:00:00Z | 45840.5 | 45774.1 | 37.35270345 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T14:00:00Z | 45774.2 | 45025.7 | 160.44264508 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T15:00:00Z | 45025.6 | 45019.6 | 55.79045988 | 7 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T16:00:00Z | 45027.2 | 44953.2 | 27.67159014 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T17:00:00Z | 44953.2 | 44983 | 28.35678128 | 3 | SAMPLED_WITH_GAPS |
| 2026-12-15T18:00:00Z | 44988.6 | 45303.1 | 46.79317593 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T19:00:00Z | 45314.8 | 45419.1 | 29.21633732 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-15T20:00:00Z | 45426.6 | 45377.2 | 32.91886838 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-12T22:00:00Z au 2026-12-15T20:00:00Z.
- Dernière clôture : 45377.2 USDC/BTC ; EMA 5 : 45286.42 ; EMA 13 : 45232.33 ; EMA 34 : 45659.02 USDC.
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
