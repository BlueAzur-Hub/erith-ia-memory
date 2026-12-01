# Seven Heaven — suivi public BTC : 2026-12-01T07:06:50Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-11-30T07:06:50Z au 2026-12-01T07:06:50Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-01T06:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 62 messages observés dans les archives ; 6 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 10 événements BTC ; relevé source 2026-11-30T16:16:15.629233+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 19 | 2 |
| binance | 34 | 2 |
| okx | 9 | 2 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-11-30T19:00:00Z | 58240.1 | 58042.6 | 43.22520258 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T20:00:00Z | 58042.6 | 58260 | 68.18157482 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T21:00:00Z | 58251.2 | 58954.6 | 42.20242548 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T22:00:00Z | 58945 | 59264 | 94.09840591 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-11-30T23:00:00Z | 59275.6 | 59549.9 | 29.5457816 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T00:00:00Z | 59562.2 | 59466.3 | 17.53305954 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T01:00:00Z | 59465.9 | 59346.5 | 15.19702498 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T02:00:00Z | 59339.6 | 60166.8 | 67.56303016 | 14 | SAMPLED_WITH_GAPS |
| 2026-12-01T03:00:00Z | 60168.1 | 60512.6 | 26.97349505 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T04:00:00Z | 60499.1 | 60491.6 | 25.08831412 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T05:00:00Z | 60491.7 | 60393.9 | 25.37636907 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T06:00:00Z | 60392.9 | 60517.7 | 18.93960681 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-11-28T08:00:00Z au 2026-12-01T06:00:00Z.
- Dernière clôture : 60517.7 USDC/BTC ; EMA 5 : 60295.49 ; EMA 13 : 59828.43 ; EMA 34 : 59570.71 USDC.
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
