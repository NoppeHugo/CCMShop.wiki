# 1. Liste des US personnelles par étudiant avec les liens pour y accéder

## US choisie pour validation (réalisée par l'étudiant en solo)

- Titre (nom) : En tant qu'administrateur, je souhaite pouvoir créer un produit afin de le rendre disponible dans le catalogue.
- Code unique : US-01
- Priorité : Haute (fonctionnalité centrale pour gestion du catalogue)
- Valeur pour le client : Permettre à la boutique d'ajouter rapidement de nouveaux articles, mettre à jour l'offre et gérer le stock.


### Description détaillée
Début : l'administrateur est authentifié sur l'interface d'administration.
Fin : un nouveau produit est créé en base et apparaît dans le catalogue (GET /api/products), le backend renvoie une réponse 201 contenant l'objet produit créé.

Comportement attendu :
- Formulaire d'ajout produit côté admin (nom, description, prix, stock, images[], catégorie, featured).
- Le formulaire effectue une validation basique côté client (champs requis, prix numérique >= 0, stock entier >= 0).
- À la soumission, le frontend envoie une requête POST vers `/api/products` avec les données; la requête inclut les cookies de session (admin) pour authentification.
- Backend : endpoint POST `/api/products` valide/normalise les champs, crée le produit via Prisma (`prisma.product.create`) et renvoie `{ success: true, data: created }` avec status 201.


### Découpage en tâches techniques
1. Backend : ajouter/valider endpoint POST `/api/products` (déjà présent dans `backend/routes/products.js`) — vérifier validations et gestion d'erreurs.
2. Backend : service `ProductsService.createProduct` (logique de création et normalisation des champs) — tests unitaires mocking Prisma.
3. DB : vérifier schéma Prisma (`Product`), champs nécessaires (name, description, price, stock, images (JSON[]), category, featured, createdAt).
4. Frontend : créer formulaire `AddProductForm` (composant React) dans `frontend/src/components/` — validations et envoi via client HTTP centralisé (`frontend/src/services/api.js`).
5. Auth : s'assurer que le cookie de session admin est présent et que le serveur valide la session (middleware/`adminSession`).
6. Tests : écrire tests unitaires pour le service, tests d'API (Supertest) pour le routeur, tests d'interface si besoin.
7. Documentation : mettre à jour la wiki (US, endpoints, tests, capture d'écran du formulaire).


### Critères d'acceptation (scénarios)
1. Scénario happy path
	- Préconditions : admin authentifié.
	- Action : soumettre form avec { name, description, price: 10, stock: 5 }.
	- Attendu : réponse 201, body.success === true, body.data contient id et champs fournis; GET /api/products inclut ce produit.

2. Scénario champs manquants
	- Action : envoyer POST sans `name`.
	- Attendu : réponse 400 ou 422 (selon choix), body.success === false et message d'erreur clair.

3. Scénario non-authentifié
	- Action : envoyer POST sans cookie de session admin.
	- Attendu : réponse 401 Unauthorized / 403 Forbidden, produit non créé.

4. Scénario validation type
	- Action : envoyer `price` non numérique ou `stock` négatif.
	- Attendu : 400/422, message d'erreur et produit non créé.


### Tests associés (exemple précis)
Emplacement des tests : `backend/tests/` (tests unitaires Jest et tests route Supertest).

Exemple de test unitaire (déjà présent) :
- Nom : `createProduct returns created product on success`
- But : vérifier que `ProductsService.createProduct(productData)` appelle `prisma.product.create` avec les bons `data` et renvoie `{ success: true, data: created }`.
- Setup : mocker `prisma.product.create` pour renvoyer un objet créé.
- Entrée : { name: 'Collier', price: 42 }
- Assertions : `prisma.product.create` appelé avec `{ data: productData }`; retour = `{ success: true, data: created }`.

Proposition de test d'API additionnel (à ajouter) : tester POST `/api/products` en mockant `prisma.product.create` et en simulant la présence/absence de la session admin pour vérifier 201 vs 401.


### Estimation et complexité
- Complexité estimée : 1 jour (développement + tests unitaires + validations) — réalisé en solo.


### Dépendances techniques
- Endpoint API : `POST /api/products` (backend)
- Table DB : `Product` (Prisma)
- Auth : cookie session admin (`adminSession`) et middleware qui vérifie l'identité.
- Frontend : `frontend/src/components/AddProductForm.jsx` et `frontend/src/services/api.js` pour l'envoi.


### Difficultés rencontrées et décisions prises
- Gestion des cookies et du CORS : nécessité d'utiliser `withCredentials` côté client et config CORS côté serveur (origins restreints), attention au flag `Secure` en prod.
- Formats d'images : pour le MVP j'ai stocké un tableau d'URLs (`images[]`) et non le binaire; upload file est une amélioration future.
















































