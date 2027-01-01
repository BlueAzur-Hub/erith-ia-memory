# Seven Heaven — suivi public BTC : 2027-01-01T13:00:06Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-31T13:00:06Z au 2027-01-01T13:00:06Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2027-01-01T12:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 31 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 6 événements BTC ; relevé source 2027-01-01T10:17:42.970866+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 7 | 4 |
| binance | 19 | 4 |
| okx | 5 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2027-01-01T01:00:00Z | 49224.8 | 49131.3 | 20.18588085 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T02:00:00Z | 49129.9 | 49285.6 | 10.16140744 | 0 | SAMPLED_WITH_GAPS |
| 2027-01-01T03:00:00Z | 49287.5 | 49174 | 5.52850893 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T04:00:00Z | 49176.2 | 49091.6 | 3.46161996 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T05:00:00Z | 49090.4 | 49113.8 | 15.08191118 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T06:00:00Z | 49105.9 | 49351.9 | 9.56600434 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T07:00:00Z | 49333.7 | 49364.9 | 2.87570635 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T08:00:00Z | 49366.3 | 49349.1 | 4.29895416 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T09:00:00Z | 49346.2 | 49446.7 | 10.69975438 | 3 | SAMPLED_WITH_GAPS |
| 2027-01-01T10:00:00Z | 49450.4 | 49525.5 | 7.08931702 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T11:00:00Z | 49525.5 | 49418 | 8.16333182 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T12:00:00Z | 49418 | 49334 | 12.67963578 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-29T14:00:00Z au 2027-01-01T12:00:00Z.
- Dernière clôture : 49334.0 USDC/BTC ; EMA 5 : 49385.18 ; EMA 13 : 49388.36 ; EMA 34 : 49479.87 USDC.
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
