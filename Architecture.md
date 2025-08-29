# 1. Backend

1. Organisation : Node.js + Express + Prisma. Routes dans `backend/routes/`, logique métier dans `backend/services/`. Entrées serveur : `server-prisma.js` (dev/prod variants existants).
2. Sessions : sessions admin stockées en DB (`adminSession`) et cookie HttpOnly envoyé au client; backend configure `SameSite`/`Secure` en production. Le frontend envoie les cookies avec `credentials`/`withCredentials`.
3. Tests : ajout de tests unitaires Jest pour `ProductsService` (Prisma mocké) et tests de routes légers avec Supertest.

---

# 2. Schémas, diagrammes et infos

1. Schéma DB : entités principales `Product`, `Order`, `OrderItem`, `Admin`, `AdminSession` (relations normalisées ; `OrderItem` gère n..n).
2. Flux : Navigateur → Reverse proxy TLS (Caddy) → Backend (Express + Prisma) → PostgreSQL. Cookies HttpOnly pour l'admin, API REST pour CRUD.
3. Déploiement : prévu via Docker Compose (services `db`, `backend`, `frontend`, `proxy`) avec reverse-proxy (Caddy) pour TLS et routage.

---

# 3. Frontend

1. Stack : React + Vite + Tailwind (UI). Code organisé en `frontend/src/pages`, `frontend/src/components`, `frontend/src/services`.
2. Communication : client utilise un client HTTP centralisé (axios/fetch) qui envoie les credentials; les endpoints attendent la forme { success, data, count }.
3. Fonctionnalités implémentées : catalogue (GET /api/products), admin (login via POST /api/auth/login, CRUD produits), formulaires et protection XSS de base.

---
