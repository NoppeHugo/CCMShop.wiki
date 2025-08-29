# 1. Organisation du groupe

J'ai réalisé ce projet seul. Il n'y a donc pas d'organisation de groupe à proprement parler (réunions, répartition des tâches entre membres, etc.). Toutes les décisions techniques et fonctionnelles ont été prises par mes soins en concertation informelle avec la cliente (ma mère, Sylvie Catteau) lors de rencontres à la maison.

# 2. Ambiance et fonctionnement

Travail en solo :
- Avantages : prise de décisions rapide, itérations rapides avec la cliente, cohérence technique.
- Inconvénients : manque de relectures croisées (code review), charge de travail et responsabilité uniques.

# 3. Outils utilisés

## 3.1 Gestionnaire de tâches

J'ai utilisé GitHub Projects pour organiser les tâches et suivre l'avancement (issues / kanban simple). Les issues référencent les user stories importantes.

## 3.2 Gestionnaire de temps

Aucun gestionnaire de temps n'a été utilisé (pas de suivi horaire formel).

## 3.3 Outils de communication et de partage

Comme travailleur solo, la communication avec la cliente s'est faite en personne à la maison (démonstrations et retours) et par téléphone si besoin. Le dépôt GitHub centralise le code et la documentation (wiki).

## 3.4 Outils de développement

- IDE : Visual Studio Code (extensions recommandées : ESLint, Prettier, Tailwind CSS IntelliSense).
- Gestionnaire de paquets : npm (présent dans `package.json`).
- Dev tools : Vite (frontend), Node.js (backend), Prisma (migrations et client).

## 3.5 Autres outils

- Docker (pour déploiement / conteneurisation) — `backend/Dockerfile` présent.
- Caddy (recommandé pour TLS en production) — documentation dans la wiki.

# 4. Qualité du code

Actuellement, le projet contient une structure fonctionnelle mais sans pipeline CI/CD ou règle de linting strictement imposée. Recommandations et notes :

- Linting : ajouter et configurer ESLint + Prettier pour standardiser le style.
- Tests : écrire tests unitaires (Vitest/Jest pour frontend) et tests d'API (Supertest) pour couvrir les routes critiques (produits, commandes, auth).
- Code review : même en solo, utiliser des PR pour chaque fonctionnalité et relire son propre code avant merge.

Ces mesures amélioreront la maintenabilité et la robustesse du projet.

---
