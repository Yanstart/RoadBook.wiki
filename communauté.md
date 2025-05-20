# RoadBook API Documentation - Partie 7 : Communauté

Endpoints pour gérer les fonctionnalités communautaires.

## Lister tous les posts

```
GET /api/community
```

Récupère tous les posts dans l'espace communautaire.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 10)
- `sortBy` (optionnel) - Champ de tri (défaut: 'createdAt')
- `sortOrder` (optionnel) - Ordre de tri ('asc' ou 'desc', défaut: 'desc')
- `category` (optionnel) - Filtrer par catégorie ('question', 'tip', 'story', etc.)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "posts": [
      {
        "id": "post_id",
        "title": "Conseils pour la conduite sur autoroute",
        "content": "Je partage quelques conseils qui m'ont aidé à maîtriser la conduite sur autoroute...",
        "category": "tip",
        "authorId": "user_id",
        "authorName": "Prénom Nom",
        "authorPicture": "https://exemple.com/photo.jpg",
        "likesCount": 15,
        "commentsCount": 5,
        "createdAt": "2023-06-15T10:30:00Z"
      },
      {
        "id": "post_id2",
        "title": "Comment bien gérer un rond-point à plusieurs voies ?",
        "content": "J'ai des difficultés à naviguer dans les ronds-points complexes...",
        "category": "question",
        "authorId": "user_id2",
        "authorName": "Jean Dupont",
        "authorPicture": "https://exemple.com/photo2.jpg",
        "likesCount": 8,
        "commentsCount": 12,
        "createdAt": "2023-06-14T14:45:30Z"
      },
      // Plus de posts...
    ],
    "pagination": {
      "total": 45,
      "pages": 5,
      "currentPage": 1,
      "hasNext": true,
      "hasPrev": false
    }
  },
  "message": "Posts récupérés avec succès"
}
```

## Rechercher des posts

```
GET /api/community/search
```

Recherche des posts dans l'espace communautaire.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `query` - Terme de recherche
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 10)
- `category` (optionnel) - Filtrer par catégorie ('question', 'tip', 'story', etc.)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "posts": [
      {
        "id": "post_id",
        "title": "Conseils pour la conduite sur autoroute",
        "content": "Je partage quelques conseils qui m'ont aidé à maîtriser la conduite sur autoroute...",
        "category": "tip",
        "authorId": "user_id",
        "authorName": "Prénom Nom",
        "likesCount": 15,
        "commentsCount": 5,
        "createdAt": "2023-06-15T10:30:00Z"
      },
      // Plus de posts correspondant à la recherche...
    ],
    "pagination": {
      "total": 3,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Résultats de recherche récupérés avec succès"
}
```

## Créer un nouveau post

```
POST /api/community
```

Crée un nouveau post dans l'espace communautaire.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Corps de la requête :**

```json
{
  "title": "Mon expérience d'apprentissage de la conduite",
  "content": "Je souhaite partager mon parcours d'apprentissage de la conduite avec vous...",
  "category": "story",
  "tags": ["apprentissage", "experience", "encouragement"],
  "media": [
    {
      "type": "image",
      "url": "https://exemple.com/ma-premiere-voiture.jpg"
    }
  ]
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "post": {
      "id": "post_id3",
      "title": "Mon expérience d'apprentissage de la conduite",
      "content": "Je souhaite partager mon parcours d'apprentissage de la conduite avec vous...",
      "category": "story",
      "tags": ["apprentissage", "experience", "encouragement"],
      "media": [
        {
          "type": "image",
          "url": "https://exemple.com/ma-premiere-voiture.jpg"
        }
      ],
      "authorId": "user_id",
      "authorName": "Prénom Nom",
      "likesCount": 0,
      "commentsCount": 0,
      "createdAt": "2023-06-16T15:30:00Z"
    }
  },
  "message": "Post créé avec succès"
}
```

## Obtenir les posts d'un utilisateur spécifique

```
GET /api/community/users/:userId
```

Récupère tous les posts créés par un utilisateur spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `userId` - ID de l'utilisateur dont les posts doivent être récupérés

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 10)
- `sortBy` (optionnel) - Champ de tri (défaut: 'createdAt')
- `sortOrder` (optionnel) - Ordre de tri ('asc' ou 'desc', défaut: 'desc')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "posts": [
      {
        "id": "post_id",
        "title": "Conseils pour la conduite sur autoroute",
        "content": "Je partage quelques conseils qui m'ont aidé à maîtriser la conduite sur autoroute...",
        "category": "tip",
        "likesCount": 15,
        "commentsCount": 5,
        "createdAt": "2023-06-15T10:30:00Z"
      },
      // Plus de posts de l'utilisateur...
    ],
    "pagination": {
      "total": 8,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Posts de l'utilisateur récupérés avec succès"
}
```

## Obtenir un post spécifique

```
GET /api/community/:postId
```

Récupère les détails d'un post spécifique avec ses commentaires.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `postId` - ID du post à récupérer

**Paramètres de requête :**
- `commentPage` (optionnel) - Numéro de page pour la pagination des commentaires (défaut: 1)
- `commentLimit` (optionnel) - Nombre de commentaires par page (défaut: 20)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "post": {
      "id": "post_id",
      "title": "Conseils pour la conduite sur autoroute",
      "content": "Je partage quelques conseils qui m'ont aidé à maîtriser la conduite sur autoroute...",
      "category": "tip",
      "tags": ["autoroute", "conseils", "debutant"],
      "media": [
        {
          "type": "image",
          "url": "https://exemple.com/autoroute.jpg"
        }
      ],
      "authorId": "user_id",
      "authorName": "Prénom Nom",
      "authorPicture": "https://exemple.com/photo.jpg",
      "likesCount": 15,
      "commentsCount": 5,
      "createdAt": "2023-06-15T10:30:00Z",
      "updatedAt": "2023-06-15T10:30:00Z",
      "comments": [
        {
          "id": "comment_id",
          "content": "Merci pour ces conseils utiles !",
          "authorId": "user_id2",
          "authorName": "Jean Dupont",
          "authorPicture": "https://exemple.com/photo2.jpg",
          "createdAt": "2023-06-15T11:15:30Z"
        },
        // Plus de commentaires...
      ],
      "commentPagination": {
        "total": 5,
        "pages": 1,
        "currentPage": 1,
        "hasNext": false,
        "hasPrev": false
      }
    }
  },
  "message": "Post récupéré avec succès"
}
```

