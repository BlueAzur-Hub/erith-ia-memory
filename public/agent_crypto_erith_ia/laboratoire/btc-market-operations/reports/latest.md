# Seven Heaven — suivi public BTC : 2026-12-28T11:58:42Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-27T11:58:42Z au 2026-12-28T11:58:42Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-28T10:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 54 messages observés dans les archives ; 12 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 3 événements BTC ; relevé source 2026-12-28T03:23:39.977355+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 15 | 4 |
| binance | 16 | 4 |
| okx | 23 | 4 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-27T23:00:00Z | 49550.2 | 49261.3 | 42.4360501 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T00:00:00Z | 49261.2 | 49187.4 | 16.01894899 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T01:00:00Z | 49194.1 | 48780.4 | 51.81306128 | 18 | SAMPLED_WITH_GAPS |
| 2026-12-28T02:00:00Z | 48783.7 | 48479 | 37.57940633 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T03:00:00Z | 48493.7 | 48565.6 | 19.4467384 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T04:00:00Z | 48565.1 | 48310 | 28.26079186 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T05:00:00Z | 48310 | 48381.2 | 16.56129342 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T06:00:00Z | 48376.5 | 48363.3 | 26.43550378 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T07:00:00Z | 48360.2 | 47976.6 | 76.03364667 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T08:00:00Z | 47973.1 | 48175.4 | 65.11667655 | 20 | SAMPLED_WITH_GAPS |
| 2026-12-28T09:00:00Z | 48193.6 | 48294.5 | 27.18286919 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-28T10:00:00Z | 48294.6 | 48158.2 | 19.4530652 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-25T12:00:00Z au 2026-12-28T10:00:00Z.
- Dernière clôture : 48158.2 USDC/BTC ; EMA 5 : 48240.85 ; EMA 13 : 48570.29 ; EMA 34 : 49028.08 USDC.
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
