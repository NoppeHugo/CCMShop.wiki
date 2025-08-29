# 1. Backend

Technologies choisies : Node.js, Express (ou serveur HTTP minimal), Prisma ORM, PostgreSQL.

## 1.1 Justification du choix

- Node.js : le projet utilise JavaScript côté frontend ; Node.js permet d'unifier la stack (même langage client/serveur), d'accélérer le développement et de réutiliser certaines librairies. Preuve dans le repo : `backend/package.json` et scripts de démarrage.
- Express / serveur HTTP minimal : le dépôt contient à la fois des routes Express et un serveur HTTP ad-hoc (`backend/server-prisma.js`, `backend/server-http.js`, `backend/server.js`). L'approche retenue privilégie la simplicité et le contrôle fin des en-têtes/CORS et cookies (implémentation custom dans `server-prisma.js`).
- Prisma : ORM moderne, typé et adapté à PostgreSQL. Déjà utilisé dans le projet (`backend/prisma/schema.prisma`, `backend/services/productsService.js`) pour simplifier les requêtes et la gestion des migrations.
- PostgreSQL : base relationnelle robuste adaptée au modèle produits/commandes; compatible avec Prisma.

Sources et références : voir `Bibliographie.md` (Prisma, PostgreSQL, Node.js).

# 2. Backend : base de données

Technologies choisies : PostgreSQL géré via Prisma (migrations + client Prisma).

## 2.1 Justification du choix

- PostgreSQL offre des garanties de cohérence (transactions, contraintes) utiles pour gérer les commandes et le stock.
- Prisma facilite la maintenance du schéma (`prisma migrate`) et fournit un client type-safe utilisé dans `backend/services/*`.
- Alternatives examinées : MySQL/MariaDB (similaire) ; NoSQL (MongoDB) — rejetées car le modèle est naturellement relationnel.

# 3. Frontend

Technologies choisies : React (Vite) + Tailwind CSS

## 3.1 Justification du choix

- React : SPA déjà en place (`frontend/src/*`). Permet construire une UI réactive et réutilisable.
- Vite : bundler moderne utilisé par le projet (`vite.config.js`) — très rapide en dev et simple à configurer.
- Tailwind CSS : présent dans le repo (`tailwind.config.js`) ; facilite un style utilitaire et cohérent sans créer beaucoup de CSS personnalisé.

Sources et références : documentation officielle React, Vite et Tailwind (voir `Bibliographie.md`).

# 4. Autres choix

- Conteneurisation : Docker + docker-compose (présence d'un `backend/Dockerfile` et recommandations dans la wiki) — facilite le déploiement reproductible sur VPS.
- Reverse-proxy / TLS : Caddy est recommandé dans la documentation/architecture pour TLS automatique (alternative possible : nginx).
- Authentification : sessions stockées en base (`adminSession`) et cookie HttpOnly pour l'admin (implémenté dans `server-prisma.js`) — avantage : cookie HttpOnly inaccessible au JS côté client.
- Tests / CI : suggestions : Vitest (frontend), Supertest (API), GitHub Actions pour CI.

## Remarques pratiques

- Le dépôt contient plusieurs variantes de serveurs (Express et serveurs HTTP custom). Pour la production, standardiser sur un point d'entrée unique (ex : `server-prisma.js` ou `server-production.js`) évitera la confusion.
- Si le frontend et l'API sont servis sur des domaines/ports différents, activer `withCredentials` / `credentials: 'include'` côté client et vérifier que le backend renvoie `Access-Control-Allow-Credentials: true` et une origine explicite.

---
