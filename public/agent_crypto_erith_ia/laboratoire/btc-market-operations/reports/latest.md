# Seven Heaven — suivi public BTC : 2026-12-30T02:51:24Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-29T02:51:24Z au 2026-12-30T02:51:24Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-30T01:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 9 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 17 événements BTC ; relevé source 2026-12-30T02:17:26.416501+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 2 | 3 |
| binance | 7 | 3 |
| okx | 0 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-29T14:00:00Z | 48225.1 | 48338 | 26.85277368 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T15:00:00Z | 48345.3 | 48235.8 | 64.02793466 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T16:00:00Z | 48240.5 | 48162.9 | 26.23111136 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T17:00:00Z | 48169.8 | 48014.2 | 18.32673293 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T18:00:00Z | 48010.7 | 47915.5 | 50.53706616 | 8 | SAMPLED_WITH_GAPS |
| 2026-12-29T19:00:00Z | 47932 | 47803.2 | 20.78378562 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T20:00:00Z | 47810 | 47917.6 | 15.64779517 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T21:00:00Z | 47917.2 | 48097.6 | 20.7646312 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T22:00:00Z | 48094.3 | 48117.5 | 12.29641033 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T23:00:00Z | 48127.4 | 48054.4 | 25.96415244 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-30T00:00:00Z | 48042.6 | 48154.1 | 9.80046637 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T01:00:00Z | 48138 | 48136.7 | 15.65887272 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-27T03:00:00Z au 2026-12-30T01:00:00Z.
- Dernière clôture : 48136.7 USDC/BTC ; EMA 5 : 48101.86 ; EMA 13 : 48148.13 ; EMA 34 : 48410.5 USDC.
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
