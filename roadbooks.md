# RoadBook API Documentation - Partie 3 : Roadbooks

Endpoints pour gérer les carnets de conduite (roadbooks).

## Lister tous les roadbooks de l'utilisateur

```
GET /api/roadbooks
```

Récupère tous les roadbooks pour l'utilisateur actuellement authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 10)
- `status` (optionnel) - Filtrer par statut ('active', 'completed', 'archived')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "roadbooks": [
      {
        "id": "roadbook_id",
        "title": "Mon carnet de conduite",
        "status": "active",
        "apprenticeId": "apprentice_id",
        "apprenticeName": "Prénom Nom",
        "progress": 45,
        "createdAt": "2023-01-15T14:30:00Z",
        "updatedAt": "2023-06-10T09:15:30Z",
        "totalSessions": 15,
        "totalHours": 22.5
      },
      // Plus de roadbooks...
    ],
    "pagination": {
      "total": 3,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Roadbooks récupérés avec succès"
}
```

## Créer un nouveau roadbook

```
POST /api/roadbooks
```

Crée un nouveau carnet de conduite.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Corps de la requête :**

```json
{
  "title": "Mon carnet de conduite",
  "description": "Carnet pour la préparation au permis B",
  "nationalRegistryNumber": "89.05.01-123.45", // Numéro de registre national de l'apprenant
  "vehicleInfo": {
    "make": "Toyota",
    "model": "Yaris",
    "year": 2020,
    "plate": "1-ABC-123"
  }
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "roadbook": {
      "id": "roadbook_id",
      "title": "Mon carnet de conduite",
      "description": "Carnet pour la préparation au permis B",
      "status": "active",
      "apprenticeId": "apprentice_id",
      "nationalRegistryNumber": "89.05.01-123.45",
      "vehicleInfo": {
        "make": "Toyota",
        "model": "Yaris",
        "year": 2020,
        "plate": "1-ABC-123"
      },
      "createdAt": "2023-06-15T10:30:00Z"
    }
  },
  "message": "Roadbook créé avec succès"
}
```

## Obtenir les roadbooks où l'utilisateur est guide

```
GET /api/roadbooks/guided
```

Récupère tous les roadbooks où l'utilisateur actuel est guide.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 10)
- `status` (optionnel) - Filtrer par statut ('active', 'completed', 'archived')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "roadbooks": [
      {
        "id": "roadbook_id",
        "title": "Carnet de conduite de Jean",
        "status": "active",
        "apprenticeId": "apprentice_id",
        "apprenticeName": "Jean Dupont",
        "progress": 65,
        "createdAt": "2023-02-20T14:30:00Z",
        "updatedAt": "2023-06-12T16:45:30Z",
        "totalSessions": 12,
        "totalHours": 18
      },
      // Plus de roadbooks...
    ],
    "pagination": {
      "total": 5,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Roadbooks guidés récupérés avec succès"
}
```

## Obtenir un roadbook spécifique

```
GET /api/roadbooks/:id
```

Récupère les détails d'un roadbook spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du roadbook à récupérer

**Réponse :**

```json
{
  "success": true,
  "data": {
    "roadbook": {
      "id": "roadbook_id",
      "title": "Mon carnet de conduite",
      "description": "Carnet pour la préparation au permis B",
      "status": "active",
      "apprenticeId": "apprentice_id",
      "apprenticeName": "Prénom Nom",
      "guides": [
        {
          "id": "guide_id",
          "firstName": "Martin",
          "lastName": "Durand",
          "role": "guide"
        }
      ],
      "nationalRegistryNumber": "89.05.01-123.45",
      "vehicleInfo": {
        "make": "Toyota",
        "model": "Yaris",
        "year": 2020,
        "plate": "1-ABC-123"
      },
      "progress": 45,
      "createdAt": "2023-01-15T14:30:00Z",
      "updatedAt": "2023-06-10T09:15:30Z",
      "totalSessions": 15,
      "totalHours": 22.5,
      "competenciesProgress": {
        "total": 50,
        "validated": 22,
        "inProgress": 8,
        "notStarted": 20
      }
    }
  },
  "message": "Roadbook récupéré avec succès"
}
```

## Mettre à jour un roadbook

```
PUT /api/roadbooks/:id
```

Met à jour un roadbook existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du roadbook à mettre à jour

**Corps de la requête :**

