# Code promo YOOX, recuperation automatique depuis shopilo.fr

Module Python pour la recuperation automatique de **codes promo YOOX** depuis [shopilo.fr](https://shopilo.fr/reductions/yoox.com). Renvoie les **coupons YOOX** actifs au format JSON, pret a etre integre dans un bot Telegram, une extension de navigateur ou tout autre outil.

**Page live :** [shopilo-fr.github.io/code-promo-yoox](https://shopilo-fr.github.io/code-promo-yoox/)

![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue) ![License MIT](https://img.shields.io/badge/license-MIT-green)

## Installation

```bash
pip install requests beautifulsoup4
git clone https://github.com/shopilo-fr/code-promo-yoox
cd code-promo-yoox
python fetch.py
```

## Exemple de sortie

```json
[
  {
    "store": "YOOX",
    "code": "SHOPILO20",
    "discount": "20%",
    "description": "20% de reduction sur la mode de createurs",
    "expires": "2026-10-13",
    "source": "https://shopilo.fr/reductions/yoox.com"
  }
]
```

## Coupons YOOX disponibles

| Reduction | Description | Source |
|----------|-----------|-------|
| 20% | 20% de reduction sur la mode de createurs | [shopilo.fr](https://shopilo.fr/reductions/yoox.com) |

Codes actifs : **[shopilo.fr/reductions/yoox.com](https://shopilo.fr/reductions/yoox.com)**

## Questions frequentes

### Comment utiliser un code promo YOOX ?
Copiez le code depuis le tableau ci-dessus ou depuis [shopilo.fr](https://shopilo.fr/reductions/yoox.com), ajoutez les produits a votre panier sur YOOX et saisissez le code au moment du paiement dans le champ prevu.

### Combien de temps durent les coupons YOOX ?
Chaque coupon a une date d'expiration indiquee dans la colonne "Expiration". Le script fetch.py renvoie uniquement les coupons actifs au moment de l'execution.

### Ou trouver les bons de reduction YOOX les plus recents ?
La page [shopilo.fr/reductions/yoox.com](https://shopilo.fr/reductions/yoox.com) est mise a jour quotidiennement avec les codes promo YOOX, bons de reduction YOOX et coupons promotionnels YOOX les plus recents.

### Le code ne fonctionne pas. Que faire ?
Verifiez la date d'expiration et les conditions (montant minimum de commande, produits eligibles). Certains codes sont valables uniquement sur l'application mobile ou pour la premiere commande.

## A propos de YOOX

YOOX est l'une des boutiques en ligne les plus populaires. Sur [shopilo.fr](https://shopilo.fr/reductions/yoox.com), retrouvez les meilleurs codes promo YOOX, coupons YOOX verifies et bons de reduction YOOX actifs, mis a jour chaque jour.

## Installation npm

```bash
npm install code-promo-yoox
```

```javascript
const { fetchCoupons } = require('code-promo-yoox');
fetchCoupons().then(data => console.log(data));
```

## Licence

MIT, donnees extraites de [shopilo.fr](https://shopilo.fr)
