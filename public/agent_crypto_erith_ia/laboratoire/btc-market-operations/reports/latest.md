# Seven Heaven — suivi public BTC : 2027-01-02T09:24:03Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2027-01-01T09:24:03Z au 2027-01-02T09:24:03Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2027-01-02T08:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 25 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 8 événements BTC ; relevé source 2027-01-02T07:14:42.792357+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 2 | 4 |
| binance | 10 | 4 |
| okx | 13 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2027-01-01T21:00:00Z | 48813.5 | 47797.5 | 209.84125663 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T22:00:00Z | 47790.5 | 47525.6 | 68.73934029 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-01T23:00:00Z | 47514.1 | 47348 | 58.79640104 | 6 | SAMPLED_WITH_GAPS |
| 2027-01-02T00:00:00Z | 47327.7 | 46782.5 | 135.67814632 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T01:00:00Z | 46774.6 | 47152.9 | 50.05178215 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T02:00:00Z | 47136.9 | 47168.2 | 20.81224306 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T03:00:00Z | 47172.4 | 47244.1 | 18.41868382 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T04:00:00Z | 47242.5 | 46941.7 | 12.12992585 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T05:00:00Z | 46941.7 | 46821.5 | 35.37520047 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T06:00:00Z | 46829.7 | 46882.4 | 12.66186078 | 2 | SAMPLED_WITH_GAPS |
| 2027-01-02T07:00:00Z | 46869.4 | 46751.2 | 17.53013615 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T08:00:00Z | 46740.4 | 46894.4 | 19.11217207 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-30T10:00:00Z au 2027-01-02T08:00:00Z.
- Dernière clôture : 46894.4 USDC/BTC ; EMA 5 : 46910.89 ; EMA 13 : 47330.57 ; EMA 34 : 48184.45 USDC.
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
