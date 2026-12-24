# Seven Heaven — suivi public BTC : 2026-12-24T23:39:16Z

**Statut : OPERATIONAL_PARTIAL_COVERAGE** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-23T23:39:16Z au 2026-12-24T23:39:16Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-24T22:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 29 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 8 événements BTC ; relevé source 2026-12-24T22:13:28.653181+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 7 | 4 |
| binance | 13 | 4 |
| okx | 9 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-24T11:00:00Z | 48193.4 | 48280.1 | 25.28307228 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T12:00:00Z | 48282 | 48470.2 | 34.79610358 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T13:00:00Z | 48465.5 | 48547.1 | 35.6932945 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T14:00:00Z | 48547.1 | 49015.9 | 167.5191453 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T15:00:00Z | 49015.4 | 49333.7 | 221.23885408 | 5 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T16:00:00Z | 49350.1 | 49773.7 | 199.78727851 | 10 | SAMPLED_WITH_GAPS |
| 2026-12-24T17:00:00Z | 49772.8 | 49575.3 | 87.06211365 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T18:00:00Z | 49575.9 | 48668.2 | 174.4578767 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T19:00:00Z | 48656.2 | 48349.5 | 49.77445903 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T20:00:00Z | 48331.3 | 48572.2 | 18.17145567 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-24T21:00:00Z | 48572.2 | 48572 | 14.90238597 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-24T22:00:00Z | 48566.8 | 49019.6 | 78.71935577 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-22T00:00:00Z au 2026-12-24T22:00:00Z.
- Dernière clôture : 49019.6 USDC/BTC ; EMA 5 : 48798.91 ; EMA 13 : 48649.59 ; EMA 34 : 47980.91 USDC.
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
