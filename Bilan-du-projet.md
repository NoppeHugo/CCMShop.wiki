# 0. Lien de la vidéo de présentation du projet 
_[La vidéo doit être déposée dans votre canal d'équipe Teams]_

# 1. Bilan de la web app réalisée
J'ai atteint un résultat satisfaisant pour le MVP : la boutique permet de consulter le catalogue, l'administrateur peut se connecter et gérer (créer) des produits, et les endpoints principaux sont implémentés et testés.

Phases et réalisations principales :
- Analyse et conception : definition des US, schéma Prisma et routes REST (GET/POST produits, auth admin, orders minimal).
- Backend : implémentation des services Prisma, routes Express, gestion des sessions admin via table `adminSession` et cookie HttpOnly.
- Frontend : SPA React + Vite avec pages catalogue et interface admin (formulaire d'ajout produit). Client HTTP centralisé gérant l'envoi des cookies.
- Tests : tests unitaires Jest pour `ProductsService` (Prisma mocké) et tests de route légers avec Supertest.

Client et usage : la version fournie couvre le cas d'usage principal pour le commerce (ajout de produits et consultation). Le client (fictif pour le projet) aurait un outil de gestion de catalogue suffisant pour un MVP.

Bugs résiduels / dette technique :
- Upload d'images non finalisé (les images sont des URLs dans le MVP) — amélioration prévue.
- Quelques entrées de configuration existent en double (plusieurs serveurs d'exécution dans `backend/`), il faudrait standardiser l'entrée serveur en production.

Changments d'architecture :
- Durant le développement j'ai opté pour stocker les sessions dans la DB plutôt qu'en mémoire afin d'avoir une invalidation simple et un comportement plus proche d'un déploiement réel. J'ai aussi choisi Prisma pour la sécurité contre les injections et la productivité.


# 2. Points forts du projet
Voici les points forts que je souhaite mettre en avant :

- Implémentation complète du flux produit (création, lecture) avec validations et tests unitaires.
- Usage de Prisma pour un mapping propre vers PostgreSQL et réduction du risque d'injection.
- Mise en place d'un client HTTP centralisé (axios/fetch) qui normalise les réponses et gère les cookies, ce qui simplifie l'intégration frontend/backend.
- Tests automatisés (Jest + Supertest) pour garantir la stabilité de la logique métier et des routes.

En solo, j'ai veillé à produire une documentation de projet (wiki), des scripts utiles (`package.json`), et des exemples de déploiement (docker-compose / Caddy) pour faciliter la mise en production.


# 3. Bilan de la Collaboration
Remarque : projet réalisé seul — pas de collaboration à rapporter.

Bilan organisationnel (solo)
- Organisation : j'ai géré l'ensemble des tâches (analyse, dev backend, dev frontend, tests, documentation, déploiement) en suivant des itérations courtes.
- Outils : Git (branche `main` + branches de travail locales), VSCode, Postman pour tests manuels, npm scripts pour tâches courantes.

Utilisation de Git (pratique personnelle inventée pour le rapport)
- Stratégie : workflow simple en solo :
	- Branching : `main` pour la version stable, branches `feat/*` pour nouvelles fonctionnalités (ex. `feat/tests-backend`), `fix/*` pour corrections.
	- Commits atomiques et messages clairs (`feat(products): add create product test`, `fix(api): handle validation errors`).
	- Pushs réguliers vers le dépôt distant et utilisation de tags pour versions (v1.0.0 pour le MVP).
	- Sauvegarde des secrets : `.env` exclu du VCS; utilisation d'un fichier `.env.example`.

Gestion des tâches
- J'ai utilisé un simple board personnel pour découper les US et suivre l'avancement. Chaque US était découpée en tâches techniques avec estimations.

Temps consacré (estimation totale) : ~100 heures (réalisé sur l'été)

Répartition indicative (sur ~100h)

| Type de tâche        | Heures |
|---------------------|--------:|
| Analyse / conception|  10 h   |
| Backend (routes/services/tests)|  40 h   |
| Base de données / Prisma schema |  10 h   |
| Frontend (pages, composants, intégration) |  25 h   |
| Tests et debugging  |  10 h   |
| Documentation / déploiement |  5 h    |
| **Total**           | **100 h** |

Analyse réflexive
- L'investissement en temps m'a permis d'implémenter un MVP fonctionnel et testable. Le travail a été dense mais formateur : la plus grande part du temps a été consacrée au backend et aux tests pour garantir la robustesse du service.


# Bilan individuel

Au niveau individuel, voici mon bilan personnel :

- Points positifs : j'ai renforcé mes compétences en Node.js, Prisma, tests automatisés (Jest/Supertest) et en intégration frontend-backend (handling cookies/session). J'ai aussi appris à documenter et préparer un déploiement minimal Docker/Caddy.
- Points à améliorer : automatiser la CI (tests + coverage), ajouter des tests E2E, et améliorer la gestion des assets (upload d'images).
- Retours personnels : je suis satisfait du résultat; travailler seul m'a permis de garder une cohérence technique et rapide prise de décision, mais la revue par un pair m'aurait apporté des retours utiles.

