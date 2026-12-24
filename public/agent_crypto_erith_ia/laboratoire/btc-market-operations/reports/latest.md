# Seven Heaven — suivi public BTC : 2026-12-24T11:46:40Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-23T11:46:40Z au 2026-12-24T11:46:40Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-24T10:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 49 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 7 événements BTC ; relevé source 2026-12-24T09:28:13.832013+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 20 | 4 |
| binance | 19 | 4 |
| okx | 10 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-23T23:00:00Z | 47010.7 | 46999.3 | 9.45898323 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T00:00:00Z | 47013.6 | 46979.1 | 24.49662265 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T01:00:00Z | 46971.8 | 47075.3 | 7.96265823 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-24T02:00:00Z | 47067.9 | 47130.5 | 10.80847132 | 14 | SAMPLED_WITH_GAPS |
| 2026-12-24T03:00:00Z | 47130.2 | 47119.4 | 8.12955479 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T04:00:00Z | 47126.9 | 47166.6 | 5.63258878 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T05:00:00Z | 47152.3 | 47699.1 | 84.65472735 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T06:00:00Z | 47697 | 47585.9 | 38.00632321 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T07:00:00Z | 47579.7 | 47772.1 | 62.87427586 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T08:00:00Z | 47772.2 | 48045.6 | 119.56121246 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-24T09:00:00Z | 48045.7 | 48208.7 | 36.62165889 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-24T10:00:00Z | 48205.1 | 48192.7 | 21.69685133 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-21T12:00:00Z au 2026-12-24T10:00:00Z.
- Dernière clôture : 48192.7 USDC/BTC ; EMA 5 : 47975.88 ; EMA 13 : 47605.61 ; EMA 34 : 47128.64 USDC.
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
