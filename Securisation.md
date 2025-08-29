# Résumé coaching 9

# Securisation — CCMShop

Ce document présente l'analyse des risques, les mesures de sécurité appliquées pendant le projet, les validations réalisées et les recommandations pour la mise en production et la maintenance continue.

Remarques et hypothèses
- Hypothèse: le serveur principal utilisé pour l'application de développement/production est le fichier serveur basé sur Prisma (ex. `server-prisma.js`). Si un autre serveur est utilisé en production, adapter les réglages décrits ci‑dessous.
- Hypothèse: le déploiement cible recommandé est un conteneur Docker derrière un reverse proxy (Caddy/Nginx) avec TLS (documentation et exemples présents dans `deploiement.md`).

## Checklist rapide (attendus)
- Analyse des biens à protéger — fait
- Identification des risques et classement — fait
- Mesures mises en place (serveur, application, DB) — partiellement implémentées (voir détails)
- Validation via outils externes ou audit léger — partiellement (audit statique et npm audit recommandé)
- Respect des contraintes légales (RGPD) — documenté et bonnes pratiques listées


---

## 1. Analyse de la sécurité

### 1.1 Biens à protéger
- Le code source (confidentialité et intégrité) : accès au dépôt, secrets (.env), pipelines.
- La base de données (confidentialité, intégrité, disponibilité) : données produits, commandes, sessions d'administration.
- Les identifiants et sessions administrateurs (confidentialité / intégrité) : cookies de session, tokens.
- L'infrastructure (disponibilité) : serveur Docker, reverse proxy, stockage/backup.

### 1.2 Risques principaux identifiés
- Fuite de secrets (.env exposé) — probabilité moyenne si mauvais contrôle, impact élevé.
- Vol ou usurpation de session admin (cookie volé ou pas de SameSite) — probabilité faible à moyenne, impact critique.
- Injection SQL / ORM misuse — faible si Prisma utilisé correctement, impact moyen/élevé si présente.
- Cross-Site Scripting (XSS) côté client — moyen si on affiche du contenu utilisateur sans échappement, impact moyen.
- Exposition de la DB au réseau public — impact élevé si non restreint.
- Dépendances vulnérables (npm) — probabilité dépend des mises à jour, impact variable.


## 2. Contre-mesures et état d'implémentation

