# Points d'accès racine

Endpoints racine pour obtenir des informations générales sur l'API.

## Obtenir le statut de l'API

```
GET /api/status
```

Vérifie si l'API est opérationnelle.

**Réponse :**

```json
{
  "success": true,
  "data": {
    "status": "operational",
    "version": "1.0.0",
    "uptime": "5d 12h 34m",
    "timestamp": "2023-06-16T20:30:00Z",
    "environment": "production"
  },
  "message": "API opérationnelle"
}
```

## Vérification de santé

```
GET /api/health
```

Effectue une vérification de santé plus détaillée de l'API.

**Réponse :**

```json
{
  "success": true,
  "data": {
    "services": {
      "api": {
        "status": "healthy",
        "responseTime": 42
      },
      "database": {
        "status": "healthy",
        "responseTime": 78
      },
      "storage": {
        "status": "healthy",
        "responseTime": 35
      },
      "cache": {
        "status": "healthy",
        "responseTime": 12
      }
    },
    "metrics": {
      "totalRequests": 1250836,
      "averageResponseTime": 65,
      "memory": {
        "used": "1.2GB",
        "total": "4GB"
      }
    }
  },
  "message": "Tous les systèmes fonctionnent correctement"
}
```

## Documentation de l'API

```
GET /api
```

Récupère la documentation de l'API.

**Réponse :**

```json
{
  "success": true,
  "data": {
    "name": "RoadBook API",
    "version": "1.0.0",
    "description": "API pour l'application RoadBook, permettant de digitaliser le parcours d'apprentissage de la conduite automobile.",
    "baseUrl": "https://roadbook-backend.onrender.com/api",
    "endpoints": {
      "auth": {
        "register": "POST /api/auth/register - Créer un nouveau compte utilisateur",
        "login": "POST /api/auth/login - S'authentifier et obtenir des jetons",
        "logout": "POST /api/auth/logout - Se déconnecter et invalider les jetons",
        "refreshToken": "POST /api/auth/refresh-token - Obtenir un nouveau jeton d'accès",
        "verify": "GET /api/auth/verify - Vérifier la validité du jeton"
      },
      "users": {
        "me": "GET /api/users/me - Obtenir le profil actuel",
        "update": "PUT /api/users/me - Mettre à jour le profil actuel",
        "changePassword": "PUT /api/users/me/password - Changer le mot de passe",
        "getById": "GET /api/users/:id - Obtenir un utilisateur spécifique",
        "updateUser": "PUT /api/users/:id - Mettre à jour un utilisateur",
        "sessions": "GET /api/users/:userId/sessions - Obtenir les sessions d'un utilisateur"
      },
      // Plus d'endpoints...
    },
    "documentation": "Pour plus d'informations, consultez la documentation détaillée."
  },
  "message": "Documentation de l'API récupérée avec succès"
}
```