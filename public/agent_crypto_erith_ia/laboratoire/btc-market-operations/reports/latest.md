# Seven Heaven — suivi public BTC : 2027-01-02T16:58:40Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2027-01-01T16:58:40Z au 2027-01-02T16:58:40Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2027-01-02T15:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 195 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 4 événements BTC ; relevé source 2027-01-02T14:51:28.550532+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 127 | 4 |
| binance | 36 | 4 |
| okx | 32 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2027-01-02T04:00:00Z | 47242.5 | 46941.7 | 12.12992585 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T05:00:00Z | 46941.7 | 46821.5 | 35.37520047 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T06:00:00Z | 46829.7 | 46882.4 | 12.66186078 | 2 | SAMPLED_WITH_GAPS |
| 2027-01-02T07:00:00Z | 46869.4 | 46751.2 | 17.53013615 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T08:00:00Z | 46740.4 | 46894.4 | 19.11217207 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T09:00:00Z | 46899 | 46883.6 | 9.73097018 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T10:00:00Z | 46882.5 | 47125.5 | 30.76926722 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T11:00:00Z | 47128.7 | 47127.4 | 14.60939575 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T12:00:00Z | 47127.4 | 46967.1 | 9.95332359 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T13:00:00Z | 46967.1 | 46854.9 | 15.77734849 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2027-01-02T14:00:00Z | 46861.3 | 46651.6 | 38.69226071 | 173 | SAMPLED_WITH_GAPS |
| 2027-01-02T15:00:00Z | 46653.9 | 46905.4 | 124.05870228 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-30T17:00:00Z au 2027-01-02T15:00:00Z.
- Dernière clôture : 46905.4 USDC/BTC ; EMA 5 : 46871.57 ; EMA 13 : 47049.48 ; EMA 34 : 47790.48 USDC.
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
