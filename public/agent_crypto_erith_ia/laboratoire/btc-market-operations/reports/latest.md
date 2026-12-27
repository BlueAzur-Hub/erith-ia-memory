# Seven Heaven — suivi public BTC : 2026-12-27T06:07:41Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-26T06:07:41Z au 2026-12-27T06:07:41Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-27T05:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 10 messages observés dans les archives ; 15 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 2 événements BTC ; relevé source 2026-12-27T00:08:32.715946+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 4 | 5 |
| binance | 2 | 5 |
| okx | 4 | 5 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-26T18:00:00Z | 49354.4 | 49600.2 | 59.3659819 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T19:00:00Z | 49592.3 | 49464.9 | 51.5077139 | 0 | SAMPLED_WITH_GAPS |
| 2026-12-26T20:00:00Z | 49464.9 | 49404.2 | 7.67563875 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T21:00:00Z | 49417.2 | 49191.7 | 18.37838643 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T22:00:00Z | 49191.8 | 49226.8 | 32.21076179 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-26T23:00:00Z | 49228.8 | 49298.3 | 15.71702413 | 4 | SAMPLED_WITH_GAPS |
| 2026-12-27T00:00:00Z | 49308.4 | 49202.7 | 5.55616699 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T01:00:00Z | 49208.9 | 49246.9 | 5.74619912 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T02:00:00Z | 49245.4 | 49186.3 | 50.34828502 | 4 | SAMPLED_WITH_GAPS |
| 2026-12-27T03:00:00Z | 49191.5 | 49262.8 | 4.2626972 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T04:00:00Z | 49261.4 | 49170.5 | 3.03042885 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-27T05:00:00Z | 49165.3 | 49223.4 | 5.01026479 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-24T07:00:00Z au 2026-12-27T05:00:00Z.
- Dernière clôture : 49223.4 USDC/BTC ; EMA 5 : 49221.46 ; EMA 13 : 49257.15 ; EMA 34 : 49284.52 USDC.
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
