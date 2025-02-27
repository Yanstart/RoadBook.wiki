# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement
```

## 1. Choix de conception pour l'API

L'API suit une architecture **RESTful** avec les principes suivants :
- **Technologie utilisée** : Express.js (Node.js)
- **Format des données** : JSON
- **Versioning** : Préfixe `/api/v1/` pour assurer la compatibilité future
- **Authentification** : JWT (JSON Web Token) pour sécuriser l’accès aux ressources
- **Nom des ressources** : Utilisation de noms au pluriel (`/users`, `/transactions`)
- **Méthodes HTTP standardisées** :
  - `GET` : Récupération de ressources
  - `POST` : Création de ressources
  - `PUT/PATCH` : Mise à jour de ressources
  - `DELETE` : Suppression de ressources

## 2. Documentation de l'API

La documentation complète de l'API est disponible ici : [Lien vers la documentation API](./docs/api_documentation.md)

### Exemple de ressource : `Utilisateurs`

- **Endpoint principal** : `/api/v1/users`
- **Méthodes disponibles** :
  - `GET /users` → Récupérer la liste des utilisateurs
  - `POST /users` → Créer un utilisateur
  - `GET /users/:id` → Récupérer un utilisateur spécifique
  - `PUT /users/:id` → Mettre à jour un utilisateur
  - `DELETE /users/:id` → Supprimer un utilisateur

#### Exemple de requête `GET /users/1`
```bash
curl -X GET "https://api.example.com/api/v1/users/1" -H "Authorization: Bearer <token>"
```

#### Exemple de réponse
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "johndoe@example.com",
  "created_at": "2024-02-27T12:00:00Z"
}
```

## 3. Outils utilisés pour développer et tester l'API

- **Postman** : Pour tester les endpoints de l’API et valider les réponses.
- **Swagger (OpenAPI)** : Génération automatique de la documentation interactive.
- **Jest & Supertest** : Framework de tests unitaires et d’intégration.
- **Docker** : Conteneurisation de l'API pour uniformiser les environnements.
- **PgAdmin** : Gestion et visualisation de la base de données PostgreSQL.

L'API est testée régulièrement et mise à jour en fonction des retours du développement.
