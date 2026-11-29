# Seven Heaven — suivi public BTC : 2026-11-29T03:50:40Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-11-28T03:50:40Z au 2026-11-29T03:50:40Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-11-29T02:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 65 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-11-29T00:50:27.003228+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 19 | 4 |
| binance | 31 | 4 |
| okx | 15 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-11-28T15:00:00Z | 59277.4 | 59459.3 | 15.05860498 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T16:00:00Z | 59440.1 | 59537.5 | 20.37589649 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T17:00:00Z | 59537.5 | 59365.1 | 16.18977807 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T18:00:00Z | 59351.7 | 59438.6 | 7.59216412 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T19:00:00Z | 59435.8 | 59299.8 | 12.84656933 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T20:00:00Z | 59300.8 | 59265.2 | 2.52318509 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T21:00:00Z | 59271.3 | 59249.7 | 6.91630491 | 0 | SAMPLED_WITH_GAPS |
| 2026-11-28T22:00:00Z | 59257.5 | 59374.9 | 4.12495084 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T23:00:00Z | 59371.6 | 59329.9 | 6.62165092 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T00:00:00Z | 59323.8 | 59200.3 | 2.4784976 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T01:00:00Z | 59193.8 | 59197.8 | 4.79614702 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-29T02:00:00Z | 59208.2 | 59305.5 | 4.72074013 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-11-26T04:00:00Z au 2026-11-29T02:00:00Z.
- Dernière clôture : 59305.5 USDC/BTC ; EMA 5 : 59272.98 ; EMA 13 : 59328.86 ; EMA 34 : 59605.62 USDC.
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
