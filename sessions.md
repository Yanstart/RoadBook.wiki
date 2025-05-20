# RoadBook API Documentation - Partie 4 : Sessions

Endpoints pour gérer les sessions de conduite.

## Obtenir une session spécifique

```
GET /api/sessions/:id
```

Récupère les détails d'une session de conduite spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de la session à récupérer

**Réponse :**

```json
{
  "success": true,
  "data": {
    "session": {
      "id": "session_id",
      "date": "2023-06-10T14:00:00Z",
      "duration": 90,
      "distance": 45.2,
      "roadbookId": "roadbook_id",
      "roadbookTitle": "Mon carnet de conduite",
      "apprenticeId": "apprentice_id",
      "apprenticeName": "Prénom Nom",
      "guideId": "guide_id",
      "guideName": "Martin Durand",
      "status": "validated",
      "weather": "cloudy",
      "route": {
        "startPoint": "Bruxelles",
        "endPoint": "Waterloo",
        "path": [
          {"lat": 50.8503, "lng": 4.3517},
          {"lat": 50.7003, "lng": 4.3917}
        ]
      },
      "notes": "Bonne session, progrès sur la gestion des ronds-points",
      "competenciesValidated": [
        {
          "id": "competency_id",
          "name": "Gérer un rond-point à plusieurs voies",
          "phase": 3
        },
        // Plus de compétences...
      ],
      "comments": [
        {
          "id": "comment_id",
          "userId": "user_id",
          "userName": "Martin Durand",
          "text": "Excellente progression sur les ronds-points",
          "createdAt": "2023-06-10T16:30:00Z"
        }
      ],
      "createdAt": "2023-06-10T14:00:00Z",
      "updatedAt": "2023-06-10T16:30:00Z"
    }
  },
  "message": "Session récupérée avec succès"
}
```

## Mettre à jour une session

```
PUT /api/sessions/:id
```

Met à jour une session de conduite existante.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de la session à mettre à jour

**Corps de la requête :**

```json
{
  "date": "2023-06-10T15:00:00Z",
  "duration": 120,
  "distance": 55.8,
  "weather": "rainy",
  "route": {
    "startPoint": "Bruxelles",
    "endPoint": "Waterloo",
    "path": [
      {"lat": 50.8503, "lng": 4.3517},
      {"lat": 50.7003, "lng": 4.3917}
    ]
  },
  "notes": "Session sous la pluie, bonne adaptation aux conditions météo"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "session": {
      "id": "session_id",
      "date": "2023-06-10T15:00:00Z",
      "duration": 120,
      "distance": 55.8,
      "weather": "rainy",
      "route": {
        "startPoint": "Bruxelles",
        "endPoint": "Waterloo",
        "path": [
          {"lat": 50.8503, "lng": 4.3517},
          {"lat": 50.7003, "lng": 4.3917}
        ]
      },
      "notes": "Session sous la pluie, bonne adaptation aux conditions météo",
      "updatedAt": "2023-06-15T10:45:30Z"
    }
  },
  "message": "Session mise à jour avec succès"
}
```

## Supprimer une session

```
DELETE /api/sessions/:id
```

Supprime une session de conduite existante.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de la session à supprimer

**Réponse :**

```json
{
  "success": true,
  "message": "Session supprimée avec succès"
}
```

## Valider une session

```
POST /api/sessions/:id/validate
```

Valide une session de conduite (par un guide ou un instructeur).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de la session à valider

**Corps de la requête :**

```json
{
  "signature": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
  "additionalNotes": "Session validée, l'apprenti a fait preuve d'une bonne maîtrise"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "session": {
      "id": "session_id",
      "status": "validated",
      "signature": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
      "validatedBy": "guide_id",
      "validatedAt": "2023-06-15T16:30:00Z"
    }
  },
  "message": "Session validée avec succès"
}
```

## Ajouter un commentaire à une session

```
POST /api/sessions/:id/comments
```

Ajoute un commentaire à une session de conduite.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de la session à laquelle ajouter un commentaire

**Corps de la requête :**

```json
{
  "text": "Excellente progression sur les dépassements et la conduite sur autoroute"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "comment": {
      "id": "comment_id",
      "sessionId": "session_id",
      "userId": "user_id",
      "userName": "Martin Durand",
      "text": "Excellente progression sur les dépassements et la conduite sur autoroute",
      "createdAt": "2023-06-15T16:45:30Z"
    }
  },
  "message": "Commentaire ajouté avec succès"
}
```