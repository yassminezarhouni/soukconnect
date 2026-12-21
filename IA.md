# Journal IA

Règle d'or : je dois pouvoir expliquer chaque ligne que je commite.
Une entrée par usage en zone orange (et par usage notable en zone verte).

| Date | TP | Outil | Prompt (résumé) | Gardé | Modifié ou rejeté, et pourquoi | Vérifié par |
|---|---|---|---|---|---|---|
| 2026-12-14 | TP1 | Claude | « Explique-moi chaque étape de la préparation du poste et du TP1 » | Les explications des commandes | Rien : l'erreur de ruff W292 corrigée avec `ruff format` | Les tests (4 passed) et `ruff check` |
| 2026-12-21 | TP2 | Claude | « Donne-moi le code de la classe Client » | Toute la classe Client | Rien de modifié ; explications relues ligne par ligne | tests/test_client.py (6 passed) |
| 2026-12-21 | TP2 | Claude | « Donne-moi le code des méthodes du Panier » | Les 8 méthodes du Panier | Rien de modifié ; explications relues (cumul, vérification sans réservation) | tests/test_panier.py (10 passed) |

| 2026-12-21 | TP3 | Claude | « Donne-moi le code de ProduitSurMesure et ProduitNumerique » | Les 2 classes | Rien de modifié ; relu : un produit numérique pèse 0 kg (Liskov) | tests/test_hierarchie.py (10 passed) |
| 2026-12-21 | TP3 | Claude | « Donne-moi le code de PaiementVirement et PaiementLivraison » | Les 2 classes | Rien de modifié ; relu : plafond de 3000 DH pour la livraison | tests/test_paiement.py (16 passed) |
