# RoadBook API Documentation - Partie 2 : Utilisateurs

Endpoints pour gérer les profils utilisateurs.

### Obtenir le profil actuel

```
GET /api/users/me
```

Récupère le profil de l'utilisateur actuellement authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_id",
      "email": "utilisateur@exemple.com",
      "firstName": "Prénom",
      "lastName": "Nom",
      "role": "apprentice",
      "profilePicture": "https://exemple.com/photo.jpg",
      "createdAt": "2023-01-15T14:30:00Z",
      "updatedAt": "2023-05-22T09:15:30Z"
    }
  },
  "message": "Profil utilisateur récupéré avec succès"
}
```

## Mettre à jour le profil actuel

```
PUT /api/users/me
```

Met à jour le profil de l'utilisateur actuellement authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Corps de la requête :**

```json
{
  "firstName": "NouveauPrénom",
  "lastName": "NouveauNom",
  "profilePicture": "https://exemple.com/nouvelle-photo.jpg",
  "phoneNumber": "+33612345678"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_id",
      "email": "utilisateur@exemple.com",
      "firstName": "NouveauPrénom",
      "lastName": "NouveauNom",
      "profilePicture": "https://exemple.com/nouvelle-photo.jpg",
      "phoneNumber": "+33612345678"
    }
  },
  "message": "Profil utilisateur mis à jour avec succès"
}
```

## Changer le mot de passe

```
PUT /api/users/me/password
```

Change le mot de passe de l'utilisateur actuellement authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Corps de la requête :**

```json
{
  "currentPassword": "MotDePasseActuel123!",
  "newPassword": "NouveauMotDePasse456!"
}
```

**Réponse :**

```json
{
  "success": true,
  "message": "Mot de passe changé avec succès"
}
```

## Obtenir un utilisateur spécifique

```
GET /api/users/:id
```

Récupère les informations d'un utilisateur spécifique par son ID.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de l'utilisateur à récupérer

**Réponse :**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_id",
      "firstName": "Prénom",
      "lastName": "Nom",
      "role": "guide",
      "profilePicture": "https://exemple.com/photo.jpg"
    }
  },
  "message": "Utilisateur récupéré avec succès"
}
```

## Mettre à jour un utilisateur spécifique

```
PUT /api/users/:id
```

Met à jour les informations d'un utilisateur spécifique (réservé aux administrateurs).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de l'utilisateur à mettre à jour

**Corps de la requête :**

```json
{
  "firstName": "NouveauPrénom",
  "lastName": "NouveauNom",
  "role": "instructor"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_id",
      "firstName": "NouveauPrénom",
      "lastName": "NouveauNom",
      "role": "instructor"
    }
  },
  "message": "Utilisateur mis à jour avec succès"
}
```

## Obtenir les sessions d'un utilisateur

```
GET /api/users/:userId/sessions
```

Récupère toutes les sessions de conduite d'un utilisateur spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `userId` - ID de l'utilisateur dont les sessions doivent être récupérées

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
        "roadbookId": "roadbook_id",
        "guideId": "guide_id",
        "status": "validated",
        "weather": "cloudy",
        "route": {
          "startPoint": "Bruxelles",
          "endPoint": "Waterloo"
        }
      },
      // Plus de sessions...
    ],
    "pagination": {
      "total": 25,
      "pages": 3,
      "currentPage": 1,
      "hasNext": true,
      "hasPrev": false
    }
  },
  "message": "Sessions récupérées avec succès"
}
```