## Mettre à jour un post

```
PUT /api/community/:postId
```

Met à jour un post existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `postId` - ID du post à mettre à jour

**Corps de la requête :**

```json
{
  "title": "Conseils mis à jour pour la conduite sur autoroute",
  "content": "J'ai ajouté quelques conseils supplémentaires qui m'ont aidé à maîtriser la conduite sur autoroute...",
  "tags": ["autoroute", "conseils", "debutant", "securite"]
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "post": {
      "id": "post_id",
      "title": "Conseils mis à jour pour la conduite sur autoroute",
      "content": "J'ai ajouté quelques conseils supplémentaires qui m'ont aidé à maîtriser la conduite sur autoroute...",
      "tags": ["autoroute", "conseils", "debutant", "securite"],
      "updatedAt": "2023-06-16T16:15:30Z"
    }
  },
  "message": "Post mis à jour avec succès"
}
```

## Supprimer un post

```
DELETE /api/community/:postId
```

Supprime un post existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `postId` - ID du post à supprimer

**Réponse :**

```json
{
  "success": true,
  "message": "Post supprimé avec succès"
}
```

### Ajouter un commentaire à un post

```
POST /api/community/:postId/comments
```

Ajoute un commentaire à un post existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `postId` - ID du post auquel ajouter un commentaire

**Corps de la requête :**

```json
{
  "content": "Je suis tout à fait d'accord avec ces conseils, ils m'ont beaucoup aidé !"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "comment": {
      "id": "comment_id2",
      "content": "Je suis tout à fait d'accord avec ces conseils, ils m'ont beaucoup aidé !",
      "postId": "post_id",
      "authorId": "user_id",
      "authorName": "Prénom Nom",
      "createdAt": "2023-06-16T16:30:00Z"
    }
  },
  "message": "Commentaire ajouté avec succès"
}
```

## Supprimer un commentaire

```
DELETE /api/community/comments/:commentId
```

Supprime un commentaire existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `commentId` - ID du commentaire à supprimer

**Réponse :**

```json
{
  "success": true,
  "message": "Commentaire supprimé avec succès"
}
```

## Aimer un post

```
POST /api/community/:postId/likes
```

Ajoute un "j'aime" à un post existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `postId` - ID du post à aimer

**Réponse :**

```json
{
  "success": true,
  "data": {
    "like": {
      "postId": "post_id",
      "userId": "user_id",
      "createdAt": "2023-06-16T16:45:30Z"
    },
    "likesCount": 16
  },
  "message": "Post aimé avec succès"
}
```

## Ne plus aimer un post

```
DELETE /api/community/:postId/likes
```

Retire un "j'aime" d'un post existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `postId` - ID du post à ne plus aimer

**Réponse :**

```json
{
  "success": true,
  "data": {
    "likesCount": 15
  },
  "message": "Like retiré avec succès"
}
```

## Obtenir les utilisateurs qui ont aimé un post

```
GET /api/community/:postId/likes
```

Récupère la liste des utilisateurs qui ont aimé un post spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `postId` - ID du post dont les likes doivent être récupérés

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "likes": [
      {
        "userId": "user_id",
        "firstName": "Prénom",
        "lastName": "Nom",
        "profilePicture": "https://exemple.com/photo.jpg",
        "likedAt": "2023-06-15T14:30:00Z"
      },
      {
        "userId": "user_id2",
        "firstName": "Jean",
        "lastName": "Dupont",
        "profilePicture": "https://exemple.com/photo2.jpg",
        "likedAt": "2023-06-15T15:45:30Z"
      },
      // Plus d'utilisateurs...
    ],
    "pagination": {
      "total": 15,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Utilisateurs ayant aimé le post récupérés avec succès"
}
```

## Vérifier si l'utilisateur a aimé un post

```
GET /api/community/:postId/likes/check
```

Vérifie si l'utilisateur actuellement authentifié a aimé un post spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `postId` - ID du post à vérifier

**Réponse :**

```json
{
  "success": true,
  "data": {
    "hasLiked": true,
    "likedAt": "2023-06-15T14:30:00Z"
  },
  "message": "Statut de like vérifié avec succès"
}
```