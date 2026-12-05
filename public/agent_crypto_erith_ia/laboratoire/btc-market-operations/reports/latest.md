# Seven Heaven — suivi public BTC : 2026-12-05T14:33:46Z

**Statut : DEGRADED_OR_UNVERIFIED** — lecture seule, couverture partielle documentée, aucune exécution réelle.

Fenêtre UTC : 2026-12-04T14:33:46Z au 2026-12-05T14:33:46Z.

## Santé et provenance

- **OKX Spot BTC-USDC 1H** : 23 bougies clôturées dans cette fenêtre ; dernière bougie 2026-12-05T13:00:00Z ; source fraîche : OUI.
- **Liquidations dérivées** : 744 messages observés dans les archives ; 9 fenêtres de connexion par fournisseur (les périodes sans connexion sont inconnues, **pas des liquidations nulles**).
- **Actualités de l'Interface** : 10 événements BTC ; relevé source 2026-12-05T13:50:09.280995+00:00.

| Source dérivés | Messages observés | Fenêtres de connexion |
|---|---:|---:|
| bybit | 379 | 3 |
| binance | 171 | 3 |
| okx | 194 | 3 |

## Interprétation autorisée

Ce rapport constate des **coïncidences temporelles** quand des données sont présentes. Il ne déduit aucune vente Spot d’une liquidation sur dérivés et ne prouve **aucune causalité** des articles.

Les montants OKX en contrats ne sont pas convertis en USDT sans multiplicateur vérifié. Les messages Bybit/Binance ne constituent pas un total mondial.

## Dernières heures Spot archivées

| UTC | Ouverture (USDC) | Clôture (USDC) | Volume Spot BTC | Messages de liquidations observés | Couverture |
|---|---:|---:|---:|---:|---|
| 2026-12-05T02:00:00Z | 43315.2 | 43959.2 | 188.72070553 | 28 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T03:00:00Z | 43959.1 | 44070 | 69.06126116 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T04:00:00Z | 44064.7 | 44506.5 | 62.86769687 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T05:00:00Z | 44505.8 | 44247.9 | 64.37812556 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T06:00:00Z | 44252 | 44896.1 | 73.59431897 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T07:00:00Z | 44893.4 | 44790 | 85.33864774 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T08:00:00Z | 44783.5 | 45131 | 84.08558571 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T09:00:00Z | 45134.9 | 44297.4 | 69.13901738 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T10:00:00Z | 44308.9 | 44062 | 303.52607846 | 342 | SAMPLED_WITH_GAPS |
| 2026-12-05T11:00:00Z | 44060.5 | 43416.5 | 104.10514003 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T12:00:00Z | 43415 | 41286.7 | 475.01244763 | 0 | NO_DOCUMENTED_OBSERVATION |
| 2026-12-05T13:00:00Z | 41291 | 42228.1 | 206.62558878 | 0 | NO_DOCUMENTED_OBSERVATION |

## Étude de stratégie — structure EMA 5/13/34 (observation, pas backtest)

- Source : OKX Spot BTC-USDC 1H ; 71 bougies consécutives du 2026-12-02T15:00:00Z au 2026-12-05T13:00:00Z.
- Dernière clôture : 42228.1 USDC/BTC ; EMA 5 : 42852.51 ; EMA 13 : 44117.51 ; EMA 34 : 47069.09 USDC.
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
