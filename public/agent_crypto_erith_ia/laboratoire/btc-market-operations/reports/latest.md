# Seven Heaven — suivi public BTC : 2026-12-02T04:45:50Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-01T04:45:50Z au 2026-12-02T04:45:50Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-02T03:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 10 messages observés dans les archives ; 3 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-12-01T07:20:19.795954+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 3 | 1 |
| binance | 4 | 1 |
| okx | 3 | 1 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-01T16:00:00Z | 60981 | 60682.8 | 43.75763845 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T17:00:00Z | 60673.5 | 60451.5 | 17.42732115 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T18:00:00Z | 60461 | 60710.4 | 40.89607373 | 1 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T19:00:00Z | 60714.1 | 60607.2 | 16.26074209 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-01T20:00:00Z | 60624 | 60435.3 | 20.87084986 | 9 | SAMPLED_WITH_GAPS |
| 2026-12-01T21:00:00Z | 60433.4 | 60345.2 | 30.78028732 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T22:00:00Z | 60345.3 | 59814.2 | 33.34894123 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-01T23:00:00Z | 59808.1 | 59634.3 | 18.79662519 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T00:00:00Z | 59642.6 | 59815 | 18.09612566 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T01:00:00Z | 59792 | 59654.6 | 15.50370239 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T02:00:00Z | 59644.2 | 59730.6 | 13.14865707 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-02T03:00:00Z | 59727.7 | 59800.4 | 19.83792449 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-11-29T05:00:00Z au 2026-12-02T03:00:00Z.
- Dernière clôture : 59800.4 USDC/BTC ; EMA 5 : 59817.21 ; EMA 13 : 60076.26 ; EMA 34 : 60110.16 USDC.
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
