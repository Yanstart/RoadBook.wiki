# RoadBook API Documentation - Partie 6 : Badges

Endpoints pour gérer les badges (accomplissements).

## Lister tous les badges

```
GET /api/badges
```

Récupère tous les badges disponibles dans le système.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)
- `category` (optionnel) - Filtrer par catégorie ('milestone', 'skill', 'achievement', etc.)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "badges": [
      {
        "id": "badge_id",
        "name": "Premier pas",
        "description": "Compléter sa première session de conduite",
        "category": "milestone",
        "iconUrl": "https://example.com/badges/first-step.png",
        "criteria": "Terminer et valider au moins une session de conduite"
      },
      {
        "id": "badge_id2",
        "name": "Maître du parking",
        "description": "Excellente maîtrise des manœuvres de stationnement",
        "category": "skill",
        "iconUrl": "https://example.com/badges/parking-master.png",
        "criteria": "Valider toutes les compétences de stationnement"
      },
      // Plus de badges...
    ],
    "pagination": {
      "total": 25,
      "pages": 2,
      "currentPage": 1,
      "hasNext": true,
      "hasPrev": false
    }
  },
  "message": "Badges récupérés avec succès"
}
```

## Obtenir un badge spécifique

```
GET /api/badges/:badgeId
```

Récupère les détails d'un badge spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `badgeId` - ID du badge à récupérer

**Réponse :**

```json
{
  "success": true,
  "data": {
    "badge": {
      "id": "badge_id",
      "name": "Premier pas",
      "description": "Compléter sa première session de conduite",
      "category": "milestone",
      "iconUrl": "https://example.com/badges/first-step.png",
      "criteria": "Terminer et valider au moins une session de conduite",
      "rarity": "common",
      "pointsValue": 10,
      "totalAwarded": 156
    }
  },
  "message": "Badge récupéré avec succès"
}
```

## Obtenir les badges par catégorie

```
GET /api/badges/categories/:category
```

Récupère tous les badges d'une catégorie spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `category` - Catégorie de badges ('milestone', 'skill', 'achievement', etc.)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "badges": [
      {
        "id": "badge_id",
        "name": "Premier pas",
        "description": "Compléter sa première session de conduite",
        "category": "milestone",
        "iconUrl": "https://example.com/badges/first-step.png"
      },
      {
        "id": "badge_id3",
        "name": "10 heures de route",
        "description": "Accumuler 10 heures de conduite",
        "category": "milestone",
        "iconUrl": "https://example.com/badges/10-hours.png"
      },
      // Plus de badges de la catégorie...
    ]
  },
  "message": "Badges de la catégorie 'milestone' récupérés avec succès"
}
```

## Obtenir le classement des badges

```
GET /api/badges/leaderboard
```

Récupère le classement des utilisateurs basé sur les badges gagnés.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `limit` (optionnel) - Nombre d'utilisateurs à récupérer (défaut: 10)
- `category` (optionnel) - Filtrer par catégorie de badge

**Réponse :**

```json
{
  "success": true,
  "data": {
    "leaderboard": [
      {
        "userId": "user_id",
        "firstName": "Prénom",
        "lastName": "Nom",
        "profilePicture": "https://exemple.com/photo.jpg",
        "badgesCount": 15,
        "totalPoints": 350,
        "rank": 1
      },
      {
        "userId": "user_id2",
        "firstName": "Jean",
        "lastName": "Dupont",
        "profilePicture": "https://exemple.com/photo2.jpg",
        "badgesCount": 12,
        "totalPoints": 320,
        "rank": 2
      },
      // Plus d'utilisateurs...
    ]
  },
  "message": "Classement des badges récupéré avec succès"
}
```

## Obtenir les badges de l'utilisateur actuel

```
GET /api/badges/users/me
```

Récupère tous les badges de l'utilisateur actuellement authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)
- `category` (optionnel) - Filtrer par catégorie ('milestone', 'skill', 'achievement', etc.)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "badges": [
      {
        "id": "badge_id",
        "name": "Premier pas",
        "description": "Compléter sa première session de conduite",
        "category": "milestone",
        "iconUrl": "https://example.com/badges/first-step.png",
        "awardedAt": "2023-05-15T14:30:00Z"
      },
      {
        "id": "badge_id2",
        "name": "Maître du parking",
        "description": "Excellente maîtrise des manœuvres de stationnement",
        "category": "skill",
        "iconUrl": "https://example.com/badges/parking-master.png",
        "awardedAt": "2023-06-10T16:45:30Z"
      },
      // Plus de badges...
    ],
    "stats": {
      "totalBadges": 8,
      "totalPoints": 180,
      "byCategory": {
        "milestone": 3,
        "skill": 4,
        "achievement": 1
      }
    },
    "pagination": {
      "total": 8,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Badges de l'utilisateur récupérés avec succès"
}
```

## Obtenir les badges d'un utilisateur spécifique

```
GET /api/badges/users/:userId
```

Récupère tous les badges d'un utilisateur spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `userId` - ID de l'utilisateur dont les badges doivent être récupérés

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)
- `category` (optionnel) - Filtrer par catégorie ('milestone', 'skill', 'achievement', etc.)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "badges": [
      {
        "id": "badge_id",
        "name": "Premier pas",
        "description": "Compléter sa première session de conduite",
        "category": "milestone",
        "iconUrl": "https://example.com/badges/first-step.png",
        "awardedAt": "2023-05-15T14:30:00Z"
      },
      // Plus de badges...
    ],
    "stats": {
      "totalBadges": 12,
      "totalPoints": 280,
      "byCategory": {
        "milestone": 5,
        "skill": 6,
        "achievement": 1
      }
    },
    "pagination": {
      "total": 12,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Badges de l'utilisateur récupérés avec succès"
}
```

