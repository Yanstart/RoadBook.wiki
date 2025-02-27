# Résumé coaching 5.a
```diff
+ Qu'avez vous comme données dans Firebase ? Quel est le format ?
+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?
+ Comment récupérez-vous les données ?
```

## 1. Les données dans Firebase

Firebase est utilisé pour stocker certaines données spécifiques du projet, notamment :
- **Utilisateurs** : Informations liées à l'authentification et aux rôles.
- **Logs d'activité** : Suivi des actions effectuées dans l'application.
- **Notifications** : Messages envoyés en temps réel aux utilisateurs.
- **Données temporaires** : Informations à usage court, comme les sessions.

Toutes ces données sont stockées au format **JSON** dans Firestore.

## 2. Enregistrement de données

Les données sont enregistrées dans Firebase via plusieurs méthodes :
- **Automatiquement par l’application** : Lorsqu’un utilisateur s’inscrit ou interagit avec l'application.
- **Avec des scripts backend** : Pour gérer des mises à jour ou stocker des logs d’activité.
- **Par l’interface Firebase** : En cas de tests ou de corrections manuelles.

## 3. Récupération de données

Les données sont récupérées via :
- **Requêtes directes depuis l’application** : Grâce au SDK Firebase.
- **API Backend** : Certaines données sont récupérées et traitées avant d’être exposées au frontend.
- **Notifications en temps réel** : Firebase Firestore envoie automatiquement des mises à jour aux clients abonnés aux collections de données.

## 4. Infos utiles pour comprendre le travail effectué et l'utilisation de Firebase au sein de votre projet

- **Authentification avec Firebase Auth** : Sécurisation des utilisateurs.
- **Utilisation de Firestore pour les données dynamiques** : Permet un accès rapide et une synchronisation en temps réel.
- **Gestion des notifications avec Firebase Cloud Messaging (FCM)** : Notifications push sur mobile.
- **Sécurisation des accès via Firestore Rules** : Définition des droits d'accès aux données en fonction des rôles utilisateurs.

L’intégration de Firebase dans le projet permet ainsi une gestion fluide des utilisateurs, des sessions et des notifications, tout en conservant une architecture hybride avec PostgreSQL pour les données critiques.
