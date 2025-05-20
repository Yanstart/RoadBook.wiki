# RoadBook API Documentation - Partie 8 : Notifications

Endpoints pour gérer les notifications.

## Lister toutes les notifications

```
GET /api/notifications
```

Récupère toutes les notifications pour l'utilisateur actuellement authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)
- `status` (optionnel) - Filtrer par statut ('read', 'unread')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "notifications": [
      {
        "id": "notification_id",
        "type": "SESSION_VALIDATED",
        "title": "Session validée",
        "message": "Votre session de conduite du 15 juin a été validée par Martin Durand",
        "data": {
          "sessionId": "session_id",
          "roadbookId": "roadbook_id",
          "validatorId": "guide_id"
        },
        "isRead": false,
        "createdAt": "2023-06-15T16:30:00Z"
      },
      {
        "id": "notification_id2",
        "type": "NEW_BADGE",
        "title": "Nouveau badge",
        "message": "Félicitations ! Vous avez obtenu le badge 'Premier pas'",
        "data": {
          "badgeId": "badge_id"
        },
        "isRead": true,
        "createdAt": "2023-06-10T14:30:00Z"
      },
      // Plus de notifications...
    ],
    "pagination": {
      "total": 15,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Notifications récupérées avec succès"
}
```

## Obtenir le nombre de notifications non lues

```
GET /api/notifications/unread-count
```

Récupère le nombre de notifications non lues pour l'utilisateur actuellement authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "unreadCount": 5
  },
  "message": "Nombre de notifications non lues récupéré avec succès"
}
```

## Marquer une notification comme lue

```
PUT /api/notifications/:notificationId/read
```

Marque une notification spécifique comme lue.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `notificationId` - ID de la notification à marquer comme lue

**Réponse :**

```json
{
  "success": true,
  "data": {
    "notification": {
      "id": "notification_id",
      "isRead": true,
      "readAt": "2023-06-16T17:30:00Z"
    }
  },
  "message": "Notification marquée comme lue avec succès"
}
```

## Marquer toutes les notifications comme lues

```
PUT /api/notifications/read-all
```

Marque toutes les notifications de l'utilisateur comme lues.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "markedCount": 5
  },
  "message": "Toutes les notifications ont été marquées comme lues"
}
```

## Supprimer une notification

```
DELETE /api/notifications/:notificationId
```

Supprime une notification spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `notificationId` - ID de la notification à supprimer

**Réponse :**

```json
{
  "success": true,
  "message": "Notification supprimée avec succès"
}
```

## Supprimer toutes les notifications

```
DELETE /api/notifications
```

Supprime toutes les notifications de l'utilisateur.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `status` (optionnel) - Filtrer par statut ('read', 'unread', 'all')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "deletedCount": 15
  },
  "message": "Notifications supprimées avec succès"
}
```

## Nettoyer les anciennes notifications (admin)

```
POST /api/notifications/cleanup
```

Nettoie les anciennes notifications du système (réservé aux administrateurs).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Corps de la requête :**

```json
{
  "olderThan": "30d",
  "status": "read"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "deletedCount": 500
  },
  "message": "Nettoyage des notifications effectué avec succès"
}
```