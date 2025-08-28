# Résumé coaching 2a

Voici le dossier « Analyse des besoins » rédigé par mes soins pour le projet réalisé seul avec ma cliente : ma mère, Mme Sylvie Catteau. J'ai documenté le contexte, nos échanges et la solution proposée de manière concise et honnête.

# 1. Description du Client

## 1.1 Présentation du client

Nom : Sylvie Catteau

Domaine : créations artisanales de bijoux (colliers), vente locale et commandes personnalisées.

Description courte : Sylvie conçoit et vend des colliers faits main. Elle travaille à petite échelle, réalise des pièces sur commande, et vend principalement via des marchés locaux et le bouche-à-oreille. Elle souhaite disposer d'une vitrine en ligne simple qui lui permette de présenter ses produits, recevoir des commandes et centraliser les demandes personnalisées.

## 1.2 Contacts avec le client

J'ai travaillé seul sur ce projet et j'ai organisé des échanges réguliers avec Sylvie, principalement au domicile. Ces rencontres m'ont permis de clarifier ses besoins, d'itérer sur le design et d'obtenir des retours rapides.

### 1.2.1 Organisation des interactions avec le client

- Fréquence : rencontres physiques au domicile tous les 7–10 jours pendant la phase de conception (adaptable selon l'avancement).
- Mode : démonstration fonctionnelle (navigation sur prototype), discussion des fonctionnalités prioritaires, validation des maquettes papier ou screenshots.

### 1.2.2 Compte-rendu des contacts

| Date       | Éléments discutés                                    | Feedback / décision prise |
|------------|------------------------------------------------------|---------------------------|
| 2025-07-10 | Présentation du projet, objectifs généraux           | Intérêt, valider gamme de produits à exposer |
| 2025-07-20 | Validation page produit & page admin                 | Préférence pour interface simple, images grandes |
| 2025-08-05 | Retour sur prototype (catalogue, fiche produit)      | Correction texte, ajouter variantes couleurs |
| 2025-08-18 | Tests commande fictive                               | Fonctionnement OK|

# 2. Description du Projet

## 2.1 Contexte

Sylvie vend des colliers artisanaux sans présence web structurée. Elle souhaite toucher une clientèle plus large tout en gardant la simplicité de gestion et la possibilité de traiter des commandes personnalisées.

## 2.2 Description du besoin

Besoins principaux identifiés :
- Présenter un catalogue clair avec photos et descriptions
- Permettre au client de commander en ligne (ou au moins envoyer une demande de commande personnalisée)
- Fournir un espace d'administration simple pour ajouter/éditer/supprimer des produits
- Gérer les commandes reçues et l'état (nouvelle, traitée, envoyée)

Contrainte utilisateur : Sylvie n'est pas à l'aise avec des outils complexes ; l'interface doit rester intuitive et peu chargée.

Actuellement : ventes locales et téléphone. Les commandes sont gérées manuellement via messages ou appel.

## 2.3 Solution imaginée avec le client

Solution retenue : une application web à deux facettes — une vitrine publique (catalogue, fiches produits) et une interface d'administration protégée par authentification (pour gérer le catalogue et visualiser les commandes).

Points techniques :
- Catalogue paginé, fiches produits avec galerie d'images
- Formulaire de commande simple (nom, email, adresse, items, commentaire)
- Espace admin protégé (login) pour CRUD produits et suivi des commandes
- Option d'export CSV des commandes pour la comptabilité

## 2.4 Objectif / valeur ajoutée pour le client

Ce projet permet à Sylvie de :
- Augmenter sa visibilité en dehors des marchés locaux
- Faciliter la réception et le suivi des commandes
- Gagner du temps administratif (centralisation des demandes)
- Présenter un catalogue soigné qui valorise ses créations

L'outil est dimensionné pour rester simple et maintenable, afin que Sylvie puisse l'utiliser sans effort quotidien important.

## 2.5 Contraintes

- Budget limité : solutions open-source et hébergement économique privilégiés
- Simplicité d'usage pour une utilisatrice non-technique
- Hébergement : privilégier un déploiement simple (Docker sur VPS ou hébergement géré)
- Sécurité : authentification admin par session, sauvegarde régulière de la base
- Performance : pages légères, optimisation des images
- Multilingue : non prioritaire (français seulement pour l'instant)

## 2.6 Alternatives existantes

Alternatives considérées :
- Utiliser une marketplace (Etsy) : rapide mais peu personnalisé et commissions élevées
- Utiliser une solution clé-en-main (Wix/Shopify) : interface simple mais coûts mensuels et moins de contrôle
- Développer une solution sur-mesure (choisie) : contrôle total, coût initial en temps, maintenance à prévoir

Justification du choix : la solution sur-mesure permet d'avoir une vitrine fidèle à l'image de Sylvie, sans frais récurrents importants pour les commissions, et facilite la gestion des commandes personnalisées.

## 2.7 Objectifs long terme

- Mettre en place un suivi des commandes et des statistiques de ventes
- Prévoir une procédure de sauvegarde et restauration de la base
- Si succès, ajouter des moyens de paiement intégrés 

## 2.8 Principes de conception UI et design

Principes adoptés :
- Minimalisme : interface épurée, éviter l'encombrement
- Priorité aux images : photos grandes et nettes sur les fiches produits
- Accessibilité basique : contraste suffisant, boutons accessibles
- Responsive pour mobile !

Choix esthétiques proposés : palette douce (tons neutres), typographie lisible, boutons contrastés pour les actions primaires (Commander, Ajouter au panier).

---
