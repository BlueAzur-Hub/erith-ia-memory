# Seven Heaven — suivi public BTC : 2026-12-31T16:34:32Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-30T16:34:32Z au 2026-12-31T16:34:32Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-31T15:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 38 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 9 événements BTC ; relevé source 2026-12-31T15:48:05.993184+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 7 | 4 |
| binance | 24 | 4 |
| okx | 7 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-31T04:00:00Z | 51088.8 | 51303.6 | 53.88922505 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T05:00:00Z | 51305.2 | 51370.3 | 21.54469713 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T06:00:00Z | 51364 | 50934.7 | 52.85871023 | 11 | SAMPLED_WITH_GAPS |
| 2026-12-31T07:00:00Z | 50945.1 | 51203.3 | 44.95094129 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T08:00:00Z | 51203.3 | 50954.5 | 36.44894743 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T09:00:00Z | 50954.4 | 50838 | 53.53034313 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T10:00:00Z | 50838.5 | 50836.5 | 22.77598082 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T11:00:00Z | 50843.7 | 51018.7 | 30.11956818 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T12:00:00Z | 51011.3 | 50953.4 | 17.46017118 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T13:00:00Z | 50949.7 | 50908.1 | 27.47998113 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-31T14:00:00Z | 50910.1 | 50681.4 | 88.66812746 | 13 | SAMPLED_WITH_GAPS |
| 2026-12-31T15:00:00Z | 50683.2 | 49595.8 | 171.6118761 | 12 | SAMPLED_WITH_GAPS |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-28T17:00:00Z au 2026-12-31T15:00:00Z.
- Dernière clôture : 49595.8 USDC/BTC ; EMA 5 : 50433.99 ; EMA 13 : 50568.55 ; EMA 34 : 49994.04 USDC.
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
