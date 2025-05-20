# RoadBook API Documentation - Partie 10 : Tableau de bord et Points d'accès racine

Endpoints pour accéder aux données de tableau de bord et aux statistiques.

## Obtenir le tableau de bord de l'utilisateur actuel

```
GET /api/dashboard/me
```

Récupère les données de tableau de bord de l'utilisateur actuellement authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "dashboard": {
      "user": {
        "id": "user_id",
        "firstName": "Prénom",
        "lastName": "Nom",
        "role": "apprentice",
        "totalRoadbooks": 2,
        "totalSessions": 15,
        "totalHours": 22.5
      },
      "roadbooks": [
        {
          "id": "roadbook_id",
          "title": "Mon carnet de conduite",
          "status": "active",
          "progress": 45,
          "totalSessions": 12,
          "totalHours": 18,
          "lastSessionDate": "2023-06-15T14:00:00Z"
        },
        // Plus de roadbooks...
      ],
      "recentSessions": [
        {
          "id": "session_id",
          "roadbookId": "roadbook_id",
          "roadbookTitle": "Mon carnet de conduite",
          "date": "2023-06-15T14:00:00Z",
          "duration": 120,
          "distance": 60.5,
          "guideName": "Martin Durand",
          "status": "validated"
        },
        // Plus de sessions récentes...
      ],
      "competenciesProgress": {
        "validated": 22,
        "inProgress": 8,
        "notStarted": 20,
        "progressPercentage": 44
      },
      "badges": {
        "total": 8,
        "recent": [
          {
            "id": "badge_id",
            "name": "Premier pas",
            "iconUrl": "https://example.com/badges/first-step.png",
            "awardedAt": "2023-06-10T14:30:00Z"
          },
          // Plus de badges récents...
        ]
      },
      "community": {
        "totalPosts": 5,
        "totalLikes": 25,
        "totalComments": 12
      }
    }
  },
  "message": "Tableau de bord récupéré avec succès"
}
```

## Obtenir les activités récentes

```
GET /api/dashboard/activity
```

Récupère les activités récentes de l'utilisateur actuellement authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "activities": [
      {
        "id": "activity_id",
        "type": "SESSION_COMPLETED",
        "title": "Session de conduite terminée",
        "description": "Vous avez terminé une session de conduite de 2h",
        "data": {
          "sessionId": "session_id",
          "roadbookId": "roadbook_id",
          "duration": 120
        },
        "createdAt": "2023-06-15T16:00:00Z"
      },
      {
        "id": "activity_id2",
        "type": "COMPETENCY_VALIDATED",
        "title": "Compétence validée",
        "description": "Vous avez validé la compétence 'Démarrage en côte'",
        "data": {
          "competencyId": "competency_id",
          "roadbookId": "roadbook_id"
        },
        "createdAt": "2023-06-15T16:30:00Z"
      },
      {
        "id": "activity_id3",
        "type": "BADGE_EARNED",
        "title": "Badge obtenu",
        "description": "Vous avez obtenu le badge 'Premier pas'",
        "data": {
          "badgeId": "badge_id"
        },
        "createdAt": "2023-06-10T14:30:00Z"
      },
      // Plus d'activités...
    ],
    "pagination": {
      "total": 25,
      "pages": 2,
      "currentPage": 1,
      "hasNext": true,
      "hasPrev": false
    }
  },
  "message": "Activités récupérées avec succès"
}
```

## Obtenir les statistiques d'un apprenti

```
GET /api/dashboard/apprentice/:id
```

Récupère les statistiques d'un apprenti spécifique (réservé aux guides et instructeurs).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de l'apprenti dont les statistiques doivent être récupérées

**Réponse :**

