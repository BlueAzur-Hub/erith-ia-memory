# Seven Heaven — suivi public BTC : 2026-12-20T22:36:51Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-19T22:36:51Z au 2026-12-20T22:36:51Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-20T21:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 202 messages observés dans les archives ; 18 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 0 événements BTC ; relevé source 2026-12-18T19:19:09.312683+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 120 | 6 |
| binance | 54 | 6 |
| okx | 28 | 6 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-20T10:00:00Z | 46439.9 | 46368.4 | 18.55512268 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T11:00:00Z | 46352.9 | 46476.5 | 13.36772034 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T12:00:00Z | 46485.8 | 46483.8 | 15.09233479 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T13:00:00Z | 46483.8 | 47048.4 | 89.61471229 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T14:00:00Z | 47059.7 | 46150.3 | 95.19234664 | 6 | SAMPLED_WITH_GAPS |
| 2026-12-20T15:00:00Z | 46148.5 | 46353 | 36.07958899 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T16:00:00Z | 46359.7 | 46732.1 | 32.64185317 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T17:00:00Z | 46717.6 | 46684.1 | 32.45693024 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T18:00:00Z | 46680.5 | 46842.1 | 16.96402504 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-20T19:00:00Z | 46842.1 | 46846.3 | 13.2798859 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-20T20:00:00Z | 46850 | 46567.5 | 18.94694883 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-20T21:00:00Z | 46583.3 | 46380 | 29.14815093 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-17T23:00:00Z au 2026-12-20T21:00:00Z.
- Dernière clôture : 46380.0 USDC/BTC ; EMA 5 : 46577.72 ; EMA 13 : 46602.92 ; EMA 34 : 46540.01 USDC.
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