```json
{
  "title": "Mon carnet de conduite - Mise à jour",
  "description": "Carnet mis à jour pour le permis B",
  "vehicleInfo": {
    "make": "Toyota",
    "model": "Corolla",
    "year": 2021,
    "plate": "1-XYZ-789"
  }
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "roadbook": {
      "id": "roadbook_id",
      "title": "Mon carnet de conduite - Mise à jour",
      "description": "Carnet mis à jour pour le permis B",
      "vehicleInfo": {
        "make": "Toyota",
        "model": "Corolla",
        "year": 2021,
        "plate": "1-XYZ-789"
      },
      "updatedAt": "2023-06-15T11:45:30Z"
    }
  },
  "message": "Roadbook mis à jour avec succès"
}
```

## Supprimer un roadbook

```
DELETE /api/roadbooks/:id
```

Supprime un roadbook existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du roadbook à supprimer

**Réponse :**

```json
{
  "success": true,
  "message": "Roadbook supprimé avec succès"
}
```

## Mettre à jour le statut d'un roadbook

```
PATCH /api/roadbooks/:id/status
```

Met à jour le statut d'un roadbook existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du roadbook à mettre à jour

**Corps de la requête :**

```json
{
  "status": "completed"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "roadbook": {
      "id": "roadbook_id",
      "status": "completed",
      "updatedAt": "2023-06-15T14:30:00Z"
    }
  },
  "message": "Statut du roadbook mis à jour avec succès"
}
```

### Assigner un guide à un roadbook

```
POST /api/roadbooks/:id/guide
```

Assigne un guide à un roadbook existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du roadbook auquel assigner un guide

**Corps de la requête :**

```json
{
  "guideId": "guide_user_id",
  "role": "parent" // Peut être "parent", "instructor", "friend" ou "other"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "guide": {
      "id": "guide_user_id",
      "firstName": "Martin",
      "lastName": "Durand",
      "role": "guide",
      "relationshipRole": "parent"
    }
  },
  "message": "Guide assigné au roadbook avec succès"
}
```

## Obtenir les sessions d'un roadbook

```
GET /api/roadbooks/:id/sessions
```

Récupère toutes les sessions de conduite associées à un roadbook.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du roadbook dont les sessions doivent être récupérées

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 10)
- `sortBy` (optionnel) - Champ de tri (défaut: 'date')
- `sortOrder` (optionnel) - Ordre de tri ('asc' ou 'desc', défaut: 'desc')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "sessions": [
      {
        "id": "session_id",
        "date": "2023-06-10T14:00:00Z",
        "duration": 90,
        "distance": 45.2,
        "guideId": "guide_id",
        "guideName": "Martin Durand",
        "status": "validated",
        "weather": "cloudy",
        "route": {
          "startPoint": "Bruxelles",
          "endPoint": "Waterloo"
        },
        "competenciesValidated": 5
      },
      // Plus de sessions...
    ],
    "pagination": {
      "total": 15,
      "pages": 2,
      "currentPage": 1,
      "hasNext": true,
      "hasPrev": false
    }
  },
  "message": "Sessions récupérées avec succès"
}
```

### Créer une nouvelle session

```
POST /api/roadbooks/:id/sessions
```

Crée une nouvelle session de conduite pour un roadbook.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du roadbook pour lequel créer une session

**Corps de la requête :**

```json
{
  "date": "2023-06-15T14:00:00Z",
  "duration": 120,
  "distance": 60.5,
  "guideId": "guide_user_id",
  "weather": "sunny",
  "route": {
    "startPoint": "Bruxelles",
    "endPoint": "Namur",
    "path": [
      {"lat": 50.8503, "lng": 4.3517},
      {"lat": 50.7503, "lng": 4.8517}
    ]
  },
  "notes": "Conduite sur autoroute, bonne maîtrise des dépassements"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "session": {
      "id": "session_id",
      "date": "2023-06-15T14:00:00Z",
      "duration": 120,
      "distance": 60.5,
      "roadbookId": "roadbook_id",
      "guideId": "guide_user_id",
      "guideName": "Martin Durand",
      "status": "pending",
      "weather": "sunny",
      "route": {
        "startPoint": "Bruxelles",
        "endPoint": "Namur",
        "path": [
          {"lat": 50.8503, "lng": 4.3517},
          {"lat": 50.7503, "lng": 4.8517}
        ]
      },
      "notes": "Conduite sur autoroute, bonne maîtrise des dépassements",
      "createdAt": "2023-06-15T15:45:30Z"
    }
  },
  "message": "Session créée avec succès"
}
```