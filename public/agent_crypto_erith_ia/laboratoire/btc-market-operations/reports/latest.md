# Seven Heaven — suivi public BTC : 2026-12-13T14:44:32Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-12T14:44:32Z au 2026-12-13T14:44:32Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-13T13:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 10 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-12-13T03:20:24.629814+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 0 | 1 |
| binance | 0 | 1 |
| okx | 10 | 1 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-13T02:00:00Z | 47871.9 | 47927.2 | 3.48217858 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T03:00:00Z | 47927.2 | 47942.5 | 6.20244588 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T04:00:00Z | 47950 | 48090 | 4.79606673 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T05:00:00Z | 48086.1 | 48422.8 | 28.23018064 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T06:00:00Z | 48422.9 | 48341.1 | 14.32088046 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T07:00:00Z | 48346.4 | 48630.9 | 13.11107574 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T08:00:00Z | 48630.8 | 48221.4 | 28.08094383 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T09:00:00Z | 48221.5 | 48194.6 | 44.90509277 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T10:00:00Z | 48194.6 | 47668.7 | 59.45047789 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T11:00:00Z | 47665.3 | 47673.1 | 73.50953694 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T12:00:00Z | 47664.6 | 47745.9 | 18.90814306 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-13T13:00:00Z | 47743.5 | 47870.4 | 23.39880398 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-10T15:00:00Z au 2026-12-13T13:00:00Z.
- Dernière clôture : 47870.4 USDC/BTC ; EMA 5 : 47871.03 ; EMA 13 : 47951.65 ; EMA 34 : 47799.6 USDC.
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
