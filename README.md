# NONVI VOYAGE PLUS
Blolab travaille depuis 2021 avec Nonvi Voyage plus, une compagnie de transport proposant des services inter-urbains reliant Cotonou et Porto-Novo ( Bénin). Nonvi voyage a fait appel à Blolab pour concevoir une API RESTful interne afin d'avoir un système de gestion des transports efficace permettant des réservations de billets, des envois de colis et des paiements mobiles.

----

## Table des Matières

- [NONVI VOYAGE PLUS](#nonvi-voyage-plus)
  - [Table des Matières](#table-des-matières)
  - [À Propos](#à-propos)
  - [Fonctionnalités Principales](#fonctionnalités-principales)
    - [Pour les Voyageurs](#pour-les-voyageurs)
    - [Pour les Expéditeurs](#pour-les-expéditeurs)
    - [Pour les Commerciaux (avec TPE)](#pour-les-commerciaux-avec-tpe)
  - [Technologies Utilisées](#technologies-utilisées)
    - [Backend](#backend)
    - [Intégrations Externes](#intégrations-externes)
    - [Serveur](#serveur)
  - [Format des données](#format-des-données)
  - [Documentation](#documentation)
  - [Démarrage Rapide](#démarrage-rapide)
    - [Prérequis](#prérequis)
    - [Installation](#installation)

----

## À Propos

Nonvi Voyage est une plateforme de transport interurbain qui permet aux utilisateurs de :
- Réserver et acheter des billets de bus en ligne
- Envoyer des colis entre différentes villes
- Recharger leur compte via mobile money
- Suivre leurs trajets en temps réel

**Version actuelle** : 1.0.0  
**Statut** : En production  
**Date de lancement** : Octobre 2025

----

## Fonctionnalités Principales

### Pour les Voyageurs
-  Réservation et achat de billets
-  Paiement mobile (MTN Mobile Money, Moov Money)
-  Choix de siège en temps réel
-  Notifications SMS/Email
-  Compte prépayé rechargeable

### Pour les Expéditeurs
-  Envoi de colis entre villes
-  Tarification transparente selon poids/distance
-  Confirmation de réception

### Pour les Commerciaux (avec TPE)
-  Vente de billets en station
-  Application pour les TPE dédiée
-  Tableau de bord des ventes
-  Recharge de comptes clients

----

##  Technologies Utilisées

### Backend
- **Langage principale** : PHP ( Laravel)
- **Framework** : Laravel 10.x
- **Base de données** : MySQL 8.0
- **Authentification** : Laravel Sanctum (Bearer Token)
- **API** : RESTful JSON

### Intégrations Externes
- **Paiement Mobile** : API FedaPay / Kkiapay
- **SMS** : Twilio / AfricasTalking
- **Facturation** : EMECEF (Système béninois de facturation électronique)

### Serveur
- **OS** : Ubuntu 22.04 LTS
- **Web Server** : Nginx
- **PHP** : 8.1+

----

## Format des données ##
**type d'API** : REST
**Format des données** : JSON
**Protocole** : HTTP

----


## Documentation

-  [Guide d'utilisation](usage.md) - Comment utiliser l'API
-  [Référence API](api.md) - Liste complète des endpoints
-  [Guide de déploiement](deployment.md) - Installation et configuration
-  [Guide de test](testing.md) - Comment tester l'API
-  [Support](support.md) - Obtenir de l'aide
-  [Roadmap](roadmap.md) - Fonctionnalités à venir
-  [Changelog](CHANGELOG.md) - Historique des versions

----

## Démarrage Rapide

### Prérequis
- **PHP** >= 8.1
- **Composer**
- **MySQL** >= 8.0
- **Node.js & NPM** (pour le frontend)

### Installation
```bash
# 1. Cloner le repository
git clone https://github.com/votre-org/nonvi-voyage-api.git
cd nonvi-voyage-api

# 2. Installer les dépendances
composer install

# 3. Configurer l'environnement
cp .env.example .env
php artisan key:generate

# 4. Configurer la base de données dans .env
DB_DATABASE=nonvi_voyage
DB_USERNAME=votre_user
DB_PASSWORD=votre_password

# 5. Lancer les migrations
php artisan migrate --seed

# 6. Démarrer le serveur
php artisan serve
```

L'API est accessible en local sur ( PRECISER LORSQUE L'URL OFFICIELLE EST OK)


