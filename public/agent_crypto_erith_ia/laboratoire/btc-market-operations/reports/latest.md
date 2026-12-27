# Seven Heaven — suivi public BTC : 2026-12-27T18:59:20Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-26T18:59:20Z au 2026-12-27T18:59:20Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-27T17:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 18 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 1 événements BTC ; relevé source 2026-12-27T14:02:05.441330+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 5 | 5 |
| binance | 9 | 5 |
| okx | 4 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-27T06:00:00Z | 49223.1 | 49301.2 | 4.92419079 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T07:00:00Z | 49304.3 | 49574.2 | 20.27416438 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T08:00:00Z | 49584.3 | 49745.1 | 17.537427 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T09:00:00Z | 49739 | 49643.3 | 15.09874456 | 10 | SAMPLED_WITH_GAPS |
| 2026-12-27T10:00:00Z | 49656.6 | 49763.6 | 14.64142905 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T11:00:00Z | 49763.6 | 49988.2 | 42.08458111 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T12:00:00Z | 49990.6 | 49773.1 | 26.85861279 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T13:00:00Z | 49782.5 | 49570 | 133.63755149 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T14:00:00Z | 49569.9 | 49820.4 | 35.13359881 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T15:00:00Z | 49820.4 | 49919.2 | 10.50729576 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T16:00:00Z | 49910.4 | 49874.8 | 22.79712984 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-27T17:00:00Z | 49879 | 50164.2 | 38.51733023 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-24T19:00:00Z au 2026-12-27T17:00:00Z.
- Dernière clôture : 50164.2 USDC/BTC ; EMA 5 : 49935.97 ; EMA 13 : 49751.07 ; EMA 34 : 49559.64 USDC.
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
