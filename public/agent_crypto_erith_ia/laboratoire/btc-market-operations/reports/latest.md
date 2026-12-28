# Seven Heaven — suivi public BTC : 2026-12-28T22:48:02Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-27T22:48:02Z au 2026-12-28T22:48:02Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-28T21:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 40 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 8 événements BTC ; relevé source 2026-12-28T12:32:02.155120+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 5 | 3 |
| binance | 15 | 3 |
| okx | 20 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-28T10:00:00Z | 48294.6 | 48158.2 | 19.4530652 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T11:00:00Z | 48159 | 48116.9 | 31.38072115 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T12:00:00Z | 48115.8 | 48283.8 | 64.01949218 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T13:00:00Z | 48281 | 48585.3 | 168.48859472 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T14:00:00Z | 48577.8 | 48497.4 | 46.80879646 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T15:00:00Z | 48489.2 | 48516.7 | 104.64616508 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T16:00:00Z | 48517 | 48612.9 | 122.1076846 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T17:00:00Z | 48607.2 | 48566.9 | 24.78204726 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T18:00:00Z | 48572.8 | 48424.3 | 28.3135791 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T19:00:00Z | 48426.8 | 48562.8 | 15.64988763 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-28T20:00:00Z | 48555.4 | 48636.7 | 116.657019 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T21:00:00Z | 48633.4 | 48600.4 | 80.03727217 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-25T23:00:00Z au 2026-12-28T21:00:00Z.
- Dernière clôture : 48600.4 USDC/BTC ; EMA 5 : 48569.49 ; EMA 13 : 48541.33 ; EMA 34 : 48774.62 USDC.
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
