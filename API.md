# Documentation API - Nonvi voyage #

## introduction

Cette documentation décrit tous les endpoints de l'API REST de Nonvi Voyage.


### Informations Générales
- **URL de base** : 
- **Format** :JSON
- **Versioning** : v1
- **Encodage** : UTF-8



### Authentification 
La plupart des endpoints nécessitent une authethification avec Laravel Sanctum via **Bearer Token**

**Comment s'authentifier** :
1. Appelez `/v1/login` pour obtenir un token
2. Incluez ce token dans vos requêtes :
```http
Authorization: Bearer {votre_token}
Accept: application/json
Content-Type: application/json
```


### Codes de Réponse HTTP

| Code | Signification | Description |
|------|---------------|-------------|
| 200 | OK | Requête réussie |
| 201 | Created | Ressource créée avec succès |
| 400 | Bad Request | Paramètres invalides |
| 401 | Unauthorized | Token manquant ou invalide |
| 403 | Forbidden | Accès refusé |
| 404 | Not Found | Ressource introuvable |
| 422 | Unprocessable Entity | Erreur de validation |
| 500 | Internal Server Error | Erreur serveur |

### Format des Réponses

**Succès** :
```json
{
  "success": true,
  "data": {...},
  "message": "Operation successful"
}
```

**Erreur** :
```json
{
  "success": false,
  "message": "Error description",
  "errors": {...}
}
```


## Gestion des Erreurs

### Erreurs de Validation (422)
```json
{
  "success": false,
  "message": "Les données fournies sont invalides",
  "errors": {
    "phone": ["Le numéro de téléphone est requis"],
    "password": ["Le mot de passe doit contenir au moins 6 caractères"]
  }
}
```

### Erreurs d'Authentification (401)
```json
{
  "success": false,
  "message": "Non authentifié. Token manquant ou invalide"
}
```

### Erreurs Serveur (500)
```json
{
  "success": false,
  "message": "Une erreur serveur s'est produite. Veuillez réessayer."
}
```

> pas d'exemples de requêtes et de réponses JSON pour le moment car j'ai pas testé dans laravel mais est ce que c'est obligé ? ( demander à Mr Paul)
> pas de codes d'erreurs exacts non plus mais j'ai mis les généraux sur lesquels on tombe souvent pour le moment
> je n'ai pas mis les routes inactives dans la docu ( celles grisées ni les doublons)
> pas de paramètres non plus pour chaque endpoint ni d'indicateurs d'authentification claire
> dans le fichier api dan le repo surement dupplication pour les deux review en get ( ligne 85 et 86) pareils dans evaluation (ligne 97 et 98) dans station ( ligne 75 et 144) et dans lines ( ligne 82 et 153)

Dans ce fichiers tous les endpoints vont être classés dans différentes catégories : 

## Table des matières ##

