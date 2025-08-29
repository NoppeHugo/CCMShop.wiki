# 1. Backend

## 1.1 Organisation du code

Le backend est développé en Node.js avec Express et Prisma comme ORM.  
Organisation des fichiers :

- `backend/server-prisma.js` : point d’entrée du serveur
- `backend/routes/` : routes REST (`/api/products`, `/api/auth`, `/api/orders`)
- `backend/services/` : logique métier
- `backend/package.json` : dépendances et scripts
- `prisma/schema.prisma` : schéma de la base de données (ou `backend/prisma/schema.prisma` selon organisation)

Les sessions admin sont gérées via un cookie HttpOnly, configuré avec `SameSite` et `Secure`. Les appels front utilisent `withCredentials`.

## 1.2 Diagramme de classes UML

[Diagramme de classes]  
Le diagramme représenterait au minimum :
- `Product` (CRUD produits via Prisma)
- `Order` (liens avec produits et infos client)
- `AdminSession` (gestion authentification et sessions)
- Relations : `Order` → `Product` (n..n), `AdminSession` → `Admin`

[Explication textuelle du diagramme de classes]  
Les entités principales sont `Product`, `Order`, `Admin`. Les `Orders` agrègent plusieurs `Products`. Les `AdminSessions` sont reliées à un `Admin` unique et valident l’accès aux routes protégées. Prisma traduit ce modèle relationnel en tables PostgreSQL.

---

# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

[Schémas EA / Relationnel de la DB]  
- `Product(id, name, description, price, image, …)`
- `Order(id, customerName, createdAt, …)`
- `OrderItem(orderId, productId, quantity)`
- `Admin(id, email, passwordHash)`
- `AdminSession(id, adminId, token, expiresAt)`

Les tables sont normalisées pour séparer produits, commandes et sessions. `OrderItem` gère la relation plusieurs-à-plusieurs entre `Order` et `Product`. Les sessions sont stockées côté serveur pour plus de sécurité.

## 2.2 Résumé du fonctionnement général de l'application

L’application est une architecture 3-tiers avec reverse-proxy :  

- Client (navigateur) → Reverse-proxy (TLS/Caddy) → Backend API → Prisma → PostgreSQL  
- Client ← Backend (cookies HttpOnly pour l’admin)

Flux principaux :  
1. Catalogue : Front appelle `GET /api/products`, Backend renvoie via Prisma.  
2. Auth admin : `POST /api/auth/login` → cookie HttpOnly, puis `GET /api/auth/me`.  
3. Création produit : `POST /api/products` (admin authentifié) → Prisma → DB.

## 2.3 Autres diagrammes de fonctionnement et d'architecture

- Diagramme d’architecture logique : 


- Schéma de déploiement : VPS (docker-compose avec services `db`, `backend`, `frontend`, `proxy`) + reverse-proxy Caddy pour TLS et routage.  

Observabilité : logs structurés, endpoint `/health`.  
Sécurité : validation inputs, cookies sécurisés, middleware d’auth sur les routes sensibles.

---

# 3. Frontend

## 3.1 Organisation du code

Le frontend est une SPA construite avec React + Vite.  
Organisation typique :

- `frontend/src/pages/*` : pages (accueil, catalogue, produit, admin, etc.)
- `frontend/src/components/*` : composants réutilisables (ProductCard, Cart, etc.)
- `frontend/src/services/*` : appels API (`fetch` ou `axios` avec `credentials: 'include'`)
- `frontend/package.json` : dépendances

Développement local via `npm run dev` sur `http://localhost:5173`.

## 3.2 Apparence

Quelques screenshots illustrent le rendu final :

- Page d’accueil/catalogue : 

- Interface admin CRUD produits : 

Évolution : des prototypes avec images encodées base64 ont été remplacés par un stockage structuré et une UI réactive. La SPA offre navigation fluide, formulaires validés et gestion de sessions sécurisée.

---
