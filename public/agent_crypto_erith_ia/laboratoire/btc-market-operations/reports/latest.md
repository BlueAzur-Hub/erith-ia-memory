# Seven Heaven — suivi public BTC : 2026-12-31T08:05:09Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-30T08:05:09Z au 2026-12-31T08:05:09Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-31T07:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 40 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 14 événements BTC ; relevé source 2026-12-31T07:27:30.263365+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 9 | 4 |
| binance | 19 | 4 |
| okx | 12 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-30T20:00:00Z | 48364.9 | 48242.4 | 29.15991091 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T21:00:00Z | 48233.5 | 48827.3 | 43.54314123 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T22:00:00Z | 48821.5 | 49586.1 | 125.86070596 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-30T23:00:00Z | 49600.2 | 49949 | 64.72109723 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T00:00:00Z | 49949 | 50990.2 | 151.17994018 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-31T01:00:00Z | 51008.5 | 50830 | 175.26812404 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T02:00:00Z | 50827 | 50967.1 | 34.59279716 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T03:00:00Z | 50978 | 51077.3 | 28.22460343 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T04:00:00Z | 51088.8 | 51303.6 | 53.88922505 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T05:00:00Z | 51305.2 | 51370.3 | 21.54469713 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T06:00:00Z | 51364 | 50934.7 | 52.85871023 | 11 | SAMPLED_WITH_GAPS |
| 2026-12-31T07:00:00Z | 50945.1 | 51203.3 | 44.95094129 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-28T09:00:00Z au 2026-12-31T07:00:00Z.
- Dernière clôture : 51203.3 USDC/BTC ; EMA 5 : 51067.97 ; EMA 13 : 50460.31 ; EMA 34 : 49562.23 USDC.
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