- [Documentation API - Nonvi voyage](#documentation-api---nonvi-voyage)
  - [introduction](#introduction)
    - [Informations Générales](#informations-générales)
    - [Authentification](#authentification)
    - [Codes de Réponse HTTP](#codes-de-réponse-http)
    - [Format des Réponses](#format-des-réponses)
  - [Gestion des Erreurs](#gestion-des-erreurs)
    - [Erreurs de Validation (422)](#erreurs-de-validation-422)
    - [Erreurs d'Authentification (401)](#erreurs-dauthentification-401)
    - [Erreurs Serveur (500)](#erreurs-serveur-500)
  - [Table des matières](#table-des-matières)
  - [Authentifiaction et comptes](#authentifiaction-et-comptes)
    - [Login](#login)
    - [Register](#register)
    - [Check if phone exists](#check-if-phone-exists)
    - [Reset password](#reset-password)
    - [Get OTP](#get-otp)
    - [Check OTP](#check-otp)
    - [Check client account number](#check-client-account-number)
    - [Check client user](#check-client-user)
    - [Logout](#logout)
  - [Utilisateurs et profils](#utilisateurs-et-profils)
    - [List users](#list-users)
    - [Show user](#show-user)
    - [Account info](#account-info)
    - [Update profile](#update-profile)
    - [Update password](#update-password)
    - [Update user](#update-user)
    - [User locations](#user-locations)
  - [Stations et agences](#stations-et-agences)
    - [List stations](#list-stations)
    - [Sations town list](#sations-town-list)
    - [Agencies town list](#agencies-town-list)
  - [Lignes et trajets](#lignes-et-trajets)
    - [Lines list](#lines-list)
    - [Get lines](#get-lines)
    - [Get debarquements](#get-debarquements)
  - [Tickets et voyages](#tickets-et-voyages)
    - [Pay ticket](#pay-ticket)
    - [Sell ticket](#sell-ticket)
    - [my tickets](#my-tickets)
    - [Réservation tickets](#réservation-tickets)
    - [Get tickets by seller](#get-tickets-by-seller)
    - [Scan ticket](#scan-ticket)
    - [Reprint ticket](#reprint-ticket)
  - [Packages](#packages)
    - [Register package](#register-package)
    - [Receive package](#receive-package)
    - [Get package](#get-package)
    - [Search package by code](#search-package-by-code)
    - [My packages](#my-packages)
    - [Get cars](#get-cars)
  - [Paiement et recharge](#paiement-et-recharge)
    - [Charging account](#charging-account)
    - [Ask card](#ask-card)
    - [Recharge compte users](#recharge-compte-users)
    - [Recharge compte agents](#recharge-compte-agents)
    - [Charge client account](#charge-client-account)
    - [Paiement tickets](#paiement-tickets)
    - [Paiement](#paiement)
    - [Charging requests](#charging-requests)
    - [Get recharges agent](#get-recharges-agent)
    - [Check travels - departs - seats -amount](#check-travels---departs---seats--amount)
  - [Reviews et évaluations](#reviews-et-évaluations)
    - [Reviews](#reviews)
    - [Index of testimony](#index-of-testimony)
    - [Evaluations](#evaluations)
    - [Survey](#survey)
  - [Carburations](#carburations)
  - [Categories](#categories)
  - [Dispatch et messages](#dispatch-et-messages)
    - [Dispatches](#dispatches)
    - [Send message](#send-message)
    - [Message list](#message-list)
    - [Notification list](#notification-list)
  - [EMECEF facturation electronique](#emecef-facturation-electronique)
    - [Check EMECEF API](#check-emecef-api)
    - [Init EMECEF invoice](#init-emecef-invoice)
    - [Validate EMECEF invoice](#validate-emecef-invoice)
  - [Autres](#autres)
    - [Landing points](#landing-points)
    - [Landing points by line](#landing-points-by-line)
    - [Tarification](#tarification)
    - [Parameter by slug](#parameter-by-slug)
    - [Parameters list](#parameters-list)

-----

## Authentifiaction et comptes

### Login
- **Méthode** : POST
- **Endpoint** :'/v1/login'
- **Description** : permet à un utilisateur de se connecter avec son numéro de téléphone et un mot de passe
  
### Register
- **Méthode** : POST
- **Endpoints** : '/v1/register'
- **Description** : permet à un nouvel utilisateur de créer un compte
  
### Check if phone exists
- **Méthode** : POST
- **Endpoints**: '/v1/check-if-phone-exists'
- **Description** : Vérifie si le numéro de téléphone est déjà enregistré

### Reset password
- **Méthode** : POST
- **Endpoints** : '/v1/reset-password'
- **Description** : Permet de réinitialisé le mot de passe d'un utilisateur

### Get OTP
- **Méthode** : POST
- **Endpoints** : '/v1/get-otp'
- **Description** : Demande un code OTP pour vérification

### Check OTP
- **Méthode** : POST
- **Endpoints** : '/v1/check-otp'
- **Description** : Vérifie la validité du code OTP renseigné

### Check client account number
- **Méthode** : POST
- **Endpoints** : '/v1/check-client-account-number'
- **Description** : Vérifie si le numéro de compte client renseigné est correct

### Check client user
- **Méthode** : POST
- **Endpoint** : '/v1/check-client-user'
- **Description** : Permet de vérifier l'existance et les informations d'un compte client

### Logout
- **Méthode** : POST
- **Endpoint** : '/v1/logout'
- **Description** : Permet à un utilisateur de se déconnecter

-----

> Les prochains endpoints compris dans la balise verte nécessitent une authentification valide 

## Utilisateurs et profils

### List users
- **Méthode** : GET
- **Endpoint** : '/v1/users'
- **Description** : Renvoie la liste de tous les utilisateurs 

### Show user
- **Méthode** : GET
- **Endpoint** : '/v1/user'
- **Description** : Renvoie les informations de l'utilisateur connecté
  
### Account info
- **Méthode** : GET
- **Endpoint** : '/v1/account/{userId}'
- **Description** : Renvoie les informations du compte d'un utilisateur
- **Authentification** : NON
- **Exemple de requête** : 
  
   public function info(Request $request, $userId): \Illuminate\Http\JsonResponse
    {
        $user = User::find($userId);
        return response()->json([
            'success' => true,
            'data'    => $user->account()->with(['accountHistories' => function ($query) {
                $query->orderBy('created_at', 'desc'); // du plus récent au plus ancien
            }])->get(),
        ]);

    }

  
### Update profile
- **Méthode** : POST
- **Endpoint** : '/v1/profile/update'
- **Description** : Met à jour les informations du profil de l'utilisateur

### Update password
- **Méthode** : POST
- **Endpoint** : '/v1/profile/update-password'
- **Description** : Modifie le mot de passe de l'utilisateur

### Update user
- **Méthode** : POST
- **Endpoint** : '/v1/update-profile'
- **Description** : Met à jour certaines informations de l'utilisateur

### User locations
- **Méthode** : GET
- **Endpoint** : '/v1/locations'
- **Description** : Récupère la localisation actuelle associée à l'utilisateur ( pas besoin d'authentification)


----

## Stations et agences

### List stations
- **Méthode** : GET
- **Endpoint** : '/v1/stations'
- **Description** : Récupère la liste de toutes les stations (pas besoin d'authentification)

### Sations town list
- **Méthode** : GET
- **Endpoint** : '/v1/stations-town-list'
- **Description** : Récupère la liste des villes dans lesquels il y a des stations (pas besoin d'authentification)

### Agencies town list
- **Méthode** : GET
- **Endpoint** : '/v1/agencies-town-list'
- **Description** : Récupère la liste des agences par villes
- **Authentification** : 
- **Exemple de requêtes** :
{
 public function index(): \Illuminate\Http\JsonResponse
    {
        $agencies = Agency::with('town')
            ->get()
            ->groupBy('town.title')
            ->toArray();

        return response()->json([
            'success' => true,
            'data' => $agencies
        ]);
    }
}



----

## Lignes et trajets

### Lines list
- **Méthode** : GET
- **Endpoint** : '/v1/lines-list'
- **Description** : Récupère la liste de toutes les lignes de transport disponible

### Get lines
- **Méthode** : GET
- **Endpoint** : '/v1/get-lines'
- **Description** : Récupère la liste des lignes de transport et leurs détails

### Get debarquements
- **Méthode** : GET
- **Endpoints** : '/v1/get-debarquements'
- **Description** : Récupère la liste complète des points de débarquement

## Tickets et voyages

### Pay ticket
- **Méthode** : POST
- **Endpoint** : '/v1/pay-ticket'
- **Description** : Permet de payer un ticket

### Sell ticket
- **Méthode** : POST
- **Endpoint** : '/v1/sell-ticket'
- **Description** : permet la vente de ticket par un commercial avec un TPE

### my tickets
- **Méthode** : GET
- **Endpoint** : '/v1/my-tickets/{userId}'
- **Description** : Donne la liste des tickets d'un utilisateur spécifique

### Réservation tickets
- **Méthode** : POST
- **Endpoint** : '/v1/reservation-tickets'
- **Description** : Permet de réserver un ou plusieurs tickets

### Get tickets by seller
- **Méthode** : GET
- **Endpoint** : '/v1/get-tickets/{seller_id}'
- **Description** : Donne la liste des tickets vendus par un commercial

### Scan ticket
- **Méthode** : GET
- **Endpoint** : '/v1/scan-ticket/{ticket_id}/{seller_id}'
- **Description** : Permet de scanner un ticket par un commercial via un TPE

### Reprint ticket
- **Méthode** : POST
- **Endpoint** : '/v1/reprint-ticket
- **Description** : Permet de réimprimer un ticket

----

## Packages

### Register package
- **Méthode** : POST
- **Endpoint** : '/v1/register-package'
- **Description** : Permet d'enregistrer un nouveau colis

### Receive package
- **Méthode** : POST
- **Endpoint** : '/v1/receive-package'
- **Description** : Permet de récupérer un colis

### Get package
- **Méthode** : GET
- **Endpoint** : '/v1/get-packages/{userId}'
- **Description** : Donne la liste des colis pour un utilisateur donné quand on fait la recherche depuis un commercial ( avec tpe)

### Search package by code
- **Méthode** : GET
- **Endpoint** : '/v1/search-package/{code}'
- **Description** : Recherche un colis grace à son numéro code colis

### My packages
- **Méthode** : GET
- **Endpoint** : '/v1/my-packages/{userId}'
- **Description** : Donne la liste des colis associés à l'utilisateur (compte personnel)

### Get cars
- **Méthode** : GET
- **Endpoint** : '/v1/get-cars'
- **Description** : Donne la liste des cars disponibles pour faire transiter les colis


----

## Paiement et recharge

### Charging account
- **Méthode** : POST
- **Endpoint** : '/v1/charging-account'
- **Description** : Permet de recharger le compte utilisateur

### Ask card
- **Méthode** : POST
- **Endpoint** : '/v1/askcard'
- **Description** : Permet de demander une carte
- **Authentification** : 
- **Exemple de requête** : 


### Recharge compte users
- **Méthode** : POST
- **Endpoint** : '/v1/recharge-compte-users'
- **Description** : Permet de recharger le compte utilisateur soit même par carte

### Recharge compte agents
- **Méthode** : POST
- **Endpoint** : '/v1/recharge-compte-agents'
- **Description** : Permet de recharger le compte d'un commercial par carte ( lorsque le client recharche son compte le commercial prend l'argent mais il doit pouvoir crédité le compte du client)
  
### Charge client account
- **Méthode** : POST
- **Endpoint** : '/v1/charge-client-account'
- **Description** : Permet de recharger le comptze client en station
- **Authentification** : NON
- **Exemple de requête** : 
public function charge(Request $request): \Illuminate\Http\JsonResponse
    {
        $validator = \Validator::make($request->all(), [
            'transactionId' => 'required',
            'userId'        => 'required',
            'amount'        => 'required',
        ]);

        if ($validator->fails()) {
            return response()->json([
                'success'   => false,
                'hasErrors' => true,
                'errors'    => $validator->errors()->all(),
            ]);
        }

        $status = false;
        if (isset($request->status)) {
            $status = $request->status;
        }

        ChargingAccount::create([
            'user_id'        => $request->userId,
            'amount'         => $request->amount,
            'transaction_id' => $request->transactionId,
            'status'         => $status,
        ]);

        $this->sendMail("Recharge de compte", "Nouvelle demande de recharge d'un compte.\n
        Montant : " . $request->amount . " FCFA\n
        ID de la transaction : " . $request->transactionId . "\n
        Numéro de téléphone : " . User::find($request->userId)->phone);
        // Notification::send(User::all(), new AccountChargeRequestNotification);
        // return redirect()->back();

        return response()->json([
            'success' => true,
            'message' => 'Votre requête a été envoyée avec succès',
        ]);
    }


### Paiement tickets
- **Méthode** : POST
- **Endpoint** : '/v1/paiement-tickets'
- **Description** : paiement d'un ou plusieurs tickets

### Paiement
- **Méthode** : POST
- **Endpoint** : '/v1/paiement'
- **Description** : Route générale pour les paiement qui compte comme une finalisation du paiement après avoir interrogé le systhème externe pour le paiement

### Charging requests
- **Méthode** : GET
- **Endpoint** : '/v1/charging-requests/{userId}'
- **Description** : Récupère l'historique des demandes de recharge d'un utilisateur donné
- **Authentification** : NON
- **Exemple de requête** : 
public function chargingRequests(Request $request, $userId)
    {
        $chargingRequests = ChargingAccount::where('user_id', $userId)
            ->orderBy('id', 'desc')
            ->limit(10)
            ->get()
            ->toArray();

        return response()->json([
            'success' => true,
            'data'    => $chargingRequests,
        ]);
    }


### Get recharges agent
- **Méthode** : GET
- **Endpoint** : '/v1/recharges-agent'
- **Description** : Récupère la liste des recharges faites par un commercial ( avec le TPE)

### Check travels - departs - seats -amount
- **Méthode** : POST
- **Endpoint** : '/v1/check-travels'
-                '/v1/check-departs'
-                '/v1/check-seats'
-                '/v1/check-travel-amount'
- **Description** : Permet d'effectuer des vérifications liés aux voyages et aux sièges


----

## Reviews et évaluations

### Reviews
- **Méthode** : GET
- **Endpoint** : '/v1/reviews'
- **Description** : Récupère tous les avis

- **Méthode** : POST
- **Endpoint** : '/V1/reviews'
- **Description** : Permet de créer un nouvel avis

- **Méthode** : GET
- **Endpoint** : '/v1/reviews/{review}'
- **Description** : Récupère un avis spécifique

- **Méthode** : PUT
- **Endpoint** : '/v1/reviews/{review}'
- **Description** : Met à jour un avis spécifique

- **Méthode** : DELETE
- **Endpoint** : '/v1/reviews/{review}'
- **Description** : supprime un avis spécifique

### Index of testimony
- **Méthode** : GET
- **Endpoint** : '/v1/indexOfTestimony'
- **Description** : Récupère les témoignages mis en avant

### Evaluations
- **Méthode** : GET
- **Endpoint** : '/v1/evaluations'
- **Description** : Récupère toutes les évaluations d'un utilisateur

- **Méthode** : POST
- **Endpoint** : '/v1/evaluations'
- **Description** : Permet de créer une nouvelle évaluation

- **Méthode** : GET
- **Endpoint** : '/v1/evaluations/{evaluation}'
- **Description** : Récupère les détails d'une évaluation spécifique

- **Méthode** : PUT
- **Endpoint** : '/v1/evaluations/{evaluation}'
- **Description** : Mettre à jour une évaluation déjà existante ( correction par l'utilisateur ou modération par l'admin)

- **Méthode** : DELETE
- **Endpoint** : '/v1/evaluations/{evaluation}'
- **Description** : Supprime une évaluation existante

### Survey
- **Méthode** : GET
- **Endpoint** : '/v1/survey'
- **Description** : Récupère les enquêtes disponibles


----

## Carburations
- **Méthode** : GET
- **Endpoint** : '/v1/carburations'
- **Description** : Récupère la liste de toutes les opérations de carburant faites

- **Méthode** : POST
- **Endpoint** : '/v1/carburations'
- **Description** : Permet de saisir une nouvelle opération de carburation

- **Méthode** : GET
- **Endpoint** : '/v1/carburations/{carburation}'
- **Description** : Récupère les détails d'une opération de carburation spécifique

- **Méthode** : PUT
- **Endpoint** : '/v1/carburations/{carburation}'
- **Description** : Met à jour les détails d'une opération de carburation spécifique ( mauvais remplissage du prix, mauvaise quantité...)

- **Méthode** : DELETE
- **Endpoint** : '/v1/carburations/{carburation}'
- **Description** : Supprime une opération de carburation spécifique


-----

## Categories
- **Méthode** : GET
- **Endpoint** : '/v1/categories'
- **Decription** : Récupère la liste des catégories pour les colis

----


## Dispatch et messages

### Dispatches
- **Méthode** : POST
- **Endpoint** : '/v1/dispatches'
- **Description** : Permet de créer un nouvel envois

### Send message
- **Méthode** : POST
- **Endpoint** : '/v1/send-message'
- **Description** : Permet d'envoyer un message à un utilisateur

### Message list
- **Méthode** : GET
- **Endpoint** : '/v1/messages-list/{userId}'
- **Description** : Récupère la liste des messages d'un utilisateur donné

### Notification list
- **Méthode** : GET
- **Endpoint** : '/v1/notifications-list'
- **Description** : Récupère les notification de l'utilisateur


----

## EMECEF facturation electronique

### Check EMECEF API
- **Méthode** : GET
- **Endpoint** : '/v1/check-emecef-api'
- **DEscription** : Vérifie la disponibilité et le statut de l'API EMECEF

### Init EMECEF invoice
- **Méthode** : POST
- **Endpoint** : '/v1/init-emecef-invoice'
- **Description** : Permet d'initialiser une nouvelle facture électronique EMECEF

### Validate EMECEF invoice
- **Méthode** : GET
- **Endpoint** : '/v1/validate-emecef-invoice/{UID}/{ACTION}'
- **Description** : Valide ou annule une facture électronique EMECEF

----


## Autres 

### Landing points
- **Méthode** : GET
- **Endpoint** : '/v1/landing-points'
- **Description** : Récupère la liste des points de débarquement

### Landing points by line
- **Méthode** : GET
- **Endpoint** : '/v1/landing-points/{lineId}'
- **Description** : Récupère la liste des point de débarquement pour une ligne spécifique

### Tarification
- **Méthode** : GET
- **Endpoint** : '/v1/tarifications'
- **Description** : Récupère la liste des tarification

### Parameter by slug
- **Méthode** : GET
- **Endpoint** : '/v1/parameter/{slug}'
- **Description** : Récupère un paramètre de configuration spécifique grace au slug

### Parameters list
- **Méthode** : GET
- **Endpoint** : '/v1/parameters-list'
- **Description** : Récupère la liste de tous les paramètres de configuration de l'application

