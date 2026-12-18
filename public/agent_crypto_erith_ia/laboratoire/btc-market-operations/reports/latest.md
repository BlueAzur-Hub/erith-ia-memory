# Seven Heaven — suivi public BTC : 2026-12-18T14:07:47Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-17T14:07:47Z au 2026-12-18T14:07:47Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-18T13:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 173 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 7 événements BTC ; relevé source 2026-12-18T07:16:45.070612+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 74 | 5 |
| binance | 62 | 5 |
| okx | 37 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-18T02:00:00Z | 45185 | 44493.2 | 91.72065578 | 73 | SAMPLED_WITH_GAPS |
| 2026-12-18T03:00:00Z | 44489.5 | 44682.4 | 16.48244601 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T04:00:00Z | 44683 | 44586.2 | 13.40195027 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T05:00:00Z | 44599.2 | 44781.9 | 17.66290665 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T06:00:00Z | 44767 | 44769.7 | 19.21761142 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T07:00:00Z | 44805 | 44788.6 | 18.46224506 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T08:00:00Z | 44773.4 | 44660.7 | 20.18680626 | 5 | SAMPLED_WITH_GAPS |
| 2026-12-18T09:00:00Z | 44681.6 | 44372.1 | 28.7338398 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T10:00:00Z | 44376.6 | 44584.3 | 41.17611114 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T11:00:00Z | 44576.2 | 44487.1 | 30.07808485 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T12:00:00Z | 44494 | 44284 | 21.09091209 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-18T13:00:00Z | 44287.1 | 44064.1 | 94.75170623 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-15T15:00:00Z au 2026-12-18T13:00:00Z.
- Dernière clôture : 44064.1 USDC/BTC ; EMA 5 : 44337.29 ; EMA 13 : 44620.21 ; EMA 34 : 44856.24 USDC.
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
