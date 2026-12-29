# Seven Heaven — suivi public BTC : 2026-12-29T13:47:02Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-28T13:47:02Z au 2026-12-29T13:47:02Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-29T12:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 5 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 8 événements BTC ; relevé source 2026-12-29T05:00:07.991687+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 1 | 3 |
| binance | 4 | 3 |
| okx | 0 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-29T01:00:00Z | 48908.1 | 48933.3 | 81.84952923 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T02:00:00Z | 48934.8 | 48861.3 | 156.2845581 | 2 | SAMPLED_WITH_GAPS |
| 2026-12-29T03:00:00Z | 48855.4 | 49110.9 | 255.86712059 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T04:00:00Z | 49110.9 | 49153.4 | 97.72731248 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T05:00:00Z | 49153.4 | 48998.3 | 42.25634105 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T06:00:00Z | 49004.6 | 48895.1 | 17.86745412 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T07:00:00Z | 48897.1 | 48476.4 | 136.98036042 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T08:00:00Z | 48468.1 | 48652.6 | 100.09141412 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T09:00:00Z | 48651.2 | 48622.4 | 11.12937818 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T10:00:00Z | 48621.7 | 48286.2 | 34.39938632 | 1 | SAMPLED_WITH_GAPS |
| 2026-12-29T11:00:00Z | 48284.1 | 48247.7 | 37.59515114 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-29T12:00:00Z | 48245 | 48328.1 | 14.07000699 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-26T14:00:00Z au 2026-12-29T12:00:00Z.
- Dernière clôture : 48328.1 USDC/BTC ; EMA 5 : 48417.12 ; EMA 13 : 48586.71 ; EMA 34 : 48716.89 USDC.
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
