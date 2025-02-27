# Résumé coaching 3
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.
+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

Le backend suit une architecture **MVC (Modèle-Vue-Contrôleur)** organisée comme suit :

```
/backend
 ├── controllers/   # Contient la logique métier
 ├── models/        # Contient la définition des modèles de données
 ├── routes/        # Contient les définitions des routes API
 ├── middlewares/   # Gestion des middlewares pour l'authentification et la validation
 ├── config/        # Configuration (Base de données, variables d'environnement, etc.)
 ├── services/      # Logique de services métier
 ├── tests/         # Tests unitaires et d'intégration
 ├── index.js       # Point d'entrée principal du serveur
```

## 1.2 Diagramme de classes UML

![Diagramme de classes](./docs/uml_class_diagram.png)

**Explication :**
- Le **modèle utilisateur** gère les rôles et permissions.
- Le **modèle session** assure le suivi des connexions utilisateurs.
- Les **relations** entre les entités sont modélisées pour assurer l'intégrité des données.

# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

### Schéma relationnel de la base de données

![Schéma relationnel](./docs/database_schema.png)

La base de données repose sur **PostgreSQL** avec les principales entités suivantes :
- **Utilisateurs** : stocke les informations des comptes.
- **Sessions** : suit les connexions.
- **Transactions** : enregistre les interactions principales.

## 2.2 Résumé du fonctionnement général de l'application

L’application suit une architecture **client-serveur** avec un backend en **Node.js (Express.js)** et un frontend en **React Native**. 

![Architecture](./docs/system_architecture.png)

- **Frontend** : Application mobile avec React Native
- **Backend** : API REST en Express.js connectée à PostgreSQL
- **Base de données** : Stockage SQL optimisé pour la scalabilité
- **Authentification** : Gérée via JWT pour sécuriser l’accès utilisateur

## 2.3 Autres diagrammes de fonctionnement et d'architecture

- **Schéma de séquence** : [Schéma](./docs/sequence_diagram.png)
- **Flux d’authentification** : [Diagramme](./docs/auth_flow.png)

# 3. Frontend

## 3.1 Organisation du code

Le frontend suit une structure modulaire :

```
/frontend
 ├── src/
 │   ├── components/       # Composants réutilisables
 │   ├── screens/          # Pages de l'application
 │   ├── navigation/       # Gestion des routes et navigation
 │   ├── services/         # API calls et gestion des données
 │   ├── context/          # Gestion du state global avec Context API
 │   ├── styles/           # Styles globaux et thèmes
 │   ├── App.js            # Point d'entrée de l'application
```

## 3.2 Apparence

**Screenshots de l'application :**

- Écran de connexion : ![Login](./docs/login_screen.png)
- Page d’accueil : ![Home](./docs/home_screen.png)

L’application évoluera selon les retours utilisateurs et l’itération des maquettes.
