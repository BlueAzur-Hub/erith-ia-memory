# Seven Heaven — suivi public BTC : 2026-12-05T04:32:38Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-04T04:32:38Z au 2026-12-05T04:32:38Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-05T03:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 418 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 19 événements BTC ; relevé source 2026-12-05T03:53:02.141706+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 198 | 3 |
| binance | 115 | 3 |
| okx | 105 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-04T16:00:00Z | 51090.3 | 50632 | 56.50255322 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T17:00:00Z | 50646.6 | 50119.9 | 91.48676807 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T18:00:00Z | 50117.9 | 48940.1 | 441.54105565 | 3 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T19:00:00Z | 48948.4 | 48699.3 | 268.88623944 | 65 | SAMPLED_WITH_GAPS |
| 2026-12-04T20:00:00Z | 48711.9 | 48713.9 | 427.39957552 | 4 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T21:00:00Z | 48712 | 48000 | 98.55774943 | 3 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T22:00:00Z | 47998 | 45961.8 | 544.81353878 | 32 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-04T23:00:00Z | 45950.1 | 45444.1 | 1087.18166821 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T00:00:00Z | 45443.1 | 43928.4 | 383.51319234 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T01:00:00Z | 43941.5 | 43315.1 | 165.43936886 | 253 | SAMPLED_WITH_GAPS |
| 2026-12-05T02:00:00Z | 43315.2 | 43959.2 | 188.72070553 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T03:00:00Z | 43959.1 | 44070 | 69.06126116 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-02T05:00:00Z au 2026-12-05T03:00:00Z.
- Dernière clôture : 44070.0 USDC/BTC ; EMA 5 : 44517.52 ; EMA 13 : 46542.3 ; EMA 34 : 49706.07 USDC.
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
