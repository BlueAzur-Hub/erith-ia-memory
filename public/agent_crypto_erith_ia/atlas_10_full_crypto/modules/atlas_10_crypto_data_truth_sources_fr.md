# Atlas-10 Crypto — Data Truth & Sources FR

**Version :** V1.1 
**Date :** 2026-12-09 
**Statut :** Module public Atlas-10 Crypto 
**Périmètre :** Agent-Crypto @erith.IA / Atlas-10 Full Crypto 

---

## Mission

Garantir que chaque valeur affichée possède une provenance, une date, une devise, un type et un statut de fraîcheur.

## Types de données

- spot ;
- historique ;
- global ;
- on-chain ;
- dérivé ;
- cache ;
- estimation ;
- indisponible.

## Contrat minimal

Toute donnée contient :

- source ;
- endpoint ou document ;
- actif ;
- devise ;
- timestamp source ;
- timestamp de récupération ;
- statut de fraîcheur ;
- méthode si dérivée ;
- limite connue.

## Hiérarchie

1. source ou API officielle ;
2. API publique documentée ;
3. agrégateur reconnu ;
4. source secondaire recoupée ;
5. cache daté ;
6. absence de donnée.

## Contradictions

Ne jamais fusionner silencieusement deux valeurs incompatibles.

Afficher :

- source A ;
- source B ;
- écart ;
- cause connue ou hypothèse ;
- source retenue pour le contexte courant.

## Réseau

- timeout ;
- retry borné ;
- backoff après 429 ;
- conservation du dernier état valide ;
- pause lorsque l’onglet est caché ;
- reprise explicite au retour.

## OKX — données et preuves pour les bots Spot Grid

### Sources vérifiées le 9 décembre 2026

| Source | Données utilisables | Usage |
| --- | --- | --- |
| [OKX Historical Market Data](https://www.okx.com/historical-data) | Transactions tick par tick depuis septembre 2021, bougies OHLC depuis juillet 2023, carnet L2 depuis mars 2023 et funding des perpétuels depuis mars 2022, selon la couverture de chaque instrument | Rejeu historique. Vérifier les fichiers, dates, unités et trous de la paire avant de déclarer une fenêtre couverte. |
| [API V5 · marché Europe](https://my.okx.com/docs-v5/en/#order-book-trading-market-data-get-candlesticks-history) | `GET /api/v5/market/history-candles` pour compléter l’historique et `GET /api/v5/market/candles` pour les bougies récentes | Horodater en UTC, utiliser les bougies confirmées (`confirm=1`) et dédupliquer par instrument, intervalle et ouverture. |
| [API V5 · Grid AI Parameter](https://www.okx.com/docs-v5/en/#trading-bot-grid-trading-get-grid-ai-parameter) | `GET /api/v5/tradingBot/grid/ai-param` public. Proposition de bornes et nombre de grilles pour des horizons 7, 30 ou 180 jours | Benchmark daté. Conserver l’instrument OKX, l’horizon, la réponse et sa fraîcheur. La réponse pour un instrument donné doit être vérifiée. Le backtest de la proposition et la simulation indépendante ont leurs propres périodes. |
| [API V5 · grid trading](https://www.okx.com/docs-v5/en/#trading-bot-grid-trading) | Lecture authentifiée des grilles actives et historiques, de leurs détails et des sous-ordres via `orders-algo-pending`, `orders-algo-history`, `orders-algo-details` et `sub-orders` | Rapprocher les preuves du compte par `algoId`, puis par identifiant de sous-ordre, avec l’identité logique locale. Les cycles OKX et les fragments FIFO restent des mesures distinctes. |
| [Catalogue OKX Europe](https://www.okx.com/en-eu/help/how-do-i-automate-my-trades) | Le Bot Marketplace présente des paramètres et indicateurs de certains bots publiés dans l’interface | Inspiration et comparaison descriptive. La disponibilité d’un historique public complet des exécutions de ces bots reste à établir. |

### Contrat de rejeu Spot Grid

- Conserver l’identifiant exact OKX de l’instrument, la devise de règlement et la granularité. Par exemple, `BTC-USDC` et `BTC-USDT` sont des séries distinctes. Un carnet actuel renseigne uniquement son instant d’observation.
- Utiliser une même fenêtre et un capital initial comparable pour les variantes. Appliquer les frais maker/taker, tailles minimales et pas de prix. Avec une bougie qui traverse plusieurs niveaux, utiliser les transactions horodatées ou documenter une hypothèse d’exécution prudente. Les fills simulés restent des estimations.
- Publier la variation du P&L net en devise de règlement et en pourcentage du capital de départ, le drawdown, les cycles complets, le temps hors plage et la couverture. Pour un choix de profil, conserver aussi le régime, la décision et l’instant où ils étaient connus.
- Une identité logique identifie le bot au fil de ses instances. Le profil décrit ses règles. L’`algoId` d’OKX désigne une instance. Documenter les changements de paramètres et les changements d’instance pour garder une comparaison reproductible.

## Règle dure

```text
Pas de source réelle = pas de prix.
Pas de données récupérées = pas de tableau chiffré.
```
