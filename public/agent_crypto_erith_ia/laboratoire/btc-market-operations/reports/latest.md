# Seven Heaven — suivi public BTC : 2026-12-21T10:57:47Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-20T10:57:47Z au 2026-12-21T10:57:47Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-21T09:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 207 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 0 événements BTC ; relevé source 2026-12-18T19:19:09.312683+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 122 | 5 |
| binance | 57 | 5 |
| okx | 28 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-20T22:00:00Z | 46370.6 | 45952.6 | 41.17858973 | 189 | SAMPLED_WITH_GAPS |
| 2026-12-20T23:00:00Z | 45949.9 | 46416.2 | 27.43983166 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T00:00:00Z | 46405.3 | 45960.1 | 17.40699733 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T01:00:00Z | 45965.7 | 46078.6 | 10.74881575 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-21T02:00:00Z | 46065.7 | 45607.4 | 28.57918287 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T03:00:00Z | 45612 | 45559.3 | 6.47089006 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T04:00:00Z | 45547.7 | 45633.6 | 9.50472894 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T05:00:00Z | 45654.7 | 45743.4 | 19.01478746 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T06:00:00Z | 45742.7 | 45847.3 | 23.8499124 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-21T07:00:00Z | 45831.2 | 45949.8 | 14.58970599 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-21T08:00:00Z | 45949.8 | 45272 | 63.14979617 | 9 | SAMPLED_WITH_GAPS |
| 2026-12-21T09:00:00Z | 45289.1 | 45312.3 | 21.49016396 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-18T11:00:00Z au 2026-12-21T09:00:00Z.
- Dernière clôture : 45312.3 USDC/BTC ; EMA 5 : 45540.29 ; EMA 13 : 45813.7 ; EMA 34 : 46136.46 USDC.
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