## Vérifier et attribuer de nouveaux badges

```
POST /api/badges/check
```

Vérifie les critères et attribue de nouveaux badges à l'utilisateur actuel si applicable.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "newBadges": [
      {
        "id": "badge_id3",
        "name": "10 heures de route",
        "description": "Accumuler 10 heures de conduite",
        "category": "milestone",
        "iconUrl": "https://example.com/badges/10-hours.png"
      }
    ],
    "totalBadges": 9
  },
  "message": "Badges vérifiés avec succès, 1 nouveau badge attribué"
}
```

## Créer un nouveau badge (admin)

```
POST /api/badges
```

Crée un nouveau badge dans le système (réservé aux administrateurs).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Corps de la requête :**

```json
{
  "name": "Conduite de nuit",
  "description": "Maîtriser la conduite nocturne",
  "category": "skill",
  "iconUrl": "https://example.com/badges/night-driving.png",
  "criteria": "Compléter au moins 3 sessions de conduite nocturne",
  "rarity": "uncommon",
  "pointsValue": 30,
  "requiredCompetencies": ["comp_id1", "comp_id2"]
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "badge": {
      "id": "badge_id4",
      "name": "Conduite de nuit",
      "description": "Maîtriser la conduite nocturne",
      "category": "skill",
      "iconUrl": "https://example.com/badges/night-driving.png",
      "criteria": "Compléter au moins 3 sessions de conduite nocturne",
      "rarity": "uncommon",
      "pointsValue": 30,
      "requiredCompetencies": ["comp_id1", "comp_id2"],
      "createdAt": "2023-06-16T10:30:00Z"
    }
  },
  "message": "Badge créé avec succès"
}
```

## Mettre à jour un badge (admin)

```
PUT /api/badges/:badgeId
```

Met à jour un badge existant (réservé aux administrateurs).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `badgeId` - ID du badge à mettre à jour

**Corps de la requête :**

```json
{
  "name": "Expert de la conduite de nuit",
  "description": "Maîtriser parfaitement la conduite nocturne",
  "pointsValue": 40
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "badge": {
      "id": "badge_id4",
      "name": "Expert de la conduite de nuit",
      "description": "Maîtriser parfaitement la conduite nocturne",
      "pointsValue": 40,
      "updatedAt": "2023-06-16T11:15:30Z"
    }
  },
  "message": "Badge mis à jour avec succès"
}
```

## Supprimer un badge (admin)

```
DELETE /api/badges/:badgeId
```

Supprime un badge existant (réservé aux administrateurs).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `badgeId` - ID du badge à supprimer

**Réponse :**

```json
{
  "success": true,
  "message": "Badge supprimé avec succès"
}
```

## Attribuer un badge à un utilisateur (admin)

```
POST /api/badges/award
```

Attribue un badge à un utilisateur spécifique (réservé aux administrateurs).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Corps de la requête :**

```json
{
  "badgeId": "badge_id4",
  "userId": "user_id",
  "notes": "Attribution manuelle pour excellence en conduite nocturne"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "award": {
      "badgeId": "badge_id4",
      "userId": "user_id",
      "badgeName": "Expert de la conduite de nuit",
      "userName": "Prénom Nom",
      "awardedAt": "2023-06-16T14:30:00Z",
      "notes": "Attribution manuelle pour excellence en conduite nocturne"
    }
  },
  "message": "Badge attribué avec succès"
}
```

## Révoquer un badge d'un utilisateur (admin)

```
DELETE /api/badges/:badgeId/users/:userId
```

Révoque un badge attribué à un utilisateur (réservé aux administrateurs).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `badgeId` - ID du badge à révoquer
- `userId` - ID de l'utilisateur dont le badge doit être révoqué

**Réponse :**

```json
{
  "success": true,
  "message": "Badge révoqué avec succès"
}
```