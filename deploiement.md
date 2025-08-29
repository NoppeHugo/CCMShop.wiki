## 1. Choix du serveur d'hébergement

Pour ce projet j'ai choisi un VPS Linux OVH (Ubuntu 22.04/24.04) : configuration minimale recommandée pour le MVP — 1 vCPU, 2–4 GB RAM, 20–40 GB SSD. Fournisseurs Le VPS permet d'héberger Docker, la base Postgres et le reverse-proxy (Caddy).

## 2. Configuration matérielle recommandée

- CPU : 1–2 vCPU
- RAM : 2–4 GB
- Stockage : 20–40 GB SSD
- Sauvegarde : planifier dump Postgres régulier 

Ces ressources sont suffisantes pour une boutique artisanale à faible trafic.

## 3. Technique de déploiement

Procédure minimale manuelle :
1. Se connecter au VPS (SSH).
2. Cloner ou pull le dépôt : `git pull`.
3. Placer/mettre à jour `.env` avec `DATABASE_URL`, `SESSION_SECRET`, etc.
4. Lancer : `docker-compose build && docker-compose up -d` (ou `docker compose` selon l'installation).
5. Appliquer les migrations Prisma si nécessaire : ex. `docker exec -it <backend> npx prisma migrate deploy`.
6. Vérifier les services : `docker-compose logs -f backend proxy`.

## 4. Automatisation (CI/CD)

Option simple : pipeline GitHub Actions qui build les images et exécute les tests, puis déploie via SSH (script qui exécute `git pull && docker-compose pull && docker-compose up -d`).

Remarque : pour l'instant le déploiement  rester manuel ; automatiser via Actions est prévu ensuite pour fiabiliser les mises à jour.


