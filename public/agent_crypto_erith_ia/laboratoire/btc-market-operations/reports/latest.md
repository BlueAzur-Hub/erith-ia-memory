# Seven Heaven — suivi public BTC : 2027-01-02T02:04:20Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2027-01-01T02:04:20Z au 2027-01-02T02:04:20Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2027-01-02T01:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 23 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 7 événements BTC ; relevé source 2027-01-02T00:15:30.659223+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 2 | 4 |
| binance | 8 | 4 |
| okx | 13 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2027-01-01T14:00:00Z | 49482.3 | 48907.4 | 74.30159391 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T15:00:00Z | 48900 | 49045.3 | 23.31249948 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T16:00:00Z | 49044.8 | 49112.2 | 14.59443119 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T17:00:00Z | 49112.3 | 49160.1 | 77.94182565 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T18:00:00Z | 49160 | 48968.2 | 96.34761975 | 14 | SAMPLED_WITH_GAPS |
| 2027-01-01T19:00:00Z | 48968 | 49051.9 | 22.5774024 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T20:00:00Z | 49046.2 | 48813.6 | 19.32401832 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T21:00:00Z | 48813.5 | 47797.5 | 209.84125663 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T22:00:00Z | 47790.5 | 47525.6 | 68.73934029 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T23:00:00Z | 47514.1 | 47348 | 58.79640104 | 6 | SAMPLED_WITH_GAPS |
| 2027-01-02T00:00:00Z | 47327.7 | 46782.5 | 135.67814632 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T01:00:00Z | 46774.6 | 47152.9 | 50.05178215 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-30T03:00:00Z au 2027-01-02T01:00:00Z.
- Dernière clôture : 47152.9 USDC/BTC ; EMA 5 : 47420.89 ; EMA 13 : 48127.78 ; EMA 34 : 48775.81 USDC.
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