### 2.1 Mesures côté serveur
- Cookies de session HttpOnly et SameSite : le serveur utilise un cookie HttpOnly pour la session admin; la configuration conditionnelle du flag `Secure` et de `SameSite` est présente dans le serveur (mettre `Secure` en production). — Implémenté (voir `server-prisma.js`).
- Utilisation d'un stockage de session côté DB (table `adminSession`) au lieu d'un token stocké côté client : permet d'invalider facilement une session. — Implémenté.
- CORS restreint : le serveur met les entêtes CORS et autorise l'origine du frontend; s'assurer d'autoriser uniquement l'origine de production en prod. — Partiellement implémenté (vérifier configuration selon l'entrée serveur utilisée).
- Écoute sur ports standard et reverse proxy TLS : en production, déployer derrière Caddy/Nginx pour gérer TLS; éviter l'exposition directe du serveur Node sur Internet. — Recommandé / Prévu (voir `deploiement.md`).
- Hardening basique : limiter services ouverts sur la VM, utiliser un pare-feu, mises à jour OS planifiées. — Recommandé.

### 2.2 Mesures côté application (backend)
- Utilisation de Prisma : minimise risque d'injection SQL si utilisé correctement (requêtes paramétrées). — Implémenté.
- Validation et sanitation des entrées : les endpoints valident les champs essentiels (ex : présence de nom/prix pour les produits). Ajouter une validation formelle (Zod / Joi) est recommandé. — Partiellement implémenté, ajouter bibliothèque de validation est recommandé.
- Gestion des erreurs : réponses structurées ({ success, data, error }) ; ne pas renvoyer de stack trace en production. — Implémenté partiellement; retirer les traces d'erreur en prod.

### 2.3 Mesures côté frontend
- Envoi des requêtes avec 'credentials' / axios avecCredentials pour s'assurer que le cookie de session est envoyé. — Implémenté dans la version normalisée du client HTTP (vérifier `frontend/src/services/api.js`).
- Protection XSS : éviter l'insertion de HTML non échappé; utiliser React sans dangerouslySetInnerHTML et échapper les valeurs affichées. — Pratique suivie (code React standard), éviter d'insérer HTML externe.

### 2.4 Sécurisation de la base de données
- Accès restreint : la base PostgreSQL n'est pas exposée directement au réseau public dans le déploiement recommandé ; accès via réseau privé ou socket. — Recommandé / à vérifier selon l'hébergement.
- Comptes et permissions : utiliser un rôle DB dédié avec permissions minimales (lecture/écriture sur les tables nécessaires). — Recommandé.
- Sauvegardes régulières : planifier backups (dump ou snapshot) et vérifier procédure de restauration. — Recommandé.

### 2.5 Gestion des secrets
- Fichiers `.env` utilisés pour stocker secrets (DB URL, SECRET_SESSION) : ne pas committer, stocker dans le CI / secrets manager en production. — Recommandé et partiellement respecté (vérifier .gitignore et absence de `.env` committé).


## 3. Validation de la sécurité (tests / outils)
Actions réalisées ou recommandées :
- `npm audit` sur les dépendances (recommandé à chaque build). — Recommandé.
- Scan statique de dépendances (Snyk / Dependabot) et mise à jour régulière. — Recommandé.
- Tests manuels : vérification que la création de produit nécessite authentification admin (tester endpoints `/api/auth/me`, `/api/products`). — Réalisé pendant le développement.
- Analyse des entêtes HTTP (ex : vérifier HSTS, X-Frame-Options, Content-Security-Policy) : ajouter CSP stricte pour limiter sources de scripts. — Partiellement recommandé, pas entièrement implémenté.

Si un pentest formel doit être fait : prioriser tests d'authentification, contrôle d'accès, XSS, CSRF, et exposition de la DB.


## 4. Cadre légal (RGPD et bonnes pratiques)
### 4.1 Données personnelles
- Données collectées ici : email admin (gestion des accès), données de commande si utilisateurs passeraient des commandes. Même si le site gère peu de données personnelles, respecter le principe de minimisation.

### 4.2 Mesures pour conformité
- Minimiser les données stockées et documenter leur usage dans le wiki.
- Conserver les sauvegardes chiffrées (ou contrôler l'accès aux sauvegardes).
- Fournir un moyen de suppression/rectification des données personnelles si applicable.
- Documenter la politique de conservation des données.


## 5. Suivi et maintenance
- Logs : garder logs serveur (sans secrets) et mettre en place rotation (logrotate) ; centraliser les logs si possible (ELK / Loki) pour faciliter investigation.
- Monitoring : superviser disponibilité (uptime), erreurs 5xx et latence via un outil simple (Prometheus/Grafana ou service externe).
- Alerting : déclencher alertes pour erreurs critiques et baisse de disponibilité.
- Processus de mise à jour : appliquer patchs de sécurité OS/librairies rapidement avec fenêtres planifiées et notices de rollback.


## 6. Diagramme de flux de données
- Inclure ici un visuel montrant : Utilisateur (navigateur) ⇄ Frontend (Vite / React) ⇄ Reverse proxy TLS (Caddy) ⇄ Backend Node (Prisma) ⇄ PostgreSQL.
- Pour le wiki : ajouter un fichier image `DFD.png` ou `DFD.svg` dans le dépôt wiki et insérer le lien markdown : `![DFD](DFD.png)`.


## 7. Bilan et limites
- Ce qui est fait : sessions HttpOnly, stockage de session côté DB, utilisation de Prisma (réduction du risque d'injection), envoi des cookies avec 'credentials'.
- Limites actuelles : absence d'un CSP strict et d'un scan de dépendances automatisé dans la CI, procédure de backup/restauration documentée mais à automatiser, validation d'entrées à renforcer (Zod/Joi), et tests de pentest formel non exécutés.

## 8. Priorités d'amélioration (court terme)
1. Ajouter une validation formelle des entrées côté backend (ex. Zod) et rejeter les requêtes invalides.
2. Mettre en place Dependabot / Snyk et exiger green on `npm audit` pour merges.
3. Ajouter Content-Security-Policy et vérifier HSTS en production.
4. Automatiser backups et tests de restauration.
5. Documenter la procédure d'urgence (révocation de sessions, rotation secrets).


---

Annexe — Actions concrètes à faire maintenant
- Vérifier que `frontend/src/services/api.js` et les appels fetch/axios utilisent bien l'option `credentials: 'include'` ou `axios({ withCredentials: true })`.
- Vérifier que la configuration de cookie dans le serveur définit `Secure` seulement en production et `SameSite='Lax'` ou `Strict` selon besoin.
- S'assurer que `.env` n'est pas committé et que les secrets sont fournis par le mécanisme CI / secrets manager.

Si tu veux, j'intègre ici un modèle de contrôles automatiques (script npm) pour lancer `npm audit`, exécuter un scanner statique et générer un rapport résumé à mettre dans le wiki.

