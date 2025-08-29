# 1. Liste des utilisateurs

- Administrateur  
  - Rôle : gestionnaire de la boutique (propriétaire / opérateur).  
  - Besoins : pouvoir créer/modifier/supprimer les produits, gérer les stocks, consulter et traiter les commandes, accéder aux exports CSV des commandes et aux logs simples.  
  - Droits d'accès : accès complet à l'interface /admin (toutes les routes CRUD /api/products, lecture/gestion des /api/orders, actions d'administration). Authentification requise (login admin).

- Client (visiteur / acheteur)  
  - Rôle : utilisateur final qui navigue et commande.  
  - Besoins : consulter le catalogue, voir les fiches produit, ajouter des articles au panier, passer commande via un formulaire simple (guest checkout) et recevoir une confirmation. Optionnel : suivre l'état d'une commande si un système d'identification est présent.  
  - Droits d'accès : accès public en lecture au catalogue et fiche produit ; droit de créer une commande via POST /api/orders. Pas d'accès aux routes admin.


# 2. EPICs

Voici une proposition de découpage du projet en Epics, chacun avec une courte description, quelques User Stories représentatives, critères d'acceptation, parties du code concernées et estimation indicative.

2.1 Epic A — Catalogue & Pages produit
- Description : afficher le catalogue, navigation, fiche produit détaillée et recherche simple.
- Exemples d'US :
  - En tant que visiteur, je veux voir la liste des produits pour sélectionner.
  - En tant que visiteur, je veux consulter la fiche produit (images, description, prix).
- Critères d'acceptation : GET /api/products renvoie la liste; page produit affiche toutes les infos; images chargées.
- Fichiers : frontend/src/pages/Boutique.jsx, CollectionDetail.jsx, frontend/src/components/ProductCard.jsx, backend/routes/products.js
- Estimation : 2–4 jours

2.2 Epic B — Panier & Checkout (Commande)
- Description : gestion du panier côté client, formulaire de commande et création d'order côté backend.
- Exemples d'US :
  - En tant que client, je veux ajouter/retirer des articles au panier.
  - En tant que client, je veux passer une commande via un formulaire simple.
- Critères d'acceptation : POST /api/orders crée un enregistrement; frontend affiche confirmation.
- Fichiers : frontend/src/context/CartContext.jsx, frontend/src/pages/Checkout.jsx, backend/routes/orders.js
- Estimation : 2–3 jours

2.3 Epic C — Administration & Auth
- Description : espace admin protégé (login), CRUD produits, visualisation des commandes.
- Exemples d'US :
  - En tant qu'admin, je veux me connecter pour accéder à /admin.
  - En tant qu'admin, je veux créer/éditer/supprimer un produit.
- Critères d'acceptation : auth via POST /api/auth/login (cookie HttpOnly), routes protégées, opérations CRUD fonctionnelles.
- Fichiers : frontend/src/pages/AdminLogin.jsx, AdminDashboard.jsx, frontend/src/components/AddProductForm.jsx, backend/routes/admin.js, backend/routes/products.js
- Estimation : 2–3 jours

2.4 Epic D — Images & Stockage médias
- Description : prise en charge des images produits (upload/stockage ou URLs) et affichage optimisé.
- Exemples d'US :
  - En tant qu'admin, je veux ajouter des images à un produit.
  - En tant que visiteur, je veux voir une galerie d'images.
- Critères d'acceptation : images sauvegardées (URL ou storage), thumbnails affichés, tailles raisonnables.
- Fichiers : frontend AddProductForm, imageCompressionService.js, backend (stockage / champs images)
- Estimation : 1–2 jours

2.5 Epic E — Commandes & Traitement (Admin)
- Description : tableau de suivi des commandes, changement de statut, export CSV.
- Exemples d'US :
  - En tant qu'admin, je veux voir la liste des commandes et leur statut.
  - En tant qu'admin, je veux exporter les commandes en CSV.
- Critères d'acceptation : GET /api/admin/orders renvoie commandes, possibilité de mettre à jour status, export téléchargeable.
- Fichiers : backend/routes/admin.js, frontend/src/pages/AdminDashboard.jsx, SalesManagement.jsx
- Estimation : 1–2 jours

2.6 Epic F — Tests, Qualité & CI
- Description : suites de tests unitaires et d'API, linting et workflow CI (tests automatiques).
- Exemples d'US :
  - En tant que développeur, je veux que les tests passent automatiquement sur chaque push.
  - En tant que développeur, je veux des tests unitaires pour productsService.
- Critères d'acceptation : jest/supertest présents, tests passent en CI.
- Fichiers : backend/tests/, .github/workflows/, package.json (scripts test)
- Estimation : 1–2 jours

2.7 Epic G — Déploiement & Infra
- Description : docker-compose, reverse-proxy (Caddy), configuration env et procédures de déploiement.
- Exemples d'US :
  - En tant qu'admin système, je veux déployer l'application sur un VPS via docker-compose.
- Critères d'acceptation : images construites, services up, TLS fonctionnel via Caddy.
- Fichiers : docker-compose.yml, Caddyfile, backend/Dockerfile, frontend/Dockerfile
- Estimation : 1–2 jours

# 3. User Stories détaillées

Ci‑dessous les User Stories découpées par Epic. Chaque US contient : code, titre (format attendu), valeur pour le client, description, tâches techniques, critères d'acceptation et estimation.

---

## Epic A — Catalogue & Pages produit

- US-A01 — En tant que visiteur, je veux voir la liste des produits afin de choisir un article
  - Valeur : Permettre la découverte rapide de l'offre.
  - Description : Page boutique qui affiche tous les produits paginés avec miniatures, titre, prix et lien fiche.
  - Tâches : API GET /api/products; composant ProductCard; pagination simple; styles Tailwind.
  - Critères : GET renvoie 200 + array; page affiche items; pagination fonctionne.
  - Estimation : 6h

- US-A02 — En tant que visiteur, je veux consulter la fiche produit afin de voir détails et photos
  - Valeur : Informer l'achat (description, images, variantes).
  - Description : Fiche produit avec galerie, description, prix, stock indicatif.
  - Tâches : API GET /api/products/:id; page ProductDetail; carousel images.
  - Critères : Fiche affiche nom, description, images; URL directe fonctionne.
  - Estimation : 8h

---

## Epic B — Panier & Checkout

- US-B01 — En tant que client, je veux ajouter un produit au panier afin de préparer une commande
  - Valeur : Commencer le parcours d'achat.
  - Description : Bouton "Ajouter au panier" stocke localement (CartContext).
  - Tâches : CartContext, bouton dans ProductCard, affichage quantité.
  - Critères : Ajout incrémente quantité; affichage panier correct.
  - Estimation : 4h

- US-B02 — En tant que client, je veux passer une commande via un formulaire simple afin d'envoyer ma demande
  - Valeur : Recevoir commandes structurées.
  - Description : Checkout : nom, email, adresse, items, commentaire → POST /api/orders.
  - Tâches : Form validation, service ordersService.create, page confirmation.
  - Critères : POST 201 + orderId; utilisateur voit page de confirmation.
  - Estimation : 8h

---

## Epic C — Administration & Auth

- US-C01 — En tant qu'admin, je veux me connecter afin d'accéder à l'espace d'administration
  - Valeur : Sécuriser la gestion du catalogue.
  - Description : Form login → POST /api/auth/login (cookie HttpOnly), redirection /admin.
  - Tâches : AdminLogin.jsx, authService.login, backend route auth.
  - Critères : Login valide installe cookie; /api/auth/me renvoie admin; accès /admin autorisé.
  - Estimation : 4h

- US-C02 — En tant qu'admin, je veux créer un produit afin de le publier sur le site
  - Valeur : Permettre gestion autonome du catalogue.
  - Description : Formulaire AddProductForm → POST /api/products (auth requis).
  - Tâches : Form UI, images (URL/base64), backend create, validation.
  - Critères : POST renvoie 201 + product; dashboard affiche nouveau produit.
  - Estimation : 6h

- US-C03 — En tant qu'admin, je veux éditer et supprimer des produits afin de maintenir le catalogue
  - Valeur : Gestion complète du cycle produit.
  - Description : Edit inline ou page, DELETE /api/products/:id.
  - Tâches : update route, delete route, UI actions, confirmation modale.
  - Critères : Update renvoie 200; delete renvoie 200 et l'UI se met à jour.
  - Estimation : 6h

---

## Epic D — Images & Stockage médias

- US-D01 — En tant qu'admin, je veux ajouter des images à un produit afin d'améliorer la présentation
  - Valeur : Meilleure conversion grâce aux visuels.
  - Description : Supporter upload simple (base64 ou URL) et affichage galerie.
  - Tâches : Form input images, compression client (service), backend stockage (ou conserver URL).
  - Critères : Images sauvegardées et affichées en galerie.
  - Estimation : 4h

---

## Epic E — Commandes & Traitement (Admin)

- US-E01 — En tant qu'admin, je veux voir la liste des commandes afin de les traiter
  - Valeur : Suivi opérationnel des ventes.
  - Description : Page admin orders list (status, date, client).
  - Tâches : API GET /api/orders (auth), AdminOrders.jsx, filtre status.
  - Critères : Liste renvoyée; filtre status fonctionne.
  - Estimation : 6h

- US-E02 — En tant qu'admin, je veux changer le statut d'une commande afin d'indiquer son avancement
  - Valeur : Traçabilité des préparations/expéditions.
  - Tâches : PATCH /api/orders/:id/status, UI action, notification visuelle.
  - Critères : PATCH renvoie 200; status mis à jour en DB et UI.
  - Estimation : 4h

- US-E03 — En tant qu'admin, je veux exporter les commandes en CSV afin de faire la comptabilité
  - Valeur : Simplifier export comptable.
  - Tâches : Endpoint export CSV, bouton export, génération CSV côté serveur.
  - Critères : Fichier CSV téléchargeable contenant champs essentiels.
  - Estimation : 4h

---

## Epic F — Tests, Qualité & CI

- US-F01 — En tant que développeur, je veux une suite de tests unitaires pour productsService afin d'assurer la robustesse
  - Valeur : Réduction des régressions.
  - Tâches : Jest unit tests (mock Prisma) dans backend/tests, scripts npm test.
  - Critères : Tests passent localement; couverture minimale (smoke).
  - Estimation : 6h

- US-F02 — En tant que développeur, je veux des tests d'API légers pour routes produits afin de vérifier intégration
  - Tâches : supertest + express minimal, tests GET/404.
  - Critères : Tests d'API passent en CI.
  - Estimation : 4h

---

## Epic G — Déploiement & Infra

- US-G01 — En tant qu'administrateur système, je veux déployer l'app en Docker Compose afin d’avoir un environnement reproduisible
  - Valeur : Déploiement fiable sur VPS.
  - Tâches : docker-compose.yml, Dockerfiles frontend/backend, Caddyfile.
  - Critères : docker-compose up démarre services et site répond.
  - Estimation : 6h

---

## Epic H — Observabilité & Maintenance

- US-H01 — En tant qu'administrateur, je veux un endpoint `/health` afin de vérifier l'état du service
  - Tâches : ajouter route /health renvoyant 200 et état DB simple.
  - Critères : endpoint 200; utilisé par monitoring.
  - Estimation : 2h