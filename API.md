## 1. Choix de conception (bref)

- Style REST simple : ressources `products`, `auth`, `orders`.
- Réponses normalisées : `{ success: boolean, data: any, count?: number, error?: string }`.
- Authentification admin : session stockée en DB (`adminSession`), cookie HttpOnly envoyé au client.


## 2. Documentation rapide des endpoints

- GET /api/products
	- Description : lister les produits
	- Params query : `category`, `featured` (`true`), `limit`
	- Réponse 200 : `{ success: true, count: N, data: [ ... ] }`

- GET /api/products/:id
	- Description : récupérer un produit par id
	- Réponse 200 : `{ success: true, data: { ... } }` ou 404 `{ success: false, error: 'Produit non trouvé' }`

- GET /api/products/meta/categories
	- Description : liste des catégories disponibles
	- Réponse 200 : `{ success: true, data: ['colliers','bagues', ...] }`

- POST /api/products
	- Description : créer un produit (admin)
	- Body JSON : `{ name, description, price, stock, images:[], category, featured }`
	- Auth : cookie HttpOnly admin (doit être envoyé avec `credentials: 'include'` / `withCredentials`)
	- Réponse 201 : `{ success: true, data: createdProduct }` ou 401/403 si non autorisé

- POST /api/auth/login
	- Description : authentifier un administrateur
	- Body JSON : `{ email, password }`
	- Réponse 200 : cookie HttpOnly set + `{ success: true }` ou 401 si échec

- GET /api/auth/me
	- Description : vérifier la session actuelle
	- Réponse 200 : `{ success: true, data: { admin details } }` ou 401 si non authentifié

- POST /api/orders
	- Description : créer une commande (client)
	- Body JSON : `{ items: [{ productId, quantity }], customer: { name,email }, ... }`
	- Réponse 201 : `{ success: true, data: order }`


## 3. Outils utilisés pour développer et tester l'API

- Postman / Insomnia pour tests manuels.
- Supertest + Jest pour tests automatisés (voir `backend/tests/`).
- `npm run dev` (backend) et `npm run dev` (frontend) pour tests locaux.

Exemple curl (lister produits) :
```
curl -X GET "http://localhost:3000/api/products"
```