```json
{
  "success": true,
  "data": {
    "stats": {
      "apprentice": {
        "id": "apprentice_id",
        "firstName": "Jean",
        "lastName": "Dupont",
        "profilePicture": "https://exemple.com/photo2.jpg"
      },
      "overview": {
        "roadbooksCount": 1,
        "sessionsCount": 15,
        "totalHours": 22.5,
        "averageSessionDuration": 90,
        "totalDistance": 325.8,
        "competenciesValidated": 22,
        "competenciesTotal": 50,
        "progressPercentage": 44
      },
      "roadbooks": [
        {
          "id": "roadbook_id",
          "title": "Carnet de conduite de Jean",
          "status": "active",
          "progress": 44,
          "createdAt": "2023-02-15T10:30:00Z",
          "lastSessionDate": "2023-06-15T14:00:00Z"
        }
      ],
      "sessionsOverTime": {
        "labels": ["Jan 2023", "Fév 2023", "Mar 2023", "Avr 2023", "Mai 2023", "Juin 2023"],
        "data": [0, 2, 4, 3, 3, 3]
      },
      "competenciesProgress": {
        "byPhase": [
          {
            "phase": 1,
            "total": 10,
            "validated": 10,
            "progressPercentage": 100
          },
          {
            "phase": 2,
            "total": 10,
            "validated": 8,
            "progressPercentage": 80
          },
          {
            "phase": 3,
            "total": 10,
            "validated": 4,
            "progressPercentage": 40
          },
          {
            "phase": 4,
            "total": 10,
            "validated": 0,
            "progressPercentage": 0
          },
          {
            "phase": 5,
            "total": 10,
            "validated": 0,
            "progressPercentage": 0
          }
        ],
        "lastValidated": [
          {
            "id": "competency_id",
            "name": "Maîtriser le démarrage en côte",
            "phase": 2,
            "validatedAt": "2023-06-15T16:30:00Z"
          },
          // Plus de compétences récemment validées...
        ]
      },
      "badgesEarned": 8
    }
  },
  "message": "Statistiques de l'apprenti récupérées avec succès"
}
```

## Obtenir les statistiques d'un roadbook

```
GET /api/dashboard/roadbook/:id
```

Récupère les statistiques d'un roadbook spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du roadbook dont les statistiques doivent être récupérées

**Réponse :**

```json
{
  "success": true,
  "data": {
    "stats": {
      "roadbook": {
        "id": "roadbook_id",
        "title": "Mon carnet de conduite",
        "status": "active",
        "apprenticeId": "apprentice_id",
        "apprenticeName": "Jean Dupont",
        "createdAt": "2023-02-15T10:30:00Z"
      },
      "overview": {
        "sessionsCount": 15,
        "totalHours": 22.5,
        "averageSessionDuration": 90,
        "totalDistance": 325.8,
        "competenciesValidated": 22,
        "competenciesTotal": 50,
        "progressPercentage": 44
      },
      "sessions": {
        "recent": [
          {
            "id": "session_id",
            "date": "2023-06-15T14:00:00Z",
            "duration": 120,
            "distance": 60.5,
            "guideName": "Martin Durand",
            "status": "validated"
          },
          // Plus de sessions récentes...
        ],
        "overTime": {
          "labels": ["Jan 2023", "Fév 2023", "Mar 2023", "Avr 2023", "Mai 2023", "Juin 2023"],
          "data": [0, 2, 4, 3, 3, 3]
        }
      },
      "competenciesProgress": {
        "byPhase": [
          {
            "phase": 1,
            "total": 10,
            "validated": 10,
            "progressPercentage": 100
          },
          {
            "phase": 2,
            "total": 10,
            "validated": 8,
            "progressPercentage": 80
          },
          {
            "phase": 3,
            "total": 10,
            "validated": 4,
            "progressPercentage": 40
          },
          {
            "phase": 4,
            "total": 10,
            "validated": 0,
            "progressPercentage": 0
          },
          {
            "phase": 5,
            "total": 10,
            "validated": 0,
            "progressPercentage": 0
          }
        ],
        "lastValidated": [
          {
            "id": "competency_id",
            "name": "Maîtriser le démarrage en côte",
            "phase": 2,
            "validatedAt": "2023-06-15T16:30:00Z"
          },
          // Plus de compétences récemment validées...
        ]
      },
      "guides": [
        {
          "id": "guide_id",
          "firstName": "Martin",
          "lastName": "Durand",
          "profilePicture": "https://exemple.com/photo3.jpg",
          "role": "parent",
          "sessionsCount": 12
        },
        // Plus de guides...
      ]
    }
  },
  "message": "Statistiques du roadbook récupérées avec succès"
}
```

## Points d'accès racine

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

