# Seven Heaven — suivi public BTC : 2026-12-29T21:24:55Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-28T21:24:55Z au 2026-12-29T21:24:55Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-29T20:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 11 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 11 événements BTC ; relevé source 2026-12-29T14:00:25.942798+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 2 | 3 |
| binance | 9 | 3 |
| okx | 0 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-29T09:00:00Z | 48651.2 | 48622.4 | 11.12937818 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T10:00:00Z | 48621.7 | 48286.2 | 34.39938632 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-29T11:00:00Z | 48284.1 | 48247.7 | 37.59515114 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T12:00:00Z | 48245 | 48328.1 | 14.07000699 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T13:00:00Z | 48317.1 | 48225.5 | 19.61732613 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T14:00:00Z | 48225.1 | 48338 | 26.85277368 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T15:00:00Z | 48345.3 | 48235.8 | 64.02793466 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T16:00:00Z | 48240.5 | 48162.9 | 26.23111136 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T17:00:00Z | 48169.8 | 48014.2 | 18.32673293 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T18:00:00Z | 48010.7 | 47915.5 | 50.53706616 | 8 | SAMPLED_WITH_GAPS |
| 2026-12-29T19:00:00Z | 47932 | 47803.2 | 20.78378562 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T20:00:00Z | 47810 | 47917.6 | 15.64779517 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-26T22:00:00Z au 2026-12-29T20:00:00Z.
- Dernière clôture : 47917.6 USDC/BTC ; EMA 5 : 47969.33 ; EMA 13 : 48185.71 ; EMA 34 : 48491.11 USDC.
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
