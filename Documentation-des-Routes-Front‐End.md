# Documentation des Routes Front-End

Le fichier principal du projet définit les routes front-end à l'aide de la bibliothèque de routage `react-router`. Ci-dessous se trouve une documentation des principales routes utilisées dans l'application.

## Table des Matières

1. [Dashboard](#dashboard)
2. [Suivi de Commande](#suivi-de-commande)
3. [Commandes Client](#commandes-client)
4. [Accueil](#accueil)
5. [Connexion](#connexion)
6. [Inscription](#inscription)
7. [Vérification d'Email](#vérification-d-email)
8. [Mot de Passe Oublié](#mot-de-passe-oublié)
9. [Réinitialisation de Mot de Passe](#réinitialisation-de-mot-de-passe)
10. [Espace Privé](#espace-privé)
   - [Liste des Utilisateurs](#liste-des-utilisateurs)
   - [Profil Utilisateur](#profil-utilisateur)
   - [Remplir un Restaurant](#remplir-un-restaurant)
   - [Produits d'un Restaurant](#produits-d-un-restaurant)
   - [Paiement](#paiement)
   - [Liste des Restaurants](#liste-des-restaurants)

---

## 1. Dashboard
- **Chemin :** `/dash`
- **Description :** Page principale du tableau de bord accessible aux utilisateurs ayant le rôle de "manager".
- **Composant :** `<DashboardNavbar />`

## 2. Suivi de Commande
- **Chemin :** `/track-order/:orderId`
- **Description :** Page de suivi d'une commande spécifique.
- **Composant :** `<TrackOrder />`

## 3. Commandes Client
- **Chemin :** `/ClientOrder`
- **Description :** Page affichant les commandes clients.
- **Composant :** `<ClientOrders />`

## 4. Accueil
- **Chemin :** `/`
- **Description :** Page d'accueil de l'application.
- **Composant :** `<Home />`

## 5. Connexion
- **Chemin :** `/login`
- **Description :** Page de connexion pour les utilisateurs.
- **Composant :** `<LoginPage />`

## 6. Inscription
- **Chemin :** `/register`
- **Description :** Page d'inscription pour les nouveaux utilisateurs.
- **Composant :** `<RegisterPage />`

## 7. Vérification d'Email
- **Chemin :** `/mail/verify-email`
- **Description :** Page pour la vérification d'email après l'inscription.
- **Composant :** `<VerificationPage />`

## 8. Mot de Passe Oublié
- **Chemin :** `/forgot`
- **Description :** Page pour la récupération du mot de passe.
- **Composant :** `<ForgotPasswordPage />`

## 9. Réinitialisation de Mot de Passe
- **Chemin :** `/user/reset-password/:token/:email`
- **Description :** Page pour la réinitialisation du mot de passe après la récupération.
- **Composant :** `<ResetPasswordPage />`

## 10. Espace Privé

Les routes suivantes nécessitent une authentification.

### Liste des Utilisateurs
- **Chemin :** `/users`
- **Description :** Page affichant la liste des utilisateurs.
- **Composant :** `<UserListPage />`

### Profil Utilisateur
- **Chemin :** `/profile`
- **Description :** Page du profil utilisateur.
- **Composant :** `<ProfilePage />`

### Remplir un Restaurant
- **Chemin :** `/manager/fill-restaurant`
- **Description :** Page pour remplir les informations d'un restaurant.
- **Composant :** `<FillRestaurant />`

### Produits d'un Restaurant
- **Chemin :** `/:restaurantName/products`
- **Description :** Page affichant les produits d'un restaurant spécifique.
- **Composant :** `<Products />`

### Paiement
- **Chemin :** `/checkout`
- **Description :** Page pour le processus de paiement.
- **Composant :** `<Checkout />`

### Liste des Restaurants
- **Chemin :** `/restaurants`
- **Description :** Page affichant la liste des restaurants.
- **Composant :** `<Restaurant />`
