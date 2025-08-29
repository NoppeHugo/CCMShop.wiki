# 1. Présentation globale des tests

J'ai réalisé seul le projet et j'ai mis en place une stratégie de tests complète pour couvrir la logique métier et les routes principales. Types de tests utilisés :
- Tests unitaires : Jest, mocks pour Prisma (vérifier `backend/tests/productsService.test.js`).
- Tests d'API / intégration légers : Supertest pour tester les routeurs Express sans base réelle (`backend/tests/productsRoute.test.js`).

Raisons : rapidité d'exécution en CI, isolation des composants (mock Prisma) et vérification des contrats API exposés.


# 2. Tests effectués

Les tests sont tous dans le dossier `backend/tests/` (fichiers `productsService.test.js` et `productsRoute.test.js`).

## 2.1 Tests unitaires : Outils et Bilan

- Outil : Jest
- Nombre de tests actuels : 6+ (tests CRUD + filters pour `ProductsService`, voir `productsService.test.js`).
- Coverage : non généré automatiquement pour l'instant (on peut activer `--coverage` dans le script `test`).
- Méthodologie : tests unitaires qui mockent `prisma` pour isoler la logique de service. Choix des valeurs : cas happy-path, absence d'élément (ex. produit non trouvé), et cas de filtre (category, featured, limit).
- Lien vers les tests : `backend/tests/`.

Exemple de test décrit :
- Objectif : vérifier que `ProductsService.createProduct` retourne l'objet créé.
- Setup : mocker `prisma.product.create` pour qu'il renvoie un objet créé.
- Entrée : { name: 'Collier', price: 42 }
- Résultat attendu : { success: true, data: { id: 'abc', name: 'Collier', price: 42 } }

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan

- Outil : Supertest (avec une app Express minimale qui monte `routes/products`).
- But : vérifier le comportement des routes publiques (GET /api/products, GET /api/products/:id) en utilisant les données de développement embarquées dans le routeur.
- Nombre : tests de base (liste et 404) — extensible.

## 2.3 Tests end-to-end : Bilan

- Pas de tests E2E full browser (Cypress / Playwright) pour l'instant ; ceci peut être ajouté si nécessaire.
- Justification : portée du projet individuel et priorité donnée aux tests unitaires et d'API pour assurer la qualité rapide.


# 3. Rapport de test et interprétation

Résumé : les tests unitaires et d'API passent localement. Ils démontrent que la logique de `ProductsService` gère correctement les opérations CRUD et les filtres, et que les routes exposent les réponses attendues. Les tests mettent en évidence la séparation entre la logique métier (services) et l'accès aux données (Prisma), ce qui facilite la maintenance.

Actions recommandées : activer la couverture (`jest --coverage`), ajouter des tests pour les endpoints protégés (mock de session admin) et ajouter des tests E2E si le déploiement est automatisé.


# 4. Tests individuels

J'ai travaillé seul sur le projet ; tous les tests listés ci-dessus ont été écrits et exécutés par moi. Ci‑dessous un résumé personnel :

## 4.1 Bilan personnel
- Ce que j'ai testé : `ProductsService` (unitaires), routes produits (Supertest), et quelques validations d'API manuelles.
- Nombre de tests : ~8 (actuels) avec possibilités d'extension.
- Emplacement du code de test : `backend/tests/`.



