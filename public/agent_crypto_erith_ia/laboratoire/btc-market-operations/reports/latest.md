# Seven Heaven — suivi public BTC : 2026-11-28T22:53:09Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-11-27T22:53:09Z au 2026-11-28T22:53:09Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-11-28T21:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 67 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-11-28T19:09:47.908659+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 20 | 4 |
| binance | 32 | 4 |
| okx | 15 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-11-28T10:00:00Z | 59535.7 | 59219.1 | 21.23680915 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T11:00:00Z | 59213 | 59199.2 | 9.99029238 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T12:00:00Z | 59194.4 | 59166.5 | 7.38989675 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T13:00:00Z | 59160 | 59061 | 15.28920145 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T14:00:00Z | 59061 | 59275.9 | 13.55235652 | 17 | SAMPLED_WITH_GAPS |
| 2026-11-28T15:00:00Z | 59277.4 | 59459.3 | 15.05860498 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T16:00:00Z | 59440.1 | 59537.5 | 20.37589649 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T17:00:00Z | 59537.5 | 59365.1 | 16.18977807 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T18:00:00Z | 59351.7 | 59438.6 | 7.59216412 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T19:00:00Z | 59435.8 | 59299.8 | 12.84656933 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T20:00:00Z | 59300.8 | 59265.2 | 2.52318509 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-28T21:00:00Z | 59271.3 | 59249.7 | 6.91630491 | 0 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-11-25T23:00:00Z au 2026-11-28T21:00:00Z.
- Dernière clôture : 59249.7 USDC/BTC ; EMA 5 : 59305.62 ; EMA 13 : 59392.04 ; EMA 34 : 59724.57 USDC.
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
